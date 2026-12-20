# Connect to AppSumo | AppSumo Licensing API (v2)

# [#](#connect-to-appsumo) Connect to AppSumo

## [#](#receiving-webhook-requests) Receiving webhook requests

Receiving webhook requests from AppSumo requires 4 steps.

1.  Saving your webhook URL _(See [Webhooks: Getting started](/webhook/webhook__getting_started.html))_
2.  Validating the request
3.  Processing the webhook request
4.  Return a "success" response

There is also a [test webhook](#test-webhook-events) request that verifies the webhook saved in the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/).

## [#](#validating-the-request) Validating the request

Anytime a user makes a purchase (or activates/deactivates a license) a webhook is sent to the webhook URL provided. Every request must be checked before you process it. This is **required** for every listing:

*   Verify the `X-Appsumo-Signature` header, and answer `401` when it does not match.
*   Refuse a request whose `X-Appsumo-Timestamp` is more than 5 minutes from your server's clock, and answer `401`.
*   For each license key, ignore an event older than the last one you applied (compare `created_at`). The subscription events `renewed` and `past_due` stay out of this check: they neither use it nor move it.

AppSumo's QA check fails a listing that accepts a bad signature or a request dated 10 minutes ago. _(See [Webhook security](/webhook/webhook__security.html))_.

## [#](#processing-the-webhook-request) Processing the webhook request

After validating the request, you will need to process the data that is sent to you. The request sent will allow onboarding of new users or deactivating existing ones. What you decide to do with this information is up to you. However, we suggest that you update the status of the license in your system as well, for auditing purposes. For example, if you receive a `deactivate` event, set the license status for your user's account to `deactivated`.

**Important note regarding add-ons**: In the webhook examples below, you’ll see both a standard (non-add-on) example and an add-on-specific example. Add-on webhooks are sent for the following events:

```
purchase, activate, upgrade, downgrade, and deactivate
```

.

Additionally, the **`migrate` event** is sent for both `upgrade` and `downgrade` events specifically related to deal add-ons. (See [Migrate Events](#migrate-events-deal-add-ons-specific) for detailed information.)

You can identify an add-on webhook by the presence of the `parent_license_key`. This field links the add-on’s `license_key` to the `license_key` of its parent deal and is the key indicator that the webhook is for an add-on.

Looking for a list of webhook definitions? Check out [Webhook Object](#webhook-object) located at the bottom of this page.

### [#](#which-plan-did-the-customer-buy) Which plan did the customer buy?

Use `partner_plan_name` to tell your plans apart. It is the name of the plan the customer bought, for example `"Pro Plan"`, and it is sent for every license whose plan has a name, not only for add-ons.

Do not rely on the `tier` number alone: after a deal is updated, the same tier number can mean a different plan.

*   **You agree the names with AppSumo**, one for each plan. Ask for a different name for each plan, and check that every plan has one before you go live.
*   **The name is saved on the license at purchase.** If a plan is renamed later, licenses already sold keep the old name in their webhooks and in the [Licensing API](/api/api__license.html#license-object). Keep the old names in your code, next to the new ones.
*   **An upgrade or downgrade to another plan creates a new license**, with the name of the new plan. The `deactivate` for the old license carries the old plan's name.
*   **The field is left out when the plan had no name at purchase.** Naming the plan later does not add it to licenses already sold. Nothing else in the webhook reliably names the plan, and `tier` can mean a different plan after a deal update. Ask AppSumo to name the plan before you sell it. [Test webhooks](#test-webhook-events) never include it.
*   **A subscription on top of a lifetime license raises the `tier`, but `partner_plan_name` still names the lifetime plan.** It starts with an `upgrade` whose `prev_license_key` equals its `license_key`. While it lasts, use `tier` for what the customer gets.
*   **A subscription with no lifetime license underneath carries its own plan's name.** It starts with a `purchase`. Use `partner_plan_name`, as for any other license (see [Subscription events](#subscription-events)).

### [#](#purchase-events) Purchase events

After a license is purchased, the `purchase` data will be sent to your webhook. You can use the `license_key` to set up a placeholder account for the user (so it will be ready when they `activate` and access your product.)

The following 4 examples demonstrate `purchase` events for deals without add-ons, deals with associated add-ons, and standalone add-on purchases.

1.  `Purchase` event of a parent deal with no associated deal add-ons.
2.  `Purchase` event with 2 associated deal add-ons.
3.  **Post** `purchase` event of a standalone add-on where the parent deal has yet to be activated.
4.  **Post** `purchase` event of a standalone add-on where the parent deal has been previously activated. This scenario triggers both a `purchase` event and an `activate` event for the add-on. The activation occurs automatically since the parent deal was previously activated.

**Example #1: `purchase` event of a deal with no associated deal add-ons**:

```json
{
  "license_key": "3794577c-3dbc-11ec-9bbc-0242ac130002",
  "event": "purchase",
  "event_timestamp": 1318781876406,
  "created_at": 1318781876400,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Purchased" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
```

**Example #2: `purchase` event with 2 associated deal add-ons**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.

```json
{
  "license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa",
  "event": "purchase",
  "event_timestamp": 1754671919169,
  "created_at": 1754671919158,
  "license_status": "inactive",
  "tier": 2,
  "extra": { "reason": "Purchased" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}
{
  "license_key": "9204570c-7832-47e2-8708-efb67d702995",
  "event": "purchase",
  "event_timestamp": 1754671919197,
  "created_at": 1754671919194,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Purchased" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 10,
  "parent_license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa"
}
{
  "license_key": "1a5eb69f-4fb3-4734-ba69-e6e9fdd7da1b",
  "event": "purchase",
  "event_timestamp": 1754671919221,
  "created_at": 1754671919219,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Purchased" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa"
}
```

**Example #3: Post `purchase` event of a standalone add-on where the parent deal has yet to be activated**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.

```json
{
  "license_key": "cbc72957-f6cf-4d0c-ab5b-48f48930f8b5",
  "event": "purchase",
  "event_timestamp": 1754671919221,
  "created_at": 1754671919219,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Purchased" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "826315d7-1bfc-43d9-a3b4-ef80c47352b6"
}
```

**Example #4: Post `purchase` event of a standalone add-on where the parent deal has been previously activated**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.

```json
{
  "license_key": "b0c3ceec-d4dd-4ca6-a074-744e08733729",
  "event": "purchase",
  "event_timestamp": 1754671919221,
  "created_at": 1754671919219,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Purchased" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "826315d7-1bfc-43d9-a3b4-ef80c47352b6"
}
{
  "license_key": "b0c3ceec-d4dd-4ca6-a074-744e08733729",
  "event": "activate",
  "event_timestamp": 1754671919221,
  "created_at": 1754671919219,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Post-purchase add-on for active parent deal" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "826315d7-1bfc-43d9-a3b4-ef80c47352b6"
}
```

### [#](#activate-events) Activate events

After a license is activated, the `activate` data will be sent to your webhook.

**Example (no deal add-ons)**:

```json
{
  "license_key": "3794577c-3dbc-11ec-9bbc-0242ac130002",
  "event": "activate",
  "event_timestamp": 1318781876406,
  "created_at": 1318781876400,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Activated by user" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
```

Notice that the `event` is `activate` but the license status is `inactive`. The reason for this is because AppSumo needs a successful (`200`) response from your application to `activate` it on AppSumo. Once activated, the user will be able to access it via AppSumo.

**Example: `activate` event with 2 associated deal add-ons**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.

```json
{
  "license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa",
  "event": "activate",
  "event_timestamp": 1754671943761,
  "created_at": 1754671943750,
  "license_status": "inactive",
  "tier": 2,
  "extra": { "reason": "Activated by user" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}
{
  "license_key": "9204570c-7832-47e2-8708-efb67d702995",
  "event": "activate",
  "event_timestamp": 1754671943783,
  "created_at": 1754671943781,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Parent deal activated" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 10,
  "parent_license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa"
}
{
  "license_key": "c01f7931-9c74-4a45-bca8-3f82e32579e5",
  "event": "activate",
  "event_timestamp": 1754671943783,
  "created_at": 1754671943781,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Parent deal activated" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 10,
  "parent_license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa"
}
```

**Note: It is the responsibility of the AppSumo Partner to activate the user in their application as well.**

### [#](#upgrade-events) Upgrade events

An `upgrade` event is sent when customer enhances the license tier of a product.

**Example: `upgrade` from tier 1 to tier 2 (no deal add-ons)**:

```json
{
  "license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "prev_license_key": "3794577c-3dbc-11ec-9bbc-0242ac130002",
  "event": "upgrade",
  "event_timestamp": 1671586387628,
  "created_at": 1671586387624,
  "license_status": "inactive",
  "tier": 2,
  "extra": { "reason": "Upgraded by customer" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}
```

Each time a license is upgraded, it generates a new and unique `license_key` UUID. This key will be the customer's current **activated** license key for your product. The license status will be `inactive` and you need to `activate` it on your side. Once you reply with a [successful](#sending-a-successful-response) response AppSumo is going to `activate` it in our side.

The purpose of the new UUID is to provide a better license history and traceability.

**Exception: subscriptions.** When a customer subscribes on top of a license, the `upgrade` keeps the same key: `prev_license_key` equals `license_key`, no `deactivate` follows, and the license stays as it was (usually `active`). See [Subscription events](#subscription-events).

**Two kinds of tier change.** Compare `prev_license_key` with `license_key` to tell them apart:

Lifetime tier change

A subscription on top of a lifetime license starts or ends

Event

`upgrade` or `downgrade`

`upgrade` when it starts, `downgrade` when it ends

`license_key`

A new key

The same key as before

`prev_license_key`

The old key

Equals `license_key`

`license_status`

`inactive` until you answer

Unchanged (usually `active`)

`deactivate` for the old key

Yes, after you accept the `upgrade` / `downgrade`

No

`subscription` object

Only while a subscription on the license grants its tier

Yes

What to do

Find the account by `prev_license_key`, save the new key, `tier` and `partner_plan_name`, and turn the old key off

Find the account by `license_key` and apply `tier`. Do not turn off any key

If you turn off the key named in `prev_license_key` on every `upgrade` or `downgrade`, a subscription's tier change turns off the customer's only key.

A subscription with no lifetime license underneath sends no `upgrade` or `downgrade`: it starts with a `purchase` (then an `activate`) and ends with a `deactivate`, as for any license.

The `prev_license_key` and `tier` properties will allow you to apply the new tier to a customer. A very brief example would be to:

*   Find the customer by their `license_key`
*   Either:
    *   Remove old license key entry and create a new one
    *   Replace the license key with the new license key and update the tier.

After you answer a lifetime `upgrade` (a new `license_key`) with a [successful response](#sending-a-successful-response), AppSumo sends a `deactivate` event for the previous license. It never arrives before the `upgrade` is accepted. Its `license_key` is the upgrade's `prev_license_key`, and it has no `prev_license_key` of its own. A subscription `upgrade` (same key) sends no `deactivate`:

```json
{
  "license_key": "3794577c-3dbc-11ec-9bbc-0242ac130002",
  "event": "deactivate",
  "event_timestamp": 1671586388077,
  "created_at": 1671586388072,
  "license_status": "deactivated",
  "tier": 1,
  "extra": { "reason": "Upgraded by customer" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
```

**Example: `upgrade` event with 2 associated deal add-ons**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.
*   For add-ons, the `migrate` event serves as a notification to the partner. It indicates that data should be transferred to the newly issued `license_key`.
    *   Check out [Migrate events](#migrate-events-deal-add-ons-specific) for detailed information.

```json
{
  "license_key": "5be40bfd-1f04-44e9-ab4f-cc0e8848415c",
  "prev_license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb",
  "event": "upgrade",
  "event_timestamp": 1754671653171,
  "created_at": 1754671653169,
  "license_status": "inactive",
  "tier": 2,
  "extra": { "reason": "Upgraded by customer" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}
{
  "license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb",
  "event": "deactivate",
  "event_timestamp": 1754671653184,
  "created_at": 1754671653182,
  "license_status": "deactivated",
  "tier": 1,
  "extra": { "reason": "Upgraded by customer" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
{
  "license_key": "6e3d9ed5-96f8-47e9-9e37-cce4fcbd2fea",
  "event": "migrate",
  "event_timestamp": 1754671653193,
  "created_at": 1754671653192,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Parent deal upgrade" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 5,
  "parent_license_key": "5be40bfd-1f04-44e9-ab4f-cc0e8848415c"
}
{
  "license_key": "c01f7931-9c74-4a45-bca8-3f82e32579e5",
  "event": "migrate",
  "event_timestamp": 1754671653200,
  "created_at": 1754671653198,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Parent deal upgrade" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "5be40bfd-1f04-44e9-ab4f-cc0e8848415c"
}
```

### [#](#downgrade-events) Downgrade events

A `downgrade` event is sent when customer reduces the license tier. An example would be downgrading tier 2 to tier 1.

**Example (no deal add-ons)**:

```json
{
  "license_key": "c8e57fa3-ea5b-4c39-a2bf-74f7f51d01b0",
  "prev_license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "event": "downgrade",
  "event_timestamp": 1671586699435,
  "created_at": 1671586699431,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Downgraded by customer" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
```

Similarly to **upgrade** events, each license's **downgrade** event generates a new and unique inactive `license_key` UUID. Even if a product is **upgraded** to tier 2, then **downgraded** to tier 1 and finally **upgraded** back again to tier 2, AppSumo will send the new `license_key` for each upgrade and downgrade. The exception is the `downgrade` sent when a subscription ends: it keeps the same key, no `deactivate` follows, and the license status stays as it was (see [Subscription events](#subscription-events)).

After you answer a lifetime `downgrade` (a new `license_key`) with a [successful response](#sending-a-successful-response), AppSumo sends a `deactivate` event for the previous license, the same way as for an `upgrade`. The `downgrade` that ends a subscription (same key) sends no `deactivate`. Its `license_key` is the downgrade's `prev_license_key` and its `license_status` is `deactivated`:

```json
{
  "license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "event": "deactivate",
  "event_timestamp": 1671586699927,
  "created_at": 1671586699922,
  "license_status": "deactivated",
  "tier": 2,
  "extra": { "reason": "Downgraded by customer" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}
```

**Example: `downgrade` event with 2 associated deal add-ons**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.
*   For add-ons, the `migrate` event serves as a notification to the partner. It indicates that data should be transferred to the newly issued `license_key`.
    *   Check out [Migrate events](#migrate-events-deal-add-ons-specific) for detailed information.

```json
{
  "license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb",
  "prev_license_key": "8f8e107a-5438-4f47-9ec0-d1bce6c88dbd",
  "event": "downgrade",
  "event_timestamp": 1754671031718,
  "created_at": 1754671031716,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Downgraded by customer" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}

{
  "license_key": "8f8e107a-5438-4f47-9ec0-d1bce6c88dbd",
  "event": "deactivate",
  "event_timestamp": 1754671031736,
  "created_at": 1754671031734,
  "license_status": "deactivated",
  "tier": 2,
  "extra": { "reason": "Downgraded by customer" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}

{
  "license_key": "6e3d9ed5-96f8-47e9-9e37-cce4fcbd2fea",
  "event": "migrate",
  "event_timestamp": 1754671031747,
  "created_at": 1754671031744,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Parent deal downgrade" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 5,
  "parent_license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb"
}

{
  "license_key": "c01f7931-9c74-4a45-bca8-3f82e32579e5",
  "event": "migrate",
  "event_timestamp": 1754671031753,
  "created_at": 1754671031751,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Parent deal downgrade" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb"
}
```

### [#](#deactivate-events) Deactivate events

After a license is deactivated, the `deactivate` data will be sent to your webhook. A separate, unrelated `deactivate` event will be triggered by a user requesting a refund or intervention by AppSumo staff.

**Example**:

```json
{
  "license_key": "c8e57fa3-ea5b-4c39-a2bf-74f7f51d01b0",
  "event": "deactivate",
  "event_timestamp": 1671586699927,
  "created_at": 1671586699922,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Refunded by customer" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
```

Notice that the `event` is `deactivate` but the `license_status` is `active`. The reason for this is because AppSumo needs a successful (`200`) response from your application to `deactivate` it on AppSumo. Once deactivated, the user will no longer be able to access it via AppSumo.

`license_status` is the license's status on AppSumo when the webhook is sent:

*   A refund, a cancellation or a deactivation by AppSumo staff sends `active` for a license that was activated, and `inactive` for a license that was never activated.
*   The `deactivate` for the previous license after an `upgrade` or `downgrade` sends `deactivated`.

In every case, remove access for that `license_key`.

**Note: It is the responsibility of the AppSumo Partner to deactivate the user in their application as well.**

**Example: `deactivate` event with 2 associated deal add-ons**:

*   To identify an add-on-specific webhook request, look for the `parent_license_key` object, which serves as the key identifier.
*   Upon a customer initiating a refund, the `deactivate` event is triggered for the parent license. This action automatically deactivates both the parent license and all associated add-ons.

```json
{
  "license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa",
  "event": "deactivate",
  "event_timestamp": 1754671973183,
  "created_at": 1754671973166,
  "license_status": "active",
  "tier": 2,
  "extra": { "reason": "Refunded by customer" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}

{
  "license_key": "9204570c-7832-47e2-8708-efb67d702995",
  "event": "deactivate",
  "event_timestamp": 1754671975099,
  "created_at": 1754671975096,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Refunded by customer" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 10,
  "parent_license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa"
}

{
  "license_key": "1a5eb69f-4fb3-4734-ba69-e6e9fdd7da1b",
  "event": "deactivate",
  "event_timestamp": 1754671976902,
  "created_at": 1754671976879,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Refunded by customer" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "9869ba65-cf39-405e-98db-6e2ca29f94fa"
}
```

### [#](#migrate-events-deal-add-ons-specific) Migrate events (deal add-ons specific)

A `migrate` event is sent during both `upgrade` and `downgrade` events specifically related to **deal add-ons**. This event serves as a ledger record, assuming the association with the newly upgraded or downgraded parent deal has already been established through the `upgrade/downgrade` webhook.

**Example**:

```json
{
  "license_key": "9ac1dd89-d8ac-4a26-9bfd-856e9b79c3f4",
  "event": "migrate",
  "event_timestamp": 1754434889229,
  "created_at": 1754434889226,
  "license_status": "inactive",
  "tier": 1,
  "extra": { "reason": "Parent deal upgrade" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 15,
  "parent_license_key": "cba05276-0c32-493b-856e-7836b71df387"
}
```

**Example: parent license `upgrade` webhook with associated `migrate` event webhooks for deal add-ons**:  

Notes:

*   This establishes the link between the new parent deal's license key and the existing add-on.
*   Notice how the `parent_license_key` in the above example matches the new `license_key` of the upgraded parent.

```json
{
  "license_key": "5be40bfd-1f04-44e9-ab4f-cc0e8848415c",
  "prev_license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb",
  "event": "upgrade",
  "event_timestamp": 1754671653171,
  "created_at": 1754671653169,
  "license_status": "inactive",
  "tier": 2,
  "extra": { "reason": "Upgraded by customer" },
  "partner_plan_name": "Pro Plan",
  "unit_quantity": 1
}
{
  "license_key": "10281aa4-d79e-469a-ade2-0a0601b76ebb",
  "event": "deactivate",
  "event_timestamp": 1754671653184,
  "created_at": 1754671653182,
  "license_status": "deactivated",
  "tier": 1,
  "extra": { "reason": "Upgraded by customer" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1
}
{
  "license_key": "6e3d9ed5-96f8-47e9-9e37-cce4fcbd2fea",
  "event": "migrate",
  "event_timestamp": 1754671653193,
  "created_at": 1754671653192,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Parent deal upgrade" },
  "partner_plan_name": "addon_partner_name_here_add_seats",
  "unit_quantity": 5,
  "parent_license_key": "5be40bfd-1f04-44e9-ab4f-cc0e8848415c"
}
{
  "license_key": "c01f7931-9c74-4a45-bca8-3f82e32579e5",
  "event": "migrate",
  "event_timestamp": 1754671653200,
  "created_at": 1754671653198,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Parent deal upgrade" },
  "partner_plan_name": "addon_partner_name_here_white_labeling",
  "unit_quantity": 1,
  "parent_license_key": "5be40bfd-1f04-44e9-ab4f-cc0e8848415c"
}
```

### [#](#subscription-events) Subscription events

A customer can add a monthly or yearly subscription on top of a license. Starting, renewing and ending the subscription keep the same `license_key`. The one exception: a subscription with no lifetime license underneath that has ended and is then paid for again starts over with a `purchase` on a new `license_key`, since its first one was deactivated.

*   **Tier changes use the events above.** Subscribing sends an `upgrade`, and ending the subscription sends a `downgrade`, with `prev_license_key` equal to `license_key`. When the customer has no lifetime license under the subscription, it starts with a `purchase` and ends with a `deactivate`. Apply `tier` as usual.
*   **`renewed` and `past_due` are information only.** They never change the tier. Use them for things like monthly credits or a "payment failed" banner. Do not remove access on `past_due`: if the payment is not recovered, you get a `downgrade` or `deactivate`.
*   **Subscription webhooks carry a `subscription` object** (see [below](#subscription-object)): the `upgrade` / `downgrade` / `purchase` / `deactivate` a subscription starts or ends, every `renewed` and `past_due`, and any other webhook while the subscription grants the license's tier. A license with no subscription gets no `subscription` key, so lifetime licenses are unchanged. If the customer's lifetime license is upgraded to or past the subscription's tier, the subscription grants nothing more: its block is left out and its `renewed` / `past_due` are not sent.

**What to do with each subscription webhook**:

Event

`subscription.status`

Changes the tier?

What to do

`upgrade` (same key)

`active`

Yes

Apply `tier`. The customer subscribed on top of their license.

`purchase`

`active`

Yes

A new license, as for any purchase. The customer subscribed with no license underneath.

`renewed`

`active`

No

The customer paid for a new period: a month or a year, per `subscription.interval`. Grant the period's allowance once per `current_period_end`. A `year` subscription renews once a year, so schedule any monthly credits for it yourself while it is active. `subscription.interval` can differ from the last webhook's: the customer switched between monthly and yearly (see below).

`past_due`

`past_due`

No

The renewal payment failed. Keep access; you can show a "payment failed" notice.

`downgrade` (same key)

`canceled`

Yes

The subscription ended. Apply `tier`: the license falls back to its lifetime tier.

`deactivate`

`canceled`

Yes

The subscription ended and there is no license underneath. Remove access.

**Switching between monthly and yearly.** A customer can switch their subscription to the other billing interval of the same tier. There is no separate event for it: the `tier` and the `license_key` stay the same, so access does not change. The switch shows up in `subscription.interval` on the next `renewed` (or `past_due`):

*   Monthly to yearly applies at once: the customer pays for a year from that moment, and you get a `renewed` with `interval` `year` and a `current_period_end` a year away. Grant that period's allowance as for any `renewed`.
*   Yearly to monthly applies at the end of the paid year: until then nothing is sent, and the first monthly renewal arrives as a `renewed` with `interval` `month` (or a `past_due` with `interval` `month`, if that payment fails).

When a subscription ends, you get the `downgrade` or `deactivate` at that moment, not before. It can end:

*   at the end of the paid period, when the customer cancels while their payments are up to date;
*   at once, when the customer cancels while a renewal payment has failed, or when AppSumo cancels or refunds it;
*   when a failed payment is not recovered within the grace period after `past_due`.

Remove or reduce access on the `downgrade` or `deactivate` itself, never on `current_period_end`.

In the examples below, `partner_plan_name` stays `"Basic Plan"`, the customer's lifetime plan, while the subscription raises the `tier` to 2. A subscription with no lifetime license underneath carries the name of the subscription's own plan.

**Example: `upgrade` when the customer subscribes on top of a tier 1 license**:

```json
{
  "license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "prev_license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "event": "upgrade",
  "event_timestamp": 1761912000000,
  "created_at": 1761912000000,
  "license_status": "active",
  "tier": 2,
  "extra": { "reason": "Subscribed" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1,
  "subscription": {
    "status": "active",
    "interval": "month",
    "current_period_end": 1764504000000
  }
}
```

**Example: `renewed`**:

```json
{
  "license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "event": "renewed",
  "event_timestamp": 1764504000000,
  "created_at": 1764504000000,
  "license_status": "active",
  "tier": 2,
  "extra": { "reason": "Subscription renewed" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1,
  "subscription": {
    "status": "active",
    "interval": "month",
    "current_period_end": 1767182400000
  }
}
```

**Example: `downgrade` when a canceled subscription reaches the end of its paid period**:

```json
{
  "license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "prev_license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "event": "downgrade",
  "event_timestamp": 1767182400000,
  "created_at": 1767182400000,
  "license_status": "active",
  "tier": 1,
  "extra": { "reason": "Subscription ended" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1,
  "subscription": {
    "status": "canceled",
    "interval": "month",
    "current_period_end": 1767182400000
  }
}
```

**Example: `past_due`** (a different customer, whose renewal payment failed):

```json
{
  "license_key": "c86ad3d7-3942-4d11-8814-b0bd81971691",
  "event": "past_due",
  "event_timestamp": 1767182400000,
  "created_at": 1767182400000,
  "license_status": "active",
  "tier": 2,
  "extra": { "reason": "Subscription renewal failed" },
  "partner_plan_name": "Basic Plan",
  "unit_quantity": 1,
  "subscription": {
    "status": "past_due",
    "interval": "month",
    "current_period_end": 1769860800000
  }
}
```

A webhook can arrive more than once (a retry after a timeout), and a retry can arrive after a newer event. So:

*   Credit a `renewed` once per license and `subscription.current_period_end`: that is the period it paid for. A tier change can give the license a new `license_key` (the `upgrade` names the old one in `prev_license_key`), and a renewal that failed before it is sent again on the new key. So treat the old and new keys as one license when you dedupe.
*   For a license's current `tier`, trust the webhook other than `renewed` / `past_due` with the latest `created_at` for that `license_key` (it stays the same when a webhook is retried; `event_timestamp` does not). `renewed` and `past_due` never change the `tier` and must not move this check, or a retried `upgrade` that arrives after a `renewed` is skipped. A retried `upgrade` can also arrive after a newer `downgrade`.
*   Keep the subscription's current status apart: trust the webhook carrying a `subscription` object with the latest `created_at`. Do not order by `current_period_end`: a failed payment moves it too. If the customer's lifetime license reaches the subscription's tier, the subscription grants nothing more: later webhooks and [`GET /v2/licenses/:license_key`](/api/api__license.html) both leave the object out, and a stored status stops being updated. Do not act on a stored status for that license: its access comes from the lifetime `tier` alone.
*   Two webhooks for one `license_key` can share a `created_at`. For the `tier`, break the tie by the event's rank _(See [Apply events in order, and only once](/webhook/webhook__security.html#apply-events-in-order-and-only-once))_; `renewed` and `past_due` never change it. For the subscription's status, two webhooks with the same `created_at` and different `subscription.status` values (for example a `renewed` and a `past_due`, or a `past_due` and the `downgrade` that ends the subscription) cannot be ordered from the payload, and the order they arrive in is not reliable: read the license's current `subscription` from [`GET /v2/licenses/:license_key`](/api/api__license.html) instead of choosing either.

### [#](#test-webhook-events) Test webhook events

Test events are initiated when trying to save a webhook via the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/). Notice that the `test` is `true`. Test events are signed the same way as live events, with the same private key: verify the signature first, as for any webhook. Do not change real accounts for a test event, but you **must still send a successful (`200`) response**.

Test values can differ from live ones. For example, the test `deactivate` that follows a test `upgrade` or `downgrade` has `license_status` `inactive`, where a live one has `deactivated`, and test events have no `partner_plan_name` or `unit_quantity`. Act on `event`, not on `license_status`.

When your listing can sell subscriptions, the Partner Portal also sends these test events. They are optional: your listing can go live without them, but test them before you sell a subscription.

*   `renewed` and `past_due`, each with a `subscription` object.
*   A subscription `upgrade` and `downgrade`: an `upgrade` or `downgrade` whose `prev_license_key` equals its `license_key`, with a `subscription` object. They are not followed by a `deactivate`. These two are sent only for listings with more than one tier.

Answer each one as you would the real event, with `event` set to the event you received (`upgrade` or `downgrade` for the subscription tier changes).

**Example**:

```json
{
  "license_key": "00000000-aaaa-1111-bbbb-abcdef012345",
  "event": "purchase",
  "license_status": "active",
  "event_timestamp": 1318781876406,
  "created_at": 1318781876400,
  "tier": 1,
  "test": true,
  "extra": {
    "reason": "Purchased by customer"
  }
}
```

## [#](#sending-a-successful-response) Sending a successful response

In order to ensure that the webhook was successfully received, AppSumo needs a confirmation response. AppSumo waits up to 30 seconds; aim to answer within 10. Answer with an HTTP `2xx` status and a JSON body that contains `"success": true`. Echoing the `event` back is optional; AppSumo does not check it. Answer only after the change is saved.

**Example**:

##### Python

```
import json

from django.views.generic import View
from django.http import JsonResponse
from rest_framework.status import HTTP_200_OK


# Use your urls.py to use this view
class MyAppSumoWebhook(View):
  def post(self, request, *args, **kwargs):

    body_unicode = request.body.decode('utf-8')
    body = json.loads(body_unicode)

    license_key = body.get('license_key')
    event = body.get('event')
    license_status = body.get('license_status')
    created_at = body.get('created_at')
    event_timestamp = body.get('event_timestamp')
    test = body.get('test')

    # TODO -- Process license_key, license_status, and event for your user
    # If test is true, do not process

    return JsonResponse({
         "success": True,
         "event": event,
         "message": "Your OPTIONAL message"
    }, status=HTTP_200_OK)
```

##### Node.js

```
const express = require('express')
const bodyParser = require('body-parser');

const app = express();
const port = 3000;

// Configuring body parser middleware
app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());

app.post('/your-appsumo-webhook-url', (req, res) => {
  const {
    created_at,
    event_timestamp,
    event,
    license_key,
    license_status,
    test,
  } = req.body;

  // Verify the signature first (see Webhook Security). If test is true,
  // do not change real accounts, but still answer success.

  // TODO -- Process license_key, license_status, and event for your user
  // If test is true, do not process

  res.json({
    event,
    success: true,
    message: 'Your OPTIONAL message',
  });
});

app.listen(port, () => console.log(`Listening on port ${port}!`));
```

##### Go

```
package main

import (
	"encoding/json"
	"io"
	"log"
	"net/http"
)

type webhookRequest struct {
	LicenseKey     string `json:"license_key"`
	LicenseStatus  string `json:"license_status"`
	EventTimestamp int    `json:"event_timestamp"`
	CreatedAt      int    `json:"created_at"`
	Event          string `json:"event"`
	Test           bool   `json:"test"`
}

type myWebhookResponse struct {
	Success bool   `json:"success"`
	Event   string `json:"event"`
  Message   string `json:"message"`
}

func myAppSumoWebhook(w http.ResponseWriter, r *http.Request) {
	var request webhookRequest

	body, _ := io.ReadAll(r.Body)
	json.Unmarshal(body, &request)

	// TODO -- Process license_key, license_status for your user
  // If request.Test is true, do not process

	// Send the response
	res := myWebhookResponse{
		Success: true,
		Event:   request.Event,
    Message: "Your OPTIONAL message",
	}

	json.NewEncoder(w).Encode(res)
}

func handleRequests() {
	http.HandleFunc("/my-appsumo-webhook-url", myAppSumoWebhook)
	log.Fatal(http.ListenAndServe(":5000", nil))
}

func main() {
	handleRequests()
}
```

##### PHP

```
<?php
  class MyControllers
  {
    # Have your router use this controller
    function myWebhookController()
    {
      $json = file_get_contents('php://input');
      $data = json_decode($json, true);

      $event = $data['event'];
      $license_key = $data['license_key'];
      $license_status = $data['license_status'];
      $event_timestamp = $data['event_timestamp'];
      $created_at = $data['created_at'];
      $test = $data['test'] ?? false; // only test webhooks include it

      # TODO -- Process license_key, license_status, and event for your user
      # If $test is true, do not process

      $message = 'Your OPTIONAL message';
      $response = array('success' => true, 'event' => $event, 'message' => $message);

      header('Content-Type: application/json');
      echo json_encode($response);
      exit();
    }
  }
?>
```

## [#](#retries) Retries

AppSumo retries a delivery that fails, up to 5 times after the first send. Retries run about every 5 minutes, so all 5 retries take about 25 minutes. A delivery fails when:

*   your server does not answer within 30 seconds, or the connection fails,
*   your server answers with any `4xx` or `5xx` status, or
*   the body is not JSON that contains `"success": true`.

During a planned key rotation, while your previous key still works, a webhook refused with `400`, `401` or `403` is also sent again at once with your previous key; that extra send is not one of the 5 retries.

`migrate` events are not retried automatically. If a `migrate` delivery fails, contact your Launch Operations Associate.

The same event can arrive more than once. Make every handler safe to repeat, and recognize a repeat by `license_key` + `event` + `created_at` _(See [Apply events in order, and only once](/webhook/webhook__security.html#apply-events-in-order-and-only-once))_.

## [#](#webhook-object) Webhook Object

#### [#](#attributes) Attributes:

**license\_key** `string` - UUID  
The Product's license key the webhook belongs to. This is a UUID string based on [RFC 4122 (opens new window)](https://www.rfc-editor.org/rfc/rfc4122)

**prev\_license\_key** `string`  
The previous Product's license key. This field is sent only for `upgrade` or `downgrade` webhook. It equals `license_key` when a subscription on top of a lifetime license starts or ends: the key does not change and no `deactivate` follows (see [Two kinds of tier change](#upgrade-events)). A subscription with no lifetime license underneath starts with a `purchase` and ends with a `deactivate` instead.

**event** `string`  
The event is the customer action for the Product's license key, it's one of `purchase`, `activate`, `deactivate`, `upgrade`, `downgrade`, `migrate` (`migrate` is sent for deal add-ons only), `renewed`, `past_due` (subscriptions only; see [Subscription events](#subscription-events)).

**event\_timestamp** `integer` - timestamp  
Time, in milliseconds, at which the webhook was sent. It changes when retrying to deliver the webhook, so do not use it to put events in order.

**created\_at** `integer` - timestamp  
Time, in milliseconds, at which AppSumo created this event. It does not change on retrying. Use it to apply events in order _(See [Apply events in order, and only once](/webhook/webhook__security.html#apply-events-in-order-and-only-once))_.

**license\_status** `string`  
The status of the license on AppSumo's side when the webhook is sent: `inactive`, `active` or `deactivated` _(See [Deactivate events](#deactivate-events))_.

**tier** `integer`  
The tier applied for the Product license key. After a deal is updated, the same number can mean a different plan, so use `partner_plan_name` to tell your plans apart.

**partner\_plan\_name** `string`  
The name of the plan the customer bought, for example `Pro Plan`, or `add_on_user_seats` for a deal add-on. You agree it with AppSumo for each plan. It is saved on the license at purchase, so renaming a plan later does not change licenses already sold. It is left out when the plan has no name. _(See [Which plan did the customer buy?](#which-plan-did-the-customer-buy))_

**unit\_quantity** `integer`  
The number of units purchased. It is `1` for a normal plan. A deal add-on can have more, for example `15` for 15 add-on seats. It is left out when no quantity is set.

**test** `boolean`  
Present only on test webhooks, always `true`. Live webhooks do not include this field.

**extra** `extra`  
Metadata information.

**subscription** `subscription`  
The license's subscription. It is sent with every subscription event and with any other event while the subscription grants the license's tier. It is left out for a license with no subscription, and once the license's own tier reaches the subscription's.

#### [#](#deal-add-on-specific-attributes) Deal add-on specific attributes:

**parent\_license\_key** `string` - UUID  
The license key of the main (parent) deal this add-on belongs to. This key links the add-on’s license to its parent’s license. The add-on will also have its own separate `license_key`.

### [#](#subscription-object) Subscription Object

#### [#](#attributes-2) Attributes

**status** `string`  
One of `active`, `past_due` (the renewal payment failed; the tier still applies), or `canceled` (the subscription ended).

**interval** `string`  
The billing interval: `month` or `year`. It changes when the customer switches between monthly and yearly; the tier does not.

**current\_period\_end** `integer` - timestamp  
When the subscription's current period ends, in milliseconds. A failed renewal can move it forward too, so it does not mean the period is paid.

### [#](#extra-object) Extra Object

#### [#](#attributes-3) Attributes

**reason** `string`  
Human-readable text for support and logs, for example `Upgraded by customer`. It is free text, not a fixed set of values, and it can change or be missing. Do not use it to decide what to do with a webhook.

← [Getting started](/webhook/webhook__getting_started.html) [Webhook Security](/webhook/webhook__security.html) →
