---
name: connections
description: Connections in Controller AI, the signed-in app accounts (Slack, Google, a CRM, an ads account) that integration actions, workflows and agents run as. Use when the person asks which accounts are connected, wants to connect, reconnect, rename, share or remove an account, when something fails for a missing, expired or unshared account, or when it matters which account an action will use.
---

# Connections

A **connection** is one signed-in account for one integration: a person's Slack login, the company's CRM API key, an
ads account. Integration actions, workflow steps and agent tools run as a connection, and can only do what that
account is allowed to do in the app. A person can have several connections for the same integration (a personal and a
company login).

A connection belongs to the person who connected it. Nobody else can use it until the owner shares it, and a share can
cover every action of the integration or only some of them, for example "Post message" but not "Delete message". So
for each person an account is either **theirs** or **shared with them**, and a shared one may be usable for some
actions only.

Credentials never pass through the conversation. The person signs in, or types an API key, on a Controller AI page.
Don't ask for a password, key or token in chat, and if someone pastes one, don't use it; point them to the connect
link instead.

## See what the person has

`connection_list` returns their own accounts and those shared with them, working ones first. Filter with
`integration` (a slug from `integration_search`), `query` (words in the name, account or integration) or `relation`
(`mine`, `shared`, `all`). It uses the shared list
shape (the `controller-ai` skill explains the fields). What is specific to connections:

- `connectionId`, `name`, `integration` (its slug) and `isDefault`.
- `relation`: `owner` or `shared`. A shared account can reach someone more than one way, so `via` may list a person,
  a group and everyone at once.
- `scope`: `"all"`, or `{granted: [action keys]}` when the share covers only those actions.
- `status`: `live` or `expired`.
- `can`: their own get `use`, `reconnect`, `edit`, `share`, `delete`; shared ones get `use` only.

Use `connectionId` from here wherever a tool asks for an account, such as `action_run`.

When describing accounts to the person, say whose each one is and what it is good for: "your Slack account", "the
Marketing team's Meta Ads account, shared with you through the Marketing group, for reports only".

## Connect a new account

1. Find the integration's slug with `integration_search`.
2. `connection_connect_url` with `nodeSlug` returns a `url`. Show it to the person as a link and ask them to finish
   there. The page handles whatever the app needs: a sign-in window for apps like Slack or Google, or a form for an
   API key. The link works once and expires after 30 minutes; make a new one if it lapsed.
3. Confirm with `connection_list` filtered by `integration`. Don't assume it worked: the person may have closed the
   page.

The tool refuses when the integration needs no account, when an admin's rules don't let this person use the
integration (an admin fixes that), or when the integration has been retired. For an integration the company built
that signs in through the provider (OAuth), the page may say an OAuth app must be set up first; `integration-build`
explains that.

## Expired accounts

`status: expired` means the app stopped accepting the stored login: the token was revoked, a password changed, or
access was removed in the app. Everything bound to that account fails until someone signs in again.

Who does that depends on whose it is:

- **Their own** (`blocked.fixedBy: "you"`): they reconnect.
- **Shared** (`blocked.fixedBy` is the owner's name): only the owner can reconnect it. Tell the person who to ask. If
  they need it now and may use the integration, they can connect an account of their own instead.

To reconnect their own, call `connection_connect_url` with `nodeSlug` and the expired account's `connectionId` (the
item's `blocked.fix` has both). Show the link and ask them to sign in again. The same connection is updated in place:
it keeps its name, default status, shares, and every workflow step and agent tool that uses it. Confirm with
`connection_list` that it is `live`.

Sign in with the same account as before. For some apps (Slack, for one) a different account or workspace is refused,
because everything bound to the connection expects the original one. To add a different account, connect a new one
instead (leave out `connectionId`).

## Defaults

The first account a person connects for an integration becomes their default. The default is what runs when no
account is named: direct action runs, and workflow or agent steps set to each person's own account. Change it with
`connection_update` and `isDefault: true`; the previous default is cleared automatically. The same tool renames an
account with `displayName`, which helps when two accounts of one app are hard to tell apart. Only the owner can update
a connection, and a shared account is never someone's default.

## Share an account

Sharing lends an account to teammates for use in their own action runs, workflows and agents. They act in the app as
that account, so what they do there appears as done by its owner. Share the narrowest set of actions that covers the
need, and confirm with the person before sharing: who gets it and for which actions.

1. `connection_share_get` with `connectionId` shows the current `shares`, the `actions` that can be granted (keys for
   actions and triggers), and what this person may do: `canAdd`, `canShareWithEveryone`, and `notShareableReason` when
   it can't be shared at all.
2. `connection_share_set` adds or replaces one share: `principalType` (`user`, `group` or `everyone`), `principalId`
   (a user id from `member_list` or a group id from `group_list`; omit for everyone), and `actionKeys` (keys from step
   1; omit to grant every action). Calling it again for the same person or group replaces that share's actions, so
   send the full set you want, not only the addition.
3. `connection_share_remove` with `connectionId` and `shareId` ends a share. Workflow steps and agent tools of others
   that used the account stop working at once, so say that before removing.

What limits sharing:

- Only the owner can share an account or widen a share.
- Sharing with everyone needs an owner who is also an organization admin. Others share with people or groups.
- The account of a personal integration (one someone built for themselves, slug `u<id>_...`) can't be shared until the
  integration is published to the workspace.
- People an account is shared with can't share it onward, and can't see its share list.

A share is checked each time the account is used, together with the admin's rules for the integration. A person needs
both: the rule allowing them the action, and an account that covers it.

## Delete an account

`connection_delete` with `connectionId` removes the connection from Controller AI. Only the owner can. Workflow steps
and agent tools set to it lose their account immediately, and people it was shared with lose it too. Before deleting,
tell the person what will stop working and confirm; it can't be restored, only connected again as a new account.
Deleting here doesn't necessarily remove Controller AI's access inside the app; if the person wants that, they remove
it in the app's own security settings.

## What an admin can and can't do

An organization admin governs use, not the accounts themselves:

- Can decide who may use each integration and action, and turn an integration off (see `sharing`).
  A person who isn't allowed to use an integration can't connect an account for it.
- Can open `connection_share_get` for any account in the workspace, narrow a share to fewer actions, or remove one.
- Can't widen a share, add a new one, rename, set as default, reconnect or delete someone else's account. Those stay
  with the owner.
- Can't use a teammate's account unless it is shared with them like anyone else.
- Doesn't see teammates' accounts in `connection_list`; it shows only their own and those shared with them.

When an owner has left the organization, their accounts stop being available to the people they were shared with. The
fix is for someone else to connect the account and re-point what used it.

## Related skills

- `integration-actions`: find and run actions with these accounts; why an action is blocked.
- `sharing`: groups, admin rules for integrations, and how sharing works across all resources.
- `workflow-build`, `agent-build`: choose the account a step or tool runs as.
- `integration-build`: connect and test an integration the company is building, including its OAuth app.
