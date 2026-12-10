---
name: skill-write
description: Write, edit, publish and share a company skill in Controller AI. Use when someone says "make this a skill", "save how we do this", "write up our process", "teach the assistant or the agents to do X our way", wants to change, fix, publish or share an existing skill, or says a skill isn't being picked up. To find and follow a skill, use skills.
---

# Writing a company skill

A company skill records how a team does one recurring piece of work: when it applies, the steps, which workflows and
integration actions to use, and what the answer looks like. Teammates' assistants and the company's agents find it by
its description and follow its steps. So you are writing for a reader that is capable but knows nothing about this
team: it needs to be told when the skill applies, what to run, and what a good answer is here.

(The `skills` skill covers finding and following skills. Read it too if you haven't: it shows what a reader gets
from `skill_load`, which is what you are writing for.)

## What makes a good skill

- **One recurring piece of work.** "Weekly sales report", "New customer handover check", "Reply to a refund
  request". If the description needs "and also", it is two skills. A second skill can link to the first.
- **The team's choices, not general knowledge.** Leave out what any assistant already knows (what a report is, how
  to summarise). Put in what only this team knows: which flow has the numbers, which channel it goes to, what counts
  as "last week", what never to include.
- **Real things, named exactly.** Steps link to the actual workflow, action or skill, so the reader runs the right
  one instead of searching.
- **A defined answer.** Say what the result looks like, so two people asking get the same shape of answer.

Before writing, get the method from the person: ask them to walk through the last time they did it, what they
looked at, what they produced and what would have been wrong. If they have just done the work in this conversation,
write up what was done.

## The description decides whether it is ever used

A reader sees only names and descriptions (`skill_list`) and picks from those. The brain also suggests skills by
matching the words of a question against the name and description. A skill with a vague description is never
loaded, however good its steps.

Write the description so that it:

1. **Starts with when it applies**, using the words people actually say when they ask. People say "how did we do
   last week", not "revenue performance analysis".
2. **Lists the trigger words early**: the names, nicknames and abbreviations the team uses for this work, the apps
   and channels involved, the questions that lead to it.
3. **Says what it produces** in a few words.
4. **Says what it is not for**, when a neighbouring skill exists.

Weak: `Sales reporting.`

Better: `Weekly sales report, "how did we do last week", the Monday numbers, pipeline recap, deals won and lost.
Use whenever someone asks for sales results for a week or wants the Monday update written. Produces a short summary
with the three headline numbers and the top deals. Not for forecasts (see Sales forecast check).`

Keep it under 1,024 characters (the limit) and well short of that. The name is up to 120 characters; use the name
the team already calls the work.

## The steps

The body is Markdown, written as instructions to the reader. Don't start it with YAML front matter (`---`): name and
description are separate fields, and front matter would just appear as text in the steps.

A shape that works:

```markdown
## Steps
1. Work out the week: the last full Monday to Sunday, unless the person names another.
2. Run [Sales reports: Weekly summary](controller://workflow/<workflowId>/<flowId>) with `weekStart` set to
   that Monday.
3. If the person asks about one deal, look it up with
   [CRM · Get deal](controller://action/<integration>/<key>).
4. Write the answer in the format below.

## Answer format
- One line: total won, total lost, change from the week before.
- Top five deals as a table: name, owner, amount.
- At most 150 words outside the table.

## Rules
- Quote numbers exactly as the workflow returns them; don't recompute or round them.
- Read-only. Don't post the report anywhere unless the person asks.
- If the workflow can't be run, say who owns it and stop; don't rebuild the numbers another way.
```

Write steps in order, in the imperative, one action each. Say why where the reason isn't obvious ("the CRM total
includes test deals, so use the workflow's number"): a reader that knows the reason handles the cases you didn't
list.

### Linking real things

A link written as `[Label](controller://...)` becomes a mention. When someone loads the skill, each mention is
checked against that person's own access and handed to them with the ids to call it. Seven kinds exist:

| To link | Write | Where the ids come from |
| --- | --- | --- |
| A workflow's flow | `controller://workflow/<workflowId>/<flowId>` | `workflow_list` (each published item's `flows`), `workflow_outline` (your own) or `workflow_get` (shared with you) |
| An integration action | `controller://action/<integration>/<key>` | `integration_action_list` (`nodeSlug` and `key`) |
| Another skill | `controller://skill/<skillId>` | `skill_list` |
| An artifact (a document or page to read) | `controller://artifact/<artifactId>` | `artifact_list` |
| A brain page | `controller://page/<pageId>` | `page_index` or `page_search` |
| A Directory object | `controller://object/<objectId>` | `object_list` or `object_resolve` |
| A metric | `controller://metric/<metricKey>` | `metric_list` |

- Always include the flow. A workflow can have several flows, and a link without one can't be run once it does.
- Copy ids and keys exactly as the tools return them. Many action keys repeat the integration's slug, for example
  `controller://action/registry_slack/registry_slack-send-message-to-channel`; don't shorten or build one.
- Give each link a label a person would recognise, such as the workflow and flow name.
- Only these seven kinds are mentions. Anything else, such as an agent, stays ordinary text: name it in words.
- Next to a workflow link, say which inputs to pass and where their values come from. The reader gets the flow's
  input names from `workflow_get`, but only the skill can say "use last Monday".

**A link names a thing; it does not give access to it.** Everyone follows the skill with their own access. Before
publishing, make sure the people the skill is for can use what it links to: the workflow's flows shared with the
same groups, and an account for each action (their own or a shared one). The `sharing` skill covers how. Where
access will differ between people, write the step so it says what to do without it.

### Answer format and rules

State the format concretely: sections, order, length, table or prose, what to leave out. An example of a finished
answer is the clearest specification; put a long one in a file.

Rules are the things that hold for the whole task: read-only or not, what needs the person's confirmation, where
numbers come from, what must never be included. Keep them few and give the reason.

## Files

A skill can carry files next to its steps, for material that would make the body long:

- `references/` for documents read when a step needs them: a glossary, a long example, account lists.
- `assets/` for templates and data the answer is built from.
- `scripts/` for code.

Point to each file from the step that needs it ("format the table as in `references/example-report.md`"), so the
reader opens it at the right moment. A file nothing points to is never read.

Scripts: agents that carry the skill can run them. An assistant following the skill through the connector can only
read them, so don't make a step depend on running a script unless the skill is meant for agents; otherwise describe
the calculation in the steps or put it in a workflow.

Limits: 5 MB per file, 25 MB and 200 files per skill. The steps themselves are the body, not a file: a path named
`SKILL.md` is refused.

## Create, publish, share

1. **Check it doesn't exist.** `skill_list`. If a skill already covers the work, improve that one (below).
2. **Create the draft.** `skill_create` with `name`, `description` and `body`. It starts private, owned by the
   person. The result's `skill.id` is the `skillId` for every later call, and `skill.appUrl` opens it in the app.
3. **Add files.** `skill_file_write` with `skillId`, `path` and `content` (text) or `contentBase64` (anything else).
   `skill_file_move` (`path`, `to`) and `skill_file_delete` (`path`) rearrange them.
4. **Show the person the draft** and adjust it with `skill_update` until it says what they mean.
5. **Publish.** `skill_publish` with `skillId`. It needs a description and a body. Publishing makes this the version
   everyone it is shared with follows, so confirm with the person first.
6. **Share.** `skill_share_set` with `sharing`: `organization` for the whole workspace, or `groups` with `groupIds`
   (from `group_list`). Use can't be shared with individual people; if the right group doesn't exist, an admin
   creates it. To let a person edit and publish it, add them with `maintainerIds` (from `member_list`); they get an
   email. Confirm who it will reach before setting it.

Steps 5 and 6 are separate on purpose: a published skill stays private until it is shared, and a shared draft can't
be used until it is published. Do both, in either order, and check `skill.status` is `live` and `skill.sharing` is
what was intended.

To put the skill on an agent, see `agent-build`.

## Editing later

A live skill has two copies: the published version people follow, and the draft its editors change. Edits never
reach anyone until the next publish.

- `skill_get` with `skillId` reads the draft (for someone who can edit), with `hasUnpublishedChanges`, the
  `mentions` found in it, its files and the list of `versions`. Pass `version` to read an older published one.
- `skill_update` changes `name`, `description` and/or `body`. `body` replaces the whole body, so read the current
  draft with `skill_get` first and send back the full text with your change in it. If the skill is open in someone's
  editor in the app, they see the change as it lands.
- `skill_publish` turns the draft into the next version. Earlier versions stay readable. There is no undo tool: to
  go back, read the old version with `skill_get` and its files with `skill_file_read` (both take `version`), write
  them into the draft, and publish again.

Who can edit: its maintainers (the owner and the people they added), and a workspace admin when the skill is shared
(not when it is private). The `skill` object says so with `isOwner`, `maintainerIds`, `canEdit` and `canPublish`. When
the person can't edit a skill that needs fixing, they take the change to a maintainer: `member_list` turns
`maintainerIds` into names.

Removing a skill (retiring it) is done by its owner in the app; there is no tool for it. To take it out of use
through the connector, set its sharing to `only_me`.

## Test it the way a teammate would ask

A skill works when someone who has never seen it gets the right answer by asking in their own words.

1. **Check the links resolved.** After publishing, `skill_load` it and read `uses`. Every link in the steps should
   be there with the right `kind` and `name`. A missing entry means the link wasn't written in a recognised form; a
   `reason` about a missing flow means the link needs its `flowId`.
2. **Remember whose access that was.** `canRun` in `uses` is for the person who loaded it, usually the author, who
   owns most of what it links to. It says nothing about teammates. Check the shares of each linked workflow and
   account against the groups the skill is shared with.
3. **Test finding it.** Write three or four requests the way teammates would really type them, without the skill's
   name, including a vague one and one that should *not* match. Compare them with the descriptions in `skill_list`:
   would this skill clearly be picked, and only when it should be? If not, fix the description, not the steps.
4. **Test following it.** Follow the published steps exactly as written for one of those requests, without using
   anything you know from the conversation that wrote it. Where you had to guess (which week, which input, which
   format), the skill is missing a sentence. Runs here are real: use a read-only path or confirm with the person
   before a step that sends or changes something.
5. **Have a teammate try it**, ideally someone in the group it is shared with, and ask what they typed and what came
   back. Their wording belongs in the description.

Fix what the test showed, publish again, and tell the person the new version number (`skill.liveVersion`).

## Related skills

- `skills`: how a reader finds, loads and follows what you write.
- `sharing`: groups, and sharing the workflows and accounts a skill links to.
- `workflow-build`: when a step should be an automation rather than instructions.
- `agent-build`: giving an agent a skill.
