# Publishing, sharing and running an agent

Read this before publishing an agent, sharing it, putting it on a schedule, turning it off or deleting it.

## Contents

- What publishing does
- Preflight
- Publish and check
- Updating a published agent
- Sharing
- Slack
- Schedules
- Turning off and deleting

## What publishing does

`agent_publish` takes a snapshot of the draft and makes it the live version. The snapshot holds the name, the
instructions, the tools with their descriptions, approval settings and Slack approval routes, the knowledge files,
the attached skills and the default model.

At the same moment:

- Every existing live conversation moves to the new version. People in the middle of a chat continue on the new
  instructions and tools.
- Approval requests still pending in those conversations expire. The action they were about is not run; the person
  has to ask the agent again.

That is why publishing is the person's decision, and why timing matters for an agent in use.

Versions can't be changed, and no tool makes an older one live again. A bad publish is corrected by fixing the
draft and publishing once more.

## Preflight

`agent_publish_preflight` with `agentId` checks the draft and every tool without publishing. It returns `tools` and
`hasBlockers`. Run it before every publish and read each tool's entry.

For an integration action, the flags and what to do:

| Flag | Meaning | Fix |
| --- | --- | --- |
| `actionMissing` | The action no longer exists. | Remove the tool, attach a replacement. |
| `connectionMissing` | It needs an account and has none. | `agent_tool_update` with `connectionId`, or `connectionMode: "caller"`. |
| `connectionInactive` | The account is expired or disconnected. | Reconnect it (the `connections` skill). |
| `connectionOwnerMismatch` | The account isn't one the owner may use. | Choose an account the owner owns or has been shared. |
| `connectionAppMismatch` | The account belongs to a different app. | Choose an account for this integration. |
| `connectionUnexpected` | An account is set on an action that takes none. | Attach the tool again without `connectionId`. |

Each entry also has `diagnostics`, a list of `{code, message}`. The messages say what is wrong in words; pass them
on to the person when you can't fix the cause yourself. Two codes are warnings and don't block:

- `schema_tier_changed`: the action's input definition changed since it was attached. Publishing picks up the new
  one; test the tool again.
- `integration_not_allowed`: an admin's rule doesn't let the owner use this action. The publish goes through, but
  the tool is left out of conversations. Tell the person; an admin decides (the `sharing` skill).

For a workflow flow, the entry names the workflow and flow (`workflowName`, `flowName`, `latestReleaseNumber`) and
flags:

| Flag | Meaning | Blocks? |
| --- | --- | --- |
| `neverPublished` | The workflow has no published release. | Yes |
| `flowUnpublished` | The published release doesn't contain this flow. | Yes |
| `workflowMissing`, `flowMissing` | The workflow or flow is gone. | Yes |
| `flowUnrunnable` | The flow can't be run as a tool. | Yes |
| `hasUnpublishedChanges` | The workflow has changes newer than its release. | No |

The first two are the common ones. Draft conversations run a workflow's development version, so everything works
in testing while the live agent would have nothing to run. Publish the workflow (`workflow-build`), then run
preflight again.

`hasUnpublishedChanges` deserves a sentence to the person even though it doesn't block: the live agent will run
the released version, which may behave differently from what you just tested on the draft rail.

## Publish and check

1. Preflight shows no blockers.
2. No approval request you care about is pending in live conversations.
3. The person asked for the publish.
4. `agent_publish` with `agentId`, and optionally `name` to label the release. It returns `agentVersionId`,
   `versionNumber` and `appUrl`. If something blocks, it refuses and changes nothing.
5. `agent_test` with `rail: "live"` and one realistic message, in a fresh conversation. Live conversations run
   the published version and the released workflows, so this is the first real proof of what users get. The same
   warning applies as for draft tests: tools run for real.
6. `agent_version_list` with `agentId` shows the versions; `isLive` marks the live one.

`agent_get` returns `hasUnpublishedChanges` for the owner. Check it before publishing: an unchanged draft doesn't
need a new version, and publishing it would still interrupt pending approvals.

## Updating a published agent

1. Change the draft: instructions, tools, skills, knowledge.
2. Test on the draft rail.
3. Publish any workflow the agent depends on, if it changed and the person agreed.
4. Preflight, then publish the agent.
5. Test once on the live rail.

Some changes need no agent publish because they reach the live agent at once (the "Live immediately" column in the
skill's main file: a tool's account, removing an action tool, workspace files, on/off, visibility and shares, a new
workflow release). Say so when you make one. The person may assume nothing reaches users until a publish.

## Sharing

A new agent is private: only its owner can use it. Sharing needs a published agent, since there is nothing for
others to talk to before that. All sharing is immediate and is done by the owner.

**Everyone.** `agent_visibility_set` with `agentId` and `value`:

- `organization`: every member of the workspace can chat with the agent.
- `private`: back to the owner and the people shared one by one. Teammates' access ends at once, including chats
  that are running.

**One person.** `agent_share_add` with `agentId` and `userId` (from `member_list`). They can chat with it in the app
and in Slack, and they get an email the first time. `agent_share_remove` with the same arguments ends their access;
their running chats stop, unless the agent is shared with everyone.

**See the current state.** `agent_share_get` with `agentId` returns `visibility` and `people`.

Agents can't be shared with groups. For a team, either share with everyone or add its members one by one.

What sharing means for the people who get it:

- They chat with the published version. They never see the draft, and they can't edit, publish or share.
- Their conversations are their own. Nobody else, the owner included, reads them through these tools.
- Fixed-account tools run on the account the builder chose, so each person acts through that account. Review the
  tool list with that in mind before sharing widely: what can someone now do that they couldn't do before?
- Caller-mode tools run on each person's own account, and they need one connected.

## Slack

An agent can be used in Slack: in direct messages, in channel threads, and, when its owner allows specific places,
by starting threads itself. Its owner sets this up in the Controller AI app. No tool here places an agent in Slack,
so after publishing, tell the person that this step is theirs to finish in the app.

For the design it matters that a direct message is private (the agent acts for that person) while a channel thread
is shared (the agent uses only its own access, without caller-mode tools).

## Schedules

A schedule sends the agent a fixed message at set times. Each time, the published agent gets the message in a **new
live conversation**. The run counts as a shared place: it runs as the agent's owner with the agent's own access,
and caller-mode tools aren't available.

Only the owner manages schedules, and the agent must be published. An agent can have up to 10.

`agent_schedule_create`:

| Argument | Meaning |
| --- | --- |
| `agentId` | The agent. |
| `name` | A short name. It also appears in the titles of the runs. |
| `message` | What the agent is told each time. |
| `cron` | Five-field cron expression. At most once every 15 minutes. |
| `timezone` | IANA timezone the cron is read in, for example `Europe/Berlin`. |
| `model` | Optional model for these runs. Leave out for the agent's default. |
| `enabled` | Optional; a schedule can be created switched off. |

Writing a schedule well:

- **The message is the whole brief.** Nobody is in the conversation to answer questions. Write it as a complete
  request: what to produce, from what, and where to put it ("Summarise yesterday's new support tickets by topic
  and post the summary to the support channel").
- **Say where the result goes.** A run that only replies in its own conversation is seen by nobody but the owner.
  The agent needs a tool that delivers: a Slack post, an email, a record update, or an artifact.
- **Mind approvals.** A tool that asks for approval stops the run until someone answers. For unattended runs,
  give such tools a Slack approval route so the request reaches people, or leave them out of the scheduled job.
- **Ask for the timezone.** "Every weekday at 9" means the person's 9, not the server's.
- **Runs don't wait for each other.** Every tick starts a run, even while the previous one is still going. Choose
  an interval longer than the job takes.
- **Every run spends usage.** Tell the person before creating a frequent schedule.

Managing schedules:

- `agent_schedule_list` with `agentId`: each schedule with `scheduleId`, `cron`, `timezone`, `enabled`,
  `lastFiredAt`, `lastConversationId`, `lastStatus` and `lastError`.
- `agent_schedule_update` with `agentId`, `scheduleId` and the fields to change. The others keep their values.
  `enabled: false` pauses it.
- `agent_schedule_run` with `agentId`, `scheduleId`: runs it once now. It returns before the run starts and is
  refused for a schedule that is switched off. Use it to prove a new schedule instead of waiting for the first
  tick, with the person's agreement, since it does the real work.
- `agent_schedule_delete` with `agentId`, `scheduleId`. Conversations it started remain.

Reading a run: `agent_schedule_list` gives `lastStatus` and `lastConversationId`. A `lastStatus` of `failed` comes
with `lastError`, for instance when the agent is turned off or the workspace is out of usage. Read what the agent
did with `agent_conversation_history` and that conversation id, or find the run in `agent_conversation_list`.

## Turning off and deleting

`agent_set_enabled` with `agentId` and `enabled`:

- `false` stops live use immediately, for everyone and for schedules. In lists the agent shows as `paused`.
- The draft, the versions, the shares and the schedules stay as they are. The owner can still test on the draft
  rail.
- `true` brings it back as it was.

It doesn't touch the draft and needs no publish. Use it when something is wrong with a live agent and you need time
to fix it, or when the person wants a break from it.

`agent_delete` with `agentId` removes the agent: it disappears from lists, its conversations are stopped and its
shares are removed. The tool asks for no confirmation and none of these tools restores an agent, so confirm with
the person, by name, before calling it. When they hesitate, turn it off instead.
