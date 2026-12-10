---
name: integration-actions
description: Integration actions in Controller AI, the ready-made operations on the company's connected apps (post a Slack message, create an Asana task, look up a CRM record, pull an ads report). Use whenever the person wants one thing done or looked up in an app, asks which apps or actions are available, or an action is blocked or fails, before reaching for another connector or a raw API call.
---

# Integration actions

An **integration** is an app Controller AI supports (Slack, Asana, Meta Ads, or one the company built itself), with its
integration actions and triggers. An **integration action** is one ready-made operation on that app's API: Slack "Post
message", Asana "Create task", a CRM "Find contact". It has typed inputs and a kind (read, write or destructive), and
it runs as a connection: a signed-in account the person owns or that a teammate shared with them. The action can only
do what that account is allowed to do in the app.

The same action is used in three places: as a step in a workflow, as a tool given to an agent, or called directly by
you for the person. To you, an integration action is a tool: it has a description, an input schema and a result. This
skill covers calling one directly. Use it for a single step in an app; when the work is several steps, or should run
on a schedule or an event, that is a workflow.

An action is identified by two exact strings: the integration's slug and the action's key. Native integrations have
slugs like `registry_slack`; ones built by the company look like `o12_acme` (workspace) or `u7_acme` (personal). The
key includes the slug, for example `registry_slack-send-message-to-channel`. Copy both from the tools below. Guessing
them from the display name fails, because keys don't follow the names.

## Find the action

1. `integration_search` with `query` (an app name or what the person wants to do) finds integrations. Each result has
   `slug` and `name`. An `access` block with `usable: false` means an admin rule blocks it for this person; its
   `message` says why.
2. `integration_action_list` lists actions. Pass `integration` (the slug) to see one app's actions, `query` to search
   by intent across apps, or both. Each item tells you what you need to decide:
   - `key`, `name`, `description`, `propNames` (its main inputs).
   - `kind`: `read`, `write`, `destructive`, or `null` when it hasn't been classified.
   - `can`: `["run"]` when this person may run it now, otherwise empty with `blocked` `{reason, fixedBy, fix?}`.
   - `agentAttachable`: whether it can be called directly at all. Check this even when `can` says `run`: the list
     doesn't account for it, and `action_describe` and `action_run` refuse an action where it is false.
   - `authRequired` (needs an account), `usesMeteredUsage` and `usagePricingDescription` (costs extra per call).

If nothing fits, say so. Don't substitute a similar app or a generic HTTP request. A missing app or operation can be
built: see `integration-build`.

## Read it before running

`action_describe` with `integration` and `key` returns everything needed to call the action:

- `inputSchema`: the JSON schema for `args`. Required fields, types and descriptions are here.
- `optionFields`: fields whose valid values come from the app (a channel, a project, an ad account).
- `needsAccount` and `accounts`: the accounts this person can run it with, each `{connectionId, name, whose, isDefault}`
  where `whose` is `yours` or `shared`.
- `canRun`, and `reason` when it is false.
- `pricing`: what a call costs beyond the flat fee, or null.

For each field in `optionFields` you need, call `action_options` with `integration`, `key` and `field` to get the
valid choices. Pass `args` with the values chosen so far, because earlier choices narrow later ones (the projects of
the chosen workspace). `query` searches when the list is long; `page` and `prevContext` move through pages;
`connectionId` picks the account to look in. Use the returned value, not the label, in `args`. This call asks the app
itself, so it also proves the account works.

## Run it

`action_run` with `integration`, `key`, `args` (matching `inputSchema`) and optionally `connectionId`.

**Which account it runs as.** Without `connectionId`, the person's default account for that integration is used, then
their first working own account. A shared account is chosen automatically only when they have none of their own and
exactly one is shared with them. With several shared accounts and none of their own, the call is refused and lists
them: ask the person which one, then pass its `connectionId`. When the person has more than one account (a personal
and a company login, two ad accounts), say which one you are about to use, since the result and its side effects
belong to that account.

**Confirm by kind.** This is the `controller-ai` confirmation rule applied to actions:

- `read` only retrieves or computes. Run it without asking.
- `write` creates or updates something, or sends a message. Before running, tell the person what will be written,
  where, and as which account, and wait for a yes. A message posted to the wrong channel can't be taken back.
- `destructive` deletes, cancels, overwrites, spends money, or starts a bulk send or campaign. Always confirm, and say
  plainly that it can't be undone.
- `null` kind: treat it as a write.

**Cost.** A direct run is charged to the organization's usage balance: a small flat fee per call, plus the provider's
cost for actions with `pricing`. A call the app rejected is still charged, because the call was made. So read the
schema first instead of probing with trial calls, and mention the cost before a run that `pricing` shows is expensive.

**Result.** `{integration, key, connectionId, status, output, error}`. `status` is `succeeded` or `failed`. On failure
read `error`: it is usually the app's own message (a missing permission in the app, an unknown id, a rate limit). Fix
the arguments and try again when the cause is clear. After a failed write, check with a read whether anything was
created before retrying, so you don't do it twice. A direct run leaves no workflow run behind, so there is nothing to
look up afterwards: report what happened from the result you have.

## When an action is blocked

A block is the platform working as intended. Don't look for another route to the same effect; tell the person what is
blocked, why, and who can fix it, then do the rest of the task.

| What you see | Cause | Who fixes it |
| --- | --- | --- |
| "... is turned off for your organization" (`INTEGRATION_TURNED_OFF`) | An admin turned the integration off. It is off for everyone, admins included. | An admin |
| "Your admin hasn't allowed you to run ..." (`INTEGRATION_NOT_ALLOWED`) | The admin's rules don't allow this person this action. | An admin |
| "You have no account for ..." | No working account of their own, and none shared for this action. | The person: connect one (`connections` skill). Or a teammate shares theirs. |
| "... isn't shared with you for ..." | A teammate's account is shared, but not for this action. | The account's owner |
| "Several accounts can run ..." | More than one shared account, none of their own. | You: ask, then pass `connectionId` |
| "fields that change with earlier choices ... Use it as a step in a workflow" | The action's form reshapes itself as it is filled in, which a single call can't express. | Use it in a workflow (`workflow-build`) |
| "isn't an action that can be run directly" | Not callable directly (`agentAttachable: false`), such as raw HTTP, email or webhook steps. | Use it in a workflow |
| "You have no remaining usage balance for this period" (`INSUFFICIENT_USAGE_BALANCE`) | The organization's balance is used up. | A plan change or more credit, usually an admin |
| The app returns 401/403 or "invalid token" | The account expired or lacks the permission in the app. | The account's owner reconnects (`connections` skill) |

In `integration_action_list`, an action that can only be a workflow step comes back with `can: []` and `blocked`
saying so (`fixedBy: "nobody"`): use it in a workflow instead. `blocked.fix`, when present, names the tool and
arguments that fix it, for example `connection_connect_url` with the `nodeSlug` to connect an account.

If a tool itself misbehaves (not a block, not the app's error), report it with `feedback_submit` and tell the person.

## The same action in workflows and agents

Whose permissions and account apply depends on where the action runs:

- Called directly: the person you are working for.
- As a workflow step: the workflow's owner, with the account the owner chose for the step; or, for steps set to each
  person's own account, the person the run acts for.
- As an agent's tool: the agent's owner, not the person chatting, unless the tool is set to the chatter's own account.

So an action the person can't run directly may still work inside a workflow or agent that was shared with them, and
the reverse. Building those belongs to `workflow-build` and `agent-build`.

## Admin rules

Settings → Integrations decides who may use each integration and action: an admin can turn an integration off or
allow and deny actions per person, group or role. Those blocks show up here as `access` on a search result, `blocked`
with `fixedBy: "an admin"`, or the refusals in the table above. Changing the rules (`integration_access_*`,
`integration_rule_*`, `integration_enabled_set`) is admin work, and the `sharing` skill explains how the rules decide
and what to check before changing one.

## Related skills

- `connections`: accounts, connecting a new one, expired accounts, sharing an account with teammates.
- `workflows`: run an existing multi-step automation. `workflow-build`: use actions as steps in a new one.
- `agent-build`: give an action to an agent as a tool.
- `integration-build`: build an integration for an app that isn't supported yet.
- `sharing`: the admin rules for integrations, and how to explain a block.
- `skills`: when a company skill links an action (`controller://action/<integration>/<key>`), run it as described here.
