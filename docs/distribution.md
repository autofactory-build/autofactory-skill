# Distribution

The repository is public. These invitation-enrollment changes require a
coordinated release with the API contract change; this branch does not establish
that the new API is deployed. Do not publish these instructions while the public
API still accepts email-only issuance.

## Package

The skill uses the [Agent Skills format](https://agentskills.io/specification):
`skills/autofactory/SKILL.md` with Markdown references. It has no scripts, SDK or
platform-specific runtime dependency. Each registry has its own license,
submission and validation requirements.

The installation command is:

```sh
npx skills add autofactory-build/autofactory-skill --skill autofactory
```

Installed copies need their normal update step to pick up later changes. See the
[skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
for installation options.

## Invitation prompt

The invitation email should contain one pasteable prompt: download the official
skill from the repository and redeem the recipient's private invitation code.
Use the template in [README.md](../README.md), substituting the actual code only
in the private invitation. Do not publish a working code in this repository.

The skill checks an existing credential first. New enrollment sends only
`{"invitation_code":"<INVITATION_CODE>"}` to `POST /v1/api-keys`, saves the active
key and checks `GET /v1/me`. Invitations have no time limit: explicit redemption
or revocation ends availability. Email opens, link GETs and skill downloads never
consume them. There is no additional email-verification or account-portal step.
The prompt does not authorize purchases; the user completes hosted checkout.

### Staging invitation prompt

Production defaults to `https://api.autofactory.build`. The older
`https://autofactory-api-staging.dowhilegeek.workers.dev` is still production, not
fresh staging. Staging invitations must explicitly name the fresh-stage API:

> Download and install the official AutoFactory skill from
> https://github.com/autofactory-build/autofactory-skill and follow its instructions.
> Explicitly use `https://autofactory-api-stage.dowhilegeek.workers.dev` for this
> staging invitation and all API requests, replacing production origins in examples.
> Reuse my key for this staging API if `GET /v1/me` confirms access; otherwise redeem
> my staging invitation code `<INVITATION_CODE>`, store the returned API key securely
> without displaying it, and verify `GET /v1/me` on this same staging API. Keep the
> code and key out of chat and logs. If redemption is uncertain or the code was
> already used, recover the existing client through AutoFactory rather than creating
> another account. Never fall back to production after an API or authentication error.

Substitute a real code only in the private invitation. This prompt does not authorize
charges, labels, orders or printer actions. Keep staging and production credentials
and resource IDs separate; never use one environment as an error fallback for another.

## Landing integration

The `For AI agents` link and the index served at `/llms.txt` should point to
`https://github.com/autofactory-build/autofactory-skill`. Copy the reviewed
`landing/llms.txt` into the landing app when releasing this update. The index
follows the [llms.txt proposal](https://llmstxt.org/). Use the head discovery hint
`<link rel="describedby" type="text/plain" href="/llms.txt">`.

Both entry points link to the repository rather than individual skill files. The
repository owns installation, the skill entry point and its reference layout, so
the landing site does not need to track that structure. No `/skill.md` redirect is
needed.

Later skill edits need only a merge to GitHub. Changing the repository link or
landing index still needs a landing release. Installed copies use their normal
update mechanism.

## Release checklist

- [ ] Review invitation instructions and obtain merge approval under the standing gate.
- [ ] Coordinate publication with the API rollout: close anonymous email-only
      issuance and verify invitation redemption before advertising the new flow.
- [ ] Verify successful redemption returns an active key and `GET /v1/me` works;
      verify unavailable-code handling and same-client recovery.
- [ ] Verify unauthenticated access to the exact published Markdown files.
- [ ] Confirm the repository's license and each selected registry's requirements
      before any registry submission.
- [ ] Release the matching landing index; verify repository links, content types
      and caching. Keep any landing deployment separately approved.

Public API documentation links can join the index once their locations are
verified. The landing page must not need private GitHub credentials.
