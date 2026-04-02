---
name: firebase-ios-proxy-auth-skill
description: Firebase Auth patterns for iOS apps that route API calls through a backend proxy. Covers auth state management, JWT token handling, compile-time API routing strategy, HTTP 403 retry with token refresh, anonymous auth flows, sign-out/deletion, auth-gated UI, and dual Firebase app isolation. All patterns are Swift 6 / iOS 16+.
allowed-tools: Read, Glob, Grep
metadata:
  version: 1.0.0
  last-updated: 2026-04-02
  platform: iOS 16+, Swift 6, SwiftUI
  frameworks: FirebaseAuth, FirebaseAuthUI
---

# Firebase iOS Proxy Auth Patterns

Production-tested patterns for iOS apps that authenticate API calls through a
backend proxy using Firebase JWT tokens.

## When to Use This Skill

Use when you're building an iOS app that:
- Routes third-party API calls (OpenAI, Google APIs, etc.) through a backend proxy authenticated with a Firebase ID token
- Needs anonymous auth for API access without requiring user accounts
- Requires compile-time switching between direct API keys (debug) and proxy auth (release)
- Handles token expiry with automatic force-refresh and retry on HTTP 403
- Has multiple auth pipelines that must not interfere with each other

Trigger keywords: `firebase auth`, `proxy auth`, `firebase JWT`, `bearer token`,
`token refresh`, `anonymous auth`, `sign-out`, `account deletion`, `auth-gated UI`,
`API routing strategy`, `HTTP 403 retry`, `dual firebase app`, `App Attest`,
`isFullySignedIn`, `ProxyAuthProvider`, `ensureAuthenticated`

## Scope

**In scope:** Firebase Auth on iOS client, JWT-based proxy authentication, auth state
observation in SwiftUI, token lifecycle, anonymous-to-signed-in transitions, account
deletion with Apple/Google credential revocation, dual Firebase app instances.

**Out of scope:** Backend proxy implementation, Firebase Admin SDK, Firestore rules,
Cloud Functions, App Attest key registration (referenced as a concept, not detailed).

## Task Navigation

| Task | Reference |
|------|-----------|
| Set up Firebase auth singleton with observable SwiftUI state | [auth-state-management.md](references/auth-state-management.md) |
| Define `isFullySignedIn` vs `isAuthenticated` distinction | [auth-state-management.md](references/auth-state-management.md) |
| Define `AuthServiceProtocol` for testable DI | [auth-state-management.md](references/auth-state-management.md) |
| Extract auth decision logic as a pure function (unit testable) | [auth-state-management.md](references/auth-state-management.md) |
| Post notifications for non-SwiftUI auth state observers | [auth-state-management.md](references/auth-state-management.md) |
| Attach Firebase JWT as Bearer token to proxy requests | [token-handling-proxy-auth.md](references/token-handling-proxy-auth.md) |
| Create `ProxyAuthProvider` with protocol-based DI | [token-handling-proxy-auth.md](references/token-handling-proxy-auth.md) |
| Add App Attest headers (best-effort, non-blocking) | [token-handling-proxy-auth.md](references/token-handling-proxy-auth.md) |
| Lazy Firebase resolution to avoid init-order crashes | [token-handling-proxy-auth.md](references/token-handling-proxy-auth.md) |
| Write test doubles for auth provider | [token-handling-proxy-auth.md](references/token-handling-proxy-auth.md) |
| Switch between direct API keys (debug) and proxy JWT (release) | [api-routing-strategy.md](references/api-routing-strategy.md) |
| Design `APIRoutingStrategy` protocol with per-API auth methods | [api-routing-strategy.md](references/api-routing-strategy.md) |
| Implement proxy URL convention (`/v1/proxy/{service}/{endpoint}`) | [api-routing-strategy.md](references/api-routing-strategy.md) |
| Make `ProxyAPIStrategy` injectable for unit tests | [api-routing-strategy.md](references/api-routing-strategy.md) |
| Handle HTTP 403 with force-refresh + single retry | [http-403-retry-token-refresh.md](references/http-403-retry-token-refresh.md) |
| Implement bounded retry (prevent infinite loops) | [http-403-retry-token-refresh.md](references/http-403-retry-token-refresh.md) |
| Escalate persistent 403 after retry (clear App Attest) | [http-403-retry-token-refresh.md](references/http-403-retry-token-refresh.md) |
| Distinguish 401 (no token) from 403 (stale token) | [http-403-retry-token-refresh.md](references/http-403-retry-token-refresh.md) |
| Always create anonymous user for API access | [anonymous-auth-flow.md](references/anonymous-auth-flow.md) |
| Wait for auth state restoration before creating anonymous user | [anonymous-auth-flow.md](references/anonymous-auth-flow.md) |
| Manage suppress flag in Keychain (not UserDefaults) | [anonymous-auth-flow.md](references/anonymous-auth-flow.md) |
| Migrate suppress flag from UserDefaults to Keychain | [anonymous-auth-flow.md](references/anonymous-auth-flow.md) |
| Sign out without breaking anonymous API access | [sign-out-account-deletion.md](references/sign-out-account-deletion.md) |
| Delete server data before `user.delete()` (JWT validity window) | [sign-out-account-deletion.md](references/sign-out-account-deletion.md) |
| Revoke Apple token before account deletion (App Store requirement) | [sign-out-account-deletion.md](references/sign-out-account-deletion.md) |
| Reauthenticate within 5-minute window for account deletion | [sign-out-account-deletion.md](references/sign-out-account-deletion.md) |
| Gate UI features on `isFullySignedIn` | [auth-gated-ui.md](references/auth-gated-ui.md) |
| Create pure value types for auth-dependent UI logic (testable) | [auth-gated-ui.md](references/auth-gated-ui.md) |
| Show "sign in required" for anonymous users hitting limits | [auth-gated-ui.md](references/auth-gated-ui.md) |
| Isolate secondary Firebase app for independent auth pipeline | [dual-firebase-app-isolation.md](references/dual-firebase-app-isolation.md) |
| Configure named Firebase app using same GoogleService-Info.plist | [dual-firebase-app-isolation.md](references/dual-firebase-app-isolation.md) |
| Build a simpler secondary auth service (anonymous-only) | [dual-firebase-app-isolation.md](references/dual-firebase-app-isolation.md) |

## Pre-Implementation Checklist

- [ ] `FirebaseApp.configure()` is called before any auth service is accessed
- [ ] `ProxyAuthProvider` resolves `FirebaseAuthService.shared` lazily (init-order safety)
- [ ] Suppress flag is stored in Keychain, not UserDefaults (survives reinstall)
- [ ] 403 retry is bounded: retry **once**, then escalate — no infinite loops
- [ ] Account deletion: server data deleted **before** `user.delete()` (5-minute JWT window)
- [ ] Apple token revocation included in deletion flow (App Store Review requirement)
- [ ] All auth protocols have test doubles for both success and failure paths
- [ ] Secondary Firebase app uses `configureIfNeeded()` guard against double-configuration
