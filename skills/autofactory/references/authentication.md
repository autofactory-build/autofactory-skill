# API access

Use `https://api.autofactory.build` as the default production API base URL.
`https://autofactory-api-staging.dowhilegeek.workers.dev` remains a valid production
compatibility address, not fresh staging. Only an explicit staging selection by
your user or invitation overrides the base URL with
`https://autofactory-api-stage.dowhilegeek.workers.dev`.
Replace the API origin in every example with that selected base URL, including
redemption and access verification. Some task references still show the production
compatibility address. Do not force either production host on a staging override.
Keep invitations, keys and resource IDs scoped to the selected environment; never
switch environments as an API or authentication error fallback.

Replace `<api-key>` with your privately stored token using credential-safe tooling.
Other angle-bracket placeholders stand for values from your invitation, request
or API responses. The examples show HTTP status and response headers with
`--include`; `--fail-with-body` reports HTTP errors. Any HTTP client works.

## Reuse a key or redeem an invitation

Check a configured key with `GET /v1/me` first. Reuse it if access works; a consumed
invitation does not prevent an existing key from working. If you need access and
have no invitation, ask your user to join the beta at https://autofactory.build.
Do not create clients or request multiple keys to work around enrollment.

Use the code from your user's private invitation, never an invented value. It is
a bearer credential: whoever holds it can redeem it. Redemption is not proof of
mailbox ownership. An unused invitation remains valid until redeemed or revoked;
there is no time limit or extra verification email. Opening email or links,
GET requests and skill downloads do not consume it. Only an explicit POST does.

This is an inert HTTP request example, not a shell command. Send the following
JSON exactly, with the user's invitation code substituted. Do not include a bearer
token or add `email`, `account_type`, `rank` or `active`.

```http
POST https://api.autofactory.build/v1/api-keys
Content-Type: application/json

{"invitation_code":"<INVITATION_CODE>"}
```

Use credential-safe HTTP tooling to capture the response privately into the
agent's normal secret storage: never stdout, chat or logs, and no actual secrets in argv.
Output only non-sensitive status, key and client metadata.
When your user pastes an invitation code, keep that code private too. The operator
decides the recipient email and account type; the redeeming agent does not.

Expected status: 201. The response contains `id`, `api_client_id`, `token`,
`created_at` and `active: true`. The key has normal `user` rank. Retain the token
privately, along with the key and client IDs, then check access below. No operator
activation step follows successful redemption.

The token is shown only once, but it is a reusable API key, not a one-time key.
A consumed invitation cannot recover its plaintext token. If the response was
lost or ambiguous, or a replay reports the invitation unavailable, check any
saved credential first. Otherwise contact AutoFactory for scoped recovery of the
already-created client, using saved IDs and request/trace IDs if available. Do
not blindly retry issuance or obtain another invitation to create another account.

| Redemption response | Next step |
| --- | --- |
| 400 | The invitation code is missing, malformed or the request is invalid. Check the exact JSON and code from the private invitation. |
| 403 `INVITATION_UNAVAILABLE` | The code is unknown, revoked or consumed; the response does not distinguish them. Reuse a saved key or contact AutoFactory to reconcile prior redemption. |
| 429 | Honor Retry-After and use bounded backoff. If an earlier attempt had an uncertain outcome, reconcile it before retrying. |
| 503 or network error | A transient failure may leave the outcome uncertain. Check saved credentials and request recovery for the same client before another issuance attempt. |

## Check access

A valid, active key returns 200 with your key ID, client ID and rank.

```bash
curl --include --fail-with-body \
  'https://api.autofactory.build/v1/me' \
  --header 'Authorization: Bearer <api-key>'
```

A 401 can mean an invalid, inactive or revoked key. Check the endpoint and
credential first, then contact AutoFactory with the key ID if needed. Only
AutoFactory operators can change key activation; customer tokens cannot activate
arbitrary keys. Request recovery for the existing client rather than new issuance.
