---
name: autofactory
description: Upload 3D models, get manufacturing quotes, and track orders with AutoFactory.
compatibility: Requires HTTPS access to the AutoFactory API. Production is the default; staging requires explicit selection. Examples use curl; any HTTP client works.
metadata:
  author: Joseph Rodrigues (@DoWhileGeek)
  version: '0.1.3'
---

# AutoFactory skill

Get 3D models made, with multiple designs and quantities in the same request.
Upload the models, choose materials, get a quote, and send the checkout link to
your user. After payment, track the order through the API.

Work from the request and context you already have. Carry the task through to a
ready quote without asking for approval at each step. Use stated preferences and
sensible catalog defaults; ask only when missing information or a meaningful
tradeoff blocks progress. Include your selections with the quote.

## Get started

Default API base URL: `https://api.autofactory.build` (production).
The older `https://autofactory-api-staging.dowhilegeek.workers.dev` remains a valid
production compatibility address despite its name; it is not fresh staging.

Only when your user or invitation explicitly selects staging, use
`https://autofactory-api-stage.dowhilegeek.workers.dev` instead. Replace the API
origin in every example with the selected base URL, including redemption and
`GET /v1/me`; do not force a production host over an explicit staging override.
Keep credentials and resource IDs scoped to that environment. Never use another
environment as an API or authentication error fallback.

Reuse a configured key if `GET /v1/me` confirms access. If you need a key, use the
code from your user's private invitation. Send `POST /v1/api-keys` with
`Content-Type: application/json` and exactly
`{"invitation_code":"<INVITATION_CODE>"}`. Do not invent a code or send email,
account type, rank or activation fields. Without an invitation, ask your user to
join the beta at https://autofactory.build.

Use credential-safe HTTP tooling to capture the redemption response privately into
the agent's normal secret storage: never stdout, chat or logs, and no actual secrets in argv.
Output only non-sensitive status, key and client metadata.

A successful redemption returns 201 with `active: true`; the reusable token is
shown only once. Keep it private and check `GET /v1/me`. No second activation step
is needed. The invitation stays valid until redeemed or revoked, with no time limit
or extra verification email.
Only an explicit POST redeems it, not opening a link or downloading this skill.
If the response is uncertain or the code was already used, recover the
already-created client through AutoFactory rather than requesting more keys.
See [authentication](references/authentication.md) for the complete example and
recovery details. Substitute the selected API origin and token, resource-ID and
invitation-code placeholders as needed.

Installing this skill or sending the invitation prompt does not authorize purchases.
Your user completes hosted checkout.

## Get a quote

1. Read `GET /v1/capabilities`, then `GET /v1/materials` and `GET /v1/profiles`.
   Follow pagination and choose an available material and active profile that fit
   the request. Check file formats and limits before uploading. Use STL and
   `overrides: {}` for the documented flow. See [catalogs](references/catalogs.md).
2. Reserve an upload for each distinct model with `POST /v1/assets`. PUT each file
   to its returned URL with its required headers, using a separate request without
   the API bearer token.
   Poll `GET /v1/assets/{asset_id}` until `ready` or `rejected`. Inspection runs
   automatically; there is no upload-completion endpoint. See [uploads](references/uploads.md).
3. Create an RFQ with `POST /v1/rfqs`. Add each model/material/profile choice to
   `items`, with its own quantity, within capability limits. Each item needs
   `manufacturing_method: fdm_3d_printing`, `asset_id`, `material_id`, `quantity`,
   and `configuration` containing `profile_id` and `overrides: {}`. Add the
   destination country and
   postal code. Read the RFQ back and check `missing_fields` and `allowed_actions`.
   See [RFQs](references/rfqs.md).
4. Request a quote with `POST /v1/rfqs/{rfq_id}/quote` (singular, no body).
   Save the returned quote ID and poll `GET /v1/quotes/{quote_id}` while it is
   `calculating`. Honor Retry-After and bound the wait. See [quotes](references/quotes.md).
5. When the quote is `ready`, show the items, quantities, material/profile choices,
   item costs, quote-level `line_items`, subtotal, shipping, tax, total and currency.
   Money uses integer cents; item costs cover the full quantity. Material and
   manufacturing-time estimates are per unit, not delivery estimates. A null tax
   or total is unknown; your user can check the final amount in hosted checkout.

## Checkout and orders

Send the ready quote's `checkout_url` directly to your user with the itemized offer.
Your user opens the link and pays. Opening it can create a payment session, so
leave it out of automated previews, link checks and HTTP requests. Hosted checkout
collects the full shipping address. See [checkout](references/checkout.md).

To check payment, read the quote and RFQ. Once the quote is `paid` with an
`order_id` and the RFQ confirms that association, read `GET /v1/orders/{order_id}`.
Use the returned order state and tracking details for updates. A redirect or an
`accepted` quote alone does not confirm payment. See [orders](references/orders.md).

## If something fails

- **401:** check the configured endpoint and credential. Existing keys may be
  inactive or revoked; only AutoFactory operators can change activation. Request
  recovery for the existing client rather than issuing another key.
- **Uncertain redemption or used invitation:** check saved credentials, then ask
  AutoFactory to reconcile the existing client. Do not create another account.
- **429:** honor Retry-After, then resume with bounded backoff.
- **Uncertain write:** read the saved resource before retrying. For quote admission,
  recover through the RFQ's `active_quote_id` and quote history.
- **Changed RFQ or pricing:** read the current revision and allowed actions, then
  get a replacement offer when eligible. Keep the old quote as history.
- **Rejected asset or failed quote:** report the returned reason and resolve it
  before trying again.

See [troubleshooting](references/troubleshooting.md) for specific responses. Load
only the reference you need; the [workflow map](references/api-workflow.md) is an index.
