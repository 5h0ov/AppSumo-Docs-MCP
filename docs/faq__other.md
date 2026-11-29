# Other FAQ | AppSumo Licensing API (v2)

# [#](#other-faq) Other FAQ

## [#](#how-can-i-reset-my-oauth-and-webhook-urls) How Can I Reset My OAuth and Webhook URLs?

**What's Happening**:

You may need to reset your OAuth and Webhook URLs for various reasons within the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/).

![Oauth Redirect Config](/assets/img/oauth_redirect_config.fe888aac.png) ![Webhook URL](/assets/img/Webhook_url.74266dc8.png)

* * *

To update your OAuth and Webhook URLs in the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/), contact your **Launch Operations Associate** directly. They will invalidate your current URLs and reopen them for further testing.

**Important**:

1.  When updating your URLs in the [AppSumo Partner Portal (opens new window)](https://www.appsumo.com/partners/products/), it's **essential** to also update them on your back end to ensure they **match exactly**
2.  It's **crucial** that once your product is live on AppSumo, you do not change these URLs, as this will break the connection between AppSumo and your system.

For detailed information, see [OAuth Getting Started](/licensing/licensing__getting_started.html).

* * *

## [#](#how-do-i-rotate-my-private-key-or-client-secret) How Do I Rotate My Private Key or Client Secret?

Open your listing in the [AppSumo Partner Portal (opens new window)](https://partners.appsumo.com/portal), go to **Redemption**, and use **Rotate** next to the key.

There are two ways to rotate:

1.  **Keys leaked (recommended).** The old key stops working the moment you rotate. Webhooks that fail while you update your server are retried up to 5 times, about every 5 minutes, for about 25 minutes _(See [Retries](/webhook/webhook__connect.html#retries))_, so deploy the new key as soon as you rotate.
2.  **Planned rotation.** The old key keeps working for 60 minutes, then stops. You can end it earlier with **Stop old key now**. While both keys work, a webhook your server refuses with 400, 401 or 403 is re-sent at once signed with the old key, so you don't miss events while you deploy.

After you deploy, use the test buttons on the same page (**Send test webhook**, **Check private key**, **Test OAuth**) to confirm the new key works. Rotating the OAuth client secret never changes your client ID.

← [Webhooks FAQ](/faq/faq__webhooks.html)
