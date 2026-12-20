# Next steps | AppSumo Licensing API (v2)

# [#](#next-steps) Next steps

## [#](#what-to-do-after-you-have-a-user-s-license-key) What to Do After You Have a User's License Key

Once you have a user's license key, you can verify its `status` and allow the user to access your product. Refer to the "License Key Verification" section below for details.

**Important:** The license key will serve as the primary identifier for both you and AppSumo.

## [#](#license-key-verification-required) License Key Verification (Required)

### [#](#new-users-who-don-t-already-have-an-account-with-your-product) New users who don’t already have an account with your product

If the **license key is not linked to an account** in your database, create the account for it, link the license and sign the user in, with the appropriate license `tier`. Check for the linked account, not for the key: the `purchase` or `activate` webhook has usually saved the key before the user arrives. Keep any form short: ask only for what your product cannot work without, plus a way to sign in again (an email, and a password or an emailed link). The OAuth flow at `/openid/` runs once, at activation, so it cannot sign the user in later.

With [Sign in with AppSumo](/sign-in/sign-in__overview.html) you need no form at all: **Redeem in {your app}** signs the buyer in with their AppSumo account and gives your app the license in the same exchange. See [Redeem in your app](/sign-in/sign-in__redeem.html).

If the user already has an account with the same email, do not link it by email alone. Ask them to sign in to it (or confirm a code sent to its email) once, then link the license.

### [#](#existing-users-with-an-account-already-set-up) Existing users with an account already set up

For existing users, check the license key when they visit your page. If the license is valid, log them in and provide access to your product.

## [#](#checking-a-license-status) Checking a License Status

After fetching a license (see [Licensing: Fetching a license](/licensing/licensing__connect.html#fetching-a-license)), you will receive a `JSON` response indicating the current `status` of the license, which can be one of the following:

*   `active`: The license is valid and previously activated. The user's account should already be set up and linked to this license, granting them access. If no account is linked yet, create it as described above.
    
*   `deactivated`: The license is no longer valid, so access to your product should be restricted or disabled.
    
*   `inactive`: The license is valid but not yet activated. You need to create an account for the user and activate the license to provide access.
    

**Example response JSON**:

```
{
  "license_key": "d8bfa201-d8c0-4bc8-a27c-b1c12efa4a5a",
  "status": "active",
  "scopes": ["read_license"]
}
```

← [Connect to AppSumo](/licensing/licensing__connect.html) [Overview](/webhook/webhook__overview.html) →
