# Webhook Security | AppSumo Licensing API (v2)

# [#](#webhook-security) Webhook Security

## [#](#why-this-is-required-now) Why this is required now

Automated attack tools, including AI agents, make it cheap to forge a webhook or to replay one that was sent before. A forged `activate` gives someone a free license. A replayed `activate` can switch a refunded license back on.

So AppSumo now requires this for every listing, new or revised:

*   verify the signature of every webhook, and
*   refuse a webhook that is more than **5 minutes** old (or 5 minutes in the future).

AppSumo's QA check sends a webhook with a bad signature and a correctly signed webhook dated 10 minutes ago. **If your server accepts either one, the listing fails QA.** If you built your handler earlier without these checks, add them now.

## [#](#the-rules) The rules

#

Rule

What to do

When the check fails

1

Verify the signature

HMAC-SHA256 of the timestamp and the **raw** request body, with your private key. Compare in constant time.

Answer `401`. Do not process the event.

2

Refuse old and future requests

Reject when `X-Appsumo-Timestamp` is more than 5 minutes (300,000 ms) from your server's clock, either direction.

Answer `401`. Do not process the event.

3

Apply events in order

For each license key, ignore an event that is older than the last event you applied. Compare `created_at`.

Answer `200` with `"success": true`. The event is handled; nothing changes.

4

Make every handler idempotent

The same event can arrive more than once. A repeat must give the same result.

Answer `200` with `"success": true`.

5

Answer only after the change is saved

`200` with `"success": true` only when the event is applied.

On your own error, answer `5xx`. AppSumo sends it again.

6

Keep the key secret

HTTPS only. Never log the signature header, your private key or full request bodies.

Rotate the key if it leaks.

## [#](#how-appsumo-signs-a-webhook) How AppSumo signs a webhook

Every webhook, including test webhooks, has two headers:

Header

Value

Example

`X-Appsumo-Timestamp`

The time AppSumo sent this request, in **milliseconds** since the Unix epoch, as decimal digits.

`1763560000000`

`X-Appsumo-Signature`

HMAC-SHA256 of the message below, as 64 **lowercase hex** characters.

`5f0c…e91a`

The signed message is the `X-Appsumo-Timestamp` value followed directly by the raw request body, with nothing between them:

```text
message   = X-Appsumo-Timestamp + raw request body
signature = lowercase_hex( HMAC_SHA256( key = your private key, message ) )
```

*   **The key** is your private key: the API key on your product's **Redemption** page in the [AppSumo Partner Portal (opens new window)](https://partners.appsumo.com/portal). It is the same key you send in `X-AppSumo-Licensing-Key` to the Licensing API _(See [API: Getting started](/api/api__getting_started.html))_.
*   **The body** must be the exact bytes AppSumo sent. Read it **before** you parse the JSON. If your framework parses the JSON and you encode it again, the spacing, key order or escapes can change, and the signature does not match.
*   **Each delivery is signed again with the current time.** This includes retries. So a real webhook is never more than a few seconds old when it arrives, and the 5-minute window never refuses a real retry.

Where to get the raw body:

Framework

Raw body

Express

`express.raw({ type: '*/*' })` on the webhook route, then `req.body` (a `Buffer`). Not `express.json()`.

Next.js (route handler)

`Buffer.from(await request.arrayBuffer())`

Flask

`request.get_data()`

Django

`request.body`

Laravel

`$request->getContent()`

Plain PHP

`file_get_contents('php://input')`

Go `net/http`

`io.ReadAll(r.Body)`

## [#](#verify-the-signature-and-the-timestamp) Verify the signature and the timestamp

Both checks are **required**. Do them before you read anything from the body.

1.  Read the raw body, `X-Appsumo-Timestamp` and `X-Appsumo-Signature`.
2.  Refuse the request if the timestamp is not a number, or if it is more than 5 minutes from your server's clock in either direction. Keep your server's clock in sync (NTP).
3.  Compute the HMAC-SHA256 of `timestamp + raw body` with your private key, as lowercase hex.
4.  Compare it with `X-Appsumo-Signature` using a constant-time compare (`crypto.timingSafeEqual`, `hmac.compare_digest`, `hash_equals`, `hmac.Equal`). A normal `==` leaks timing.
5.  If any check fails, answer `401` and stop. Refuse the request if your private key is not set: an empty key is a key anyone can sign with.

Each example below is a complete webhook handler. Set the `APPSUMO_PRIVATE_KEY` environment variable to your private key.

##### Python

```
import hashlib
import hmac
import json
import os
import time

from flask import Flask, jsonify, request

MAX_AGE_MS = 5 * 60 * 1000  # 5 minutes, either direction


def verify_appsumo_webhook(raw_body, timestamp, signature, private_key, now_ms=None):
    """True only when the request is signed with your private key and was sent
    within 5 minutes of your server's clock. raw_body is the body as bytes,
    exactly as received."""
    if not private_key or not signature or not signature.isascii():
        return False
    if not (timestamp.isascii() and timestamp.isdigit() and len(timestamp) <= 16):
        return False
    if now_ms is None:
        now_ms = int(time.time() * 1000)
    if abs(now_ms - int(timestamp)) > MAX_AGE_MS:
        return False  # a replayed request, or a wrong clock
    message = timestamp.encode() + raw_body
    expected = hmac.new(private_key.encode(), message, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)  # constant-time compare


app = Flask(__name__)


@app.post("/webhooks/appsumo")
def appsumo_webhook():
    raw_body = request.get_data()  # the raw bytes: verify BEFORE parsing JSON
    if not verify_appsumo_webhook(
        raw_body,
        request.headers.get("X-Appsumo-Timestamp", ""),
        request.headers.get("X-Appsumo-Signature", ""),
        os.environ.get("APPSUMO_PRIVATE_KEY", ""),
    ):
        return jsonify(success=False), 401

    event = json.loads(raw_body)
    # Apply the event here. See "Apply events in order, and only once".
    # Answer success only after the change is saved.
    return jsonify(success=True, event=event["event"])
```

##### Node.js

```
const crypto = require('crypto');
const express = require('express');

const MAX_AGE_MS = 5 * 60 * 1000; // 5 minutes, either direction

// True only when the request is signed with your private key and was sent
// within 5 minutes of your server's clock. rawBody is a Buffer, exactly as received.
function verifyAppSumoWebhook(rawBody, timestamp, signature, privateKey, nowMs = Date.now()) {
  if (!privateKey || !Buffer.isBuffer(rawBody) || typeof signature !== 'string') return false;
  if (typeof timestamp !== 'string' || !/^\d{1,16}$/.test(timestamp)) return false;
  if (Math.abs(nowMs - Number(timestamp)) > MAX_AGE_MS) return false; // a replayed request, or a wrong clock

  const expected = Buffer.from(
    crypto.createHmac('sha256', privateKey)
      .update(Buffer.concat([Buffer.from(timestamp), rawBody]))
      .digest('hex'),
  );
  const received = Buffer.from(signature);
  // Constant-time compare. timingSafeEqual needs equal lengths.
  return received.length === expected.length && crypto.timingSafeEqual(received, expected);
}

const app = express();

// express.raw() keeps the exact bytes AppSumo sent. Do not use express.json()
// on this route: re-encoded JSON does not match the signature.
app.post('/webhooks/appsumo', express.raw({ type: '*/*' }), (req, res) => {
  const ok = verifyAppSumoWebhook(
    req.body,
    req.get('X-Appsumo-Timestamp'),
    req.get('X-Appsumo-Signature'),
    process.env.APPSUMO_PRIVATE_KEY,
  );
  if (!ok) return res.status(401).json({ success: false });

  const event = JSON.parse(req.body.toString('utf8'));
  // Apply the event here. See "Apply events in order, and only once".
  // Answer success only after the change is saved.
  return res.json({ success: true, event: event.event });
});

app.listen(3000);
```

##### Go

```
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"io"
	"net/http"
	"os"
	"strconv"
	"time"
)

const maxAge = 5 * time.Minute // either direction

// verifyAppSumoWebhook is true only when the request is signed with your
// private key and was sent within 5 minutes of your server's clock.
// rawBody is the request body exactly as received.
func verifyAppSumoWebhook(rawBody []byte, timestamp, signature, privateKey string, now time.Time) bool {
	if privateKey == "" || len(timestamp) == 0 || len(timestamp) > 16 {
		return false
	}
	for _, c := range timestamp {
		if c < '0' || c > '9' {
			return false
		}
	}
	ms, err := strconv.ParseInt(timestamp, 10, 64)
	if err != nil {
		return false
	}
	age := now.Sub(time.UnixMilli(ms))
	if age > maxAge || age < -maxAge {
		return false // a replayed request, or a wrong clock
	}
	mac := hmac.New(sha256.New, []byte(privateKey))
	mac.Write([]byte(timestamp))
	mac.Write(rawBody)
	expected := hex.EncodeToString(mac.Sum(nil))
	return hmac.Equal([]byte(expected), []byte(signature)) // constant-time compare
}

func writeJSON(w http.ResponseWriter, status int, body any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(body)
}

func appsumoWebhook(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		writeJSON(w, http.StatusMethodNotAllowed, map[string]any{"success": false})
		return
	}
	// The raw bytes: verify BEFORE parsing JSON.
	rawBody, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))
	if err != nil {
		writeJSON(w, http.StatusBadRequest, map[string]any{"success": false})
		return
	}
	if !verifyAppSumoWebhook(rawBody,
		r.Header.Get("X-Appsumo-Timestamp"),
		r.Header.Get("X-Appsumo-Signature"),
		os.Getenv("APPSUMO_PRIVATE_KEY"),
		time.Now()) {
		writeJSON(w, http.StatusUnauthorized, map[string]any{"success": false})
		return
	}

	var event struct {
		Event string `json:"event"`
	}
	if err := json.Unmarshal(rawBody, &event); err != nil {
		writeJSON(w, http.StatusBadRequest, map[string]any{"success": false})
		return
	}
	// Apply the event here. See "Apply events in order, and only once".
	// Answer success only after the change is saved.
	writeJSON(w, http.StatusOK, map[string]any{"success": true, "event": event.Event})
}

func main() {
	http.HandleFunc("/webhooks/appsumo", appsumoWebhook)
	_ = http.ListenAndServe(":3000", nil)
}
```

##### PHP

```
<?php
// AppSumo sends a POST request to this script.

const MAX_AGE_MS = 5 * 60 * 1000; // 5 minutes, either direction

// True only when the request is signed with your private key and was sent
// within 5 minutes of your server's clock. $rawBody is the body exactly as received.
function verify_appsumo_webhook(string $rawBody, string $timestamp, string $signature, string $privateKey, ?int $nowMs = null): bool
{
    if ($privateKey === '' || $signature === '' || !preg_match('/^[0-9]{1,16}$/', $timestamp)) {
        return false;
    }
    $nowMs = $nowMs ?? (int) floor(microtime(true) * 1000);
    if (abs($nowMs - (int) $timestamp) > MAX_AGE_MS) {
        return false; // a replayed request, or a wrong clock
    }
    $expected = hash_hmac('sha256', $timestamp . $rawBody, $privateKey);
    return hash_equals($expected, $signature); // constant-time compare
}

$rawBody = file_get_contents('php://input'); // the raw bytes: verify BEFORE json_decode
$ok = verify_appsumo_webhook(
    $rawBody,
    $_SERVER['HTTP_X_APPSUMO_TIMESTAMP'] ?? '',
    $_SERVER['HTTP_X_APPSUMO_SIGNATURE'] ?? '',
    getenv('APPSUMO_PRIVATE_KEY') ?: ''
);

header('Content-Type: application/json');
if (!$ok) {
    http_response_code(401);
    echo json_encode(['success' => false]);
    exit;
}

$event = json_decode($rawBody, true);
// Apply the event here. See "Apply events in order, and only once".
// Answer success only after the change is saved.
echo json_encode(['success' => true, 'event' => $event['event']]);
```

### [#](#check-your-code-with-a-known-example) Check your code with a known example

Sign these exact inputs with your code. If it does not give the signature below, your code does not sign webhooks the way AppSumo does.

Input

Value

Private key

`c73455d8-0f64-4354-bd64-1f454a227104`

`X-Appsumo-Timestamp`

`1625165884119`

Raw body

```
{"license_key":"3794577c-3dbc-11ec-9bbc-0242ac130002","event":"purchase","event_timestamp":1625165884119,"created_at":1625165884100,"license_status":"inactive","tier":1,"extra":{"reason":"Purchased by customer"}}
```

`X-Appsumo-Signature`

```
461692dfb71bd544a78f38c5896886a7c3326611d55d15dc5f5231c6a377e5c3
```

Each example below prints `true`. It checks only the signature: this timestamp is years old, so the 5-minute check in your handler refuses it.

Python Node.js Go PHP ![copy-image](/assets/img/copy.07609553.svg) Copy

```python
import hashlib
import hmac

private_key = "c73455d8-0f64-4354-bd64-1f454a227104"
timestamp = "1625165884119"
raw_body = b'{"license_key":"3794577c-3dbc-11ec-9bbc-0242ac130002","event":"purchase","event_timestamp":1625165884119,"created_at":1625165884100,"license_status":"inactive","tier":1,"extra":{"reason":"Purchased by customer"}}'
expected = "461692dfb71bd544a78f38c5896886a7c3326611d55d15dc5f5231c6a377e5c3"

signature = hmac.new(private_key.encode(), timestamp.encode() + raw_body, hashlib.sha256).hexdigest()
print(hmac.compare_digest(signature, expected))  # True
```

## [#](#apply-events-in-order-and-only-once) Apply events in order, and only once

AppSumo retries a webhook that your server did not accept, up to 5 times _(See [Retries](/webhook/webhook__connect.html#retries))_. So:

*   **The same event can arrive more than once.** Applying it twice must give the same result as applying it once. For example, an `activate` for a license that is already active changes nothing and answers `"success": true`. AppSumo's QA check sends the same `activate` twice.
*   **An older event can arrive after a newer one.** For example: the `activate` fails because your server is down, the customer gets a refund, the `deactivate` arrives, and then the retry of the old `activate` arrives. If you apply that `activate`, the refunded customer gets the product again.

To stop this, for each `license_key`, save the `created_at` of the last event you applied. When an event arrives with a **smaller** `created_at` for the same `license_key`, do not apply it, and answer `200` with `"success": true` so AppSumo stops retrying it.

Field

Meaning

Use it for ordering?

`created_at`

The time AppSumo created the event, in milliseconds. It does not change when AppSumo retries.

**Yes**

`event_timestamp`

The time AppSumo sent this delivery, in milliseconds. It changes on every retry.

**No.** A retry of an old event has a new `event_timestamp`.

`X-Appsumo-Timestamp`

The time this request was signed. Use it only for the 5-minute check.

**No**

Two different events for one `license_key` can share a `created_at`. For example, an add-on bought for a parent deal that is already active gets a `purchase` and an `activate` created in the same millisecond. Break a tie by the event's rank:

Rank

Events

0

`purchase`

1

`activate`, `upgrade`, `downgrade`, `migrate`

2

`deactivate`

Apply an event when its `(created_at, rank)` is the same as or later than the last one you applied for that `license_key`. On a full tie, apply it: a repeat of the same event changes nothing, and a different event of the same rank (for example an add-on's `migrate`) still takes effect. A tie between `activate` and `deactivate` keeps the license inactive, so a refund always wins.

The subscription events `renewed` and `past_due` never change the tier or the license status, so they have no rank and stay out of this check. Do not compare them with the saved `created_at`, and do not let them move it. Otherwise a `renewed` could make you skip an older `upgrade` that is still being retried, and a newer `past_due` could make you skip a retried `renewed`, so its period is never credited. Credit a `renewed` once per license and `subscription.current_period_end` instead, and keep the subscription's status apart from the tier _(See [Subscription events](/webhook/webhook__connect.html#subscription-events))_.

If an `upgrade` and a `downgrade` for the same `license_key` share a `created_at` (for example a subscription that starts and ends on one key), their rank cannot order them. Read the license's current `tier` from [`GET /v2/licenses/:license_key`](/api/api__license.html) instead of choosing either.

One way to do it is a single conditional update, so two deliveries at the same time cannot both win:

```sql
UPDATE appsumo_licenses
   SET status = :status, tier = :tier,
       last_event_created_at = :created_at, last_event_rank = :rank
 WHERE license_key = :license_key
   AND (last_event_created_at IS NULL
        OR last_event_created_at < :created_at
        OR (last_event_created_at = :created_at AND last_event_rank <= :rank));
```

If you add these columns to a table that already has licenses, fill them for every existing key before the new handler goes live, with the `created_at` and the rank of the last event you applied to that key. If you did not save that event, do not put in a time of your own: a local time can be later than an event that is still being retried, and that event is then skipped. Leave those rows empty, and once AppSumo has stopped retrying older events _(See [Retries](/webhook/webhook__connect.html#retries))_, compare each of them with AppSumo's state from [`GET /v2/licenses/:license_key`](/api/api__license.html) and correct any license whose status is different.

An `upgrade` or `downgrade` comes in two kinds. Tell them apart by comparing `prev_license_key` with `license_key` _(See [Upgrade events](/webhook/webhook__connect.html#upgrade-events))_:

*   **Lifetime tier change: `prev_license_key` is a different key.** The event has a new `license_key`. Find the account by `prev_license_key`, save the new key and tier with the event's `created_at`, and mark the old key inactive. AppSumo also sends a `deactivate` for the old key as its own event; applying it again changes nothing.
*   **A subscription on top of a lifetime license starts or ends: `prev_license_key` equals `license_key`.** The key stays the same and no `deactivate` follows. Find the account by `license_key` and save the new tier with the event's `created_at`. Do not mark any key inactive: the key you would mark is the customer's only key _(See [Subscription events](/webhook/webhook__connect.html#subscription-events))_.

## [#](#answer-correctly-and-quickly) Answer correctly and quickly

Situation

Answer

The signature or the timestamp check fails

`401` (or `403`). Do not process the event.

The event is applied, or was applied before, or is older than the last one applied

`200` with `{"success": true, "event": "<event>"}`

Your own error (for example, your database is down)

`5xx`. AppSumo sends the event again later.

*   Answer `"success": true` only after the change is saved. AppSumo marks the license as active or inactive on its side when you answer `"success": true`.
*   Answer within 10 seconds. AppSumo stops waiting after 30 seconds and retries. Do slow work, such as sending email, after you answer.
*   Use `401` or `403` for a failed check, not `200` with `"success": false`. During a planned key rotation, AppSumo sends a webhook refused with `400`, `401` or `403` again at once, signed with your old key, so you do not miss events while you deploy the new key.

## [#](#keep-your-private-key-secret) Keep your private key secret

*   Use an `https://` webhook URL. Over plain `http://`, anyone on the network path can read and change the request.
*   Keep the private key in an environment variable or a secret manager. Never put it in source code, in a repository or in code that runs in a browser.
*   Never log the `X-Appsumo-Signature` header, your private key or full request bodies. Log the `license_key`, the `event` and your answer.
*   If the key leaks, rotate it at once _(See [How do I rotate my private key or client secret?](/faq/faq__other.html#how-do-i-rotate-my-private-key-or-client-secret))_.

## [#](#what-appsumo-s-qa-check-tests) What AppSumo's QA check tests

The QA check plays a full test customer through your webhook URL with test license keys. These are the webhook steps, in order:

Step

What AppSumo sends

A pass

`activate`

A signed `activate` for a test license key.

`2xx` with `"success": true`. The key is active in your database.

`activate_again`

The same `activate` again.

`2xx` with `"success": true`. Nothing changes: the handler is idempotent.

`bad_signature`

An `activate` signed with a key that is not yours.

Your server refuses it: `401` or `403`.

`stale_timestamp`

An `activate` correctly signed, with `X-Appsumo-Timestamp` 10 minutes in the past.

Your server refuses it: `401` or `403`.

`upgrade`

An `upgrade` with a new `license_key`, and `prev_license_key` set to the active key.

`2xx` with `"success": true`. The new key is active with the new tier. The old key is inactive.

`downgrade`

A `downgrade` with a new `license_key`, and `prev_license_key` set to the upgraded key.

`2xx` with `"success": true`. The new key is active with the new tier. The old key is inactive.

`deactivate`

A `deactivate` for the downgraded key.

`2xx` with `"success": true`. The key is inactive.

The QA check uses a lifetime license, so its `upgrade` and `downgrade` each have a new `license_key`. A subscription's `upgrade` and `downgrade` keep the same key: test them with the Partner Portal's test events _(See [Test webhook events](/webhook/webhook__connect.html#test-webhook-events))_.

If your server accepts the `bad_signature` or the `stale_timestamp` request, the listing fails QA. The check also tests your redirect URL, your private key, the OAuth flow and how fast your server answers.

← [Connect to AppSumo](/webhook/webhook__connect.html) [Overview](/api/api__overview.html) →
