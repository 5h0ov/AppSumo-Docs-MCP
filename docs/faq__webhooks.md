# Webhooks FAQ | AppSumo Licensing API (v2)

# [#](#webhooks-faq) Webhooks FAQ

## [#](#how-to-identify-a-user-s-tier) How to Identify a User's `Tier`

**What's Happening**:

If you're unsure which plan a customer bought, here's a breakdown below.

*   Use `partner_plan_name` to tell your plans apart. It is the plan's name, agreed with AppSumo, and it is saved on the license at purchase.
*   Do not rely on the `tier` number alone. After a deal is updated, the same number can mean a different plan.
*   If `partner_plan_name` is missing from a real webhook, the plan had no name when the license was bought. Naming the plan later does not add it to licenses already sold, so ask AppSumo to name every plan before you sell it: `tier` alone can mean a different plan after a deal update.
*   Test webhooks never include `partner_plan_name`, even when the plan has a name. Nothing needs fixing there.
*   A subscription on top of a lifetime license raises the `tier`, but the name stays the lifetime plan's: use `tier` for what the customer gets while it lasts. A subscription with no lifetime license underneath carries its own plan's name: use the name.

For example, a product with 3 plans sends one of these pairs in its webhooks (other fields not shown):

```
{
  "tier": 1,
  "partner_plan_name": "Basic Plan"
}
```

```
{
  "tier": 2,
  "partner_plan_name": "Pro Plan"
}
```

```
{
  "tier": 3,
  "partner_plan_name": "Agency Plan"
}
```

For detailed information, see [Which plan did the customer buy?](/webhook/webhook__connect.html#which-plan-did-the-customer-buy) and [Webhook Object](/webhook/webhook__connect.html#webhook-object).

## [#](#appsumo-event-sequence-customer-journey-overview) AppSumo Event Sequence: Customer Journey Overview

**What's Happening**:

If you're uncertain about the **flow** from the customer’s perspective, here’s a step-by-step breakdown:

**1\. `Purchase` **Event Webhook****

*   Triggered after a user successfully buys a license for your product.
*   See [Purchase events](/webhook/webhook__connect.html#purchase-events)

**2\. `Activate` **Event Webhook****

*   Sent when the user attempts to `activate` their license, starting the OAuth process.
*   See [Activate events](/webhook/webhook__connect.html#activate-events)

**3\. **OAuth Flow****

*   AppSumo initiates the OAuth steps to send the user to your OAuth `redirect_uri` including:
    *   Extracting the `code`
    *   Fetching a temporoary `access_token`
    *   Fetching the users license
*   See [Connecting to AppSumo (OAuth)](/licensing/licensing__connect.html#connecting-to-appsumo-oauth)

**4\. **User Lands on Your** `redirect_uri`**

*   Your server reads the license and signs the user in to the account that holds it, or creates that account. With [Sign in with AppSumo](/sign-in/sign-in__redeem.html) the user arrives already signed in, and your app gets their verified email from AppSumo.
*   See [Best practice example (`redirect_uri`)](/licensing/licensing__getting_started.html#best-practice-example)

**5\. `Upgrade` **Event Webhook****

*   Now that the user is successfully using your tool, they've decided to upgrade their license, unlocking additional features and higher limits.
*   See [Upgrade events](/webhook/webhook__connect.html#upgrade-events)
    *   If implementing deal add-ons, also see [Migrate events](/webhook/webhook__connect.html#migrate-events-deal-add-ons-specific) for detailed information

**6\. `Downgrade` **Event Webhook****

*   Similar to the above upgrade event, the user has decided to downgrade their license, reducing available features and limits.
*   See [Downgrade events](/webhook/webhook__connect.html#downgrade-events)
    *   If implementing deal add-ons, also see [Migrate events](/webhook/webhook__connect.html#migrate-events-deal-add-ons-specific) for detailed information

**7\. `Deactivate` **Event Webhook (a.k.a. Refund)****

*   Now that the user has requested a refund, their license should be revoked, removing access to all features and limits associated with your tool.
*   See [Deactivate events](/webhook/webhook__connect.html#deactivate-events)

## [#](#subscriptions-customer-journey-overview) Subscriptions: Customer Journey Overview

**What's Happening**:

A customer can buy a monthly or yearly subscription, on top of a license they already have or on its own. Starting, renewing and ending a subscription never change the `license_key`. Here is the sequence:

**1\. `upgrade` (or `purchase`) **Event Webhook****

*   The customer subscribed. With a license underneath, you get an `upgrade` whose `prev_license_key` equals its `license_key`. With no license underneath, you get a `purchase` (and then an `activate`, as for any purchase).
*   Apply the `tier`. The webhook carries a `subscription` object with `status` `active`.

**2\. `renewed` **Event Webhook** (every period)**

*   The customer paid for a new month or year. The tier does not change.
*   Use it for things like credits. Grant the period's allowance once per `subscription.current_period_end`.
*   A `year` subscription renews once a year (`subscription.interval` is `year`). If you give monthly credits, schedule them yourself while the subscription is active: do not wait for a `renewed` each month.
*   The customer can switch between monthly and yearly on the same tier. No separate event is sent: the next `renewed` (or `past_due`) carries the new `subscription.interval` (at once for monthly to yearly, at the end of the paid year for yearly to monthly). The tier does not change.

**3\. `past_due` **Event Webhook** (only if a payment fails)**

*   The renewal payment failed. The tier does not change, so keep access. You can show a "payment failed" notice.
*   If the customer fixes the payment within the grace period, the next webhook is a `renewed`.

**4\. `downgrade` (or `deactivate`) **Event Webhook****

*   The subscription ended. A customer who cancels with payments up to date keeps it until the paid period is over. It ends at once if they cancel while a payment has failed, or if AppSumo cancels or refunds it. It also ends when a failed payment is not recovered within the grace period.
*   With a license underneath, you get a `downgrade` on the same `license_key`: apply the `tier`, which is the license's own tier again. With no license underneath, you get a `deactivate`: remove access.

**5\. Resubscribing after it ended**

*   With a license underneath: a new `upgrade` on the same `license_key`.
*   With no license underneath: a new `purchase` on a new `license_key` (the old one was deactivated).

See [Subscription events](/webhook/webhook__connect.html#subscription-events) for the payloads.

## [#](#how-to-collect-a-user-s-email-address-and-link-it-to-their-license-key) How to Collect a User's Email Address and Link It to Their License Key

**What's Happening**:

If you're uncertain about a users **email address** because you are not seeing it in the webhook request paramters, here’s a step-by-step breakdown:

AppSumo **does not** provide the user's email address through Webhooks. With [Sign in with AppSumo](/sign-in/sign-in__overview.html), your app gets it (with `email_verified`) in the `id_token` when the user redeems, with the `email` scope. With the OAuth flow at `/openid/`, you collect it when the user reaches your OAuth `redirect_uri`. Here's the step-by-step breakdown:

**1\. `Purchase` **Event Webhook****

*   This webhook is triggered when a user purchases your product.

**2\. `Activate` **Event Webhook****

*   A second webhook is sent when the user attempts to activate their license.

**3\. **OAuth Flow****

*   After activation, the OAuth process begins. Once completed, the user is redirected to your OAuth [`redirect_uri`](/licensing/licensing__getting_started.html#best-practice-example). With Sign in with AppSumo, the `id_token` already carries their verified email; otherwise ask for it there.

**4\. **Linking the License****

*   At this stage, you’ll have an active `license_key` that you can associate with the **user’s email address** in your system.

[Webhook](/webhook/webhook__getting_started.html) information is detailed in our documentation. Key the account on the AppSumo `sub` (Sign in with AppSumo) or on the `license_key`, never on the email: an email can change.

## [#](#webhook-events-managed-exclusively-by-appsumo) Webhook Events Managed Exclusively by AppSumo

**1\. What are the guidelines regarding webhook events with AppSumo?**

All webhook events must be be triggered exclusively by AppSumo. Partners are required to **avoid manually** activating, upgrading, downgrading, or deactivating/refunding a license. This protocol ensures seamless integration and communication between your system and AppSumo’s platform.

**2\. Why should partners avoid manual creation or modification of webhook events?**

AppSumo triggers and manages all webhook events to maintain system integrity and ensure proper tracking of transactions. Manual interventions can disrupt the synchronization and potentially cause errors in customer data management.

**3\. What should I do if I receive a request for manual webhook event generation or modification?**

If you encounter any requests regarding manual activation, upgrade, downgrade, or deactivate/refund of a license, please contact our support team.

*   **Select Partners**: You can reach the Support team directly in your designated **\_customer-support Slack channel** for prompt assistance.
*   **Self-listed Partners**: Email them directly at [support@appsumo.com](mailto:support@appsumo.com).

**4\. What are the potential consequences of not adhering to the webhook event management guidelines?**

Non-compliance with these guidelines can lead to discrepancies in data synchronization, causing potential service disruptions and impacting customer experience. It is critical to follow the established protocols to maintain the integrity of our partnership.

**5\. How can I contact support if I need further clarification or assistance?**

For any questions or further assistance, please reach out through the following channels:

*   **Select Partners**: You can reach the Support team directly in your designated **\_customer-support Slack channel** for prompt assistance.
*   **Self-listed Partners**: Email them directly at [support@appsumo.com](mailto:support@appsumo.com).

Our support team is ready to help you address any concerns.

← [OAuth FAQ](/faq/faq__oauth.html) [Other FAQ](/faq/faq__other.html) →
