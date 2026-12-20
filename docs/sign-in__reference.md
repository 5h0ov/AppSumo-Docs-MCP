# Reference | AppSumo Licensing API (v2)

# [#](#reference) Reference

## [#](#endpoints) Endpoints

All under the issuer, `https://appsumo.com/oauth2`. Discovery lists them, and only what the issuer enforces.

Endpoint

Path

Notes

Discovery

`/.well-known/openid-configuration`

Cached for an hour.

Authorize

`/authorize`

`response_type=code`, `response_mode=query` only.

Token

`/token`

`authorization_code` and `refresh_token` grants only.

UserInfo

`/userinfo`

The same claims as the `id_token`, without the sign-in details.

JWKS

`/jwks`

The signing key, plus the next or previous key during a rotation.

Revocation

`/revoke`

RFC 7009. Your own tokens only.

Introspection

`/introspect`

RFC 7662. Your own tokens only; confidential clients only.

Licenses

`/licenses`

`appsumo:licenses`. See [Redeem in your app](/sign-in/sign-in__redeem.html#reading-licenses-later).

Purchases

`/purchases`

`appsumo:purchases` (code deals).

Workspace

`/workspace`

`appsumo:workspace`: `{ "workspaces": [{ "id", "name" }] }`.

Logout

`/logout`

RP-initiated logout. See [Sign-out](#sign-out).

PAR

`/par`

Optional pushed authorization requests (RFC 9126).

## [#](#the-id-token) The `id_token`

Signed with RS256. The header has the key's `kid`. It lasts **5 minutes**: check it once, at the callback.

Claim

Value

`iss`

`https://appsumo.com/oauth2`

`aud`

Your client ID

`sub`

The buyer's pairwise ID: 26 random lowercase characters, the same for every app of your company, different for every other partner. Never changes.

`exp`, `iat`

Unix time

`auth_time`

When the buyer signed in to AppSumo (not when they approved your app)

`nonce`

The `nonce` you sent

`amr`

How they signed in ([RFC 8176 (opens new window)](https://www.rfc-editor.org/rfc/rfc8176)): `pwd` (password), `otp` (an email code or authenticator app), `user` (a passkey), `fed` (Google or LinkedIn)

`acr`

`urn:appsumo:acr:passkey` or `urn:appsumo:acr:mfa`; left out for one factor

`sid`

An ID of the AppSumo sign-in session

`email`, `email_verified`

With `email`. `email` is left out (and `email_verified` is `false`) until the buyer verified it on AppSumo.

`name`, `given_name`, `family_name`, `picture`

With `profile`, when set

The `id_token` never holds license or purchase data.

When your app asks for `email` and the buyer's address is not verified, AppSumo first asks the buyer to confirm it with a code.

## [#](#tokens) Tokens

Token

Lifetime

Authorization code

1 use, 60 seconds: swap it at once

Access token

10 minutes

Refresh token

Only with `offline_access`. 30 days from when it was issued, renewed on each refresh; 90 days after the first sign-in at most. Then the buyer signs in again.

*   Every refresh returns a **new** refresh token. Store it and drop the old one.
*   Using an old refresh token again ends the whole sign-in: the new token stops working too. So do not retry a refresh with the same token after a network error; sign the buyer in again.
*   A refresh returns no new `id_token`. The access token is enough.
*   Revoke tokens you no longer need at `/revoke` (with your client authentication).

## [#](#sign-out) Sign-out

**AppSumo tells your app (back-channel logout).** Set a **Back-channel logout URI**. AppSumo sends a `POST` with a form field `logout_token` when the buyer:

*   signs out everywhere, or AppSumo ends all their sessions (a security reset, a deactivated account);
*   removes your app in **Account > Connected apps**;
*   changes their email;
*   deletes their account.

It goes to every app the buyer signed in to since that app was last told, or that still holds a live token for them. Removing an app always tells that app. The token does not say which of these happened: treat them all the same. After an email change, the next sign-in's `id_token` has the new email; update the account then, if you keep the email.

**The token.** The `logout_token` is a JWT signed like the `id_token`, with the claims `iss`, `aud`, `iat`, `exp`, `jti`, `sub` and `events`. It has **no `sid`** and no `nonce`. Check it:

*   the header `typ` is `logout+jwt` and `alg` is `RS256`, with a key from the JWKS picked by `kid`;
*   `iss` and `aud` as for the `id_token`;
*   `exp` is in the future. A logout token lasts 2 minutes;
*   `iat` is no more than 5 minutes old;
*   `events` has the key `http://schemas.openid.net/event/backchannel-logout`;
*   there is a `sub`, and **no** `nonce`;
*   `jti` was not seen before (refuse a replay). Keep each `jti` for at least 10 minutes.

**Which sessions to end.** The token names the buyer (`sub`), not a session. AppSumo does not keep which of your sessions came from which AppSumo sign-in, so it cannot name one (discovery says `backchannel_logout_session_supported: false`). The [OpenID Back-Channel Logout (opens new window)](https://openid.net/specs/openid-connect-backchannel-1_0.html#LogoutToken) spec says that without a `sid`, the intent is that the app logs out all sessions of that `iss` and `sub`. How it does that is up to the app.

*   **Required:** end every session that signed in through Sign in with AppSumo for that `sub`. This includes a session that a remember-me cookie brought back, and the cookie itself: otherwise the cookie signs the buyer in again right after the logout. **Fail closed:** when your app cannot tell how a session started, treat it as an AppSumo session.
*   **Optional:** also end the account's other sessions (password, Google and the like). This is stricter, and some apps want it.

**Compare AppSumo times, not your login time.** Most apps cannot reach another device's session at once. Instead:

1.  At each AppSumo sign-in, keep the `sub` and the `id_token`'s `iat` in the session.
2.  When a logout token comes, store its `iat` for that `sub` ("signed out of AppSumo at") in a table of its own, keyed by `sub`, even when no account has that `sub` yet. Only ever raise that value, in single database statements: two deliveries can run at the same time.
3.  Also end the remember-me cookies of the account with that `sub` (for example, rotate its remember token), and the sessions they already brought back (for example, keep which remember token a session used, and end it when the token changes).
4.  On each request, end an AppSumo session when the stored time for its `sub` is at or after its `iat`.

Because step 4 runs on every request, and step 2 does not need the account, the order does not matter. A logout that lands while a sign-in is still in progress (a new account, or a second login step) ends that session on its next request. No lock is needed.

Use the `id_token`'s `iat`, not the time your app finished the login. When your login has a second step (two-factor, an email code, a device check), a logout can arrive between AppSumo's answer and the end of that step; your login time is after it, so the session would survive. Both `iat` values are on AppSumo's clock. Do not use `auth_time` either: it is when the buyer signed in to AppSumo, which can be long before, so a new sign-in after the buyer removed your app would be ended at once.

A held sign-in waiting for [a link](/sign-in/sign-in__overview.html#linking-an-existing-account) keeps its `iat` too. Do not link it when the stored time for its `sub` is at or after that `iat`.

When someone disconnects AppSumo from their account, store a logout for that `sub`, and end the account's remember-me cookies: once the `sub` is gone from the account, AppSumo's logout cannot reach them through it. For the stored time, keep the `iat` of the latest AppSumo sign-in to the account, and use that, not your own clock: your clock can be behind AppSumo's. Remove the `sub` and store the logout in one transaction.

**Answer.**

*   `200` once the logout is stored. Answer `200` for a `sub` with no account too: the stored logout still covers a sign-in for it that is in progress.
*   `400` when a check fails. A JSON body `{"error": "invalid_request"}` is optional.
*   Add `Cache-Control: no-store`. Answer within 10 seconds, and never with a redirect.

AppSumo counts any `2xx` as delivered. Anything else, or no answer, is retried 5 times over about 30 minutes, each time with a new token (new `iat`, `exp` and `jti`). After repeated failures your app is flagged, and Connected apps stops promising buyers that removing it signs them out.

A retry's `iat` is when that retry was sent, not when the buyer signed out, and the token has no claim for the first time. So a retry also ends an AppSumo sign-in made after the first attempt, and that buyer signs in again. This happens only when your app did not answer `2xx` to an earlier attempt: answer `200` as soon as the logout is stored.

**The route.**

*   It is a server-to-server `POST` (`application/x-www-form-urlencoded`) with no cookie and no CSRF token. Exempt it from your CSRF check, and run it without your session middleware if you can: it needs no session, and would create one per call. Laravel: `routes/api.php`. Django: `@csrf_exempt`. Rails: `skip_forgery_protection`. Express: mount it before your CSRF middleware.
*   It must be `https://` on a public address. To test it locally, use an `https://` tunnel.
*   AppSumo does not publish the addresses it sends from. Do not allow-list by IP: the signature is the check.
*   **Rate-limit failures only.** First do the free checks that refuse junk without counting it (size, three dot-separated parts, header `typ`). Then verify the token. Count a failure only after verification fails, per client IP. Never refuse a token that verifies, and never put one limit on the whole route: anyone could fill it with junk and block AppSumo's real logouts.
*   **Use the real client IP.** Behind a load balancer or proxy, read the client IP from the header your proxy sets (such as `X-Forwarded-For`), and trust that header only from your proxy's own addresses. If anyone can reach your app directly while it trusts that header from everyone, they can send any IP they like.

The Laravel sample does all of this: see [Laravel: back-channel logout](/sign-in/sign-in__libraries.html#laravel-back-channel-logout).

**Your app signs the buyer out of AppSumo (RP-initiated logout).** Optional. Send the buyer to:

```
https://appsumo.com/oauth2/logout?id_token_hint=<the id_token>&post_logout_redirect_uri=<registered URI>&state=<value>
```

AppSumo signs them out only when the hint's `sub` is the person signed in, then returns to `post_logout_redirect_uri` (with `state`) when it is registered for your app, or to AppSumo's home page.

## [#](#errors) Errors

At the callback, `error` is one of the [OpenID Connect (opens new window)](https://openid.net/specs/openid-connect-core-1_0.html#AuthError) codes, with `state` and `iss`:

`error`

Meaning

`access_denied`

The buyer pressed Cancel. With `prompt=none` or one tap, it can also mean your app is in development mode and they are not on your team or a tester.

`login_required`, `consent_required`

Only with `prompt=none`: the buyer must sign in or approve first.

`invalid_request`, `invalid_scope`

Your request is wrong (for example PKCE missing, or a scope your app may not ask for). `invalid_scope` is also the answer to `appsumo:licenses` or `appsumo:purchases` while the app is in development mode or has no product linked.

Check `state` and `iss` before you act on any `error`. An `error` with a wrong `state` or `iss` did not come from your sign-in.

Both answers to `access_denied` (Cancel, and not a tester) look the same to your app. Show no error message: see [Development mode and testers](/sign-in/sign-in__getting_started.html#development-mode-and-testers) for how to spot the tester case.

A request that cannot go back to your app (an unknown client ID, a redirect URI that is not registered) shows an AppSumo error page with a reference for support, and never redirects. So does a sign-in to an app in development mode by someone who is not on your team or a tester, unless the request has `prompt=none`.

## [#](#rate-limits) Rate limits

Endpoint

Limit

`/authorize`

60 a minute per IP address

`/token`, `/revoke`, `/introspect`

600 a minute per client; 20 failed client logins a minute per IP address

`/userinfo`, `/licenses`, `/purchases`, `/workspace`

120 a minute per access token

Over a limit, the answer is `429` with `Retry-After`.

## [#](#security-checklist) Security checklist

*   PKCE `S256`, `state` and `nonce` on every request; each used once.
*   Check `iss` at the callback and at your Redeem start URL. At the callback, check `state` and `iss` before you act on an `error`.
*   Check the `id_token` signature, `iss`, `aud`, `exp` and `nonce`.
*   Find accounts by `sub`. Never link or find an account by email alone. Link an existing account only after a fresh login to it, or its password on a Connect page ([Linking an existing account](/sign-in/sign-in__overview.html#linking-an-existing-account)).
*   Create accounts from the `id_token` claims only, never from the callback request.
*   Keep the client secret on your server only. Rotate it from the portal if it leaks.
*   Send access tokens in the `Authorization` header, never in a URL.
*   Handle back-channel logout (recommended).

← [The Continue with AppSumo button](/sign-in/sign-in__button.html) [Testing and review](/sign-in/sign-in__testing.html) →
