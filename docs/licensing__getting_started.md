# Getting started | AppSumo Licensing API (v2)

# [#](#getting-started) Getting started

We recommend Sign in with AppSumo for new listings

This section is the OAuth flow at `https://appsumo.com/openid/`. It keeps working, for existing and new listings. With [Sign in with AppSumo](/sign-in/sign-in__overview.html), buyers arrive in your app signed in, with their license attached, and you need no sign-up form.

## [#](#prerequisites) Prerequisites

1.  **Approved AppSumo Application:** Your product must be approved on AppSumo.
2.  **OAuth Redirect URL:** A URL capable of processing OAuth requests.
3.  **OAuth Keys:** `client_id` and `client_secret` keys, which are available once your URLs are validated.

## [#](#oauth-redirect-url) OAuth Redirect URL

Redirect URLs are essential for the OAuth flow, guiding users back to your app with an `authorization code` after access is granted. Ensure this URL securely handles requests and is validated with a `200 OK` response from the AppSumo Partner Portal.

Because the OAuth Redirect URL will contain sensitive information, it is critical that the service doesn’t redirect the user to arbitrary locations.

To add a Redirect URL, visit the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/) and select your product. In order to save the URL, AppSumo must get a successful `200 OK` response.

![Oauth Redirect Config](/assets/img/oauth_redirect_config.fe888aac.png)

**Important:** The OAuth Redirect URL is your callback: it swaps the `code` and reads the license, then signs the customer in to the account that holds that license, or creates one.

### [#](#best-practice-example) Best practice example:

Upon completing a `purchase` on AppSumo, users `activate` their license and come back to your OAuth Redirect URL. Your server reads their license there (see [Connecting to AppSumo](/licensing/licensing__connect.html)):

*   **The license key is already on an account:** sign that account in.
*   **The license key is not on an account yet:** your webhook handler has usually saved the key already, so check for the account, not for the key. Create the account with the license's `tier`, link the license to it and sign it in. Ask only for what your product cannot work without, plus a way to sign in again (an email, and a password or an emailed link): the OAuth flow at `/openid/` runs once, at activation, so it cannot sign the customer in later. With [Sign in with AppSumo](/sign-in/sign-in__overview.html) the customer needs no password: they sign in with their AppSumo account every time, and your app gets a stable `sub` and their verified email in the same exchange.

Never link the license to an existing account by email alone. If the customer says they already have an account, ask them to sign in to it (or confirm a code sent to its email) once, then link the license.

## [#](#testing) Testing

When saving your OAuth Redirect URL in the AppSumo Partner Portal:

1.  AppSumo will send a `GET` request **without any included payload** to validate it.
2.  The URL must respond with a `200 OK` status code to be deemed valid.
3.  **Once validated**, **live payloads will be sent** to your URL as detailed in this guide. Live payloads are only sent when interacting with your AppSumo Product Detail Page.

You can test and adjust these URL settings in the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/) when setting up your listing or anytime after submission, even if initial URL validation was not completed.

## [#](#oauth-keys) OAuth keys

After validating both your Webhook and OAuth Redirect URLs, your OAuth keys (`client_id` and `client_secret`) will be generated.

You can locate these keys on your product page in the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/). The keys are hidden by default; click the eye icon to view them (as shown below).

![Private keys](/assets/img/private_keys.d80967b3.png)

← [Overview](/licensing/licensing__overview.html) [Connect to AppSumo](/licensing/licensing__connect.html) →
