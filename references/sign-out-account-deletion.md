# Sign-Out & Account Deletion

## Problem

Sign-out must end the user's session without breaking anonymous API access.
Account deletion must satisfy App Store requirements (Apple token revocation),
clean up server data while the JWT is still valid, and handle the 5-minute
reauthentication window for sensitive operations.

## Sign-Out Flow

```swift
func signOut() throws {
    // Set suppress flag first. If signOut throws, we roll it back.
    // This ordering prevents a partial sign-out where the flag is set
    // but Firebase still holds the session.
    setSuppressAnonymousSignIn(true)

    do {
        // FirebaseUI manages its own credential state — prefer it over the bare Auth SDK.
        if let authUI = FUIAuth.defaultAuthUI() {
            try authUI.signOut()
        } else {
            try Auth.auth().signOut()
        }
    } catch {
        // Rollback: sign-out failed, so the user is still signed in.
        setSuppressAnonymousSignIn(false)
        throw error
    }

    // Sync state immediately. The Firebase listener will fire too,
    // but clearing here avoids a frame where views see stale state.
    Task { @MainActor in
        currentUser    = nil
        isAuthenticated = false
        isAnonymous     = false
        authError       = nil
    }
}
```

**Why use FirebaseUI's `signOut` instead of `Auth.auth().signOut()`?**
FirebaseUI persists additional state (provider selection, pending credentials).
Calling only `Auth.auth().signOut()` clears Firebase but not FirebaseUI state,
which can cause unexpected behaviour on the next sign-in flow.

## Re-Enabling Anonymous Auth

After sign-out, the user can tap "Login" or use any feature that calls
`ensureAuthenticated()`. Call `allowAnonymousSignIn()` before that to permit
anonymous user creation again:

```swift
func allowAnonymousSignIn() {
    setSuppressAnonymousSignIn(false)
}
```

Call this when the user initiates a new sign-in flow (e.g., on login button tap),
not on every `ensureAuthenticated()` call.

## Account Deletion Flow

Account deletion is a multi-step operation with strict ordering requirements:

```
1. Delete server data   ← while JWT is still valid
2. Reauthenticate       ← within 5-minute window for Firebase
3. Revoke Apple token   ← required by App Store Guidelines (Apple only)
4. user.delete()        ← invalidates the Firebase UID
5. Set suppress flag
6. Clear local state
```

**Server data must be deleted before `user.delete()`** because `user.delete()`
invalidates the Firebase UID. After that call, the backend rejects the JWT and
server-side cleanup is no longer possible.

```swift
func deleteAccount(
    appleSignInResult: AppleSignInResult? = nil,
    googleCredential: AuthCredential? = nil
) async throws {
    guard let user = Auth.auth().currentUser else {
        throw AccountDeletionError.userNotFound
    }

    // Step 1: Delete server data first, while the JWT is still valid.
    try await ServerAPI.deleteAccountData(userID: user.uid)

    // Step 2: Reauthenticate — Firebase requires recent auth for account deletion.
    // The window is ~5 minutes from last sign-in.
    let providerID = user.providerData.first?.providerID ?? ""

    if providerID == "apple.com", let result = appleSignInResult {
        try await user.reauthenticate(with: result.credential)

        // Step 3: Revoke Apple token (required by Apple App Store Guidelines).
        // Firebase 10.8+ supports revokeToken(withAuthorizationCode:).
        try await Auth.auth().revokeToken(withAuthorizationCode: result.authorizationCode)

    } else if providerID == "google.com", let credential = googleCredential {
        try await user.reauthenticate(with: credential)
        // Google does not require explicit token revocation via Firebase.
    }

    // Step 4: Delete the Firebase account.
    do {
        try await user.delete()
    } catch let nsError as NSError where nsError.code == AuthErrorCode.requiresRecentLogin.rawValue {
        // This fires if the reauthentication window expired or no credential was provided.
        throw AccountDeletionError.requiresRecentLogin
    }

    // Step 5 & 6: Set suppress flag and clear all local state.
    setSuppressAnonymousSignIn(true)
    try clearAllLocalUserData()

    Task { @MainActor in
        currentUser     = nil
        isAuthenticated = false
        isAnonymous     = false
        authError       = nil
    }
}
```

## AppleSignInResult

Hold the Apple sign-in artifacts in a value type. Two separate values are needed
for two separate operations (reauthentication vs token revocation):

```swift
struct AppleSignInResult {
    /// Firebase OAuthCredential from idToken + rawNonce — used for reauthentication.
    let credential: AuthCredential
    /// Raw authorization code from ASAuthorizationAppleIDCredential — used for token revocation.
    /// This is separate from the credential; both are available in the Apple delegate callback.
    let authorizationCode: String
}
```

Typical construction in your `ASAuthorizationControllerDelegate`:

```swift
func authorizationController(
    controller: ASAuthorizationController,
    didCompleteWithAuthorization authorization: ASAuthorization
) {
    guard let appleIDCredential = authorization.credential as? ASAuthorizationAppleIDCredential,
          let identityToken = appleIDCredential.identityToken,
          let tokenString = String(data: identityToken, encoding: .utf8),
          let authCodeData = appleIDCredential.authorizationCode,
          let authCodeString = String(data: authCodeData, encoding: .utf8)
    else { return }

    let credential = OAuthProvider.appleCredential(
        withIDToken: tokenString,
        rawNonce: currentNonce,  // from your sign-in flow
        fullName: appleIDCredential.fullName
    )
    let result = AppleSignInResult(
        credential: credential,
        authorizationCode: authCodeString
    )
    // Pass result to deleteAccount(appleSignInResult:)
}
```

## AccountDeletionError

```swift
enum AccountDeletionError: LocalizedError {
    case userNotFound
    case requiresRecentLogin
    case missingAppleCredentials
    case missingGoogleCredentials

    var errorDescription: String? {
        switch self {
        case .userNotFound:
            return "No signed-in user found."
        case .requiresRecentLogin:
            return "Please sign out and sign back in, then try again."
        case .missingAppleCredentials:
            return "Apple authentication failed. Please try again."
        case .missingGoogleCredentials:
            return "Google authentication failed. Please try again."
        }
    }
}
```

## Local Data Cleanup

Account deletion should clear all user-specific local state. What to clear
depends on your app, but typically includes:
- CloudKit or iCloud records
- Local favourites / cached items
- Chat history / conversation state
- Cached insights or AI responses
- Usage counters and sync timestamps

```swift
private func clearAllLocalUserData() throws {
    // Adapt for your app's persistence layers.
    UserDefaults.standard.removeObject(forKey: "lastSyncDate")
    try LocalDatabase.shared.deleteAllUserRecords()
    CacheService.shared.clearAll()
    CloudKitSync.shared.deleteAllRecords()
}
```

## Anti-Patterns

- **Deleting server data after `user.delete()`** — the UID is invalidated; the
  backend rejects the JWT. Always delete server data first.
- **Skipping reauthentication** — `user.delete()` requires recent authentication.
  Without it, you get `requiresRecentLogin` and the deletion fails silently.
- **Skipping Apple token revocation** — Apple requires it in their App Store
  Guidelines. Rejection risk on review.
- **Not rolling back the suppress flag on signOut failure** — if `signOut()` throws,
  the user is still signed in. A stale suppress flag would prevent anonymous auth
  on the next launch.
