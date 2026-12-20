# Sign in with AppSumo | AppSumo Licensing API (v2)

# [#](#sign-in-with-appsumo) Sign in with AppSumo

Sign in with AppSumo lets buyers sign in to your app with their AppSumo account. It is a standard [OpenID Connect (opens new window)](https://openid.net/specs/openid-connect-core-1_0.html) provider, so it works with the sign-in library you already use: Laravel Socialite, Auth.js (NextAuth), django-allauth, or any OpenID Connect client.

*   **Issuer:** `https://appsumo.com/oauth2`
*   **Discovery:**
    
    ```
    https://appsumo.com/oauth2/.well-known/openid-configuration
    ```
    

## [#](#why-use-it) Why use it

*   **Buyers arrive signed in.** "Redeem in {your app}" on AppSumo sends the buyer to your app, they approve once, and your app gets their identity **and** their license in the same exchange. No sign-up form, no new password. See [Redeem in your app](/sign-in/sign-in__redeem.html).
*   **One account everywhere.** Buyers use the passkey, Google, LinkedIn, password or email code they already use on AppSumo.
*   **Standard and small.** Authorization code flow with PKCE. One [button](/sign-in/sign-in__button.html) to copy and paste, with nothing to install.

## [#](#how-it-works) How it works

1.  The buyer clicks **Continue with AppSumo** on your sign-in page (or **Redeem in {your app}** on AppSumo).
2.  Your backend creates `state`, `nonce` and a PKCE verifier, keeps them in the session, and sends the buyer to `https://appsumo.com/oauth2/authorize`.
3.  The buyer signs in to AppSumo (if they are not already) and approves your app. AppSumo's own apps skip this screen; your app shows it once, and again only when it asks for more.
4.  AppSumo sends the buyer back to your redirect URI with a `code`, your `state` and `iss`.
5.  Your backend checks `state` and `iss` first, before it acts on anything else in the answer (an `error` too). Then it swaps the code at `https://appsumo.com/oauth2/token` with your client secret and the PKCE verifier, and checks the `id_token`.
6.  Your backend finds the account by the `id_token`'s `sub` and signs the buyer in. A new account is made from the `id_token` claims only, never from the callback request. When an account may already be theirs, it [confirms it first](#linking-an-existing-account).

Key accounts on sub, never on email

`sub` is the only stable identifier of an AppSumo person in your app. Store it on the account (a unique column such as `appsumo_sub`) and always look the account up by it.

*   **Never find an account by email.** A buyer can change their AppSumo email, and another person can later use the old one. If you look up by email, that person signs in to the first buyer's account.
*   `email` is sent only when the buyer allowed it **and** AppSumo verified it (`email_verified: true`). Even then, treat it as a hint, not a key.
*   **Never link an existing account automatically.** When your app already has an account with the same email, or someone is signed in, confirm first. See [Linking an existing account](#linking-an-existing-account).
*   `sub` is **pairwise**: each partner gets a different `sub` for the same buyer. All of your own apps get the same one. Do not compare it with values from other partners.

## [#](#linking-an-existing-account) Linking an existing account

Linking stores a `sub` on an account that already exists. After that, whoever owns that AppSumo account signs in to that account. So link only when the person proves they control the account **now**.

**Why not link on a matching email?** Someone can sign up in your app with the buyer's email before the buyer arrives, and keep the password. If your app links on email, the buyer's AppSumo sign-in lands in an account the attacker can still open. A verified email on AppSumo does not change this: it proves the AppSumo side, not your app's side.

**Someone is not signed in, and an account has the same email.** Do not sign them in to it.

1.  Hold the AppSumo sign-in in the session: the `sub`, the **one** account it may be linked to (its ID and its email), and an expiry of about 10 minutes.
2.  Ask them to log in to that account: with its password, Google, a passkey, or an email code you send to the account's address. An email code is the way for an account with no password. An email code proves the mailbox, not the account. If the account has a password or other sign-in method and its email was never verified, someone else may have set them up: before you link, reset that password and end the account's other sessions, or ask for the password instead.
3.  Link only when that same account logs in fresh, before the hold expires. A remember-me cookie does not count.
4.  Drop the hold on any other login and on logout. Otherwise, on a shared computer, the next person who logs in gets someone else's AppSumo account linked to theirs.

**Someone is signed in.** Being signed in is not enough: the session can be someone else's on a shared computer, or an old remember-me cookie.

1.  Hold the sign-in as above, bound to the signed-in account.
2.  Show a page: "Connect AppSumo account {AppSumo email} to your account {account email}?", sent as a POST with your CSRF token.
3.  Ask for the account's password on that page, every time (an email code for an account with no password).

**After every new link**, email the account's owner, so a link they did not make is seen. Never move a `sub` that is already on another account.

**Disconnect.** Show the connection in the account's settings, with a **Disconnect** button that asks for the password (or an email code) first. An account that signs in only with AppSumo needs another way in before it disconnects, or it is locked out.

The Laravel sample does all of this: see [Laravel: linking an existing account](/sign-in/sign-in__libraries.html#laravel-linking-an-existing-account).

## [#](#what-you-get) What you get

Scope

What your app gets

`openid`

Required. The `sub`, and how and when the buyer signed in (`auth_time`, `amr`, `acr`).

`email`

`email` and `email_verified`. The email is left out until the buyer verified it.

`profile`

`name`, `given_name`, `family_name`, `picture`.

`offline_access`

A refresh token, so your app can call AppSumo when the buyer is not there.

`appsumo:licenses`

The buyer's licenses for **your** products, at `/oauth2/licenses`, and the license of a redemption.

`appsumo:purchases`

For code deals: the buyer's codes for your products, at `/oauth2/purchases`, and the code of a redemption.

`appsumo:workspace`

The partner companies the buyer belongs to. Only for apps AppSumo turned it on for after review.

Your app never sees other partners' products, licenses, codes, purchases or spend.

The full list of endpoints, claims, token lifetimes and errors is in the [Reference](/sign-in/sign-in__reference.html).

## [#](#next-steps) Next steps

1.  [Create your app](/sign-in/sign-in__getting_started.html) in the Partner Portal and get its client ID and secret.
2.  Add the flow with [your sign-in library](/sign-in/sign-in__libraries.html), and the [Continue with AppSumo button](/sign-in/sign-in__button.html).
3.  Set a [Redeem start URL](/sign-in/sign-in__redeem.html) so buyers arrive signed in with their license.
4.  Run the reference integration and the sign-in check, then submit the app for review ([Testing and review](/sign-in/sign-in__testing.html)).

← [Set up licensing with AI](/quick-start/quick-start__skill.html) [Create your app](/sign-in/sign-in__getting_started.html) →
