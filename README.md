# Firebase iOS Proxy Auth Skill

A Claude Code skill containing production-tested patterns for iOS apps that
authenticate backend proxy calls using Firebase JWT tokens.

## What This Covers

| Pattern | Description |
|---------|-------------|
| Auth state management | Observable singleton, `isFullySignedIn`, `AuthServiceProtocol`, pure decision function |
| Token handling & proxy auth | `ProxyAuthProvider`, Bearer JWT, App Attest headers, lazy Firebase resolution |
| API routing strategy | Compile-time `DirectAPIStrategy` (debug) vs `ProxyAPIStrategy` (release) |
| HTTP 403 retry | Force-refresh token → rebuild request → retry once → escalate on persistent failure |
| Anonymous auth flow | `ensureAuthenticated`, 2-second restoration wait, suppress flag in Keychain |
| Sign-out & account deletion | Suppress flag, Apple token revocation, server cleanup ordering |
| Auth-gated UI | `isFullySignedIn` gate, pure value types for testing, usage-limit sign-in prompts |
| Dual Firebase app isolation | Named secondary Firebase app for independent auth pipelines |

## Platform Requirements

- iOS 16+
- Swift 6 (strict concurrency)
- SwiftUI
- FirebaseAuth, FirebaseAuthUI (CocoaPods or SPM)

## Installation

### Claude Code
```bash
claude skill add --url https://github.com/jinyanliu/firebase-ios-proxy-auth-skill
```

### Manual
```bash
git clone https://github.com/jinyanliu/firebase-ios-proxy-auth-skill \
  ~/.claude/skills/firebase-ios-proxy-auth-skill
```

## Reference Documentation

| Document | Key Patterns |
|----------|-------------|
| [Auth State Management](references/auth-state-management.md) | Observable singleton, `isFullySignedIn`, `AuthServiceProtocol`, `EnsureAuthDecision` |
| [Token Handling & Proxy Auth](references/token-handling-proxy-auth.md) | `ProxyAuthProvider`, Bearer JWT, App Attest, protocol DI |
| [API Routing Strategy](references/api-routing-strategy.md) | `DirectAPIStrategy`, `ProxyAPIStrategy`, compile-time selection, proxy URL convention |
| [HTTP 403 Retry](references/http-403-retry-token-refresh.md) | Token refresh, single retry, 401 vs 403 distinction, App Attest clearance |
| [Anonymous Auth Flow](references/anonymous-auth-flow.md) | `ensureAuthenticated`, auth restoration wait, suppress flag in Keychain |
| [Sign-Out & Account Deletion](references/sign-out-account-deletion.md) | Suppress flag, Apple token revocation, server cleanup before `user.delete()` |
| [Auth-Gated UI](references/auth-gated-ui.md) | `isFullySignedIn`, pure value types, `signInRequired` usage-gating |
| [Dual Firebase App Isolation](references/dual-firebase-app-isolation.md) | Named Firebase app, secondary auth service, `configureIfNeeded` |

## Background

These patterns were extracted from a production iOS app (T4Taste) after solving
a series of authentication stability issues:

- Anonymous users incorrectly treated as signed-in users
- `ensureAuthenticated()` creating anonymous users after explicit sign-out
- HTTP 403 errors from the backend proxy due to expired Firebase tokens
- A secondary usage-enforcement service disrupted by UI-layer sign-out events

The patterns in this skill directly address each of these failure modes.

## License

MIT
