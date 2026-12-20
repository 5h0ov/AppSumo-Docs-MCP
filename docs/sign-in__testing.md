# Testing and review | AppSumo Licensing API (v2)

# [#](#testing-and-review) Testing and review

## [#](#test-on-your-own-machine) Test on your own machine

1.  [Create an app](/sign-in/sign-in__getting_started.html). It starts in development mode, so only your team and your testers can sign in.
2.  Add a redirect URI `http://localhost:<port>/auth/appsumo/callback`, marked **Testers only**.
3.  Sign in with an AppSumo account of your team, or add the account's verified email as a tester.

`http://` is accepted only for `localhost` and `127.0.0.1`. For a Redeem start URL or back-channel logout URI you need an `https://` tunnel (for example `ngrok http <port>`).

If a teammate lands back on your sign-in page with no message, they pressed **Cancel**, or (only with `prompt=none` or one tap) the AppSumo account they are signed in with is not on your team or a tester. See [Development mode and testers](/sign-in/sign-in__getting_started.html#development-mode-and-testers).

## [#](#test-redeem-before-review) Test Redeem before review

In development mode AppSumo does not offer **Redeem in {your app}**, and answers `error=invalid_scope` to a request with `appsumo:licenses`. So you cannot redeem a real license before review. Test each part on its own:

1.  **Your Redeem start URL.** Open it by hand, with a made-up ticket:
    
    ```
    https://<your tunnel>/auth/appsumo/redeem?iss=https%3A%2F%2Fappsumo.com%2Foauth2&appsumo_redemption=test-ticket-1
    ```
    
    Your server must redirect to `https://appsumo.com/oauth2/authorize` with `appsumo:licenses` in the scope (`appsumo:purchases` for a code deal), a new `state`, `nonce` and PKCE challenge, and `appsumo_redemption=test-ticket-1` unchanged. AppSumo then sends your callback `error=invalid_scope`: that is expected in development mode.
    
2.  **A foreign issuer.** Open the same URL with `iss=https%3A%2F%2Fissuer.invalid%2Foauth2`. Your server must not start a sign-in.
    
3.  **Your license code.** Test the code that reads `appsumo_redemption` with the sample token response in [The flow](/sign-in/sign-in__redeem.html#the-flow), in your own tests. Check that a `license_key` another account already claimed is not attached again. For a code deal, test it with the code payload (
    
    ```
    { "code", "product_id", "plan_id", "purchased_at" }
    ```
    
    ) instead.
    
4.  **The sign-in.** Sign in with the normal button, as a tester, without `appsumo:licenses` or `appsumo:purchases`.
    

Once the app is verified, linked to the product and has a Redeem start URL, buyers see **Redeem in {your app}**, and the [sign-in check](#the-sign-in-check) tests that URL.

## [#](#the-reference-integration) The reference integration

The reference integration is a small, complete web app that signs people in with AppSumo: plain OpenID Connect, the Continue with AppSumo button, Redeem in your app, licenses and back-channel logout. It is written in Go with the standard library only, so every step is in one folder you can read in a few minutes, and its tests show each check failing when it should.

It lives in the licensing-api repository, at `examples/sign-in-with-appsumo/`:

File

What it shows

`main.go`

The start, Redeem start URL, callback, back-channel logout and sign-out routes.

`oidc.go`

Discovery, JWKS, the RS256 check, the `id_token` and `logout_token` checks, PKCE.

`store.go`

Accounts keyed on `sub`; a license claimed by one account only.

`main_test.go`

A fake AppSumo issuer, and a test for each rule on this site.

Run it:

```
APPSUMO_CLIENT_ID=… APPSUMO_CLIENT_SECRET=… BASE_URL=http://localhost:8090 \
  go run ./examples/sign-in-with-appsumo
```

Register `http://localhost:8090/auth/appsumo/callback` (Testers only) and open `http://localhost:8090`.

The button asks for `openid email profile` (`APPSUMO_SCOPES`), so it works in development mode. The Redeem start URL asks for `openid email profile appsumo:licenses` (`APPSUMO_REDEEM_SCOPES`; use `appsumo:purchases` for a code deal).

Route

Register it as

`/auth/appsumo/callback`

Redirect URI

`/auth/appsumo/redeem`

Redeem start URL

`/auth/appsumo/backchannel-logout`

Back-channel logout URI

`/auth/appsumo/start`

The button's `href`

## [#](#the-sign-in-check) The sign-in check

The licensing check (**Run security check** on the Redemption page, and the `run_licensing_conformance` tool for your coding agent) has a **sign\_in** step when your listing has a verified Sign in with AppSumo app, linked to the product, with a Redeem start URL. An app in development mode gets no `sign_in` step. The QA check that runs before your listing goes live runs it too, and there any warning counts as a fail.

It opens your app's **Redeem start URL** as **Redeem in {your app}** does, with `iss` and a test `appsumo_redemption` ticket, and reads where your server sends the browser. It never follows the redirect and never signs anyone in. It passes when your server:

*   answers with a redirect to `https://appsumo.com/oauth2/authorize`;
*   sends your app's `client_id`, `response_type=code`, and one of your registered redirect URIs;
*   asks for `openid` and `appsumo:licenses` (or `appsumo:purchases`);
*   sends a `state`, and PKCE with `code_challenge_method=S256`;
*   passes the `appsumo_redemption` ticket on unchanged;
*   makes a new `state` and PKCE challenge for each sign-in (it opens the URL twice);
*   does **not** start a sign-in with the ticket when `iss` is another issuer.

A missing `nonce`, or a `nonce` that repeats, is a warning. AppSumo's sign-in does not require a `nonce`, but the listing QA check fails on any warning, so send a new one each time.

The sign-in check cannot see your callback: the [reference integration](#the-reference-integration)'s tests show what the callback must refuse (a wrong `state`, a missing or foreign `iss`, a wrong `nonce`, a forged `id_token`, an email that matches another person).

← [Reference](/sign-in/sign-in__reference.html) [Overview](/licensing/licensing__overview.html) →
