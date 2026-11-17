---
name: agent-build
description: Build or change Controller AI agents - create an assistant, agent, bot or copilot, write its instructions, attach tools (integration actions, workflows), approvals, company skills and knowledge files, test, publish, share, schedule, turn off or delete it. Use whenever someone wants to make an agent, give one a tool or skill, or fix how it behaves. To only chat with an agent, use agents.
---

# Building agents

An agent is an assistant people chat with. You build one by writing its instructions and attaching what it may use.
It suits work that needs judgment and conversation: answering from reference material, deciding which of several
actions fits a request, working through a file with someone.

Only an agent's owner can change it. Everyone else gets "Agent not found" from the tools in this skill.

## The parts

| Part | What it is | Tools |
| --- | --- | --- |
| Instructions | Markdown that tells the agent its role, when to use each tool, and how to answer. | `agent_create`, `agent_update` |
| Tools | Integration actions and workflow flows the agent may call. Nothing else reaches outside systems. | `agent_tool_*` |
| Skills | Company skills the agent follows. | `agent_skills_get`, `agent_skills_set` |
| Knowledge | Reference files the agent reads. | `agent_knowledge_file_add` |
| Workspace files | Live data files shared by all of the agent's conversations. | `agent_workspace_file_add` |
| Memory | Short facts the agent saves in chats: about each person, and for the whole team. Off until turned on. | `agent_update` (`memoryEnabled`) |

Every agent also gets, without setup: a private computer for files and code, the ability to create and update
artifacts, and a way to share a file with the person. It does **not** get the company brain; if it must know company
facts, give them as knowledge files or through a tool.

## Draft and live

An agent has one **draft** that you edit and a series of published **versions**. One version is live, and that is
what everyone the agent is shared with talks to. Editing never changes what they get; publishing does.

Conversations run on one of two rails:

| | `rail: "draft"` | `rail: "live"` |
| --- | --- | --- |
| Who | The owner only | The owner and everyone it is shared with |
| Instructions, tools, skills, knowledge | The current draft | The live version |
| Workflow tools run | The workflow's development (unpublished) version | The workflow's latest published release |
| Integration actions | Real, on the real account | Real, on the real account |

So the draft rail is where you test, but it is not a sandbox: an action that posts a message posts it.

Some changes skip the draft and take effect on the live agent at once. Know which, because there is no "test first"
for them:

| Waits for `agent_publish` | Live immediately |
| --- | --- |
| Name and instructions | Turning the agent on or off |
| Tools added, their descriptions and approval settings | Which account a tool runs on (`connectionId`, `connectionMode`) |
| Skills | Removing an action tool (the live agent can no longer call it) |
| Knowledge files | Workspace files |
| Memory on or off (`memoryEnabled`) | What the agent saves to memory |
| | Visibility and shares |
| | A new release of a workflow the agent uses |

## Where the agent runs, and whose access it uses

A tool runs on the account its builder chose (`connectionMode: "fixed"`), or on the account of whoever is chatting
(`connectionMode: "caller"`).

- In a **private** conversation (the app, a Slack direct message, a conversation through this connector) the agent
  acts for the person chatting. Caller-mode tools use that person's account.
- In a **shared** place (a Slack channel thread, a scheduled run) the agent has only its own access. Caller-mode
  tools are left out of its tool list there.

Decide early where the agent will be used. An agent meant to post in a channel on a schedule needs fixed accounts.
An agent that reads each person's own calendar needs caller mode and private conversations.

## Before you build

1. **Is there already one?** `agent_list` with `relation: "mine"`, and a search of the shared ones. Changing an
   existing agent beats a near-duplicate.
2. **Is an agent the right shape?**
   - Fixed steps that run the same way every time, on a trigger or a button: a workflow (`workflow-build`). An agent
     can then call it as a tool.
   - A written method that people and their AI follow themselves: a company skill (`skill-write`).
   - Judgment, conversation, choosing among tools, working with files: an agent.
3. **What does the person want?** Get the purpose in one sentence, who will use it and where (app, Slack, a
   schedule), what it must be able to do, and what it must never do without a human. Ask when these aren't clear;
   they decide the tools and the approvals.

## Design

Work out four things before calling a tool.

- **Purpose.** One job, stated as an outcome: "answers shipping questions from the policy docs and opens a ticket
  when it can't". Agents with one clear job choose tools well; a do-everything agent guesses.
- **Tools.** List each thing the agent must do in an outside system and map it to one integration action or one
  workflow flow. Use an action for a single operation (look up a record, post a message). Use a workflow when the
  step has fixed logic, several steps, or business rules that should give the same result every time; keep those
  rules out of the instructions, where the agent would have to re-derive them on each run. Attach only what the job
  needs: every extra tool is another wrong choice the agent can make.
- **Knowledge and skills.** Reference text the agent should quote goes in knowledge files. A method the company
  already wrote as a skill gets attached, not copied into the instructions, so it stays in one place.
- **Approvals.** For each tool that sends, writes, spends or deletes, decide with the person whether a human must
  approve each call. See Tools below for the defaults.

Tell the person the design in a few lines and get agreement before you build.

## The build loop

1. **Create.** `agent_create` with `name` and `instructions`. This makes a private draft; nothing is live.
2. **Attach tools.** Integration actions with `agent_tool_action_add`, workflow flows with
   `agent_tool_workflow_add`. Read `references/tools.md` first.
3. **Attach skills and knowledge.** `agent_skills_set`, `agent_knowledge_file_add`.
4. **Read it back.** `agent_get` and `agent_tool_list` show what the draft holds now.
5. **Test on the draft rail.** `agent_test` with `rail: "draft"`. Fix and repeat.
6. **Publish**, when the person asks to ship. `agent_publish_preflight`, fix the blockers, `agent_publish`. Read
   `references/publishing.md` first.
7. **Check live.** One fresh `agent_test` with `rail: "live"`.
8. **Share, schedule, place in Slack**, as the person asked.
9. **Present.** `agent_present`, and pass on the card.

To change an existing agent, the loop is the same from step 2: edit the draft, test on the draft rail, publish.

## Instructions

`agent_create` and `agent_update` take `instructions` as Markdown. `agent_update` replaces the whole text, so read
the current text with `agent_get`, change it, and send it all back. `name` can be changed the same way.

Write for the agent as you would brief a capable new colleague. A structure that works:

```markdown
You are <role> for <who uses it>. You own <outcome>.

## Tools
- <tool>: use when <situation>. Pass <inputs, in the user's terms>. It returns <result>; <what to do with it>.

## Judgment
- <a threshold or boundary, and the reason for it>
- <what needs a question to the user first>
- <what must never happen>

## Answers
- <tone, length, format>

## When something fails
- Say what failed and what you were trying to do.
- Retry a read once. Before repeating a write whose outcome is unclear, check whether it happened.
- If an account needs reconnecting, name the app.
```

What makes instructions work:

- **Say when to use each tool, and when not.** The agent picks tools from their descriptions and from this text.
  "Use the order lookup for any question that names an order number" is better than "you can look up orders".
- **Give reasons.** "Ask before refunding more than the order total, because finance reviews those by hand" lets
  the agent handle the case you didn't list.
- **Write for the user's world.** The people chatting don't know about flows, versions or tool ids, and the agent
  shouldn't talk about them.
- **Cut what doesn't change behaviour.** A sentence the agent would follow anyway is noise.

## Tools

Full detail is in `references/tools.md`: finding actions and flows, each argument, account modes, Slack approval
routes, changing and removing tools. The essentials:

- **Integration action**: `agent_tool_action_add` with `agentId`, `integration`, `action`, and either a
  `connectionId` or `connectionMode: "caller"` when the action needs an account.
- **Workflow flow**: `agent_tool_workflow_add` with `agentId`, `workflowId`, `flow`. The flow's inputs become the
  tool's inputs. The tool follows the workflow's latest published release.
- **`description`** on either is the text the agent uses to decide when to call the tool. Write it as a "use when".
- **Approval**: `requireConfirmation: true` pauses every call for a human yes or no. If you leave it out, **only
  destructive integration actions ask**. Actions that read or write, and all workflow tools, run without asking.
  That default lets an agent send messages and change records by itself, so set it deliberately for anything that
  sends, writes, spends or deletes, and tell the person what you chose.

## Skills, knowledge and files

- **Skills.** `agent_skills_get` returns the `skillIds` on the draft and the `available` skills.
  `agent_skills_set` with `skillIds` **replaces the whole list** (`[]` removes all), so send the ones to keep along
  with the new one. Each must be a published skill the agent's owner may use. The agent follows a skill with the
  agent's own access, as with its tools.
- **Knowledge.** `agent_knowledge_file_add` with `agentId`, `name`, `type`, `content`. Text types only: `txt`, `md`,
  `json`, `csv`, `html`, `xml`. It goes into the draft and ships with the next publish. The agent can read it, not
  change it.
- **Workspace files.** `agent_workspace_file_add` for data that every conversation should see and that changes
  without a publish. It is live the moment you add it, so treat it as a change to the running agent.

`references/tools.md` covers names, replacing, listing and removing files.

## Memory

With memory on, the agent remembers things between conversations. There are two kinds:

- **About you**: what each person tells it about themselves, their work and how they like it to work. Each person
  has their own, and only the agent's conversations with that person use it.
- **Team memory**: facts for everyone who uses the agent, such as where the team keeps its docs or a naming rule.

The agent saves, corrects and forgets entries itself during a chat, and says so when it does. Nothing is learned in
the background. Entries are short sentences, up to 100 per memory, and the agent never saves passwords, keys or
payment details.

Who can change what:

- **Personal memory** is saved in private conversations: a chat in the app, a Slack direct message with a matched
  member, or a conversation through this connector. Slack channel threads and scheduled runs act for no one in
  particular, so they get no personal memory.
- **Team memory** can be changed only by the agent's owner, in their own private conversation. Everyone else,
  Slack channels and schedules read it.

Turn it on with `agent_update` and `memoryEnabled: true`. It changes the draft; publish to turn it on for the live
agent. The draft (Test) and the live agent keep **separate** memories, and nothing is copied on publish, so team
facts saved while testing are not in the live agent.

The owner can also manage team memory directly, without a chat: `memory_list` with `agentId` (and `env: "test"` for
the draft) shows it, `memory_add` with `agentId`, `about: "team"` and `env` adds a fact, and `memory_update` /
`memory_remove` change or delete one entry. Use this to give a newly published agent the team facts it needs (`env:
"live"` is the default), and confirm each fact with the owner before saving it.

Use memory for what the agent learns from people as it goes. Put what it must always know into the instructions or
knowledge files, and records the agent keeps track of (a ledger, a status per customer) into a workflow's data
collection with flows as its tools (`workflow-build`). People see and edit what an agent remembers about them from the
Memory button next to Chats on the agent's page, or in Settings → Memory. Tell the person this when you turn it on.

## Models

Each agent has a default model, set in the app; these tools don't change it. `agent_test`,
`agent_conversation_create` and `agent_schedule_create` accept a `model` to override it for that one conversation
or schedule. Leave `model` out unless the person asks for a specific one: ids change, and an unsupported id is
refused.

## Test

`agent_test` with `agentId`, `message`, `rail: "draft"` and optionally `waitSeconds` (default 60, at most 120). It
always starts a **new** conversation, sends the one message and returns `conversationId`, `status`, `reply` and
`inputs`.

Tell the person before the first test: tests spend usage, and tools run for real.

- **Reading the result.** `status` works as in the `agents` skill: `working` means still running, so check
  `agent_conversation_status` or `agent_conversation_history` and don't send again; `waiting` means an approval
  request is in `inputs`.
- **Follow-ups and approvals** go into the same conversation: `agent_conversation_send`,
  `agent_conversation_approve`, `agent_conversation_deny` with that `conversationId`. Calling `agent_test` again
  starts over in a new conversation.
- **Look at what it did.** `agent_conversation_history` shows each tool call with its input and result. A good
  reply built on the wrong tool or wrong arguments is still a failure.

What to test:

- One request per tool that should trigger it, checking the arguments it passed.
- A request that should **not** trigger a tool (a question it can answer directly; something outside its job).
- A question answered from a knowledge file.
- For a tool with approval: that the request appears, and what the agent does after an approve and after a deny.
- A failure: missing information, a lookup with no match.

When something is off, fix the cause: usually the instructions or a tool `description`, sometimes a missing tool.
Then test again in a new conversation, since an old one carries the earlier turns.

## Publish

Publish only when the person asked to ship. `references/publishing.md` has the detail; the points that surprise
people:

- **Run `agent_publish_preflight` first.** It lists every tool with what would block the publish. `agent_publish`
  runs the same check and refuses if anything blocks.
- **A workflow tool needs a published workflow** whose published release contains that flow. The draft rail ran the
  development version, so a tool that worked in testing can still block. Publish the workflow first
  (`workflow-build`), with the person's agreement, since that changes the workflow for everyone who uses it.
- **Publishing moves every live conversation to the new version** and **expires approval requests still pending**
  in them. Resolve open approvals first, and pick a moment that suits the people using the agent.
- **No tool goes back to an older version.** Fix the draft and publish again. `agent_version_list` shows the
  history and which version is live.

## Share, schedule, hand over

All of these need a published agent. Detail in `references/publishing.md`.

- **Share.** A new agent is private. `agent_visibility_set` with `value: "organization"` lets every member chat with
  it; `agent_share_add` with a `userId` (from `member_list`) adds one person. Agents can be shared with people or
  with everyone, **not with groups**. People who chat with a shared agent act through the tools and accounts you
  attached, so check what a fixed-account tool lets them do before widening access.
- **Slack.** Putting the agent in Slack channels and direct messages is set up by its owner in the app. No tool
  here does it; tell the person where to finish that step.
- **Schedule.** `agent_schedule_create` sends the agent a message on a cron schedule, each time in a new
  conversation, with the agent's own access.
- **Turn off.** `agent_set_enabled` with `enabled: false` stops live use at once and keeps everything. Use it
  instead of deleting when the person wants a pause.
- **Present.** `agent_present` with `agentId` and an optional one-line `note` returns a card with the name, what
  it does, its tools, its status and the link. Show the person that card, with what you tested and what is still
  open.

## Judgment

- **Publishing, sharing, scheduling and deleting are the person's decisions.** Building and testing a draft is
  safe to do on request. Each of these changes what other people get, so do them when asked, not because the draft
  looks done.
- **Say what is live and what isn't.** After any session, the person should know: draft or published, which
  version, shared with whom, which tools ask for approval, what was tested and what wasn't.
- **Don't widen an agent's reach to make a test pass.** If a tool fails because the account can't do something,
  that is the account owner's decision. Report it instead of swapping in a more powerful account.
- **Keep one source for each fact.** A rule that lives in a workflow or a skill shouldn't be restated in the
  instructions; the copies drift apart.
- **`agent_delete` can't be undone here.** It removes the agent, stops its conversations and drops its shares.
  Confirm the name with the person first, and offer turning it off instead.

## Related skills

- `agents`: talking to an agent, waiting for replies, answering approvals; the status model used in testing.
- `workflow-build`: building, testing and publishing the workflows an agent calls.
- `integration-actions`, `connections`: finding actions and the accounts they run on.
- `skill-write`: writing the company skills an agent can carry.
- `sharing`: who can use what across the workspace.
