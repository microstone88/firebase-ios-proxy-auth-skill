# Auth State Management

## Problem

SwiftUI views need reactive auth state to show/hide features. Services need to
check auth synchronously. Firebase's `Auth.auth().currentUser` is not observable
and its `User` type is not `Sendable`.

Storing auth state in multiple places leads to drift: a sign-out updates one
variable but not another, and the UI shows stale state.

## Pattern: Observable Auth Singleton

A single `ObservableObject` (or `@Observable`) class owns all auth state and
is the authoritative source. All services and views read from it.

```swift
import FirebaseAuth
import FirebaseAuthUI

final class AppAuthService: NSObject, ObservableObject, @unchecked Sendable {
    static let shared = AppAuthService()

    // MARK: - Published State

    @Published private(set) var currentUser: FirebaseAuth.User?
    @Published private(set) var isAuthenticated: Bool = false
    @Published private(set) var isAnonymous: Bool = false

    /// The canonical gate for user-facing features.
    /// `true` only when a real (non-anonymous) user is signed in (Google or Apple).
    /// Anonymous users are API-capable but NOT "fully signed in" from a UX perspective.
    var isFullySignedIn: Bool { isAuthenticated && !isAnonymous }

    @Published var authError: String?

    private var authStateHandle: AuthStateDidChangeListenerHandle?

    private override init() {
        super.init()
        setupAuthStateListener()
    }

    deinit {
        if let handle = authStateHandle {
            Auth.auth().removeStateDidChangeListener(handle)
        }
    }
}
```

## Why `isFullySignedIn` is a Computed Property

`isFullySignedIn = isAuthenticated && !isAnonymous` is intentionally computed,
not stored. A stored bool could drift out of sync with its two inputs. Computing
it on demand eliminates that class of bug entirely.

Never check `currentUser != nil` in views — that returns `true` for anonymous
users. Always use `isFullySignedIn` for user-facing feature gates.

## Auth State Listener

Firebase notifies you of auth changes via `addStateDidChangeListener`. The
callback fires on an arbitrary thread; marshal to `@MainActor` before writing
published properties. Firebase `User` is an Obj-C type that is thread-safe but
not Swift `Sendable` — use `nonisolated(unsafe)` to carry it across the
isolation boundary.

```swift
private func setupAuthStateListener() {
    authStateHandle = Auth.auth().addStateDidChangeListener { [weak self] _, user in
        guard let self else { return }
        // Firebase User is thread-safe (Obj-C) but not Sendable — bridge explicitly.
        nonisolated(unsafe) let sendableUser = user
        Task { @MainActor in
            self.currentUser = sendableUser
            self.isAuthenticated = sendableUser != nil
            self.isAnonymous = sendableUser?.isAnonymous ?? false

            if sendableUser != nil {
                NotificationCenter.default.post(name: .userDidSignIn, object: sendableUser)
            } else {
                NotificationCenter.default.post(name: .userDidSignOut, object: nil)
            }
        }
    }
}
```

Notification names for non-SwiftUI observers (e.g., services that need to
reinitialize when the user changes):

```swift
extension Notification.Name {
    static let userDidSignIn  = Notification.Name("userDidSignIn")
    static let userDidSignOut = Notification.Name("userDidSignOut")
}
```

## Protocol-Based DI

Services that only need to check auth state should depend on a minimal protocol,
not the concrete singleton. This makes them unit-testable without Firebase.

```swift
@MainActor
protocol AuthServiceProtocol {
    var isAuthenticated: Bool { get }
    var isAnonymous: Bool { get }
    var isFullySignedIn: Bool { get }
}

extension AppAuthService: AuthServiceProtocol {}
```

Inject with a default parameter — production uses the singleton, tests inject a mock:

```swift
final class FavouritesStore {
    private let authService: any AuthServiceProtocol

    init(authService: any AuthServiceProtocol = AppAuthService.shared) {
        self.authService = authService
    }
}
```

## Extracting Decision Logic for Unit Testing

`ensureAuthenticated()` contains branching logic (has user? was restored?) that
is worth unit-testing, but the method itself calls Firebase — an integration
concern. Extract the decision as a pure function:

```swift
/// Outcome of the auth-readiness check.
enum EnsureAuthDecision: Equatable {
    case signInAnonymously
    // Add cases here if you ever need to suppress sign-in or handle other branches.
}

/// Pure function: returns the action to take when no existing user was found.
/// Extracted from ensureAuthenticated() so it can be unit-tested without Firebase.
func resolveEnsureAuthDecision(
    hasCurrentUser: Bool,
    wasRestored: Bool
) -> EnsureAuthDecision {
    // Anonymous auth must always be available for API access.
    // The UI distinguishes anonymous users via isFullySignedIn.
    return .signInAnonymously
}
```

Unit test with Swift Testing:

```swift
import Testing

@Suite("EnsureAuthDecision")
struct EnsureAuthDecisionTests {
    @Test("always returns signInAnonymously regardless of restoration state")
    func alwaysSignsInAnonymously() {
        #expect(resolveEnsureAuthDecision(hasCurrentUser: false, wasRestored: false) == .signInAnonymously)
        #expect(resolveEnsureAuthDecision(hasCurrentUser: false, wasRestored: true)  == .signInAnonymously)
    }
}
```

## Anti-Patterns

- **Checking `currentUser != nil` in views** — this is `true` for anonymous users.
  Always use `isFullySignedIn`.
- **Storing `isFullySignedIn` as a `@Published var`** — it can drift. Keep it computed.
- **Writing to `@Published` properties from a background thread** — always marshal
  through `Task { @MainActor in }` inside the Firebase listener callback.
- **Multiple `addStateDidChangeListener` calls** — install the listener once in
  `init`, remove it in `deinit`.
