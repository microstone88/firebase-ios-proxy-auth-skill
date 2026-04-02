# Auth-Gated UI

## Problem

Multiple views need to show/hide features based on auth state. Anonymous users
should see a login prompt, not an empty state or an error. Usage limits should
present "sign in to continue" for anonymous users instead of a generic
"limit reached" message that offers no resolution path.

## `isFullySignedIn` as the Universal Gate

Every view-level auth decision uses `isFullySignedIn`, never raw `isAuthenticated`.
`isAuthenticated` is `true` for anonymous users. `isFullySignedIn` is `true`
only for real (Google or Apple) accounts.

```swift
// In your view:
@ObservedObject var authService = AppAuthService.shared

var body: some View {
    if authService.isFullySignedIn {
        SyncStatusView()
        AccountMenuView()
    } else {
        LoginPromptView(onLoginTap: showLoginSheet)
    }
}
```

## Pure Value Types for Testing

Auth-dependent UI logic should be extractable and unit-testable without rendering
SwiftUI or importing Firebase. Encode the display conditions in a pure value type:

```swift
/// Drives which section of an overflow menu to show.
/// Anonymous users are treated as unauthenticated from a UX perspective.
struct AuthMenuState {
    let isAuthenticated: Bool
    let isAnonymous: Bool

    /// Shows user summary, sync, sign-out, and delete-account options.
    /// Requires a real (non-anonymous) account.
    var showFullAuthSection: Bool { isAuthenticated && !isAnonymous }

    /// Shows the Login button.
    var showLoginButton: Bool { !showFullAuthSection }
}
```

Unit test with Swift Testing — no SwiftUI rendering, no Firebase:

```swift
@Suite("AuthMenuState")
struct AuthMenuStateTests {
    @Test("anonymous user sees login button, not full auth section")
    func anonymousUserSeesLoginButton() {
        let state = AuthMenuState(isAuthenticated: true, isAnonymous: true)
        #expect(state.showLoginButton == true)
        #expect(state.showFullAuthSection == false)
    }

    @Test("signed-in user sees full auth section")
    func signedInUserSeesFullAuthSection() {
        let state = AuthMenuState(isAuthenticated: true, isAnonymous: false)
        #expect(state.showLoginButton == false)
        #expect(state.showFullAuthSection == true)
    }

    @Test("unauthenticated user sees login button")
    func unauthenticatedUserSeesLoginButton() {
        let state = AuthMenuState(isAuthenticated: false, isAnonymous: false)
        #expect(state.showLoginButton == true)
    }
}
```

Construct from the auth service in production:

```swift
let state = AuthMenuState(
    isAuthenticated: AppAuthService.shared.isAuthenticated,
    isAnonymous: AppAuthService.shared.isAnonymous
)
```

## Common View Patterns

### Conditional sync/account section in a list

```swift
List {
    // Content rows...
    ForEach(items) { item in ItemRow(item: item) }

    // Only show sync status for fully signed-in users.
    if authService.isFullySignedIn {
        Section {
            SyncStatusRow(lastSynced: store.lastSyncDate)
        }
    }
}
```

### Empty state with login CTA

```swift
struct EmptyStateView: View {
    let isSignedIn: Bool
    let onLoginTap: () -> Void

    var body: some View {
        VStack(spacing: 16) {
            Image(systemName: "star")
            Text(isSignedIn ? "No items yet" : "Sign in to save items")
            if !isSignedIn {
                Button("Sign In", action: onLoginTap)
            }
        }
    }
}

// In parent view — pass the derived bool, not the auth service
EmptyStateView(
    isSignedIn: authService.isFullySignedIn,
    onLoginTap: { showLoginSheet = true }
)
```

Passing the derived `Bool` (not the auth service) to child views keeps them
dependency-free and trivially previewable.

## Usage-Gating with Sign-In Prompts

When anonymous users hit a usage limit, convert "limit reached" into "sign in
to continue". This turns a dead end into an action.

```swift
enum UsageGateResult {
    case allowed
    case blocked(reason: BlockReason)
}

enum BlockReason {
    case limitReached(message: String)
    case signInRequired(message: String)  // for anonymous users at limit
}

final class UsageGatingService {
    // Injected closure — defaults to AppAuthService, can be overridden in tests.
    private let isUserSignedIn: () -> Bool

    init(isUserSignedIn: @escaping () -> Bool = {
        AppAuthService.shared.isAuthenticated && !AppAuthService.shared.isAnonymous
    }) {
        self.isUserSignedIn = isUserSignedIn
    }

    func checkGate(usageCount: Int, limit: Int) -> UsageGateResult {
        guard usageCount >= limit else { return .allowed }

        if !isUserSignedIn() {
            // Anonymous user at limit — prompt to sign in, not generic "limit reached".
            return .blocked(reason: .signInRequired(
                message: "Sign in to continue using this feature."
            ))
        }
        return .blocked(reason: .limitReached(
            message: "You've reached your limit for this period."
        ))
    }
}
```

Test with injected closure — no Firebase:

```swift
@Test("anonymous user at limit gets signInRequired")
func anonymousUserAtLimitGetsSignInRequired() {
    let service = UsageGatingService(isUserSignedIn: { false })
    let result = service.checkGate(usageCount: 10, limit: 10)

    if case .blocked(let reason) = result, case .signInRequired = reason {
        // Pass
    } else {
        Issue.record("Expected signInRequired, got \(result)")
    }
}
```

## Anti-Patterns

- **Using `isAuthenticated` in views** — always returns `true` when an anonymous
  user exists. Use `isFullySignedIn`.
- **Injecting `AppAuthService` into child views** — pass the derived `Bool` instead.
  Child views become trivially previewable and testable.
- **Showing a generic "limit reached" to anonymous users** — they can't do anything
  with that message. Show `signInRequired` to give them a path forward.
- **Auth-dependent logic inside `body`** — extract into a value type (like
  `AuthMenuState`) to enable unit testing without rendering.
