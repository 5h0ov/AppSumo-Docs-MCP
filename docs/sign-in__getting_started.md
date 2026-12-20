# Create your app | AppSumo Licensing API (v2)

# [#](#create-your-app) Create your app

An **app** is one client of Sign in with AppSumo: a client ID, a client secret and its settings. A company can have several apps (for example one per product, or a staging app and a production app).

## [#](#where) Where

*   **Partner Portal > My companies > Apps** > **New app**. Give it a name and one redirect URI.
*   **A licensing listing:** on the listing's **Redemption** page, turn on **Sign in with AppSumo**. This links the product to your company's app that already uses the listing's redirect URL, or makes a new app with that redirect URL and shows its secret once on the same page.
*   **A new self-listing:** on the OAuth keys step of the listing wizard, tick **Sign in with AppSumo**. This makes the app now; the Redemption page links it to the product once the listing exists.

Every way makes the same kind of app: a new one starts in [development mode](#development-mode-and-testers) and goes through [review](#review) before anyone outside your team and testers can sign in.

Only teammates with access to all of the company's products can change apps. Others see them read only.

The client secret shows once

Copy it when the app is made, or after **Regenerate**. AppSumo keeps only a hash. After a regenerate the old secret keeps working for 7 days, so you can deploy the new one first.

## [#](#settings) Settings

Setting

What it is for

**Redirect URIs**

Where AppSumo sends the buyer back with a `code`. Matched **exactly**, character for character (no wildcard, no extra query string). `https://` only, except `http://localhost` (or `127.0.0.1`) for local development, which must be marked **Testers only**.

**Redeem start URL**

Where **Redeem in {your app}** sends buyers. See [Redeem in your app](/sign-in/sign-in__redeem.html).

**Back-channel logout URI**

Where AppSumo tells your app to sign a buyer out. See [Sign-out](/sign-in/sign-in__reference.html#sign-out). Recommended, not required for review.

**Homepage, privacy policy, terms**

Linked on the consent screen, so buyers can read how your app uses their data before they agree. The privacy policy and terms are required for review for every app, including one linked to your listing.

**Logo**

Square PNG, JPEG or WebP, 512 to 2048 px, under 1 MB. Shown on the consent screen.

**Products**

The products whose licenses (or codes) the app may read. Without a product, the app cannot ask for `appsumo:licenses` or `appsumo:purchases`.

## [#](#development-mode-and-testers) Development mode and testers

A new app is in **development mode**:

*   Only your company's team and up to 100 **testers** can sign in. A tester is added by email, and must have a **verified** AppSumo email that matches.
*   Anyone else sees an AppSumo error page with a reference code, and your app gets nothing back. With `prompt=none`, or with [one tap](/sign-in/sign-in__button.html#one-tap-fedcm), your app gets `error=access_denied` instead, the same answer as **Cancel**: your app cannot tell the two apart.
*   The app cannot read licenses: a request with `appsumo:licenses` or `appsumo:purchases` gets `error=invalid_scope`, even with a product linked. **Redeem in {your app}** is not offered for it, and the [sign-in check](/sign-in/sign-in__testing.html#the-sign-in-check) has no `sign_in` step for it yet. See [Test Redeem before review](/sign-in/sign-in__testing.html#test-redeem-before-review).

A teammate is sent back to your sign-in page with no message

They may have pressed **Cancel**. With `prompt=none` or one tap, they may instead be signed in to AppSumo with an account that is not on your team and not a tester (or its email is not verified). Then add that account's verified email as a tester, or sign in to AppSumo with another account. Without `prompt=none`, a non-tester sees an AppSumo error page and is not sent back.

## [#](#review) Review

Click **Submit for review** when the required items of the checklist are done:

1.  **Domain.** Serve the line the portal shows at `https://<your domain>/.well-known/appsumo-app.txt` (`appsumo-app-verification=<token>`), then click **Check my domain**. Not needed when the app is linked to your live listing and the app's homepage is on the same host as the listing's product URL (`www.` aside, so `app.example.com` does not match `example.com`): the portal shows **From your listing**. A listing on a storefront or hosting platform (Gumroad, Notion, Vercel and the like) does not count.
2.  **Privacy policy and terms URLs** set. Every app needs its own, even when the domain comes from your listing: buyers see both links on the consent screen before they share their data with your app.
3.  **Logo and name** set. The name cannot be AppSumo's or another company's.
4.  **Production URLs on the domain:** at least one production redirect URI, and every production redirect URI, Redeem start URL and back-channel logout URI.

**Recommended:** a **Back-channel logout URI**, so a buyer who signs out of AppSumo, or removes your app in Connected apps, is signed out of your app at once. Without it, removing the app still ends its tokens.

Before you submit, test the sign-in and your Redeem start URL by hand ([Testing and review](/sign-in/sign-in__testing.html)). An approved app is **Verified**: anyone can sign in, and buyers see a verified badge. Then run the [sign-in check](/sign-in/sign-in__testing.html#the-sign-in-check). A verified app cannot change its URLs, name or logo from the portal; contact partner support for a new review.

**Disable app** stops every sign-in at once and ends every token the app holds. **Delete app** is only offered in development mode.

## [#](#already-using-appsumo-licensing-oauth-at-openid) Already using AppSumo licensing (OAuth at `/openid/`)?

*   Your current OAuth client (the **Activate** popup and `https://appsumo.com/openid/`) keeps working. It does not change.
*   Sign in with AppSumo is a separate app with its own client ID and secret for `https://appsumo.com/oauth2`. Make it in one of the ways [above](#where); it starts in development mode and goes through review like any other app. Never send the old client ID to the new issuer, or the new one to `/openid/`.
*   Keep the two in your config under different names. If your licensing client is in `APPSUMO_CLIENT_ID`, name the new one `APPSUMO_SIGN_IN_CLIENT_ID` (and `APPSUMO_SIGN_IN_CLIENT_SECRET`). See [Name your keys apart](/sign-in/sign-in__libraries.html#use-your-sign-in-library).
*   Once the app is verified, linked to the product and has a Redeem start URL, buyers see **Redeem in {your app}** in place of **Activate now**, and **Launch {product}** goes through your Redeem start URL too. See [Which button buyers see](/sign-in/sign-in__redeem.html#which-button-buyers-see).
*   New listings can use either one. We recommend Sign in with AppSumo, because the buyer needs no sign-up form and no new password.
*   Your existing accounts have no `sub` yet. Link each one the first time its owner signs in with AppSumo, as in [Linking an existing account](/sign-in/sign-in__overview.html#linking-an-existing-account). Never link by email alone.

← [Sign in with AppSumo](/sign-in/sign-in__overview.html) [Redeem in your app](/sign-in/sign-in__redeem.html) →
