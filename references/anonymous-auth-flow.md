# Anonymous Auth Flow

## Problem

The app needs Firebase JWT tokens for all proxy API calls, even for users who
have not created an account. If no user is signed in, token generation fails and
every API call breaks.

After a user signs out, their session ends but API access should remain available.
The backend doesn't care whether the user is anonymous or real — it just validates
the JWT. But the UI should not show the user as "signed in" just because an
anonymous token exists.

## Pattern: Always-On Anonymous Auth

`ensureAuthenticated()` is the single entry point for guaranteeing a Firebase
user exists. It always succeeds by falling back to anonymous sign-in.

The UI uses `isFullySignedIn` (not `isAuthenticated`) to distinguish anonymous
users from real users. Anonymous users are API-capable but shown the Login prompt.

## `ensureAuthenticated` Implementation

Three-step sequence:

1. **Check synchronously** — `Auth.auth().currentUser` returns immediately if
   Firebase already has a session in memory.
2. **Wait for restoration** — Firebase persists Google/Apple sessions to disk.
   On cold launch, the `addStateDidChangeListener` callback fires asynchronously
   after the persisted session loads. Wait up to 2 seconds before giving up.
3. **Fallback** — if still no user, sign in anonymously.

```swift
func ensureAuthenticated() async throws {
    // Step 1: Synchronous check — covers in-memory session.
    if let user = Auth.auth().currentUser {
        await updateState(from: user)
        return
    }

    // Step 2: Wait for Firebase to restore a persisted session.
    // Google/Apple sign-ins are persisted to disk; they restore asynchronously on launch.
    if let restoredUser = await waitForAuthStateRestoration(timeoutSeconds: 2.0) {
        await updateState(from: restoredUser)
        return
    }

    // Step 3: No user found — sign in anonymously.
    // Anonymous auth is always available for API access.
    // The UI distinguishes anonymous users via isFullySignedIn.
    try await signInAnonymously()
}
```

## Auth State Restoration Wait

```swift
private func waitForAuthStateRestoration(timeoutSeconds: Double) async -> FirebaseAuth.User? {
    await withCheckedContinuation { continuation in
        Task { @MainActor in
            var didResume = false
            var handle: AuthStateDidChangeListenerHandle?

            let resumeOnce: (FirebaseAuth.User?) -> Void = { user in
                guard !didResume else { return }
                didResume = true
                if let handle { Auth.auth().removeStateDidChangeListener(handle) }
                nonisolated(unsafe) let sendableUser = user
                continuation.resume(returning: sendableUser)
            }

            handle = Auth.auth().addStateDidChangeListener { _, user in
                nonisolated(unsafe) let u = user
                Task { @MainActor in resumeOnce(u) }
            }

            // Timeout: if no state change fires within the window, return nil.
            Task {
                try? await Task.sleep(nanoseconds: UInt64(timeoutSeconds * 1_000_000_000))
                await MainActor.run { resumeOnce(nil) }
            }
        }
    }
}
```

**Why 2 seconds?** Firebase auth state restoration is async and timing varies by
device speed and network conditions. Empirically, 2 seconds covers all normal
cases without delaying the first API call meaningfully.

## Suppress Flag in Keychain

After sign-out or account deletion, the user's intent is clear: they do not want
to be signed in. Store a boolean flag to track this.

Use **Keychain**, not UserDefaults:
- UserDefaults is cleared on some iOS versions after app reinstall
- Keychain persists across reinstalls by default (unless you set
  `kSecAttrAccessibleAfterFirstUnlock` without `kSecAttrSynchronizable`)
- The suppress state is security-relevant (it controls session creation)

```swift
private let keychainService = "com.yourapp.auth"
private let keychainAccount = "suppressAnonymousSignIn"

private func shouldSuppressAnonymousSignIn() -> Bool {
    // One-time migration from UserDefaults (if you previously used it).
    migrateSuppressFlagIfNeeded()

    guard let data = KeychainHelper.read(
        service: keychainService, account: keychainAccount
    ) else { return false }
    return data.first == 1
}

private func setSuppressAnonymousSignIn(_ value: Bool) {
    let data = Data([value ? 1 : 0])
    try? KeychainHelper.write(data, service: keychainService, account: keychainAccount)
}

func allowAnonymousSignIn() {
    setSuppressAnonymousSignIn(false)
}
```

## One-Time Migration from UserDefaults

If you previously stored the suppress flag in UserDefaults, migrate it once on
first access:

```swift
private let legacyUserDefaultsKey = "com.yourapp.suppressAnonymousSignIn"

private func migrateSuppressFlagIfNeeded() {
    guard UserDefaults.standard.object(forKey: legacyUserDefaultsKey) != nil else { return }
    let legacyValue = UserDefaults.standard.bool(forKey: legacyUserDefaultsKey)
    UserDefaults.standard.removeObject(forKey: legacyUserDefaultsKey)
    setSuppressAnonymousSignIn(legacyValue)
}
```

## Why Always Sign In Anonymously (Even After Sign-Out)

The suppress flag was historically used to prevent `ensureAuthenticated()` from
creating an anonymous user after an explicit sign-out. But this creates a problem:
without a Firebase user, no JWT can be minted, and all proxy API calls fail.

The better model: **always have a Firebase user for API access**, but use
`isFullySignedIn` in the UI layer to distinguish anonymous users from real ones.
The anonymous user is infrastructure, not identity.

If your app truly requires zero API access after sign-out, you can re-enable the
suppress path — but the UI will need to gracefully handle the absence of a token.

## Anonymous Sign-In

```swift
func signInAnonymously() async throws {
    guard Auth.auth().currentUser == nil else { return }  // already authenticated

    do {
        let result = try await Auth.auth().signInAnonymously()
        await updateState(from: result.user)
    } catch {
        // Log and re-throw — caller decides how to present this.
        throw error
    }
}

@MainActor
private func updateState(from user: FirebaseAuth.User) {
    currentUser = user
    isAuthenticated = true
    isAnonymous = user.isAnonymous
    authError = nil
}
```

## Anti-Patterns

- **Storing the suppress flag in UserDefaults** — may not survive reinstall on
  some iOS versions. Use Keychain.
- **Checking `shouldSuppress` inside `ensureAuthenticated`** — this prevents token
  minting and breaks all proxy calls after sign-out. Use `isFullySignedIn` in the
  UI instead.
- **Not waiting for auth state restoration** — Google/Apple sessions restore
  asynchronously. Without the wait, a cold launch will always see `currentUser == nil`
  and sign in anonymously, overwriting the persisted session.
- **Calling `signInAnonymously()` without the `currentUser == nil` guard** —
  Firebase will error if you try to sign in again when a user already exists.
