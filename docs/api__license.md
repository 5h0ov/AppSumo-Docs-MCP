# Licensing API | AppSumo Licensing API (v2)

# [#](#licensing-api) Licensing API

For more information about licenses, events, or webhook-responses see [Key terms](#key-terms))

## [#](#endpoints) Endpoints

### [#](#get-v2-licenses) `GET` `/v2/licenses`

Gets all the licenses for you application

#### [#](#query-parameters) Query parameters

*   `status` _(See [Status types](#status-types))_.
*   `page` _(See [Pagination](#pagination))_.
*   `limit` _(See [Pagination](#pagination))_.

#### [#](#example-request) Example request

```
GET https://api.licensing.appsumo.com/v2/licenses?limit=1&page=1&status=active
```

##### Python

```
import requests

headers = {'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43'}
url = 'https://api.licensing.appsumo.com/v2/licenses?limit=1&page=1&status=active'
response = requests.get(url, headers=headers)

# Process the response
```

##### Node.js

```
const axios = require('axios').default;

(async function init() {
    const response = await axios({
    method: 'GET',
    headers: { 'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43' },
    url: 'https://api.licensing.appsumo.com/v2/licenses?limit=1&page=1&status=active',
  });

  // Process the response
})();
```

##### Go

```
package main

import (
  "encoding/json"
	"io"
	"net/http"
	"time"
)

type licenseResponse struct {
	LicenseKey      string    `json:"license_key"`
	Status          string    `json:"status"`
	Tier            int8      `json:"tier"`
	PartnerPlanName string    `json:"partner_plan_name"`
	CreatedAt       time.Time `json:"created_at"`
	UpdatedAt       time.Time `json:"updated_at"`
}

func main() {
  url := "https://api.licensing.appsumo.com/v2/licenses?limit=1&page=1&status=active"
	req, _ := http.NewRequest(http.MethodGet, url, nil)
	req.Header.Set("X-AppSumo-Licensing-Key", "94b5fb6f-4b5f-453c-b8f5-83ae071e2d43")
	resp, err := http.DefaultClient.Do(req)

	if err != nil {
		panic(err)
	}

	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)

	if err != nil {
		panic(err)
	}

	var response licenseResponse
	json.Unmarshal(body, &response)

	// Process the response
}
```

##### PHP

```
<?php
  $url = 'https://api.licensing.appsumo.com/v2/licenses?limit=1&page=1&status=active';

  $curl = curl_init($url);
  $headers = array('X-AppSumo-Licensing-Key: 94b5fb6f-4b5f-453c-b8f5-83ae071e2d43');

  curl_setopt($curl, CURLOPT_URL, $url);
  curl_setopt($curl, CURLOPT_HTTPHEADER, $headers);
  curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'GET');
  curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);

  $response = curl_exec($curl);
  curl_close($curl);
  var_dump($response);

  # Process the $response
?>
```

##### Curl

```
curl -X GET \
  -H "Cache-Control: no-cache" \
  -H "X-AppSumo-Licensing-Key: 94b5fb6f-4b5f-453c-b8f5-83ae071e2d43" \
  "https://api.licensing.appsumo.com/v2/licenses?limit=1&page=1&status=active"
```

#### [#](#example-response) Example response

```json
{
  "size": 1,
  "items": [{
    "license_key": "1ed6fdd3-f772-4b91-b12d-efb772d23cc0",
    "user_fingerprint": "fc41e49f8655305031eddc111e3c5a4fca1bdf439b7a6a544c5660b662bf1c7f",
    "license_redemption_url": "https://appsumo.com/licensing/a81169a1-eb05-4db8-8d65-2d1a8d5af719/redeem/",
    "license_change_plan_url": "https://appsumo.com/licensing/a81169a1-eb05-4db8-8d65-2d1a8d5af719/change_plan/",
    "status": "active",
    "tier": 1,
    "created_at": "2022-03-29T17:21:57.444033Z",
    "updated_at": "2022-03-29T17:23:14.791672Z",
    "unit_quantity": 1,
    "partner_plan_name": "Basic Plan"
  }]
}
```

### [#](#get-v2-licenses-events) `GET` `/v2/licenses/events`

Gets all the license events for you application. Webhook `responses` are limited to 10 items. If you need to see more responses, use the `license_key` in [webhook-responses](#get-licenses-license-key-webhook-responses)

#### [#](#query-parameters-2) Query parameters

*   `status` _(See [Status types](#status-types))_.
*   `page` _(See [Pagination](#pagination))_.
*   `limit` _(See [Pagination](#pagination))_.

#### [#](#example-request-2) Example request

```
GET https://api.licensing.appsumo.com/v2/licenses/events?limit=1&page=1&status=active
```

Python Node.js Go PHP Curl ![copy-image](/assets/img/copy.07609553.svg) Copy

```python
import requests

headers = {'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43'}
url = 'https://api.licensing.appsumo.com/v2/licenses/events?limit=1&page=1&status=active'
response = requests.get(url, headers=headers)

# Process the response
```

#### [#](#example-response-2) Example response

```json
{
  "size": 1,
  "items": [{
    "event_id": 33,
    "event": "purchase",
    "webhook": "purchase",
    "tier": 1,
    "license_key": "2191a2c1-01a9-4060-8067-1b466484f21b",
    "user_fingerprint": "fc41e49f8655305031eddc111e3c5a4fca1bdf439b7a6a544c5660b662bf1c7f",
    "responses": {
      "size": 1,
      "items": [{
        "webhook_id": 5,
        "event": "purchase",
        "license_key": "2191a2c1-01a9-4060-8067-1b466484f21b",
        "request_header": "",
        "request_body": "{\"license_key\":\"2191a2c1-01a9-4060-8067-1b466484f21b\",\"event\":\"purchase\",\"event_timestamp\":1650488393814,\"created_at\":1650488393797,\"license_status\":\"inactive\",\"tier\":1,\"extra\":{\"reason\":\"Purchased\"},\"partner_plan_name\":\"Basic Plan\",\"unit_quantity\":1}",
        "response_status": 404,
        "response_body": "Not Found",
        "response_time": 208,
        "url": "https://your-url.com/appsumo-webhook",
        "success": false,
        "created_at": "2022-04-20T20:59:54.023683Z",
        "updated_at": "2022-04-20T20:59:54.023683Z"
      }]
    },
    "created_at": "2022-04-20T20:59:53.797Z",
    "updated_at": "2022-04-20T20:59:54.023683Z",
    "extra": "{\"reason\":\"Purchased\"}",
    "unit_quantity": 1,
    "partner_plan_name": "Basic Plan"
  }]
}
```

### [#](#get-licenses-license-key) `GET` `/licenses/:license_key`

Gets the information pertaining to a specific a license

#### [#](#url-parameters) URL parameters

*   `:license_key` The user's license key

#### [#](#example-request-3) Example request

```
GET https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b
```

##### Python

```
import requests

headers = {'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43'}
url = 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b'
response = requests.get(url, headers=headers)

# Process the response
```

##### Node.js

```
const axios = require('axios').default;

(async function init() {
    const response = await axios({
    method: 'GET',
    headers: { 'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43' },
    url: 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b',
  });

  // Process the response
})();
```

##### Go

```
package main

import (
  "encoding/json"
	"io"
	"net/http"
	"time"
)

type licenseResponse struct {
	LicenseKey      string    `json:"license_key"`
	Status          string    `json:"status"`
	Tier            int8      `json:"tier"`
	PartnerPlanName string    `json:"partner_plan_name"`
	CreatedAt       time.Time `json:"created_at"`
	UpdatedAt       time.Time `json:"updated_at"`
}

func main() {
  url := "https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b"
	req, _ := http.NewRequest(http.MethodGet, url, nil)
	req.Header.Set("X-AppSumo-Licensing-Key", "94b5fb6f-4b5f-453c-b8f5-83ae071e2d43")
	resp, err := http.DefaultClient.Do(req)

	if err != nil {
		panic(err)
	}

	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)

	if err != nil {
		panic(err)
	}

	var response licenseResponse
	json.Unmarshal(body, &response)

	// Process the response
}
```

##### PHP

```
<?php
  $url = 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b';

  $curl = curl_init($url);
  $headers = array('X-AppSumo-Licensing-Key: 94b5fb6f-4b5f-453c-b8f5-83ae071e2d43');

  curl_setopt($curl, CURLOPT_URL, $url);
  curl_setopt($curl, CURLOPT_HTTPHEADER, $headers);
  curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'GET');
  curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);

  $response = curl_exec($curl);
  curl_close($curl);
  var_dump($response);

  # Process the $response
?>
```

##### Curl

```
curl -X GET \
  -H "Cache-Control: no-cache" \
  -H "X-AppSumo-Licensing-Key: 94b5fb6f-4b5f-453c-b8f5-83ae071e2d43" \
  "https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b"
```

#### [#](#example-response-3) Example response

```json
{
  "license_key": "2191a2c1-01a9-4060-8067-1b466484f21b",
  "user_fingerprint": "fc41e49f8655305031eddc111e3c5a4fca1bdf439b7a6a544c5660b662bf1c7f",
  "license_redemption_url": "https://appsumo.com/licensing/a81169a1-eb05-4db8-8d65-2d1a8d5af719/redeem/",
  "license_change_plan_url": "https://appsumo.com/licensing/a81169a1-eb05-4db8-8d65-2d1a8d5af719/change_plan/",
  "status": "inactive",
  "tier": 1,
  "created_at": "2022-04-20T20:59:53.796937Z",
  "updated_at": "2022-04-20T20:59:53.796937Z",
  "unit_quantity": 1,
  "partner_plan_name": "Basic Plan"
}
```

### [#](#get-licenses-license-key-events) `GET` `/licenses/:license_key/events`

Gets the license events pertaining to a specific a license. Webhook `responses` are limited to 10 items. If you need to see more responses, use the `license_key` in [webhook-responses](#get-licenses-license-key-webhook-responses)

#### [#](#url-parameters-2) URL parameters

*   `:license_key` The user's license key

#### [#](#query-parameters-3) Query parameters

*   `page` _(See [Pagination](#pagination))_.
*   `limit` _(See [Pagination](#pagination))_.

#### [#](#example-request-4) Example request

```
GET https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/events?limit=1&page=1
```

Python Node.js Go PHP Curl ![copy-image](/assets/img/copy.07609553.svg) Copy

```python
import requests

headers = {'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43'}
url = 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/events?limit=1&page=1'
response = requests.get(url, headers=headers)

# Process the response
```

#### [#](#example-response-4) Example response

```json
{
  "size": 1,
  "items": [{
    "event_id": 33,
    "event": "purchase",
    "webhook": "purchase",
    "tier": 1,
    "license_key": "2191a2c1-01a9-4060-8067-1b466484f21b",
    "user_fingerprint": "fc41e49f8655305031eddc111e3c5a4fca1bdf439b7a6a544c5660b662bf1c7f",
    "responses": {
      "size": 1,
      "items": [{
        "webhook_id": 5,
        "event": "purchase",
        "license_key": "2191a2c1-01a9-4060-8067-1b466484f21b",
        "request_header": "",
        "request_body": "{\"license_key\":\"2191a2c1-01a9-4060-8067-1b466484f21b\",\"event\":\"purchase\",\"event_timestamp\":1650488393814,\"created_at\":1650488393797,\"license_status\":\"inactive\",\"tier\":1,\"extra\":{\"reason\":\"Purchased\"},\"partner_plan_name\":\"Basic Plan\",\"unit_quantity\":1}",
        "response_status": 404,
        "response_body": "Not Found",
        "response_time": 208,
        "url": "https://your-url.com/appsumo-webhook",
        "success": false,
        "created_at": "2022-04-20T20:59:54.023683Z",
        "updated_at": "2022-04-20T20:59:54.023683Z"
      }]
    },
    "created_at": "2022-04-20T20:59:53.797Z",
    "updated_at": "2022-04-20T20:59:54.023683Z",
    "extra": "{\"reason\":\"Purchased\"}",
    "unit_quantity": 1,
    "partner_plan_name": "Basic Plan"
  }]
}
```

### [#](#get-licenses-license-key-webhook-responses) `GET` `/licenses/:license_key/webhook-responses`

Gets the webhook responses pertaining to a specific a license

#### [#](#url-parameters-3) URL parameters

*   `:license_key` - The user's license key

#### [#](#query-parameters-4) Query parameters

*   `page` _(See [Pagination](#pagination))_.
*   `limit` _(See [Pagination](#pagination))_.

#### [#](#example-request-5) Example request

```
GET https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/webhook-responses?limit=1&page=1
```

##### Python

```
import requests

headers = {'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43'}
url = 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/webhook-responses?limit=1&page=1'
response = requests.get(url, headers=headers)

# Process the response
```

##### Node.js

```
const axios = require('axios').default;

(async function init() {
    const response = await axios({
    method: 'GET',
    headers: { 'X-AppSumo-Licensing-Key': '94b5fb6f-4b5f-453c-b8f5-83ae071e2d43' },
    url: 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/webhook-responses?limit=1&page=1',
  });

  // Process the response
})();
```

##### Go

```
package main

import (
  "encoding/json"
	"io"
	"net/http"
	"time"
)

type licenseResponse struct {
	LicenseKey      string    `json:"license_key"`
	Status          string    `json:"status"`
	Tier            int8      `json:"tier"`
	PartnerPlanName string    `json:"partner_plan_name"`
	CreatedAt       time.Time `json:"created_at"`
	UpdatedAt       time.Time `json:"updated_at"`
}

func main() {
  url := "https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/webhook-responses?limit=1&page=1"
	req, _ := http.NewRequest(http.MethodGet, url, nil)
	req.Header.Set("X-AppSumo-Licensing-Key", "94b5fb6f-4b5f-453c-b8f5-83ae071e2d43")
	resp, err := http.DefaultClient.Do(req)

	if err != nil {
		panic(err)
	}

	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)

	if err != nil {
		panic(err)
	}

	var response licenseResponse
	json.Unmarshal(body, &response)

	// Process the response
}
```

##### PHP

```
<?php
  $url = 'https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/webhook-responses?limit=1&page=1';

  $curl = curl_init($url);
  $headers = array('X-AppSumo-Licensing-Key: 94b5fb6f-4b5f-453c-b8f5-83ae071e2d43');

  curl_setopt($curl, CURLOPT_URL, $url);
  curl_setopt($curl, CURLOPT_HTTPHEADER, $headers);
  curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'GET');
  curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);

  $response = curl_exec($curl);
  curl_close($curl);
  var_dump($response);

  # Process the $response
?>
```

##### Curl

```
curl -X GET \
  -H "Cache-Control: no-cache" \
  -H "X-AppSumo-Licensing-Key: 94b5fb6f-4b5f-453c-b8f5-83ae071e2d43" \
  "https://api.licensing.appsumo.com/v2/licenses/2191a2c1-01a9-4060-8067-1b466484f21b/webhook-responses?limit=1&page=1"
```

#### [#](#example-response-5) Example response

```json
{
  "size": 1,
  "items": [{
    "webhook_id": 5,
    "event": "purchase",
    "license_key": "2191a2c1-01a9-4060-8067-1b466484f21b",
    "request_header": "\"content-type\":\"application/json; charset=UTF-8\"",
    "request_body": "{\"license_key\":\"2191a2c1-01a9-4060-8067-1b466484f21b\",\"event\":\"purchase\",\"event_timestamp\":1650488393814,\"created_at\":1650488393797,\"license_status\":\"inactive\",\"tier\":1,\"extra\":{\"reason\":\"Purchased\"},\"partner_plan_name\":\"Basic Plan\",\"unit_quantity\":1}",
    "response_status": 404,
    "response_body": "Not Found",
    "response_time": 208,
    "url": "https://your-url.com/appsumo-webhook",
    "success": false,
    "created_at": "2022-04-20T20:59:54.023683Z",
    "updated_at": "2022-04-20T20:59:54.023683Z"
  }]
}
```

If a product moved to your account from another partner, its older webhooks can hold the other partner's `user_fingerprint`. We show yours in its place. Those records have `"redacted": true`, and their `request_header` has no signature and no timestamp.

## [#](#status-types) Status types

*   `inactive` - Inactive licenses
*   `active` - Active licenses
*   `deactivated` - Deactivated licenses

## [#](#pagination) Pagination

Pagination allows you to greater control on the amount of information received.

*   `page` - The current page (a group of results)
*   `limit` - The maximum number of results returned for that page

(_Note: `page` starts a 1 and the `limit` maximum number is 100_)

Example:

```json
https://api.licensing.appsumo.com/v2/licenses?page=2&limit=100
```

This (assuming they exist) will return the second 100 results (100 - 199)

## [#](#license-object) License object

These are the fields of a license in [`/v2/licenses`](#get-v2-licenses) and [`/v2/licenses/:license_key`](#get-licenses-license-key). The examples above leave out the fields that are not set.

Field

Type

Description

When it is sent

`license_key`

string (UUID)

The license key.

Always

`previous_license_key`

string (UUID)

The license key this license replaced. Webhooks call it `prev_license_key`.

After an upgrade or downgrade to another plan

`user_fingerprint`

string

An ID for the customer. It is the same on all the licenses this customer has for the product.

Always

`license_redemption_url`

string

The AppSumo page where the customer activates the license.

Always

`license_change_plan_url`

string

The AppSumo page where the customer changes plan.

Always

`plan_id`

string

An ID for the AppSumo plan. It is a hash, not a name or a number.

Only when AppSumo has turned it on for your product

`status`

string

See [Status types](#status-types).

Always

`tier`

integer

The tier that applies now, including what a live subscription adds.

Always

`created_at`, `updated_at`

string (date and time)

When the license was created and last changed.

Always

`unit_quantity`

integer

The number of units purchased. `1` for a normal plan; a deal add-on can have more.

When a quantity is set

`partner_plan_name`

string

The name of the plan the customer bought, as saved at purchase. Use it to tell your plans apart _(See [Which plan did the customer buy?](/webhook/webhook__connect.html#which-plan-did-the-customer-buy))_.

When the plan had a name at purchase

`addon_parent_license_link_id`

string (UUID)

For a deal add-on: the ID in the parent license's `license_redemption_url`. It is not the parent's license key.

Deal add-ons only

`subscription`

object

See [Subscriptions](#subscriptions).

Licenses with a subscription

## [#](#license-event-object) License event object

These are the fields of an event in [`/v2/licenses/events`](#get-v2-licenses-events) and [`/v2/licenses/:license_key/events`](#get-licenses-license-key-events).

Field

Type

Description

When it is sent

`event_id`

integer

The ID of the event.

Always

`event`

string

What happened to the license. See [Events](#events).

Always

`webhook`

string

The webhook the event sent.

Always

`tier`

integer

The tier sent with the event.

Always

`responses`

object

The webhook requests sent for the event and your server's answers (`size` and `items`).

Always

`created_at`, `updated_at`

string (date and time)

When the event was created and last changed.

Always

`extra`

string

The webhook's `extra` object as JSON **text**. Parse it to read `reason`.

Always

`subscription`

object

The `subscription` object the webhook carried.

Events that sent one

Each event also has `license_key`, `user_fingerprint`, `plan_id`, `unit_quantity`, `partner_plan_name` and `addon_parent_license_link_id` from its license, with the same rules as in the [License object](#license-object).

## [#](#key-terms) Key terms

### [#](#license) License

This is the license that a user has. Using the license key attched to the license, you can request information about it.

### [#](#events) Events

When an action is performed on a license, a record of the event is saved.

License events:

*   `activate` - A license is activated
*   `deactivate` - A licenses is deactivated
*   `purchase` - A license is purchased
*   `upgrade` - A license's tier was raised
*   `downgrade` - A license's tier was lowered
*   `migrate` - A deal add-on moved to its parent's new license
*   `subscribe` - A subscription started on top of the license. Its webhook was an `upgrade` on the same key
*   `unsubscribe` - A subscription ended. Its webhook was a `downgrade` on the same key, or a `deactivate` when there is no lifetime license underneath
*   `renewed` - A subscription on the license was paid for a new period (information only)
*   `past_due` - A subscription's renewal payment failed (information only)

Each event's `webhook` field names the webhook it sent, which differs from `event` only for `subscribe` and `unsubscribe`.

### [#](#subscriptions) Subscriptions

A license with a subscription carries a `subscription` object (`status`, `interval`, `current_period_end` in milliseconds; see [Subscription Object](/webhook/webhook__connect.html#subscription-object)) on the license and on the events that sent one. The license leaves it out once its lifetime tier reaches the subscription's tier: the subscription grants nothing more then. For a license, `tier` is the tier that applies now, including what a live subscription adds.

### [#](#webhook-reponses) Webhook reponses

Anytime a license event is performed, a webhook request is made. This request is saved including the response from your application.

← [Getting started](/api/api__getting_started.html) [Partner profile API](/api/api__profile.html) →
