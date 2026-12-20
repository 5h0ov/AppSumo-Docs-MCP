# Redeem in your app | AppSumo Licensing API (v2)

# [#](#redeem-in-your-app) Redeem in your app

With a **Redeem start URL**, AppSumo shows buyers of your product a **Redeem in {your app}** button. The buyer clicks it, approves once on AppSumo, and lands in your app **signed in, with the license attached**. No sign-up form, no password.

This replaces the old "send the buyer to your sign-up page" step: you do not need a sign-up form for AppSumo buyers at all.

## [#](#the-flow) The flow

1.  The buyer clicks **Redeem in {your app}** on AppSumo. Nothing is activated yet.
    
2.  AppSumo sends the buyer to your **Redeem start URL** with two parameters:
    
    ```
    https://your-app.example/auth/appsumo/redeem?iss=https%3A%2F%2Fappsumo.com%2Foauth2&appsumo_redemption=<ticket>
    ```
    
3.  Your app checks that `iss` is exactly `https://appsumo.com/oauth2`, then starts an ordinary sign-in (new `state`, `nonce` and PKCE verifier) with two additions:
    
    *   the scope includes `appsumo:licenses` (or `appsumo:purchases` for a code deal);
    *   `appsumo_redemption=<ticket>` is passed on, unchanged, to `/oauth2/authorize`.
4.  AppSumo asks the buyer to approve: **Activate {plan} in {your app}**, with **Activate and sign in** and **Cancel**. The license activates only on that click. **Cancel** activates nothing and shares nothing.
    
5.  Your callback swaps the code as usual. The token response for **this code only** carries the license:
    
    ```
    {
      "access_token": "…",
      "token_type": "Bearer",
      "expires_in": 600,
      "id_token": "eyJ…",
      "scope": "openid email profile appsumo:licenses",
      "appsumo_redemption": {
        "license_key": "d8bfa201-d8c0-4bc8-a27c-b1c12efa4a5a",
        "product_id": 1234,
        "plan_id": 5678,
        "tier": 2,
        "status": "active",
        "activated_at": "2026-12-03T10:15:00Z"
      }
    }
    ```
    
6.  Sign the buyer in **by `sub`** (create the account when it is new), and attach the license to that account **only if no other account has claimed that `license_key`**.
    

For a code deal, `appsumo_redemption` is

```
{ "code", "product_id", "plan_id", "purchased_at" }
```

. Nothing is activated: the code was already the buyer's.

The ticket is one-time, lasts 10 minutes, and works only for the buyer it was made for and your app. Your app cannot read it; just pass it on. A ticket that is used, expired or for someone else is ignored: the buyer still signs in, with no license, and your app can read [`/oauth2/licenses`](#reading-licenses-later).

The ticket uses only URL-safe characters: `A`–`Z`, `a`–`z`, `0`–`9`, `-` and `_`. Today it is 43 characters long. If your Redeem start URL checks it, allow that set and up to 256 characters, so a longer ticket still works. Refuse anything else, and never put it in your logs.

Why your app starts the request

AppSumo never sends a code to your app on its own. Your app starts every sign-in, with its own `state` and PKCE verifier, so nobody can push a code or a license into another person's session.

## [#](#which-scopes-to-ask-for) Which scopes to ask for

Ask for `appsumo:licenses` (or `appsumo:purchases` for a code deal) when you start from your Redeem start URL. The ticket counts only with that scope.

On your normal **Continue with AppSumo** button, ask for `openid email profile` only, unless your app reads [`/oauth2/licenses`](#reading-licenses-later) (or `/oauth2/purchases`) after a normal sign-in. Two reasons:

*   AppSumo answers `error=invalid_scope` to a request with `appsumo:licenses` or `appsumo:purchases` while the app is in development mode or has no product linked. A button that asks for it does not work for your testers.
*   The consent screen lists each scope. A plain sign-in that asks only for who the buyer is is simpler to approve.

## [#](#which-button-buyers-see) Which button buyers see

For a licensing listing, buyers see **Redeem in {your app}** on their AppSumo product page when your app:

*   is verified (out of development mode, not disabled or suspended),
*   is linked to the product, and
*   has a Redeem start URL.

Then **Redeem in {your app}** takes the place of **Activate now**, and the old **Activate** popup is not shown. For a license that is already active, **Launch {product}** also goes through your Redeem start URL, which signs the buyer in. Until all three are true, buyers see **Activate now** and the popup at `/openid/`, as before.

Keep your `/openid/` client and its code working: buyers see the **Activate** popup again if your app is ever disabled or suspended.

## [#](#webhooks-still-arrive) Webhooks still arrive

The licensing webhooks do not change. When the buyer clicks **Activate and sign in**, AppSumo sends the `activate` webhook to your webhook URL first. Only when your server accepts it does the buyer go on to your callback. If your server refuses it, the buyer sees "{your app} didn't activate your license" and your app gets no code. So the license is usually saved by the webhook before your callback runs; match the two on `license_key`, and accept them in either order.

## [#](#reading-licenses-later) Reading licenses later

With `appsumo:licenses`, your app can read the buyer's licenses for your linked products at any time while it holds a live access token:

```
GET https://appsumo.com/oauth2/licenses
Authorization: Bearer <access_token>
```

```
{
  "licenses": [
    {
      "license_key": "d8bfa201-d8c0-4bc8-a27c-b1c12efa4a5a",
      "product_id": 1234,
      "plan_id": 5678,
      "tier": 2,
      "status": "active",
      "activated_at": "2026-12-03T10:15:00Z"
    }
  ]
}
```

Send the token in the `Authorization` header only, never in the query string. For code deals, `GET /oauth2/purchases` with `appsumo:purchases` returns

```
{ "purchases": [{ "code", "product_id", "plan_id", "purchased_at" }] }
```

.

## [#](#test-it) Test it

*   In the Partner Portal, **Apps** > your app > **Run sign-in test** opens your Redeem start URL in a window, as **Redeem in {your app}** does.
*   The [sign-in check](/sign-in/sign-in__testing.html#the-sign-in-check) checks what your Redeem start URL sends to AppSumo, once the app is verified.
*   **Redeem in {your app}** is shown only for verified apps, with the product linked and a Redeem start URL set. In development mode you cannot redeem a real license end to end. See [Test Redeem before review](/sign-in/sign-in__testing.html#test-redeem-before-review).

← [Create your app](/sign-in/sign-in__getting_started.html) [Use your sign-in library](/sign-in/sign-in__libraries.html) →
