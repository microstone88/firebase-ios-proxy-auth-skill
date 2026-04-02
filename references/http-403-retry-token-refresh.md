# HTTP 403 Retry with Token Refresh

## Problem

Firebase ID tokens expire after 1 hour. A long-lived app session will eventually
make a proxy request with an expired token and receive HTTP 403. Without a retry
strategy, the user sees a cryptic error for a transient condition that resolves
itself with a fresh token.

But a naive retry (retry unconditionally) creates an infinite loop if the token
is revoked or the App Attest key is stale. The retry must be bounded.

## Pattern: Catch 403 → Refresh → Rebuild → Retry Once → Escalate

Three steps:

1. **Catch** the first 403.
2. **Force-refresh** the Firebase token via `APIRouting.strategy.forceTokenRefresh()`.
3. **Rebuild** the request (not reuse — the old request has the expired token in
   its `Authorization` header).
4. **Retry once** with the fresh request.
5. On **persistent 403** after the retry: escalate (clear App Attest state, throw).

### Variant A: Recursive with `isRetry` Flag

Suitable when the request builder is async and the retry is a recursive call.

```swift
func performRequest(buildRequest: @escaping () async throws -> URLRequest) async throws -> Response {
    let request = try await buildRequest()
    return try await _performOnce(request: request, buildRequest: buildRequest, isRetry: false)
}

private func _performOnce(
    request: URLRequest,
    buildRequest: @escaping () async throws -> URLRequest,
    isRetry: Bool
) async throws -> Response {
    let (data, response) = try await URLSession.shared.data(for: request)
    let http = response as! HTTPURLResponse

    if http.statusCode == 403 {
        if !isRetry {
            // First 403: stale token. Force-refresh and rebuild with fresh headers.
            try? await APIRouting.strategy.forceTokenRefresh()
            let retryRequest = try await buildRequest()
            return try await _performOnce(request: retryRequest, buildRequest: buildRequest, isRetry: true)
        } else {
            // Persistent 403: likely a stale App Attest key, not just a stale token.
            // Clear attestation so it re-registers on next app launch.
            AppAttestService.shared.clearAttestation()
            throw APIError.httpError(403)
        }
    }

    guard (200..<300).contains(http.statusCode) else {
        throw APIError.httpError(http.statusCode)
    }
    return try JSONDecoder().decode(Response.self, from: data)
}
```

### Variant B: Nested do-catch

Suitable when errors are typed and the retry is a new call, not recursive.

```swift
var response: APIResponse
do {
    response = try await APIClient.send(urlRequest)
} catch let error as APIError where error.is403 {
    // First 403: force-refresh and retry.
    try? await APIRouting.strategy.forceTokenRefresh()
    let retryRequest = try await makeRequest()  // rebuilds with fresh token
    do {
        response = try await APIClient.send(retryRequest)
    } catch let retryError as APIError where retryError.is403 {
        // Persistent 403: escalate.
        AppAttestService.shared.clearAttestation()
        throw retryError
    }
}
```

Add `is403` to your error type:

```swift
extension APIError {
    var is403: Bool {
        if case .httpError(let statusCode) = self, statusCode == 403 { return true }
        return false
    }
}
```

## Distinguishing 401 from 403

Some endpoints differentiate:
- **401 Unauthorized** — no valid token exists at all. Re-authenticate from scratch.
- **403 Forbidden** — a valid user exists but the token is stale. Force-refresh only.

```swift
// In a usage-enforcement pipeline with its own auth service:
catch let error as EnforcementError {
    if case .httpError(let status, _, _, _, _) = error, status == 401 || status == 403 {
        // Always re-authenticate first (covers both missing and expired cases).
        try await SecondaryAuthService.shared.ensureAuthenticated()

        if status == 403 {
            // Force-refresh specifically so makeRequest() picks up a fresh JWT.
            _ = try? await SecondaryAuthService.shared.getIDToken(forceRefresh: true)
        }

        let retryRequest = try await makeRequest()
        return try await execute(retryRequest, responseType: responseType)
    }
    throw error
}
```

## Why `forceTokenRefresh` is on the Strategy, Not the Auth Service Directly

Services call `APIRouting.strategy.forceTokenRefresh()`, not
`AppAuthService.shared.getIDToken(forceRefresh: true)` directly. This keeps
services free of any direct Firebase dependency and respects the strategy
abstraction: in `DirectAPIStrategy`, `forceTokenRefresh()` is a no-op because
static API keys don't expire.

## Why Rebuild the Request, Not Reuse It

The expired token is embedded in the existing `URLRequest`'s `Authorization`
header as a header value string. Mutating a `URLRequest` is possible but
error-prone (headers can have multiple values). It is safer and clearer to call
the original request builder again — it calls `addAuthenticationHeaders`, which
calls `getIDToken()` on the auth service, which now returns the fresh token.

## Why Clear App Attest on Persistent 403

A persistent 403 after a successful token refresh indicates the Firebase token
is not the issue. The most common cause is a stale App Attest key: the key
exists in the Keychain but has not been registered with the backend (e.g., after
an app reinstall). Clearing the attestation state forces `attestIfNeeded()` to
re-register the key on the next app launch.

## Error Swallowing in `forceTokenRefresh`

Notice `try?` in `try? await APIRouting.strategy.forceTokenRefresh()`. A
refresh failure (e.g., no network) should not prevent the retry attempt. The
retry will likely fail too, but with a meaningful error from the API call rather
than a confusing "token refresh failed" error that masks the original 403.

## Anti-Patterns

- **Retrying more than once** — creates cascading failures under load and can
  exceed rate limits.
- **Reusing the original `URLRequest`** — the expired token is baked into its
  headers. Always rebuild.
- **Silently swallowing the persistent 403** — the user ends up with a hanging UI.
  Throw after escalation.
- **Calling `forceTokenRefresh` inside `DirectAPIStrategy`** — static API keys do
  not expire. The default no-op is intentional.
