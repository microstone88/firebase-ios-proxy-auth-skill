# Token Handling & Proxy Auth

## Problem

Every proxy request needs a Firebase JWT in the `Authorization` header. Token
fetching is async and can fail. Multiple services (OpenAI, Places, Chat
Completions, usage enforcement) all need the same auth headers.

Duplicating the token-fetch logic in each service causes drift: one service
refreshes on failure, another doesn't; one adds App Attest headers, another
forgets them.

## Pattern: ProxyAuthProvider

A single class owns header attachment. Every service delegates auth to it.

```swift
import Foundation
import CryptoKit

/// Abstraction over Firebase auth for testing without the real SDK.
protocol ProxyAuthServiceProviding: Sendable {
    func ensureAuthenticated() async throws
    func getIDToken(forceRefresh: Bool) async throws -> String
}

extension ProxyAuthServiceProviding {
    func getIDToken() async throws -> String {
        try await getIDToken(forceRefresh: false)
    }
}

/// Abstraction over the full header-attachment step.
protocol ProxyAuthProviding {
    func addAuthenticationHeaders(to request: inout URLRequest) async throws
    /// Force-refresh the underlying Firebase token.
    /// Call once before retrying a request that received HTTP 403.
    func forceTokenRefresh() async throws
}
```

```swift
final class ProxyAuthProvider: ProxyAuthProviding {
    // Stored as optional so the singleton is resolved lazily.
    // ProxyAuthProvider may be initialized before FirebaseApp.configure().
    private let _authService: (any ProxyAuthServiceProviding)?

    private var authService: any ProxyAuthServiceProviding {
        _authService ?? AppAuthService.shared
    }

    init(authService: (any ProxyAuthServiceProviding)? = nil) {
        self._authService = authService
    }

    func forceTokenRefresh() async throws {
        _ = try await authService.getIDToken(forceRefresh: true)
    }

    func addAuthenticationHeaders(to request: inout URLRequest) async throws {
        let token = try await authService.getIDToken()
        request.addValue("Bearer \(token)", forHTTPHeaderField: "Authorization")

        // App Attest is best-effort: failure is logged, request proceeds without it.
        // Remove this block if your backend does not use App Attest.
        #if !targetEnvironment(simulator)
        await attachAppAttestHeaders(to: &request)
        #endif
    }
}
```

## Lazy Firebase Resolution

`ProxyAuthProvider` stores `_authService` as optional. The computed `authService`
property falls back to `AppAuthService.shared` on first access — not at init.
This avoids a crash when the provider is allocated before `FirebaseApp.configure()`
runs (common in app startup sequences where singletons are pre-created).

```swift
// Safe — shared is not accessed at init time
let provider = ProxyAuthProvider()

// Later, when addAuthenticationHeaders is called:
// authService → AppAuthService.shared (FirebaseApp already configured by now)
```

If you always control init order, you can simplify by injecting directly:

```swift
let provider = ProxyAuthProvider(authService: AppAuthService.shared)
```

## App Attest Headers (Best-Effort)

App Attest provides hardware-backed proof that the request comes from a genuine
iOS device running an unmodified build. It is a defence-in-depth layer — not a
hard auth gate. Failure must be non-blocking.

```swift
private func attachAppAttestHeaders(to request: inout URLRequest) async {
    guard AppAttestService.shared.isAttested,
          let keyID = AppAttestService.shared.getKeyID() else { return }

    do {
        // Server-issued nonce binds the assertion to a specific challenge
        // and prevents replay attacks.
        let (challengeID, challengeBytes) = try await AppAttestService.shared.fetchChallenge(purpose: "assertion")
        let clientData = Data(SHA256.hash(data: challengeBytes))
        let assertion = try await AppAttestService.shared.generateAssertion(for: clientData)

        request.addValue(assertion.base64EncodedString(),  forHTTPHeaderField: "X-App-Attest-Assertion")
        request.addValue(keyID,                            forHTTPHeaderField: "X-App-Attest-Key-Id")
        request.addValue(clientData.base64EncodedString(), forHTTPHeaderField: "X-App-Attest-Client-Data")
        request.addValue(challengeID,                      forHTTPHeaderField: "X-App-Attest-Challenge-Id")
    } catch {
        // Log but do NOT throw — request proceeds without App Attest.
        print("App Attest assertion failed (non-fatal): \(error)")
    }
}
```

## `getIDToken` with `ensureAuthenticated` Fallback

`getIDToken` should call `ensureAuthenticated()` if `currentUser` is nil. This
handles the edge case where a token is requested before auth state restoration
completes (e.g., a background refresh immediately after cold launch).

```swift
// In your AppAuthService:
func getIDToken(forceRefresh: Bool = false) async throws -> String {
    if currentUser == nil {
        try await ensureAuthenticated()
    }
    guard let user = currentUser else {
        throw AuthError.noUserAuthenticated
    }
    return try await user.getIDToken(forcingRefresh: forceRefresh)
}
```

## Conforming AppAuthService to the Protocol

```swift
// Extend your auth service to conform — no extra code needed if the
// method signatures already match.
extension AppAuthService: ProxyAuthServiceProviding {}
```

## Test Doubles

```swift
// Always succeeds — for happy-path tests
final class FakeAuthService: ProxyAuthServiceProviding {
    var stubbedToken = "test-firebase-token"

    func ensureAuthenticated() async throws {}
    func getIDToken(forceRefresh: Bool) async throws -> String { stubbedToken }
}

// Always throws — for failure-path tests
final class FailingAuthService: ProxyAuthServiceProviding {
    func ensureAuthenticated() async throws {
        throw NSError(domain: "test", code: -1)
    }
    func getIDToken(forceRefresh: Bool) async throws -> String {
        throw NSError(domain: "test", code: -1)
    }
}

// Spy — records calls for assertion
final class SpyAuthService: ProxyAuthServiceProviding {
    var ensureAuthCallCount = 0
    var getIDTokenCallCount = 0
    var forceRefreshRequested = false

    func ensureAuthenticated() async throws { ensureAuthCallCount += 1 }
    func getIDToken(forceRefresh: Bool) async throws -> String {
        getIDTokenCallCount += 1
        if forceRefresh { forceRefreshRequested = true }
        return "spy-token"
    }
}
```

Unit test:

```swift
@Test("addAuthenticationHeaders attaches Bearer token")
func attachesBearerToken() async throws {
    let authService = FakeAuthService()
    let provider = ProxyAuthProvider(authService: authService)
    var request = URLRequest(url: URL(string: "https://example.com")!)

    try await provider.addAuthenticationHeaders(to: &request)

    #expect(request.value(forHTTPHeaderField: "Authorization") == "Bearer test-firebase-token")
}
```

## Anti-Patterns

- **Fetching tokens in each service independently** — no consistent error handling
  or force-refresh behaviour across services.
- **Storing the token as a property and reusing it** — Firebase tokens expire after
  1 hour. Always call `getIDToken()` fresh for each request; Firebase caches it
  internally and only makes a network call when it has expired.
- **Making App Attest failure fatal** — attestation can fail for legitimate reasons
  (no network for challenge fetch, first launch before attestation). Always continue
  without it.
