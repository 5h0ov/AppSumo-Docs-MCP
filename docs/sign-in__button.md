# The Continue with AppSumo button | AppSumo Licensing API (v2)

# [#](#the-continue-with-appsumo-button) The Continue with AppSumo button

The button is a plain link to your backend. There is nothing to install: copy the HTML and CSS below.

## [#](#add-the-button) Add the button

Point `href` at the page on your site that starts the sign-in.

```
<a class="appsumo-login" href="/auth/appsumo/start">
  <span class="appsumo-login-mark" aria-hidden="true">
    <svg viewBox="0 0 14 11" focusable="false"><path fill="#FFBC00" fill-rule="evenodd" clip-rule="evenodd" d="M0.133204 7.97274C2.34073 5.45553 6.26354 1.11104 10.2289 1.11104L10.2283 1.11216C11.2186 1.10994 12.1892 1.38774 13.0283 1.91352C13.1645 1.99886 13.2955 2.09236 13.4204 2.19352C13.1459 1.54425 12.6736 0.998091 12.0707 0.632801C11.419 0.21934 10.6631 -0.000138906 9.89122 6.59561e-08C6.3096 6.59561e-08 2.45532 4.4039 0.451332 6.69365C0.370413 6.78611 0.29251 6.87512 0.217765 6.96025C0.0937487 7.09594 0.0181853 7.26889 0.0028861 7.45208C-0.0124131 7.63527 0.0334142 7.81836 0.133204 7.97274ZM1.20242 10.602L11.6907 9.44901C12.0415 9.44463 12.3839 9.34046 12.6777 9.14867C12.9716 8.95688 13.2047 8.68539 13.35 8.36596C14.0108 6.9178 14.7281 4.3166 12.422 2.86843C11.7703 2.45497 11.0143 2.23549 10.2425 2.23563C6.65993 2.23563 2.80455 6.64188 0.801516 8.93111C0.721191 9.02291 0.643845 9.11131 0.569614 9.19588C0.461658 9.31781 0.391206 9.46832 0.366722 9.62931C0.342238 9.79031 0.364765 9.95496 0.431596 10.1035C0.498426 10.252 0.606717 10.378 0.743456 10.4665C0.880195 10.5549 1.03956 10.602 1.20242 10.602Z"/></svg>
  </span>
  Continue with AppSumo
</a>
```

```
.appsumo-login {
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-width: 200px;
  height: 44px;
  padding: 0 18px 0 12px;
  border: 1px solid #c7ced7;
  border-radius: 10px;
  background: #fff;
  color: #021414;
  font: 600 15px/1 ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  text-decoration: none;
  white-space: nowrap;
}
.appsumo-login:hover { background: #f7f8fa; }
.appsumo-login:focus-visible { outline: 3px solid #ffbc00; outline-offset: 2px; }
.appsumo-login-mark {
  display: grid;
  place-items: center;
  flex: none;
  width: 22px;
  height: 22px;
  border-radius: 6px;
}
.appsumo-login-mark svg { display: block; width: 19px; height: auto; }

/* Dark button: add the class "appsumo-login-dark" to the link. */
.appsumo-login-dark { border-color: #09292b; background: #09292b; color: #fff; }
.appsumo-login-dark:hover { border-color: #0f3a3d; background: #0f3a3d; }
.appsumo-login-dark .appsumo-login-mark { background: rgba(255, 255, 255, 0.1); }
.appsumo-login-dark .appsumo-login-mark svg { width: 13px; }
```

## [#](#your-backend) Your backend

The button only opens your start page. Your backend does the rest:

1.  **Start** (the button's `href`). Create `state`, `nonce` and a PKCE verifier, keep them in the session, and redirect to `https://appsumo.com/oauth2/authorize`. See [the request](/sign-in/sign-in__libraries.html#any-openid-connect-client).
2.  **Callback** (your redirect URI). Check `state` and `iss` first. Only then look at `error`. With a good `state` and `iss`, `error=access_denied` means the buyer pressed Cancel: take them back to your sign-in page with no error message. Any other `error` (such as `login_required` or `invalid_scope`) comes with no code: show that the sign-in failed. Only when there is no `error`, swap the code, check the `id_token`, sign the buyer in **by `sub`**, and redirect into your app. See [the callback](/sign-in/sign-in__libraries.html#any-openid-connect-client).

The [Laravel sample](/sign-in/sign-in__libraries.html#laravel-socialite) and the [reference integration](/sign-in/sign-in__testing.html#the-reference-integration) do both steps.

In development mode, `access_denied` can also mean the person is not on your team or a tester. See [Development mode and testers](/sign-in/sign-in__getting_started.html#development-mode-and-testers).

## [#](#branding-rules) Branding rules

*   Do not change the taco mark or the colours.
*   The words are fixed: **Continue with AppSumo**, **Sign in with AppSumo** or **Sign up with AppSumo**.
*   Give it the same prominence as your other sign-in buttons. On pages buyers reach from an AppSumo redemption, put it first.
*   Keep 8 px of clear space around it.
*   The button looks the same for every visitor. Never show the buyer's name on it.

### [#](#size-and-shape) Size and shape

You may fit the button to your other sign-in buttons:

*   **Width:** any width of 200 px or more. To match full-width buttons, set `width: 100%`. The mark and the words stay centred.
*   **Height:** 44 px (the default), 48 px or 36 px. Use 32 px only in a page header.
*   **Corners:** 10 px (the default), or fully round.

Keep the font, its weight, the mark, the colours and the words. For example:

```
.appsumo-login { width: 100%; }                                         /* full width */
.appsumo-login { height: 48px; font-size: 16px; }                       /* large */
.appsumo-login { height: 36px; font-size: 14px; padding: 0 14px 0 9px; } /* small */
.appsumo-login { border-radius: 999px; }                                /* round */
```

## [#](#one-tap-fedcm) One tap (FedCM)

In Chrome and Edge, a buyer who is signed in to AppSumo can sign in to your site with one click on a prompt the browser draws ("Sign in to {your site} with appsumo.com"). Other browsers show nothing; the buyer uses your button.

The FedCM token is an `/oauth2/` authorization code. Your backend makes the `nonce` and PKCE verifier exactly as for a redirect and keeps them in the session. The page passes the rest of the request in `params`:

```
const { token: code } = await navigator.credentials.get({
  identity: {
    context: 'signin',
    providers: [{
      configURL: 'https://appsumo.com/oauth2/fedcm/config.json',
      clientId: 'YOUR_CLIENT_ID',
      params: {
        redirect_uri: 'https://your-app.example/auth/appsumo/callback',
        scope: 'openid email profile',
        code_challenge: '<from your backend>',
        code_challenge_method: 'S256',
        nonce: '<from your backend>',
      },
    }],
  },
});
// POST `code` to your backend, which swaps it at /oauth2/token with the verifier
// and checks the id_token, as in the callback.
```

Show the prompt on a page served from the origin of one of the app's redirect URIs: AppSumo answers only those origins. When the buyer has not yet allowed your app, the browser opens AppSumo's consent screen in a small window first.

← [Use your sign-in library](/sign-in/sign-in__libraries.html) [Reference](/sign-in/sign-in__reference.html) →
