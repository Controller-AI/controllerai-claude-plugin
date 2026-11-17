# Agent tools, skills and files

Read this before attaching, changing or removing anything on an agent.

## Contents

- What an agent can call
- Attach an integration action
- Attach a workflow flow
- Approvals
- Slack approval routes
- Change or remove a tool
- Company skills
- Files: knowledge, workspace, conversation

## What an agent can call

An agent reaches outside systems only through the tools on its list. There are two kinds:

- **Integration action**: one ready-made operation on a connected app, such as "Post message" in Slack or "Create
  task" in Asana. Best for a single lookup or a single write.
- **Workflow flow**: one flow of a workflow, called with the flow's inputs. Best when the work has fixed steps or
  business rules.

`agent_tool_list` with `agentId` shows the tools on the draft (for the owner), each with its `id`, name,
description and whether it asks for approval. The `id` is the `toolId` for updates and removal.

Built in, with nothing to attach: creating, reading, updating and listing artifacts; sharing a file with the
person; reading the result of a workflow run it started; and a private computer for reading and writing files and
running code. With memory on (`memoryEnabled`, see the skill's Memory section) it also gets `me__save`,
`me__replace` and `me__remove` for personal memory, and `team__save`, `team__replace` and `team__remove` where its
owner may change team memory. These don't appear in `agent_tool_list`. Files the agent writes on that computer are
scratch. They are gone when the session ends unless the
agent shares them, so instruct an agent that produces files to share the result.

The agent has no company brain tools.

## Attach an integration action

1. **Find the integration.** `integration_search` with `query` and `agentAttachable: true` returns integrations
   that have actions an agent can carry. Note the integration's slug.
2. **Find the action.** `integration_action_list` with `integration` and `agentAttachable: true`. Note the action's
   key and its `kind` (`read`, `write` or `destructive`). Not every action can be attached; one that can't is
   refused with "This action cannot be attached to an agent."
3. **Choose the account.** `connection_list` with `integration` shows the accounts the person owns or has been
   shared. Some actions need no account at all.
4. **Attach.** `agent_tool_action_add`:

| Argument | Meaning |
| --- | --- |
| `agentId` | The agent. |
| `integration` | The slug from step 1. |
| `action` | The key from step 2. |
| `connectionId` | The account to run on, for an action that needs one in fixed mode. |
| `connectionMode` | `fixed` (run on `connectionId`) or `caller` (run on the account of whoever is chatting). |
| `description` | When the agent should use this tool. |
| `requireConfirmation` | Whether each call waits for a human. See Approvals. |
| `slackRoute` | Where approval requests are posted in Slack. See below. |

The account rules, which the tool enforces:

- An action that needs an account, in fixed mode, requires `connectionId`.
- `caller` mode is only for actions that use an account, and takes no `connectionId`.
- An action that needs no account refuses a `connectionId`.

Choosing between the modes:

- **Fixed** makes everyone who chats with the agent act through one account. It is simple and works everywhere,
  including Slack channels and schedules. It also means a person with no access of their own to that app can now
  do, through the agent, whatever the tool allows. Choose the account and the action with that in mind, and tell
  the person which account the tool runs on.
- **Caller** makes each person act as themselves, so the app's own permissions apply. The tool is absent in shared
  places, and each person needs their own connected account.

Actions that need no account run on the platform's own service and charge the workspace's usage per call; the
price is in the tool's description.

## Attach a workflow flow

The workflow must be the builder's own, or one whose flows were shared with them. Get the flow id from
`workflow_outline` for your own workflow, or `workflow_get` for one shared with you.

`agent_tool_workflow_add`:

| Argument | Meaning |
| --- | --- |
| `agentId` | The agent. |
| `workflowId` | The workflow. |
| `flow` | The id of the flow to expose. |
| `description` | When the agent should use this tool. |
| `requireConfirmation` | Whether each call waits for a human. Default false. |
| `slackRoute` | Where approval requests are posted in Slack. |

How a workflow tool behaves:

- The flow's inputs are the tool's inputs, and its outputs are the result. Name and describe the flow's inputs well
  in the workflow; the agent fills them from those descriptions.
- The tool's name is generated. In the instructions, refer to it by the name `agent_tool_list` shows.
- On the draft rail it runs the workflow's development version. On the live rail it runs the workflow's latest
  published release, and it moves to each new release by itself. Publishing a workflow therefore changes every live
  agent that uses it, with no agent publish.
- A short run returns its result within the turn. A long one ends the agent's turn; when the run finishes, the agent
  is woken and continues in a new turn. Write the instructions so the agent tells the user the work has started
  rather than claiming a result it doesn't have yet.

Prove the flow by itself before attaching it (`workflow-build`). An agent that calls a broken flow only hides where
the fault is.

## Approvals

A tool with approval on pauses **each call**. The conversation's status becomes `waiting`, the request shows the
tool and its input, and a person approves or denies. After a denial the agent doesn't try again by itself.

Defaults when `requireConfirmation` is left out:

| Tool | Default |
| --- | --- |
| Integration action, kind `destructive` | Approval on |
| Integration action, kind `read` or `write` | Approval off |
| Workflow flow | Approval off |

So a write action (send an email, update a record) and any workflow run happen without a human unless you turn
approval on. Decide per tool:

- Reads: leave off. Approving every lookup makes the agent unusable.
- Writes inside the company that are easy to correct (a draft, a task): usually off, when the person agrees.
- Anything that reaches customers or the public, moves money, or can't be undone: on.
- A workflow that sends or writes: on, unless the workflow has its own review step.

Tell the person the setting for each tool in your summary. They are accepting what the agent may do unasked.

## Slack approval routes

By default the approval request appears in the conversation where the agent was asked. `slackRoute` also posts a
tool's requests to one Slack channel, so that a set of approvers can answer there. It is an object:

| Field | Meaning |
| --- | --- |
| `connectionId` | The Slack connection to post with (a number). Required. |
| `targetType` | `"channel"`. Required. |
| `channelId` | The Slack channel id. Required. |
| `channelName` | Optional display name. |
| `approvers` | Up to 8 Slack user ids who may answer. Left out or null: anyone in the channel may. |
| `enabled` | Default true. |

A route requires `requireConfirmation: true`; without it the call is refused. Routes are part of the published
version, so a new or changed route reaches live conversations with the next publish. Pass `slackRoute: null` to
`agent_tool_update` to remove a route.

## Change or remove a tool

`agent_tool_update` with `agentId`, `toolId` and at least one of `description`, `connectionId`, `connectionMode`,
`requireConfirmation`, `slackRoute`.

- `description`, `requireConfirmation` and `slackRoute` change the draft and go live with the next publish.
- `connectionId` and `connectionMode` on an action change the **live** agent at once. The result says so with
  `liveAuthorizationChanged`. Pointing a tool at a different account redirects what the published agent does from
  that moment, so confirm with the person first.

`agent_tool_remove` with `agentId` and `toolId` takes the tool off the draft. For an integration action the result
carries `liveAuthorizationRevoked: true`: the live agent can no longer call it from that moment, although the
published version still lists it until the next publish. Publish afterwards so the live agent stops trying a tool
it can't use, and update the instructions that mention it.

After removing a tool, test one request that used to need it and one that uses a tool you kept.

## Company skills

A company skill is a written method (see the `skills` skill). Attached to an agent, it becomes something the agent
can follow by itself.

- `agent_skills_get` with `agentId` returns `skillIds` (on the draft) and `available`, the skills that can be
  attached, each with `id`, `name` and `description`.
- `agent_skills_set` with `agentId` and `skillIds` (up to 50) replaces the whole list. `[]` removes all.

Rules:

- Only published skills that the agent's owner may use can be attached.
- The agent follows the skill with its own access, the same as its tools. A step that names a workflow or action
  the agent can't run fails for the agent, so check the skill's steps against the agent's tools.
- Draft conversations see the new list at once. Live conversations get it with the next publish.
- If the owner later loses access to a skill, the agent stops having it.

Attach a skill instead of pasting its text into the instructions: when the skill is updated and published, the
agent follows the new version.

## Files: knowledge, workspace, conversation

| Space | What it is | Changes take effect | Tool |
| --- | --- | --- | --- |
| `knowledge` | Reference material. Read-only for the agent. | With the next publish | `agent_knowledge_file_add` |
| `shared` (also called `runtime`) | Live data seen by all of the agent's conversations. | Immediately | `agent_workspace_file_add` |
| Conversation files | What a person uploads into one chat. | In that chat only | Not managed with these tools |

Both add tools take:

- `name`: letters, digits, dots, underscores and hyphens, starting with a letter or digit.
- `type`: `txt`, `md`, `json`, `csv`, `html` or `xml`. For anything else (a PDF, a spreadsheet), put the text or
  the data into one of these types and tell the person you did.
- `content`: the text, up to about 2 MB.
- `replace`: adding a name that already exists makes a numbered copy, unless `replace: true`. Pass it when you
  mean to update a file; otherwise the agent ends up with two versions and no way to tell which is right.
- `agent_workspace_file_add` also takes `space`: `shared` or `runtime` (the same thing).

The result gives the file's path as the agent sees it. Use that path when the instructions refer to the file.

Use knowledge for what the agent should know and quote: policies, product facts, a style guide, examples. Keep
files focused and named for their content, and say in the instructions when to consult each. Use workspace files
only for data that has to change between publishes.

`agent_file_list` with `agentId` lists files. Useful filters: `space` (`knowledge`, `shared`), `query`,
`folderPrefix`, `limit` (default 50, at most 200) and `cursor`. A `cursor` is valid only with the same filters as
the call that returned it. Conversation files are never listed.

`agent_file_remove` with `agentId` and exactly one of `path` or `fileId`, plus `space` (default `knowledge`). Take
the path from the list or from the add result, because a duplicate name may have been stored under a numbered name.
Removing a knowledge file takes effect with the next publish; removing a workspace file is immediate.
