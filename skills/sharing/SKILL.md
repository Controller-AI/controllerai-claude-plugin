---
name: sharing
description: Sharing and access in Controller AI: who can use what, and how to change it. Use when someone asks to share, unshare, give access, make public or private, "why can't I see or run this", "not shared with you", who has access, groups and members, admin rights or integration rules (Settings → Integrations), and whenever a list item is blocked or a skill step has canRun false.
---

# Sharing

Everything in Controller AI has one owner: the person who made it. Nobody else can see or use it until the owner
shares it. A share gives use, never ownership: the people it reaches can run, chat, view or follow, but they can't
see inside, edit, publish or share it further.

Three things decide whether a person can do something:

1. **Is it theirs or shared with them?** Directly, through a group they are in, or with everyone in the workspace.
2. **Is it in a usable state?** Published, not paused, account not expired.
3. **For integration actions: do the admins' integration rules allow it,** and is there an account to run it with?

Lists already answer this for the person asking. Each item's `relation`, `via`, `can`, `blocked` and `scope` say how
it reached them and what they may do (the `controller-ai` skill defines these fields). Start there before reading
sharing settings.

## What can be shared with whom

| Resource | A person | A group | Everyone in the workspace | Other |
| --- | --- | --- | --- | --- |
| Workflow (per flow) | yes | yes | no | another member's agent |
| Agent | yes | no | yes | |
| Connection (per action) | yes | yes | yes, if the owner is an admin | |
| Skill | as a maintainer (edit) | yes | yes | |
| Artifact | yes | yes | yes | a public link, if the workspace allows it |
| Metric (`view` or `record`) | yes | yes | yes | |
| Brain Space (`viewer` or `approver`) | owner | yes | tier: `everyone` | workspace admins manage Spaces (`space_*`) |

People are named by `userId` (from `member_list`) and groups by `groupId` (from `group_list`). Look these up; don't
guess an id from a name.

## Members and groups

- `member_list` returns the active members: `userId`, `name`, `email`, `role` (`admin` or `member`).
- `group_list` returns the groups: `groupId`, `name`, `memberIds`. Any member can read it.
- Only admins change groups: `group_create` (`name`, optional `memberIds`), `group_update` (`groupId`, with `name`
  and/or `memberIds`) and `group_delete` (`groupId`).

`memberIds` in `group_update` is the complete new list, not an addition: read the group first, then send everyone
who should be in it. Access follows membership at once, so adding someone to a group gives them everything shared
with that group, and removing them takes it away. Deleting a group ends every share and rule that names it; say so
before doing it.

Sharing with a group is usually better than sharing with people one by one, because access then follows the team as
people join and leave.

## Workflows

A workflow is shared per flow, and only its owner can share it. It has to be published first, because people run the
published release.

- `workflow_share_get` (`workflowId`): the published flows, the current shares, and the agents it could be shared
  with.
- `workflow_share_set` (`workflowId`, `principalType`: `user`, `group` or `agent`, `principalId`, optional
  `flowIds`). Leave `flowIds` out to share every published flow, including ones published later. Calling it again
  for the same person, group or agent changes which flows they get.
- `workflow_share_remove` (`workflowId`, `shareId` from `workflow_share_get`).

What a share gives a person or group: they can run the shared flows, see the run view (the flows, their inputs and
outputs, and their own recent runs), and add those flows to their own agents as tools. They never see the steps, the
accounts used, the draft or other people's runs. Sharing with an agent lends the flows to everyone who can use that
agent. The owner's own agents can already run every flow.

A shared flow runs as the owner's automation, on the accounts the owner chose (the `workflows` skill explains the
exception for steps on each person's own login). Tell an owner this before they share a flow that posts or writes:
others will be acting through the owner's accounts.

## Agents

Only the owner shares an agent, and it has to be published.

- `agent_share_get` (`agentId`): `visibility` (`private` or `organization`) and the people it is shared with.
- `agent_share_add` (`agentId`, `userId`) and `agent_share_remove` (`agentId`, `userId`).
- `agent_visibility_set` (`agentId`, `value`: `private` or `organization`). `organization` lets every member chat
  with it; `private` ends that and keeps the direct shares.

A shared agent can be chatted with, in the app and in Slack. It works with its owner's access: its tools and skills
are the owner's, so sharing an agent lets people act through what the owner set up. Agents can't be shared with a
group; use `organization` or add people.

## Connections

A connection is shared per action, with a person, a group or everyone, through `connection_share_get`,
`connection_share_set` and `connection_share_remove`. Sharing an account lets others act as that account in the app, in their own workflows, agents and
`action_run`, for the shared actions only. Only the owner adds or widens a share; an admin can narrow or remove one;
sharing with everyone needs an owner who is an admin. The `connections` skill has the tools, arguments and limits.

## Skills

A skill has maintainers: its owner and the named people they add. Maintainers edit, publish and share it, and add or
remove other maintainers; each person added gets an email. Use is shared with the whole workspace or with groups,
never with individual people. Maintainers change both, or an admin when the skill is already shared.

- `skill_share_set` (`skillId`; `sharing`: `only_me`, `organization` or `groups`, with `groupIds` for `groups`;
  `maintainerIds`: every maintainer besides the owner, from `member_list`). Pass either or both; what you leave out
  stays as it is. `only_me` means only its maintainers.
- The current settings are in the `skill` object that `skill_get` and `skill_load` return (`sharing`, `groupIds`,
  `maintainerIds` with the owner first).

Sharing gives use: people can load and follow the skill, and their agents can carry it. It doesn't let them edit;
making them a maintainer does.
It takes effect only once the skill is published. Sharing a skill doesn't share the workflows and accounts its steps
name; each of those needs its own share, or the people following it will be stopped at that step.

## Artifacts

An artifact is shared for viewing only, and only its owner changes sharing, with `artifact_share_get` and
`artifact_share_set`: `private`, `organization` or `public` (a link that opens without signing in), plus named
people and groups. The `userIds` and `groupIds` lists replace rather than add. A new artifact starts private. The
`artifacts` skill has the details, including how public links behave.

## Metrics

A metric starts private to its owner and is shared as `view` (read and query) or `record` (also record observations)
with people, groups or everyone in the workspace. Its owner, or an admin when the metric is shared, manages sharing
with `metric_share_get` (`key`) and `metric_share_set` (`key`, optional `everyone`: `none`, `view` or `record`,
`people`: `[{id, access}]`, `groups`: `[{id, access}]`). The `people` and `groups` lists replace the current ones when
given. For a Cube metric, people it is shared with read live data through its owner's Cube connection. See the
`metrics` skill.

## Integration rules

Separately from sharing, admins decide who may run which integration actions (Settings → Integrations). For one
person and one action the decision goes in this order:

1. The integration is turned off: nobody can run it, admins included.
2. A deny rule covers this person and action: refused. Deny always wins over allow.
3. If the integration has allow rules of its own, only they count. Otherwise the workspace-wide allow rules count.
   No allow that covers the person: refused.

A new workspace has one workspace-wide rule that allows everyone everything. The step people get wrong is the third:
the first allow rule added to an integration (say, allow the Sales group) makes that integration Sales-only, because
its own rules now replace the workspace-wide allow for it. Likewise, deleting the workspace-wide allow rule blocks
every integration that has no allow rules of its own. Before changing rules, read the current ones
(`integration_access_get`), tell the admin who gains and who loses access, and confirm. Changes apply at once.

The rules check whoever the action runs for: the caller for `action_run`; the workflow's owner for a step with a
fixed account; the runner for a step on each person's own login; the agent's owner for an agent's tool. A shared
connection never gets around a rule.

Admins manage rules with these tools (other members are refused):

- `integration_access_list`: every integration with whether it is on, plus the workspace-wide rules.
- `integration_access_get` (`integration`): its rules and, per action, who is allowed.
- `integration_enabled_set` (`integration`, `enabled`).
- `integration_rule_add` (`effect`: `allow` or `deny`; `appliesTo`: `everyone`, `user`, `group` or `role`;
  `principals`: the userIds, groupIds, or `admin` / `member`; optional `integration`, left out for a workspace-wide
  rule; optional `actions`, left out for all actions). A workspace-wide rule always covers all actions.
- `integration_rule_update` (`ruleId` plus the same fields; it replaces the rule) and `integration_rule_delete`
  (`ruleId`).

Members see the effect without these tools: an action's `blocked` in `integration_action_list`, `canRun` and
`reason` in `action_describe`, and the `reason` on a skill's `uses`.

## What admins can and can't do

Check the role with `account_status` (`user.organizationRole`) before offering an admin-only change.

| Area | An admin can | An admin can't |
| --- | --- | --- |
| Groups | Create, rename, set members, delete | |
| Integrations | Turn on or off, add, change and delete rules | Run an integration that is turned off |
| Connections | See any member's sharing; narrow or remove shares | Add or widen a share on someone else's account |
| Skills | Edit, publish and re-share a skill that is shared | See or touch a private skill |
| Artifacts | Read the sharing of a shared artifact | Change someone else's sharing |
| Agents | In workspaces set up for it, see and chat with every agent (`relation: "admin"`) | Edit, publish or share someone else's agent |
| Metrics | Edit, delete and re-share a metric that is shared | See or touch a private metric |
| Brain Spaces | Create, update, delete Spaces and sections (`space_*`), clear page history | |
| Workflows | | See, run or share someone else's workflow without a share |

Being an admin is not a way around ownership. When an admin asks for something only an owner can do, name the owner.

## Making a sharing change

1. Find the item in its list and check `can` includes `share` (for a skill, `canPublish` in `skill_get`). If it
   doesn't, this person can't share it; tell them who owns it.
2. Read the current sharing with the resource's `_share_get` tool (for a skill, `skill_get`), so you change it
   instead of overwriting it.
3. Resolve the people and groups to ids with `member_list` and `group_list`. If a name matches more than one person,
   ask.
4. Say what the change gives and to whom ("the Sales group will be able to run the Weekly report flow, which posts
   with your Slack account"), and wait for a yes. Sharing changes who can act, so it always gets confirmed; removing
   a share can stop other people's work immediately.
5. Make the change, then tell the person what is now shared with whom.

If the thing isn't published yet, publishing comes first (workflows, agents) or the share stays without effect
(skills). Publishing is the owner's call (a maintainer's, for a skill); ask before doing it.

## Explaining "not shared with you"

When someone can't see or use something, find the cause and give them one sentence with the reason and the person
who can fix it. Don't try another route to the same result.

| What you see | What to tell the person |
| --- | --- |
| The item isn't in their list at all | It hasn't been shared with them, or doesn't exist. They ask its owner to share it. |
| Workflow blocked: not published yet, or no shared flow is in the published release | The owner (named in `fixedBy`) needs to publish it, or share a flow that is published. |
| Workflow or agent blocked: paused or turned off by its owner | The owner turned it off; ask them. |
| A flow they expected is missing from a shared workflow | The share covers only some flows (`scope`); the owner can add the flow. |
| Connection `expired` | Their own: they sign in again (the `fix` on the item). A shared one: its owner signs in again, or they connect their own account. |
| Action blocked: no account | They connect their own account, or ask a teammate to share one for this action. |
| Action blocked by an admin rule, or the integration is off | Only an admin can change that. |
| Skill step with `canRun` false | The `reason` says which of the above applies to the workflow, action or skill it names. |

When the fix is the person's own (`fixedBy` is `"you"`), offer to do it. When it is someone else's, give the name
and what to ask for, in words they can forward: "Ask Dana to share the Weekly report flow of Sales reports with
you."

## Related skills

- `controller-ai`: the list fields (`relation`, `via`, `can`, `blocked`, `scope`).
- `connections`, `workflows`, `agents`, `artifacts`, `metrics`, `skills`, `brain`: using each resource once it is shared.
- `skill-write`, `workflow-build`, `agent-build`: publishing, which sharing depends on.
