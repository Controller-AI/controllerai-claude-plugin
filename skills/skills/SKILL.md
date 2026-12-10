---
name: skills
description: Company skills (team methods) in Controller AI: find, load and follow the written method for recurring work such as a weekly report, summary, recap, analysis or check. Use first for any task the team does again and again, when someone names a skill or asks "how do we do X here", or when brain_ask returns teamMethods, before the brain, a workflow, an agent or another connector.
---

# Skills

A skill is a short document a team writes in Controller AI to record how one piece of recurring work is done here:
when it applies, the steps, which workflows, integration actions and other skills to use, and what the answer should
look like. A skill is the team's decision about method. When one fits the task, follow it instead of working out your
own approach, so the person gets the same result a teammate would.

A skill has an owner, who shares it with groups or with the whole workspace. Its status is one of:

- `draft`: never published. Only its editors see it, and nobody can follow it yet.
- `live`: published. Everyone it is shared with can follow it. It stays live while its owner works on newer changes.
- `retired`: removed by its owner or an admin. It no longer appears in the list and can't be loaded.

## Find the right skill

Call `skill_list`. It takes no arguments and returns every skill the person can use or edit, live first:

```
{ skills: [{ skillId, name, description, status }] }
```

The description says when the skill applies. Read all of them and pick the live skill that fits the task. Judge by
meaning, not by matching words: "how did Facebook do last week" fits a skill described as the weekly Meta ads
summary.

- If several fit, take the more specific one and mention the other.
- If none fits, say so in one line and carry on with the brain, a workflow or an agent.
- A `draft` in the list is there because this person can edit it. It can't be followed; `skill_load` refuses until
  its owner publishes it. To work on it, use the `skill-write` skill.

When `brain_ask` returns `teamMethods`, find that skill here by its name and load it with the `skillId` from this
list; the `brain` skill explains why the value in `teamMethods` isn't an id.

## Load it

Call `skill_load` with `skillId`. It always returns the published version:

| Field | What it holds |
| --- | --- |
| `skill` | Name, description, status, how it is shared, and whether this person can edit or publish it. |
| `version` | The number of the published version you are reading. |
| `body` | The steps, in Markdown. |
| `files` | The files that come with the skill: `{path, size, isText, isScript}`. |
| `uses` | Every workflow, action, skill, artifact, brain page, Directory object and metric the steps name, checked for this person. |

## Follow it

Work through the body in order. It is written for you: do what each step says, with the inputs it gives, and write
the answer in the format it describes. Its rules, such as "read-only" or "quote numbers as the tools return them",
apply to the whole task.

The steps link to the things they use. A link looks like `[Weekly sales report](controller://workflow/...)`, and
each link has an entry in `uses` that tells you how to call it:

| `kind` | Link | Fields in `uses` | How to act on it |
| --- | --- | --- | --- |
| `workflow` | `controller://workflow/<workflowId>/<flowId>` | `workflowId`, `flowId` | Run that flow. |
| `action` | `controller://action/<integration>/<key>` | `integration`, `key` | Run that integration action. |
| `skill` | `controller://skill/<skillId>` | `skillId` | Load that skill and follow it where the step says. |
| `artifact` | `controller://artifact/<artifactId>` | `artifactId`, `url` | Read it with `artifact_get` where the step says. |
| `page` | `controller://page/<pageId>` | `pageId` | Read it with `page_fetch` where the step says. |
| `object` | `controller://object/<objectId>` | `objectId`, `objectType` | Read it with `object_get` where the step says. |
| `metric` | `controller://metric/<metricKey>` | `metricKey` | Read it with `metric_query` where the step says. |

Every entry also has `name`, `canRun` (whether this person can use it right now) and, when `canRun` is false,
`reason`.

`skill_load` names these things but does not describe their inputs. Get them from the thing itself before you run it:

- **A workflow's flow.** `workflow_get` with `workflowId` shows the flows this person can run, with each flow's
  inputs and outputs (the workflow's owner passes `view: "run"` to get this view). Then `workflow_run` with
  `workflowId`, `flowId` and `inputs` (values by input name). The `workflows` skill covers waiting for the result
  and reading a failed run.
- **An integration action.** `action_describe` with `integration` and `key` returns the arguments it takes and the
  accounts this person can run it with. Then `action_run` with `integration`, `key` and `args`. The
  `integration-actions` skill covers choosing an account and fields with live choices.
- **Another skill.** `skill_load` with its `skillId`.

Take input values from the step and from what the person asked. When a required input is in neither, ask the person
instead of guessing: a report for the wrong week or account is worse than a short question.

A skill doesn't replace confirmation: it says what to run, not that the person agreed to a message or a change.
Read-only steps proceed; confirm the rest as the `controller-ai` skill describes.

## When a step can't run

A link grants nothing by itself. Each person follows a skill with their own access: the workflow has to be shared
with them, the action needs an account they own or one shared with them, and a linked skill has to be shared with
them too.

When `canRun` is false, don't look for another way to get the same thing. The `reason` says what is missing. Tell
the person which step can't be done, why, and who can fix it: usually the owner of the workflow or account, or an
admin. Then do the steps that can run and say clearly which part of the answer is missing. The `sharing` skill
explains each kind of block and what to tell the person.

Check `uses` before you start. If the step the whole answer depends on can't run, say so first rather than after
doing the rest.

## Files

Some skills come with files: reference documents, templates, data or scripts, listed in `files`. Read one with
`skill_file_read` (`skillId`, `path`) when a step points to it, not before; they are there so the body can stay
short.

- Pass `version` with the number `skill_load` returned. For most people it makes no difference, but someone who can
  edit the skill otherwise gets the file from the unpublished draft, which may not match the steps you are following.
- Text files come back in `content`. For a file that isn't text, `content` is null.
- A script can be read, not run: the connector has no tool that executes a skill's scripts. Use it as the exact
  definition of a calculation or format.

## When you're done

End by naming the skill you followed, for example "Followed: Weekly sales report", so the person knows which method
produced the answer and can find it again. If a step failed, couldn't run, or the skill didn't cover part of the
request, say that next to it.

If the skill itself is wrong or out of date (a step names something that no longer exists, the format doesn't match
what the person wants), finish as well as you can and tell the person, so they or the owner can fix the skill.
Drafts and edits belong to a skill's editors; following a skill never changes it.

## Related skills

- `skill-write`: create a skill, edit a draft, add files, publish, share with groups.
- `sharing`: who can use a skill and the things it links to, and how to explain a block.
- `workflows`, `integration-actions`: running what a skill's steps name.
- `agents`: agents can carry skills too; they follow them with their owner's access.
- `brain`: `teamMethods`, the brain's pointer to a skill that fits a question, plus Brain Pages and Directory.
- `metrics`: reading or recording metrics linked from a skill.
