# Use your sign-in library | AppSumo Licensing API (v2)

# [#](#use-your-sign-in-library) Use your sign-in library

Sign in with AppSumo is standard OpenID Connect, so set it up as you would any other provider. Whatever the library, check these five things:

1.  **PKCE with `S256`** is on. AppSumo refuses a request without it, and refuses `plain`.
2.  The **redirect URI** you send is exactly one you registered.
3.  The account is found **by `sub`**, never by email. Turn off any "link accounts by email" option.
4.  Your library checks `state`, and `iss` when it supports [RFC 9207 (opens new window)](https://www.rfc-editor.org/rfc/rfc9207). AppSumo adds `iss` to every answer.
5.  A new account is made from the `id_token` claims only. Never pass the callback request into your sign-up code (see [below](#create-accounts-from-the-claims-only)).

Use these values everywhere:

Issuer / server URL

`https://appsumo.com/oauth2`

Endpoints and keys

From discovery:

```
https://appsumo.com/oauth2/.well-known/openid-configuration
```

Scopes

`openid email profile`. Add `appsumo:licenses` only when you start from your [Redeem start URL](/sign-in/sign-in__redeem.html#which-scopes-to-ask-for).

Token endpoint auth

`client_secret_basic` (or `client_secret_post`)

Signing algorithm

`RS256`

**Discovery or fixed URLs?** Both work today: the endpoint URLs in the [Reference](/sign-in/sign-in__reference.html#endpoints) are the ones discovery lists. A library that reads discovery picks up a change by itself, so use discovery when your library supports it. Never hard-code the signing key: always read it from the JWKS.

**Name your keys apart from AppSumo licensing.** If your app already uses AppSumo licensing (the **Activate** popup at `/openid/`), it often keeps that client in `APPSUMO_CLIENT_ID`. Sign in with AppSumo is a different app with a different client ID and secret. Give them their own names, such as `APPSUMO_SIGN_IN_CLIENT_ID` and `APPSUMO_SIGN_IN_CLIENT_SECRET`, as in the samples below. If you reuse the old names, you either break your licensing **Launch** button or send the old client ID to `/oauth2`, and AppSumo shows an error page that does not say why.

## [#](#laravel-socialite) Laravel Socialite

Socialite has no OpenID Connect driver of its own, so add the provider below. It does every check AppSumo asks for, so it passes the [sign-in check](/sign-in/sign-in__testing.html#the-sign-in-check):

*   it sends `state`, a new `nonce` and PKCE on every sign-in;
*   on the callback, it checks `state` and `iss` **first**, before it acts on the code or on an `error`;
*   it checks the `id_token`: the RS256 signature with a key from the JWKS (picked by `kid`), `iss`, `aud`, `exp` and `nonce`;
*   it reads the endpoints and the JWKS from discovery, and caches them.

It needs Socialite 5.9.1 or later, and `firebase/php-jwt`, which Socialite already installs:

```
composer require laravel/socialite:^5.9.1 firebase/php-jwt
```

```
<?php
// app/Socialite/AppSumoProvider.php

namespace App\Socialite;

use Firebase\JWT\JWK;
use Firebase\JWT\JWT;
use Illuminate\Support\Arr;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Str;
use Laravel\Socialite\Two\AbstractProvider;
use Laravel\Socialite\Two\InvalidStateException;
use Laravel\Socialite\Two\User;

class AppSumoProvider extends AbstractProvider
{
    public const ISSUER = 'https://appsumo.com/oauth2';
    public const LOGOUT_EVENT = 'http://schemas.openid.net/event/backchannel-logout';

    // Ask for 'appsumo:licenses' only from your Redeem start URL. See "Redeem in your app" below.
    protected $scopes = ['openid', 'email', 'profile'];
    protected $scopeSeparator = ' ';
    protected $usesPKCE = true;

    protected function getAuthUrl($state)
    {
        return $this->buildAuthUrlFromBase($this->discovery()['authorization_endpoint'], $state);
    }

    protected function getTokenUrl()
    {
        return $this->discovery()['token_endpoint'];
    }

    // A new nonce for every sign-in, kept in the session beside Socialite's state, with when it began.
    protected function getCodeFields($state = null)
    {
        $nonce = Str::random(40);
        $this->request->session()->put(['appsumo_nonce' => $nonce, 'appsumo_started_at' => now()->getTimestamp()]);

        return array_merge(parent::getCodeFields($state), ['nonce' => $nonce]);
    }

    public function user()
    {
        if ($this->user) {
            return $this->user;
        }

        // 1. state and iss, before anything else in the answer is used. Never use stateless().
        $nonce = $this->request->session()->pull('appsumo_nonce');
        $startedAt = $this->request->session()->pull('appsumo_started_at');
        if ($this->isStateless() || $this->hasInvalidState()) {
            throw new InvalidStateException('Wrong or missing state.');
        }
        if ($this->request->query('iss') !== self::ISSUER) {
            throw new InvalidStateException('Wrong or missing iss.');
        }

        // 2. Only now is an error trusted (access_denied: the buyer pressed Cancel).
        if ($this->request->has('error')) {
            throw new AppSumoAuthError((string) $this->request->query('error'));
        }

        // 3. Swap the code, and check the id_token.
        $response = $this->getAccessTokenResponse($this->getCode());
        $claims = $this->verifyIdToken(Arr::get($response, 'id_token'), $nonce);
        $user = $this->userInstance($response, $claims);

        // When this sign-in began, on your clock: a link held from it checks it against Disconnect.
        return $user->setRaw(array_merge($user->getRaw(), ['appsumo_started_at' => $startedAt]));
    }

    protected function verifyIdToken(?string $idToken, ?string $nonce): array
    {
        if (! $idToken || ! $nonce) {
            throw new InvalidStateException('No id_token or nonce.');
        }

        // Checks the RS256 signature, exp and iat.
        $claims = (array) JWT::decode($idToken, $this->signingKeys($idToken));

        if (($claims['iss'] ?? null) !== self::ISSUER
            || ($claims['aud'] ?? null) !== $this->clientId
            || ! is_string($claims['nonce'] ?? null)
            || ! hash_equals($nonce, $claims['nonce'])
            || empty($claims['sub'])) {
            throw new InvalidStateException('The id_token is not for this sign-in.');
        }

        return $claims;
    }

    // Back-channel logout: the checked claims of a logout_token. See Reference > Sign-out.
    public function verifyLogoutToken(string $token): array
    {
        $header = json_decode(JWT::urlsafeB64Decode(explode('.', $token)[0]), true);
        if (($header['typ'] ?? null) !== 'logout+jwt') {
            throw new \UnexpectedValueException('Not a logout token.');
        }

        // Checks the RS256 signature, exp and iat.
        $claims = (array) JWT::decode($token, $this->signingKeys($token));
        $events = (array) ($claims['events'] ?? []);

        if (($claims['iss'] ?? null) !== self::ISSUER
            || ($claims['aud'] ?? null) !== $this->clientId
            || ! array_key_exists(self::LOGOUT_EVENT, $events)
            || array_key_exists('nonce', $claims)
            || empty($claims['sub'])
            || empty($claims['jti'])
            || ($claims['iat'] ?? 0) < time() - 300) {
            throw new \UnexpectedValueException('Not a logout token for this app.');
        }

        return $claims;
    }

    // AppSumo's keys, by kid. A kid we do not know fetches the JWKS again, at most once a minute.
    protected function signingKeys(string $idToken): array
    {
        $header = json_decode(JWT::urlsafeB64Decode(explode('.', $idToken)[0]), true);
        $kid = $header['kid'] ?? null;
        $jwks = Cache::remember('appsumo_jwks', 3600, fn () => $this->fetchJson($this->discovery()['jwks_uri']));

        if (! in_array($kid, array_column($jwks['keys'] ?? [], 'kid'), true)
            && Cache::add('appsumo_jwks_refetched', true, 60)) {
            $jwks = $this->fetchJson($this->discovery()['jwks_uri']);
            Cache::put('appsumo_jwks', $jwks, 3600);
        }

        // RS256 keys only: a token signed with any other alg is refused.
        $jwks['keys'] = array_values(array_filter(
            $jwks['keys'] ?? [],
            fn ($key) => ($key['kty'] ?? null) === 'RSA' && ($key['alg'] ?? 'RS256') === 'RS256',
        ));

        return JWK::parseKeySet($jwks, 'RS256');
    }

    protected function discovery(): array
    {
        return Cache::remember('appsumo_oidc_discovery', 3600, function () {
            $config = $this->fetchJson(self::ISSUER.'/.well-known/openid-configuration');
            if (($config['issuer'] ?? null) !== self::ISSUER) {
                throw new \UnexpectedValueException('Discovery names another issuer.');
            }

            return $config;
        });
    }

    protected function fetchJson(string $url): array
    {
        $body = (string) $this->getHttpClient()->get($url)->getBody();

        return json_decode($body, true, 512, JSON_THROW_ON_ERROR);
    }

    // Required by Socialite; used only by userFromToken().
    protected function getUserByToken($token)
    {
        $response = $this->getHttpClient()->get($this->discovery()['userinfo_endpoint'], [
            'headers' => ['Authorization' => 'Bearer '.$token],
        ]);

        return json_decode((string) $response->getBody(), true);
    }

    protected function mapUserToObject(array $user)
    {
        return (new User)->setRaw($user)->map([
            'id' => $user['sub'],
            'name' => $user['name'] ?? null,
            'email' => ($user['email_verified'] ?? false) ? ($user['email'] ?? null) : null,
            'avatar' => $user['picture'] ?? null,
        ]);
    }

    // Keep the one-time appsumo_redemption result of the token response on the user's raw data.
    protected function userInstance(array $response, array $user)
    {
        $socialiteUser = parent::userInstance($response, $user);

        return $socialiteUser->setRaw(array_merge($socialiteUser->getRaw(), [
            'appsumo_redemption' => $response['appsumo_redemption'] ?? null,
        ]));
    }
}
```

```
<?php
// app/Socialite/AppSumoAuthError.php

namespace App\Socialite;

// AppSumo answered with an error, after state and iss were checked. The message is the error code.
class AppSumoAuthError extends \RuntimeException
{
}
```

Register it in a service provider, with its own config keys:

```
use Laravel\Socialite\Facades\Socialite;

Socialite::extend('appsumo', function ($app) {
    $config = $app['config']['services.appsumo_sign_in'];
    return Socialite::buildProvider(\App\Socialite\AppSumoProvider::class, $config);
});
```

```
// config/services.php
// If you already use AppSumo licensing, these are different keys from its APPSUMO_CLIENT_ID.
'appsumo_sign_in' => [
    'client_id' => env('APPSUMO_SIGN_IN_CLIENT_ID'),
    'client_secret' => env('APPSUMO_SIGN_IN_CLIENT_SECRET'),
    'redirect' => env('APP_URL').'/auth/appsumo/callback',
],
```

The start route is `return Socialite::driver('appsumo')->redirect();`. The callback finds the account by `$appsumo->getId()` (the `sub`), never by `$appsumo->getEmail()`:

```
use App\Models\User;
use App\Socialite\AppSumoAuthError;
use App\Support\AppSumoLink;
use App\Support\AppSumoLogouts;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;
use Laravel\Socialite\Facades\Socialite;

public function callback(Request $request)
{
    try {
        $appsumo = Socialite::driver('appsumo')->user();
    } catch (AppSumoAuthError $e) {
        // state and iss were right. access_denied: the buyer pressed Cancel. Show nothing.
        if ($e->getMessage() === 'access_denied') {
            return redirect()->route('login');
        }
        // Any other error (invalid_scope, login_required, ...): there is no code. Say so.
        report($e);
        return redirect()->route('login')->withErrors(['appsumo' => 'Sign-in with AppSumo failed. Try again.']);
    } catch (\Throwable $e) {
        // A wrong state, iss, nonce or id_token, or a failed code swap.
        report($e);
        return redirect()->route('login')->withErrors(['appsumo' => 'Sign-in with AppSumo failed. Try again.']);
    }

    $sub = $appsumo->getId();
    $iat = $appsumo->getRaw()['iat'];

    // AppSumo already signed this sub out after this sign-in began: stop here.
    if (AppSumoLogouts::endedSince($sub, $iat)) {
        return redirect()->route('login');
    }

    $user = User::firstWhere('appsumo_sub', $sub);

    // Someone is signed in, or an account has this email: it may be theirs. Confirm first.
    if (! $user && (Auth::check()
        || ($appsumo->getEmail() && User::where('email', $appsumo->getEmail())->exists()))) {
        return AppSumoLink::hold($request, $appsumo);
    }

    if (! $user && ! $appsumo->getEmail()) {
        // No verified email: this sample makes no account without one. Say so.
        return redirect()->route('login')->withErrors(['appsumo' => 'Verify your email address on AppSumo, '
            .'then try again.']);
    }

    if (! $user) {
        // From the checked id_token claims only. Never $request->all(): see "Create accounts" below.
        $user = (new User)->forceFill([
            'name' => $appsumo->getName() ?? 'AppSumo user',
            'email' => $appsumo->getEmail(),
            'password' => Hash::make(Str::random(40)),
            'appsumo_sub' => $sub,
            'appsumo_signed_in_at' => $iat,
        ]);
        $user->save();
    } elseif (! AppSumoLogouts::noteSignIn($user, $sub, $iat)) {
        // Disconnected while this sign-in was in progress.
        return redirect()->route('login')->withErrors(['appsumo' => 'Sign-in with AppSumo failed. Try again.']);
    }

    Auth::login($user);
    // How this session signed in. The middleware below checks it on every request, so a logout
    // that lands at any moment, even before the account existed, still ends this session.
    $request->session()->put(['login_via' => 'appsumo', 'appsumo_sub' => $sub, 'login_at' => $iat]);

    // Redeem: attach $appsumo->getRaw()['appsumo_redemption'] here, if no other account claimed its license_key.
    return redirect()->intended('/');
}
```

For **Redeem in your app**, check `iss` in the redeem route, then pass the ticket on with

```
Socialite::driver('appsumo')->scopes(['appsumo:licenses'])->with(['appsumo_redemption' => $ticket])->redirect()
```

. The license is in the token response, which the `userInstance()` override above keeps: read it with `$appsumo->getRaw()['appsumo_redemption'] ?? null`.

The latest back-channel logout of each `sub` is kept in a table of its own (see [Laravel: back-channel logout](#laravel-back-channel-logout)):

```
<?php
// app/Support/AppSumoLogouts.php

namespace App\Support;

use App\Models\User;
use Illuminate\Support\Facades\DB;

// The latest back-channel logout per sub, on AppSumo's clock. Kept by sub, not on the account, so it
// also covers a sub whose account does not exist yet, or no longer has that sub.
class AppSumoLogouts
{
    // Raise the stored time, never lower it. Single statements: deliveries can run at the same time.
    public static function record(string $sub, int $at): void
    {
        DB::table('appsumo_logouts')->insertOrIgnore(['sub' => $sub, 'signed_out_at' => $at]);
        DB::table('appsumo_logouts')->where('sub', $sub)->where('signed_out_at', '<', $at)
            ->update(['signed_out_at' => $at]);
    }

    // Whether AppSumo signed this sub out at or after $iat, an id_token's iat.
    public static function endedSince(string $sub, int $iat): bool
    {
        return DB::table('appsumo_logouts')->where('sub', $sub)->where('signed_out_at', '>=', $iat)->exists();
    }

    // Keep the latest AppSumo sign-in (its iat) on the account, while the account still has this sub.
    // Disconnect uses it as the cutoff, so it never compares your clock with AppSumo's.
    public static function noteSignIn(User $user, string $sub, int $iat): bool
    {
        return DB::transaction(function () use ($user, $sub, $iat) {
            $row = User::whereKey($user->id)->where('appsumo_sub', $sub)->lockForUpdate()->first();
            if (! $row) {
                return false;
            }
            if ($row->appsumo_signed_in_at < $iat) {
                $row->forceFill(['appsumo_signed_in_at' => $iat])->save();
            }

            return true;
        });
    }
}
```

```
// A migration: the logout table, and the sub on the account.
Schema::create('appsumo_logouts', function (Blueprint $table) {
    $table->string('sub', 64)->primary();
    $table->unsignedBigInteger('signed_out_at');
});
Schema::table('users', function (Blueprint $table) {
    $table->string('appsumo_sub', 64)->nullable()->unique();
    // The iat of the latest AppSumo sign-in to this account, on AppSumo's clock.
    $table->unsignedBigInteger('appsumo_signed_in_at')->nullable();
    // When the account last disconnected AppSumo, on your clock.
    $table->unsignedBigInteger('appsumo_disconnected_at')->nullable();
});
```

### [#](#laravel-linking-an-existing-account) Laravel: linking an existing account

This follows the rules in [Linking an existing account](/sign-in/sign-in__overview.html#linking-an-existing-account). The callback above holds the AppSumo sign-in, bound to one account, instead of linking it:

```
<?php
// app/Support/AppSumoLink.php

namespace App\Support;

use App\Mail\AppSumoConnected;
use App\Models\User;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Str;
use Laravel\Socialite\Two\User as SocialiteUser;

class AppSumoLink
{
    // Hold the AppSumo sign-in for 10 minutes, bound to the one account it may be linked to.
    public static function hold(Request $request, SocialiteUser $appsumo)
    {
        $account = Auth::user() ?? User::firstWhere('email', $appsumo->getEmail());

        $request->session()->put('appsumo_link', [
            // Names this hold, so a Connect page confirms only the hold it showed.
            'id' => Str::random(32),
            'sub' => $appsumo->getId(),
            // When AppSumo issued this sign-in: a later logout of the sub cancels the hold.
            'iat' => $appsumo->getRaw()['iat'],
            'appsumo_email' => $appsumo->getEmail(),
            'user_id' => $account->id,
            'user_email' => $account->email,
            'redemption' => $appsumo->getRaw()['appsumo_redemption'] ?? null,
            // Signed in: only the Connect page confirms it. Not signed in: the next fresh login does.
            'flow' => Auth::check() ? 'connect' : 'login',
            // When this AppSumo sign-in began, on your clock. A Disconnect after that, from any browser,
            // cancels the hold, even when the sign-in was still in progress.
            'held_at' => $appsumo->getRaw()['appsumo_started_at'],
            'expires_at' => now()->addMinutes(10)->getTimestamp(),
        ]);

        // Signed in: the Connect page. Not signed in: your login page, with
        // "Log in to {email} to connect your AppSumo account."
        return Auth::check()
            ? redirect()->route('appsumo.connect')
            : redirect()->route('login')->with('appsumo_link_email', $account->email);
    }

    // The held link, only while it is for this same account.
    public static function held(Request $request, User $user): ?array
    {
        $held = $request->session()->get('appsumo_link');

        return $held
            && $held['expires_at'] > now()->getTimestamp()
            && $held['user_id'] === $user->id
            && $held['user_email'] === $user->email
            ? $held : null;
    }

    // Never moves a sub that is on another account, or replaces one on this account. The database
    // checks both when it saves: the update needs an empty appsumo_sub, and the unique index on
    // appsumo_sub refuses a sub that another account has.
    public static function link(User $user, array $held): bool
    {
        // AppSumo signed this sub out after the held sign-in: it no longer proves anything. (Linking
        // starts no AppSumo session, so a logout that lands just after this check ends nothing more.)
        if (AppSumoLogouts::endedSince($held['sub'], $held['iat'])) {
            return false;
        }

        try {
            return DB::transaction(function () use ($user, $held) {
                $linked = User::whereKey($user->id)->whereNull('appsumo_sub')
                    // Not when the account disconnected AppSumo after this hold was made.
                    ->where(fn ($q) => $q->whereNull('appsumo_disconnected_at')
                        ->orWhere('appsumo_disconnected_at', '<', $held['held_at']))
                    ->update(['appsumo_sub' => $held['sub'], 'appsumo_signed_in_at' => $held['iat']]) === 1;

                if ($linked) {
                    // Tell the owner, so a link they did not make is seen. (Your own mailable.)
                    // Queued inside the transaction: if it cannot be queued, the link is not saved. Use
                    // a queue stored in this same database (the database driver, after_commit false), so
                    // the job is saved with the link, or not at all, and no worker sends it before then.
                    Mail::to($user)->queue(new AppSumoConnected($held['appsumo_email']));
                    // Redeem: attach $held['redemption'] here, if no other account claimed its license_key.
                }

                return $linked;
            });
        } catch (UniqueConstraintViolationException $e) {
            return false;
        }
    }
}
```

**Not signed in.** The person confirms by logging in to that account. Link on that fresh login only:

```
// In a service provider's boot().
use App\Support\AppSumoLink;
use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Event;

Event::listen(Login::class, function (Login $event) {
    $request = request();
    $held = AppSumoLink::held($request, $event->user);

    // Any login drops the held sign-in, so it can never reach the next person who logs in.
    $request->session()->forget('appsumo_link');

    if (Auth::viaRemember()) {
        // A remember-me cookie proves nothing: it never links. Keep which remember token it used:
        // a back-channel logout rotates the token, which ends this session too.
        $request->session()->put([
            'login_via' => 'remember',
            'remember_hash' => hash('sha256', (string) $event->user->getRememberToken()),
        ]);
        return;
    }

    // Only a hold made while signed out. A signed-in hold is confirmed on the Connect page only.
    if ($held && $held['flow'] === 'login' && ! AppSumoLink::link($event->user, $held)) {
        $request->session()->flash('appsumo_link_failed', 'AppSumo was not connected. Use Continue with '
            .'AppSumo to try again. If this account already has another AppSumo account, disconnect it in '
            .'your settings first.');
    }
});

Event::listen(Logout::class, fn () => request()->session()->forget('appsumo_link'));
```

Count a password, Google, passkey or emailed-code login. An account with no password (for example Google only) confirms with any of those, or with an email code you send to the account's address. An emailed-code login to an account whose email was never verified, and that has a password, does not count until you reset that password and end the account's other sessions: see [Linking an existing account](/sign-in/sign-in__overview.html#linking-an-existing-account).

**Signed in.** Show a Connect page: "Connect AppSumo account {appsumo\_email} to your account {user\_email}?", with a password field (an email code for an account with no password). Ask every time, even when the session is new:

```
use App\Support\AppSumoLink;
use Illuminate\Http\Request;

Route::get('/auth/appsumo/connect', function (Request $request) {
    $held = AppSumoLink::held($request, $request->user());
    abort_unless($held, 403, 'This request expired. Start again.');

    // A POST form with @csrf: "Connect AppSumo account {appsumo_email} to {user_email}?", a password
    // field, and a hidden field "hold" with $held['id'].
    return view('auth.appsumo-connect', ['held' => $held]);
})->middleware('auth')->name('appsumo.connect');

Route::post('/auth/appsumo/connect', function (Request $request) {
    $user = $request->user();
    $held = AppSumoLink::held($request, $user);
    // Only the hold this page showed: a newer sign-in in the same browser replaces it.
    abort_unless($held && hash_equals($held['id'], (string) $request->input('hold')), 403,
        'This request expired. Start again.');

    $request->validate(['password' => ['required', 'current_password']]);
    $request->session()->forget('appsumo_link');

    if (! AppSumoLink::link($user, $held)) {
        return redirect('/settings/security')->withErrors(['appsumo' => 'AppSumo was not connected. Use '
            .'Continue with AppSumo to try again.']);
    }

    return redirect('/settings/security')->with('status', 'AppSumo is connected.');
})->middleware(['auth', 'throttle:6,1'])->name('appsumo.connect.store');
```

**Disconnect.** In your account settings, show the connection and a **Disconnect** button. Ask for the password (or an email code) first. An account that signs in only with AppSumo needs another way in first, or it is locked out. Disconnect also ends that connection's AppSumo sessions and the account's remember-me cookies: once the `sub` is gone, a logout from AppSumo cannot reach them through the account.

```
use App\Models\User;
use App\Support\AppSumoLogouts;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;

Route::post('/settings/appsumo/disconnect', function (Request $request) {
    // The form sends the sub of the connection it showed, in a hidden field "sub".
    $request->validate(['password' => ['required', 'current_password'], 'sub' => ['required', 'string']]);
    $sub = $request->input('sub');

    // Remove the connection and store its logout together: both are saved, or neither is.
    $removed = DB::transaction(function () use ($request, $sub) {
        // Only that connection: if it changed in another tab, nothing is removed.
        $user = User::whereKey($request->user()->id)->where('appsumo_sub', $sub)->lockForUpdate()->first();
        if (! $user) {
            return false;
        }
        // The cutoff is the latest AppSumo sign-in to this account, on AppSumo's clock, not time().
        // It ends this sub's AppSumo sessions on their next request, and never a later sign-in.
        AppSumoLogouts::record($sub, (int) $user->appsumo_signed_in_at);
        // appsumo_disconnected_at (your clock) cancels links still held in other browsers.
        $user->forceFill(['appsumo_sub' => null, 'appsumo_signed_in_at' => null,
            'appsumo_disconnected_at' => now()->getTimestamp(), 'remember_token' => Str::random(60)])->save();

        return true;
    });
    if (! $removed) {
        return back()->withErrors(['appsumo' => 'This connection changed. Reload the page.']);
    }

    return redirect()->route('login')->with('status', 'AppSumo is disconnected.');
})->middleware(['auth', 'throttle:6,1']);
```

Keep `appsumo_sub`, `appsumo_signed_in_at` and `appsumo_disconnected_at` out of the model's `$fillable`, and give it a unique index (the migration above does).

### [#](#laravel-back-channel-logout) Laravel: back-channel logout

See [Sign-out](/sign-in/sign-in__reference.html#sign-out) for what the app must do. Put the route in `routes/api.php`: it has no session and no CSRF check, and AppSumo's server sends no cookie or CSRF token. Register

```
https://your-app.example/api/auth/appsumo/backchannel-logout
```

as the app's **Back-channel logout URI**.

```
// routes/api.php
use App\Models\User;
use App\Support\AppSumoLogouts;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Str;
use Laravel\Socialite\Facades\Socialite;

Route::post('/auth/appsumo/backchannel-logout', function (Request $request) {
    $refuse = fn ($status = 400) => response()->json(['error' => 'invalid_request'], $status)
        ->header('Cache-Control', 'no-store');
    $token = (string) $request->input('logout_token');

    // Free checks first. They refuse junk without counting it.
    if (strlen($token) > 8192 || substr_count($token, '.') !== 2) {
        return $refuse();
    }

    try {
        $claims = Socialite::driver('appsumo')->verifyLogoutToken($token);
    } catch (\Throwable $e) {
        // Count failures only, after verification, per client IP. A token that verifies is never limited.
        $key = 'appsumo-logout-failed:'.$request->ip();
        RateLimiter::hit($key, 60);
        return $refuse(RateLimiter::tooManyAttempts($key, 20) ? 429 : 400);
    }

    // A jti seen before is a replay. A logout token lives 2 minutes; keep the jti for 10.
    if (! Cache::add('appsumo-logout-jti:'.$claims['jti'], true, 600)) {
        return $refuse();
    }

    // Both, or neither: if this fails, AppSumo retries.
    DB::transaction(function () use ($claims) {
        // Ends every AppSumo session of this sub on its next request, whether or not an account
        // has the sub yet: a sign-in still in progress is covered too.
        AppSumoLogouts::record($claims['sub'], $claims['iat']);

        // Ends the account's remember-me cookies, and the sessions they brought back.
        User::where('appsumo_sub', $claims['sub'])->update(['remember_token' => Str::random(60)]);
    });

    return response('', 200)->header('Cache-Control', 'no-store');
});
```

Then a middleware in the `web` group ends the sessions on their next request:

```
<?php
// app/Http/Middleware/EndAppSumoSignedOutSessions.php

namespace App\Http\Middleware;

use App\Support\AppSumoLogouts;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class EndAppSumoSignedOutSessions
{
    public function handle(Request $request, Closure $next)
    {
        $user = $request->user();
        if (! $user) {
            return $next($request);
        }

        $session = $request->session();
        $sub = $session->get('appsumo_sub');

        // Set at every sign-in: 'appsumo', 'remember', or 'password' (set it in your own login).
        $ended = match ($session->get('login_via')) {
            // Kept. Optional: treat it like 'appsumo' to end password and Google sessions too.
            'password' => false,
            // Brought back by a remember-me cookie: ended once the remember token has changed.
            'remember' => ! hash_equals((string) $session->get('remember_hash'),
                hash('sha256', (string) $user->getRememberToken())),
            // AppSumo: its id_token iat against the latest logout of its sub.
            'appsumo' => ! $sub || AppSumoLogouts::endedSince($sub, (int) $session->get('login_at')),
            // A session we cannot place: fail closed, end it.
            default => true,
        };

        if ($ended) {
            Auth::guard('web')->logout();
            $session->invalidate();
            $session->regenerateToken();

            return redirect()->route('login');
        }

        return $next($request);
    }
}
```

In your own password and Google logins, set `login_via` to `'password'`. A session with no `login_via` is ended, because the app cannot tell how it started. When you first deploy this middleware, sessions from before it sign in again once. If your login has a second step (two-factor, a device check), start that session with the same `login_via`, `appsumo_sub` and `login_at` (the `id_token`'s `iat`) as the callback. Then a logout ends it whenever it lands. A remember-me session also ends when the remember token changes for any other reason, such as a logout on another device. That is stricter, which is allowed.

## [#](#create-accounts-from-the-claims-only) Create accounts from the claims only

When the callback makes a new account, build it from the checked `id_token` claims (`sub`, `email`, `name`), field by field. Never pass the callback request into your sign-up code (`User::create($request->all())`, `User(**request.GET)`, `new User(req.query)`). The callback URL carries `code`, `state` and `iss`, and anyone can add more parameters to it. Passed in, they are saved on the account, and they can set fields your sign-up form checks, past that check. This is true for every library on this page.

The Laravel sample uses the email only when `email_verified` is `true`. With no verified email it makes no account and asks the buyer to verify the email on AppSumo. If your accounts do not need an email, you can make the account without one instead (a nullable `email` column).

## [#](#auth-js-nextauth) Auth.js (NextAuth)

```
// auth.ts
import NextAuth from 'next-auth';

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    {
      id: 'appsumo',
      name: 'AppSumo',
      type: 'oidc',
      issuer: 'https://appsumo.com/oauth2',
      clientId: process.env.AUTH_APPSUMO_ID,
      clientSecret: process.env.AUTH_APPSUMO_SECRET,
      checks: ['pkce', 'state', 'nonce'],
      authorization: { params: { scope: 'openid email profile' } },
    },
  ],
});
```

Register `https://your-app.example/api/auth/callback/appsumo` as the redirect URI. Auth.js keys accounts on `providerAccountId`, which is the `sub`. Leave `allowDangerousEmailAccountLinking` off.

## [#](#django-django-allauth) Django (django-allauth)

```
# settings.py
INSTALLED_APPS += ['allauth.socialaccount.providers.openid_connect']

SOCIALACCOUNT_PROVIDERS = {
    'openid_connect': {
        # Required: AppSumo refuses a request without PKCE.
        'OAUTH_PKCE_ENABLED': True,
        'APPS': [
            {
                'provider_id': 'appsumo',
                'name': 'AppSumo',
                # Not the APPSUMO_CLIENT_ID of AppSumo licensing, if you use it.
                'client_id': env('APPSUMO_SIGN_IN_CLIENT_ID'),
                'secret': env('APPSUMO_SIGN_IN_CLIENT_SECRET'),
                'settings': {'server_url': 'https://appsumo.com/oauth2'},
            },
        ],
    },
}
```

Register

```
https://your-app.example/accounts/oidc/appsumo/login/callback/
```

as the redirect URI. allauth keys the social account on `sub`, and checks the `id_token`'s `iss` and `aud`. It does not send a `nonce` (PKCE protects the code instead), so the [sign-in check](/sign-in/sign-in__testing.html#the-sign-in-check) gives a warning. Keep `SOCIALACCOUNT_EMAIL_AUTHENTICATION` off, so an existing account is never taken over by email.

## [#](#any-openid-connect-client) Any OpenID Connect client

Most libraries need only the discovery URL. By hand (Go, Ruby, Python, anything):

**1\. Send the buyer to authorize.**

```
GET https://appsumo.com/oauth2/authorize
  ?response_type=code
  &client_id=YOUR_CLIENT_ID
  &redirect_uri=https%3A%2F%2Fyour-app.example%2Fauth%2Fappsumo%2Fcallback
  &scope=openid%20email%20profile
  &state=<random, kept in the session>
  &nonce=<random, kept in the session>
  &code_challenge=<BASE64URL(SHA256(verifier))>
  &code_challenge_method=S256
```

Optional: `prompt=none` (answer at once with `login_required` or `consent_required` when the buyer would have to act), `prompt=login` or `max_age=<seconds>` (the buyer confirms it's them first), `prompt=consent` (show the consent screen again).

**2\. Handle the callback.** AppSumo redirects to your redirect URI with `code`, `state` and `iss` (or `error`, `state` and `iss`). Check them in this order, and stop at the first that fails:

1.  `state` is the one in the session. Use each `state` once.
2.  `iss` is exactly `https://appsumo.com/oauth2`.
3.  Only now read `error`. `error=access_denied` means the buyer pressed Cancel: not an error, show nothing.

An `error` with a wrong `state` or `iss` did not come from your sign-in: refuse it like any other bad answer, and do not act on it.

```
def callback(request):
    expected = request.session.pop('appsumo_state', None)
    if not expected or not hmac.compare_digest(request.GET.get('state', ''), expected):
        return refuse()
    if request.GET.get('iss') != 'https://appsumo.com/oauth2':
        return refuse()
    if request.GET.get('error') == 'access_denied':
        return redirect('/login')  # Cancel: no message
    if 'error' in request.GET:
        return refuse()
    # Swap the code, then check the id_token.
```

**3\. Swap the code.**

```
POST https://appsumo.com/oauth2/token
Authorization: Basic base64(urlencode(client_id) ":" urlencode(client_secret))
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=<code>&redirect_uri=<the same redirect URI>&code_verifier=<verifier>
```

**4\. Check the `id_token`.** RS256, signed by a key from `https://appsumo.com/oauth2/jwks` (pick it by `kid`; fetch the JWKS again when you see a new `kid`). Check `iss` is `https://appsumo.com/oauth2`, `aud` is your client ID, `exp` is in the future, and `nonce` is the one in the session. Never accept another `alg`.

**5\. Sign in by `sub`.** Create a new account from the claims only (see [above](#create-accounts-from-the-claims-only)), and follow [Linking an existing account](/sign-in/sign-in__overview.html#linking-an-existing-account) when one may already be theirs.

The [reference integration](/sign-in/sign-in__testing.html#the-reference-integration) is all of this in one Go file with no dependencies, with tests for each check.

## [#](#mobile-desktop-and-single-page-apps) Mobile, desktop and single-page apps

Every app swaps the code on its server, with the client secret: there are no public clients. A mobile, desktop or browser-only front end sends the buyer to your backend's start URL, and your backend does the steps above.

*   Open the start URL in the system browser (`ASWebAuthenticationSession`, Custom Tabs), never in a web view: passkeys and Google sign-in need the real browser.
*   Register your backend's `https://` callback as the redirect URI. Your backend then hands the app its own session, for example through a universal link or app link.

**Pushed authorization requests (PAR)** are optional for every client: `POST /oauth2/par` with the authorize parameters (and your client authentication) returns a `request_uri`. Then send the buyer to `/oauth2/authorize?client_id=…&request_uri=…`. Only the pushed parameters count.

← [Redeem in your app](/sign-in/sign-in__redeem.html) [The Continue with AppSumo button](/sign-in/sign-in__button.html) →
