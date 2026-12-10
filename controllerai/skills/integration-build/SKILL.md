---
name: integration-build
description: Build a new Controller AI integration (an app connector) from the app's API docs, then validate, connect, test and publish it for one person or the workspace. Use when integration_search finds no integration or operation for an app, someone asks to connect an unsupported app, or a company-built integration needs a fix, new operation, icon, OAuth app or retiring.
---

# Building an integration

When Controller AI has no integration for an app, you can build one. An integration is a **definition**: a JSON
document that names the app, says where its API lives, how an account connects, and lists its **operations**. Each
operation is one templated HTTP request with typed inputs and a kind (read, write or destructive). You write no
server code; the platform runs the requests, keeps credentials out of them, and handles pagination. A definition can
also have polling **triggers** that start a workflow when the app has something new.

Once published, a built integration behaves like a native one: it appears in `integration_search`, its operations are
integration actions that work as workflow steps, agent tools and direct runs, and people connect accounts to it. Its
action keys are `<slug>-<operation key>`, for example `o12_acme-list_contacts`.

Build only when discovery came back empty. A native or already published integration is the better choice, and an
app with a similar name is not a substitute: ask the person instead.

## Who can build, and for whom

Any member can build an integration. Its **scope** decides who it is for:

- `personal`: only its author sees and uses it. Accounts connected to it can't be shared. Good for trying an API out.
- `org`: every member of the workspace can see, use, edit, test and publish it. Any member can publish to the
  workspace, not only admins.

Two things do need an admin. For an integration that signs in through the provider (OAuth), the workspace's OAuth app
is set by an organization admin (for a personal integration, by its author). And after publishing, admins decide who
may use it, as for any integration.

Start `personal` unless the person wants the workspace to have it. A personal integration can be promoted later, but
promotion makes a separate workspace copy (below), so when the goal is clearly a shared integration, start with `org`.
Publishing to the workspace changes every member's catalog, so get the person's go-ahead first.

## How versions and states work

- Every save is a new, immutable **version**. `integration_draft_update` works on drafts and on published
  integrations alike; it never changes what is live.
- A **draft** has never been published. It can be validated, connected and tested, but it is not in the catalog and
  can't be used in workflows, agents or direct runs.
- **Publishing** makes one version live. Later versions wait until they are published too. Steps and tools always run
  the latest published version; nothing is pinned to an older one.
- **Deprecated** hides a published integration and refuses new uses, while saved steps keep running.

Publishing is gated by tests: every operation and every trigger of the version needs a current passing test against a
real account. That is the platform's proof that the definition matches the real API, so plan the work around it.

## Before writing the definition

1. **Check what exists.** `integration_search` with the app's name, and `integration_list` for integrations the
   workspace or the person already built, including drafts (filter with `status`). Continue an existing draft rather
   than starting a second one. Note that `integration_list` and `integration_get` show only built integrations, never
   native ones.
2. **Read the app's official API reference.** You need, from the docs and not from memory: the base URL, how requests
   authenticate (which header or query parameter, or OAuth URLs and scopes), and for each operation the method, path,
   request fields, response shape, pagination and error format. If you can't fetch the docs, ask the person to paste
   the relevant sections. An operation you can't document is one you leave out; a guessed endpoint fails its test or,
   worse, passes while doing something else.
3. **Agree the smallest useful set.** Build the operations the work needs now (often a list or search, a get, and one
   write), not the whole API. Each operation must be tested before publishing, so every extra one costs a real call.

## The loop

1. **Draft.** `integration_draft_create` with `scope` and `definition`. The format is in
   [references/definition.md](references/definition.md); read it before writing the first one. Leave `icon` out.
   The result has the `integration` (keep its `id` as `integrationId`), `validation` and `connect`.
2. **Fix validation.** `validation.errors` name the exact path of each problem; `warnings` are worth fixing too (short
   descriptions, a DELETE not marked destructive, a missing `auth.test`). Save fixes with `integration_draft_update`,
   passing `integrationId` and the complete definition each time; the slug can't change. `integration_validate` checks
   a `definition` (or a stored `integrationId`) without saving. Even an invalid draft is saved, but only a valid one
   can be connected.
3. **Icon (optional).** `integration_icon_set` with `integrationId` and a public https `url` of the app's logo, or
   `base64` with `mimeType`. The platform stores its own copy. Do it before connecting, since the connect page shows
   it. If no logo is found, go on without one.
4. **Connect an account.** `connect` in the draft result tells you what is needed: `ready`, `nodeSlug`, `hosts` and a
   `note`.
   - No auth: skip this step.
   - API key, token or other typed credentials: tell the person the integration is unpublished and that their key is
     sent only to `connect.hosts`. Then `connection_connect_url` with `nodeSlug: connect.nodeSlug`, show the link, and
     confirm with `connection_list`. The person types the key on that page, never in chat.
   - OAuth: an OAuth app must exist first. See [references/oauth-apps.md](references/oauth-apps.md), then connect the
     same way.
5. **Test every operation and trigger.** `integration_test` with `integrationId`, `operation` (or `trigger`) and
   literal `inputs`. It makes the real call with the person's own account and records the result on the version. Reads
   first. A write or destructive test changes the real account, so use a target the person named (a test contact, a
   sandbox list), and say what it changed. Read `status`, `error`, `outputShape` and `sample`, and check the output is
   the useful part (the list of contacts, not the envelope around it). `publishGate` shows what is still `untested` or
   `failed`. Details and failure causes: [references/testing.md](references/testing.md).
6. **Fix and retest.** When a test fails or the shape is wrong, change the definition and test again. Tests of
   operations you didn't change carry over to the new version, so only the changed ones need retesting.
7. **Publish.** `integration_publish` with `integrationId` once `publishGate.ready` is true. Until then the
   integration is not usable anywhere, so don't describe it as done before this step.
8. **Use it.** `integration_action_list` with the published slug shows its actions. From here it is an ordinary
   integration: `integration-actions` to run one, `workflow-build` to use it as a step or trigger, `agent-build` to
   give it to an agent.

Finish by telling the person what was built: name, slug, scope, published version, the operations and their kinds,
which account each test ran against and what it changed, and anything still open (an OAuth app an admin must set, a
teammate who must connect, operations left out for lack of docs).

## Promote a personal integration to the workspace

`integration_publish` with `scope: "org"` on a personal integration copies that version, with its test results, into a
workspace integration on its own slug (`o<orgId>_<slug>`) and publishes it. The result's `promotedFrom` points back.
The personal integration, its accounts and the steps using it stay where they are. Accounts belong to one slug, so
everyone, the author included, connects again on the workspace slug, and steps that should use the shared one must be
pointed at it. A workspace integration can't be turned back into a personal one.

## Change a published integration

`integration_get` (by `integrationId` or `slug`) shows the versions, the latest definition and its test results. Save
the change with `integration_draft_update`, retest what changed, and `integration_publish` again. Until you publish,
the live version is untouched.

Because steps always run the latest published version, removing or renaming an operation or input breaks whatever
uses it. Add rather than rename where you can, and tell the person which workflows or agents to check when you must
remove something.

A version that sends credentials to a host the previous one didn't (a new entry in `allowedHosts` or `oauthHosts`)
can't be published while other people have connected accounts, because their keys would follow it there. Keep the
hosts, or build a separate integration.

## Retire one

- `integration_deprecate` (published integrations): hides it from search and pickers and refuses new steps, agent
  tools and connections. Saved steps keep running. Publishing a version again brings it back.
- `integration_draft_delete` (never-published drafts only): permanently deletes every version, everyone's accounts
  connected to it and its OAuth app, and frees the slug.

Do either only when the person asks, and confirm first; a draft delete can't be undone.

## Access after publishing

A published workspace integration is governed like a native one. It is on by default and follows the organization's
rules, so with the default rule every member can use it. An admin can limit it to certain people, groups or actions,
or turn it off; `integration-actions` explains the rules. Each person still needs an account: their own, or a
teammate's shared with them (`connections`).

## Judgment

- **Credentials live only in `auth`.** Never put a key, token or `Authorization` header in an operation, an input or a
  literal; the validator refuses it, and it would leak into every workflow that uses the step. Never ask for a
  credential in chat.
- **Hosts are exact.** `allowedHosts` lists the API hosts and nothing else. For apps with a host per customer
  (`<shop>.example.com`), ask for the exact host and build for that; don't guess or template it.
- **Pick the kind from the effect, not the HTTP method.** A search sent with POST is `read`. Anything that deletes,
  cancels, overwrites, spends money or starts a bulk send is `destructive`, even when only one input value makes it
  so. The kind drives confirmation and agent approvals later, so a wrong `read` removes a safeguard.
- **Write descriptions for the next reader.** Agents choose tools by the operation's description, and people fill
  inputs by theirs. Say what it does, what it returns, and the format each required input expects.
- **Prefer the declarative fields** (`response` paths, the built-in pagination styles) over transforms. Write a
  transform only for reshaping they can't express.
- **Don't publish around a failure.** A failing test means the definition is wrong or the account lacks access. Fix
  the cause; removing the operation is fine when the person agrees it isn't needed.

## References

- [references/definition.md](references/definition.md): every field of a definition (auth types, operations, inputs,
  templates, pagination, transforms, polling triggers, limits) and a worked example. Read before writing or editing a
  definition.
- [references/testing.md](references/testing.md): `integration_test` in detail, the publish gate, testing writes and
  triggers safely, and a table of common failures with their fixes. Read when a test or a publish is refused.
- [references/oauth-apps.md](references/oauth-apps.md): setting up the OAuth app for an `oauth2` integration. Read
  when `auth.type` is `oauth2`.

## Related skills

- `integration-actions`: find and run the published actions; admin rules for who may use them.
- `connections`: accounts, defaults, sharing.
- `workflow-build`, `agent-build`: use the integration in a workflow or an agent.
