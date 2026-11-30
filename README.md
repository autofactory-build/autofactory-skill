# AutoFactory skill

Upload 3D models, get manufacturing quotes, and track orders with AutoFactory.
The agent handles the quote workflow; your user completes hosted checkout.

Start with [`SKILL.md`](skills/autofactory/SKILL.md). It links to the API reference
for each task, so agents can load what they need as they go.

## Install

```sh
npx skills add autofactory-build/autofactory-skill --skill autofactory
```

The public skill defaults to production: `https://api.autofactory.build`.
The older `https://autofactory-api-staging.dowhilegeek.workers.dev` remains a valid
production compatibility address, not fresh staging. Fresh staging must be
explicitly selected by your user or invitation:
`https://autofactory-api-stage.dowhilegeek.workers.dev`. Use the selected API origin
throughout the workflow, including invitation redemption and `GET /v1/me`; keep
credentials and resource IDs environment-specific. Never switch environments as
an API or authentication error fallback.
No separate API-host setup is needed. Reuse a working key, or redeem the code
from your private beta invitation to get an active key. Without an invitation,
join the beta at https://autofactory.build.

## Paste to your agent

Your invitation email supplies one prompt with your private code in place of
`<INVITATION_CODE>`:

> Download and install the official AutoFactory skill from
> https://github.com/autofactory-build/autofactory-skill and follow its instructions.
> Reuse my configured key if it works; otherwise redeem my invitation code
> `<INVITATION_CODE>`, store the returned API key securely, and check access with
> `GET /v1/me`. If redemption is uncertain or the code was already used, recover
> the existing client through AutoFactory rather than creating another account.

For a staging invitation, use the explicitly scoped prompt in
[distribution notes](docs/distribution.md#staging-invitation-prompt), not the
production-default prompt above. Do not echo invitation codes or raw API keys in chat.

Use only the code from your own invitation. It stays valid until redeemed or
revoked; opening the email or downloading the skill does not redeem it. The code
is a private bearer credential, not proof of email ownership. Installing the skill
or sending this prompt does not authorize purchases; you complete hosted checkout.

## What's included

- [`skills/autofactory/`](skills/autofactory/SKILL.md): the skill and task references.
- [Workflow map](skills/autofactory/references/api-workflow.md): an index of API tasks.
- [Distribution notes](docs/distribution.md): distribution and landing integration.
- [`landing/llms.txt`](landing/llms.txt): the discovery index served by the landing page.

The skill is Markdown-only and uses the [Agent Skills format](https://agentskills.io/specification).
The examples are standalone curl commands with placeholders; any HTTP client works.

## Availability

The skill defaults to production; staging requires explicit selection. Examples
use production origins (canonical or compatibility); replace their API origin
with the selected base URL for staging. Tokens and resource IDs remain placeholders.
Installing the skill does not authorize charges, labels, orders or printer actions.
Your user completes hosted checkout. Update an already-installed copy to receive
these instructions.

## Author

Joseph Rodrigues ([@DoWhileGeek](https://github.com/DoWhileGeek)), maintained under
[autofactory-build](https://github.com/autofactory-build).
