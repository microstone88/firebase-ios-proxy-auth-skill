# Dual Firebase App Isolation

## Problem

A secondary service (e.g., usage enforcement, analytics, a B2B integration)
needs its own Firebase auth pipeline. If it shares the primary `Auth.auth()`
instance, a user sign-out or token refresh in the UI layer disrupts the
secondary service mid-request.

Common symptoms:
- Usage enforcement requests fail immediately after user signs out
- Token refresh in one service triggers listener callbacks that interrupt another
- Anonymous users created for the secondary service appear in the primary auth state

## Pattern: Named Firebase App Instance

Firebase supports multiple app instances in the same process. Use
`FirebaseApp.configure(name:options:)` to create a secondary app with its own
`Auth` instance, its own user state, and its own token cache.

```swift
// UsageEnforcementFirebaseApp.swift

import FirebaseCore
import FirebaseAuth

enum UsageEnforcementFirebaseApp {
    private static let appName = "usage-enforcement"

    /// Configure the secondary Firebase app if it hasn't been configured yet.
    /// Safe to call multiple times — idempotent.
    static func configureIfNeeded() {
        // Guard prevents crash on double-configuration.
        guard FirebaseApp.app(name: appName) == nil else { return }

        guard let path = Bundle.main.path(forResource: "GoogleService-Info", ofType: "plist"),
              let options = FirebaseOptions(contentsOfFile: path)
        else {
            // Log and return — do not crash. The secondary service will degrade gracefully.
            print("Warning: Secondary Firebase app not configured — missing GoogleService-Info.plist")
            return
        }

        FirebaseApp.configure(name: appName, options: options)
    }

    /// Returns the Auth instance for the secondary Firebase app.
    /// Returns nil if the app is not configured (graceful degradation path).
    static func auth() -> Auth? {
        guard let app = FirebaseApp.app(name: appName) else { return nil }
        return Auth.auth(app: app)
    }
}
```

## Secondary Auth Service

The secondary auth service is simpler than the primary — it only needs anonymous
auth. No Google/Apple sign-in, no suppress flag, no state restoration wait.

```swift
// SecondaryAuthService.swift

import FirebaseAuth

@MainActor
final class SecondaryAuthService {
    static let shared = SecondaryAuthService()
    private init() {}

    private func auth() -> Auth? {
        UsageEnforcementFirebaseApp.configureIfNeeded()
        return UsageEnforcementFirebaseApp.auth()
    }

    /// Ensure a Firebase user exists in the secondary pipeline.
    /// Creates an anonymous user if none exists.
    func ensureAuthenticated() async throws {
        guard let auth = auth() else {
            throw SecondaryAuthError.notConfigured
        }
        guard auth.currentUser == nil else { return }

        let result = try await auth.signInAnonymously()
        _ = result.user.uid  // force-unwrap safety: signInAnonymously always returns a user
    }

    func getCurrentUID() -> String? {
        auth()?.currentUser?.uid
    }

    func getIDToken(forceRefresh: Bool = false) async throws -> String {
        guard let auth = auth() else {
            throw SecondaryAuthError.notConfigured
        }
        if auth.currentUser == nil {
            try await ensureAuthenticated()
        }
        guard let user = auth.currentUser else {
            throw SecondaryAuthError.noUser
        }
        return try await user.getIDToken(forcingRefresh: forceRefresh)
    }
}

enum SecondaryAuthError: Error {
    case notConfigured
    case noUser
}
```

## Conforming to the ProxyAuth Protocol

The secondary service can conform to the same `ProxyAuthServiceProviding`
protocol as the primary, so it plugs directly into `ProxyAuthProvider`:

```swift
extension SecondaryAuthService: ProxyAuthServiceProviding {}

// Then in your secondary networking layer:
let authProvider = ProxyAuthProvider(authService: SecondaryAuthService.shared)
```

## Shared `GoogleService-Info.plist`

Both apps can use the same `GoogleService-Info.plist` (same Firebase project).
The named app instance provides auth isolation within the same project — the
two auth instances maintain independent user sessions, token caches, and
listeners. They share the Firebase project's auth configuration (enabled
providers, rules) but nothing at the runtime level.

If you need project-level isolation (separate Firebase projects), pass different
`FirebaseOptions` to each `configure` call.

## Initialization Order

Call `configureIfNeeded()` lazily (inside methods that need the auth instance),
not at app startup. This avoids:
- Startup latency for a secondary app that may not be needed immediately
- Init-order issues if the primary `FirebaseApp.configure()` hasn't run yet
- Double-configuration crashes if called from multiple code paths

The `guard FirebaseApp.app(name:) == nil else { return }` guard makes repeated
calls safe.

## When to Use This Pattern

Use a named Firebase app when a secondary service:
1. Needs Firebase JWT auth
2. Must not be disrupted by user-facing auth state changes (sign-out, sign-in)
3. Does not need the full sign-in UI (anonymous-only is sufficient)

Examples:
- Usage enforcement or rate-limiting services
- Analytics pipelines that tag events with a stable UID
- Background sync services that run regardless of UI auth state
- A/B testing or feature flag services

Do **not** use this pattern just to avoid an import or dependency — it adds
complexity. Use it only when true auth isolation is needed.

## Anti-Patterns

- **Sharing `Auth.auth()` between the primary UI and a background service** — a
  sign-out from the UI will clear the background service's user, causing its next
  request to fail.
- **Configuring the secondary app at startup unconditionally** — configure lazily
  to avoid unnecessary Firebase SDK initialization and startup cost.
- **Double-configuring without the guard** — `FirebaseApp.configure(name:options:)`
  crashes if called twice for the same name. Always guard with
  `FirebaseApp.app(name:) == nil`.
- **Different `GoogleService-Info.plist` files for project isolation** — only do
  this if you genuinely need separate Firebase projects. Same-project isolation
  (the common case) is achieved with a named app instance from the same plist.
