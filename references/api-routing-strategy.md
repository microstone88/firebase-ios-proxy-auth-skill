# API Routing Strategy

## Problem

Debug builds should call third-party APIs directly with embedded API keys (fast
iteration, no proxy dependency). Release builds must route through the backend
proxy using Firebase JWT (no API keys in the production binary).

Scattering `#if DEBUG` checks inside service classes creates noise, makes the
service logic hard to follow, and means any service that forgets the check
silently leaks an API key in production.

## Pattern: Compile-Time Strategy Selection

Define an `APIRoutingStrategy` protocol. Provide two implementations. Select
once at compile time in a single location. Services use `APIRouting.strategy`
and contain zero `#if DEBUG` checks.

```swift
// APIRoutingStrategy.swift

protocol APIRoutingStrategy {
    // MARK: - URL Properties
    var primaryAPIURL: String { get }
    var secondaryAPIURL: String { get }
    // Add one URL property per proxied API.

    // MARK: - Auth
    /// Add auth headers appropriate for this strategy (API key or Firebase JWT).
    func addPrimaryAPIAuth(to request: inout URLRequest) async throws
    func addSecondaryAPIAuth(to request: inout URLRequest) async throws

    /// Force-refresh the Firebase ID token.
    /// Default is a no-op — DirectAPIStrategy uses static keys that don't expire.
    func forceTokenRefresh() async throws
}

extension APIRoutingStrategy {
    func forceTokenRefresh() async throws {}  // default no-op
}

// Global compile-time selector — the only #if DEBUG in the auth stack.
enum APIRouting {
    #if DEBUG
    nonisolated(unsafe) static var strategy: any APIRoutingStrategy = DirectAPIStrategy()
    #else
    nonisolated(unsafe) static var strategy: any APIRoutingStrategy = ProxyAPIStrategy()
    #endif
}
```

`nonisolated(unsafe)` satisfies Swift 6's `Sendable` requirement for a global
`var` without adding actor isolation — `strategy` is written once at launch and
never mutated on a data-race path.

## DirectAPIStrategy (Debug)

Reads API keys from `Info.plist`. Never links proxy URLs or Firebase auth.

```swift
// DirectAPIStrategy.swift (DEBUG only)

final class DirectAPIStrategy: APIRoutingStrategy, @unchecked Sendable {
    // Keys are read from Info.plist — never hardcoded in source.
    private var primaryAPIKey: String {
        Bundle.main.infoDictionary?["PRIMARY_API_KEY"] as? String ?? ""
    }

    var primaryAPIURL: String   { "https://api.primary-service.com/v1/endpoint" }
    var secondaryAPIURL: String { "https://api.secondary-service.com/v1/endpoint" }

    func addPrimaryAPIAuth(to request: inout URLRequest) async throws {
        request.addValue("Bearer \(primaryAPIKey)", forHTTPHeaderField: "Authorization")
    }

    func addSecondaryAPIAuth(to request: inout URLRequest) async throws {
        request.addValue(secondaryAPIKey, forHTTPHeaderField: "X-API-Key")
    }

    // forceTokenRefresh() inherits the default no-op — static keys don't expire.
}
```

## ProxyAPIStrategy (Release)

Routes all requests through the backend proxy. All auth delegated to
`ProxyAuthProvider`. Injectable `baseURL` and `authProvider` for unit tests.

```swift
// ProxyAPIStrategy.swift

final class ProxyAPIStrategy: APIRoutingStrategy, @unchecked Sendable {
    private let baseURL: String
    private let authProvider: any ProxyAuthProviding

    init(
        baseURL: String? = nil,
        authProvider: (any ProxyAuthProviding)? = nil
    ) {
        self.baseURL = baseURL ?? BackendURLResolver.resolve()?.absoluteString ?? ""
        self.authProvider = authProvider ?? ProxyAuthProvider()
    }

    func forceTokenRefresh() async throws {
        try await authProvider.forceTokenRefresh()
    }

    // MARK: - Proxy URL Convention: /v1/proxy/{service}/{endpoint}

    private func proxyURL(_ path: String) -> String {
        guard !baseURL.isEmpty else { return "" }
        return "\(baseURL)\(path)"
    }

    var primaryAPIURL: String   { proxyURL("/v1/proxy/primary-service/endpoint") }
    var secondaryAPIURL: String { proxyURL("/v1/proxy/secondary-service/endpoint") }

    // Provider-parameterised URL example:
    func chatCompletionsURL(for provider: String) -> String {
        proxyURL("/v1/proxy/chat-completions/\(provider)")
    }

    // MARK: - Auth (all delegated to ProxyAuthProvider)

    func addPrimaryAPIAuth(to request: inout URLRequest) async throws {
        try await authProvider.addAuthenticationHeaders(to: &request)
    }

    func addSecondaryAPIAuth(to request: inout URLRequest) async throws {
        try await authProvider.addAuthenticationHeaders(to: &request)
    }
}
```

## Why Per-API Auth Methods?

Different third-party APIs use different auth header formats:
- OpenAI: `Authorization: Bearer <key>`
- Google APIs: `X-Goog-Api-Key: <key>` + `X-Ios-Bundle-Identifier: <bundle>`

`DirectAPIStrategy` needs this distinction. `ProxyAPIStrategy` happens to use
the same `ProxyAuthProvider` for all of them — but the protocol preserves the
distinction so the contract is correct for both implementations.

## Proxy URL Convention

Use a consistent path prefix that signals "this is proxied":

```
{baseURL}/v1/proxy/{upstream-service}/{endpoint}
```

Examples:
- `/v1/proxy/openai/responses`
- `/v1/proxy/places/nearby-search`
- `/v1/proxy/places/details/{placeId}`
- `/v1/proxy/chat-completions/{provider}`
- `/v1/proxy/geocoding`

Benefits:
- Backend can route by path prefix without inspecting headers
- Easy to trace in logs — all proxy calls share a prefix
- Avoids collisions with your own API paths (`/v1/usage/...` vs `/v1/proxy/...`)

## Making ProxyAPIStrategy Testable

```swift
// In tests: inject a fake base URL and a spy auth provider
let spy = SpyProxyAuthProvider()
let strategy = ProxyAPIStrategy(
    baseURL: "https://test.example.com",
    authProvider: spy
)

var request = URLRequest(url: URL(string: strategy.primaryAPIURL)!)
try await strategy.addPrimaryAPIAuth(to: &request)

#expect(spy.addAuthHeadersCallCount == 1)
#expect(request.value(forHTTPHeaderField: "Authorization") != nil)
```

## Anti-Patterns

- **`#if DEBUG` in service classes** — the strategy pattern exists to push this
  into one place. A service with its own `#if DEBUG` bypasses the abstraction.
- **Hardcoding API keys in source** — always read from `Info.plist` or `.xcconfig`
  and ensure these files are gitignored.
- **Making `forceTokenRefresh` throw fatally in `DirectAPIStrategy`** — the default
  no-op is correct. Static keys don't expire and there's nothing to refresh.
