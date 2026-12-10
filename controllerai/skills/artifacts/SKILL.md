---
name: artifacts
description: Artifacts in Controller AI, the documents, pages, diagrams, charts and small apps that have one stable link, versions and sharing. Use when the person wants something written up or built to keep or share (a report, page, dashboard, diagram), asks to find, open, update, share, make public or delete one, or pastes an artifact link. Also says when a downloadable file (file_share) fits better.
---

# Artifacts

An artifact is a titled piece of content that lives in the company's Controller AI workspace: a report, a page, a
diagram, a small interactive app. It has one link that never changes, a history of versions, and an owner who
decides who can see it. People open it in the app; you, agents and the app all read and write the same library.

Use one whenever the result of the work is something to read again, improve or pass around. A long answer in chat
is gone when the chat scrolls on. An artifact stays, can be corrected in place, and everyone with the link always
sees the latest version.

## Types

| `type` | Use it for | Notes |
| --- | --- | --- |
| `markdown` | Reports, summaries, notes, plans. The default for text. | |
| `html` | A designed page, a dashboard, a styled report. | One self-contained page. |
| `react` | An interactive app: filters, tabs, charts that respond. | One component as the default export. |
| `mermaid` | Flowcharts, sequence diagrams, timelines. | Mermaid source. |
| `svg` | An illustration or a hand-built diagram. | |
| `code` | A script or config to read and copy. | Set `language` (for example `python`). |

Pick the simplest type that does the job. Markdown is easy for anyone to update later; a React app is worth it only
when the reader needs to interact.

Pages (`html`, `react`, `mermaid`) open in a sealed frame that **cannot reach the network**. Put the data inside the
artifact: a page that tries to fetch numbers when opened will show nothing. Scripts and styles must be inline or
come from cdnjs or jsDelivr; images must be embedded (data URLs) or come from those two.

`react` artifacts can use Tailwind classes and import only from `react`, `react-dom`, `recharts`, `lucide-react`,
`d3`, `lodash`, `papaparse` and `mathjs`.

## Artifact or file?

| The person wants | Use |
| --- | --- |
| Something to read, iterate on and share inside the company: a document, page, diagram, app | An artifact |
| A file to download or attach: a spreadsheet, PDF, image, CSV export | `file_share` |

`file_share` (`name`, `content`, optional `encoding` of `utf8` or `base64`, optional `mimeType`) stores one file and
returns a `url` and `expiresAt`. That link is the opposite of an artifact's: it **expires**, and until then it opens
for anyone who has it, without signing in. It suits handing over a deliverable now. It doesn't suit anything that
should last, be updated or be limited to certain people. Tell the person when the link expires, and think twice
before putting sensitive data behind a link that needs no sign-in.

## Create

`artifact_create`:

- `title`: always give one. Name it the way the person would look for it ("Q3 pipeline review"), not "Report".
- `type`: from the table above.
- `content`: the full content.
- `language`: for `code` only.
- `visibility`: `private` (the default), `organization` or `public`. See Share below.

The result has the artifact's `id`, its `version`, the `visibility`, a `url` and `compileError`.

- **Give the person the `url`.** That is how they open it.
- **The link opens only for people who can view the artifact.** A new artifact is private, so if the person plans
  to send the link to someone, sort out sharing first; otherwise the recipient sees "not found".
- **Check `compileError`** on a `react` artifact. If it is set, the artifact was saved but won't display. Fix the
  code with `artifact_update` before you hand over the link.

Before creating, consider whether this is a new artifact or a new version of an existing one. "Update the pipeline
review" means update. A second artifact with the same title leaves the team with two links and no idea which is
current.

## Find

`artifact_list` returns the person's own artifacts and those shared with them, their own first, then newest first.

- `query`: words from the title.
- `relation`: `mine`, `shared` or `all` (default `all`).
- `limit` (default 50, max 100) and `cursor` (the previous page's `nextCursor`).

Each item has `artifactId`, `name` (the title), `type`, `latestVersion`, `owner`, `relation` (`owner` or `shared`),
`via` (how it reaches them: by name, a group, everyone, a public link), `visibility`, `url` and `can`. An owner can
`view`, `edit`, `share` and `delete`; anyone else can `view`.

`total` counts every match. If what you want isn't on the first page, narrow it with `query` or follow
`nextCursor`, instead of assuming it doesn't exist.

When the person pastes an artifact link, the id is the last part of `…/artifacts/<id>`. A public link
(`…/artifacts/public/…`) ends in a token instead, which isn't an id; find that artifact by its title.

## Read

`artifact_get` with `artifactId` returns the `content`, the `version` you are reading, `latestVersion`, `isOwner`,
`visibility` and `url`. It works for artifacts shared with the person as well as their own.

Pass `version` (a number) to read an older version. That is how you compare what changed or recover something that
was removed.

## Update

Only the owner can change an artifact. `artifact_update` with `artifactId` and one of:

- **`edits`**: a list of `{oldText, newText}` replacements, up to 50, applied in order. Use this for anything short
  of a rewrite. It sends only the change, so it is quick and can't accidentally alter the rest of the document.
- **`content`**: the complete new content. Use it for a rewrite or a restructure.

Pass one or the other, not both. `title` and `visibility` can be changed in the same call or alone.

How `edits` behave:

- Each `oldText` must match the current text **exactly, and exactly once**. Read the artifact with `artifact_get`
  first and copy the text from it, including spaces and line breaks; text from memory tends to differ by a character.
- If it isn't found, re-read and copy again. If it matches several times, include more of the surrounding text
  until it is unique.
- All the edits succeed or none do, so a failed call leaves the artifact as it was.

Every change to the content makes a new version, and **the link stays the same**: people who already have it see
the new version the next time they open it. Changing only the title or the visibility doesn't make a version, and
neither does saving identical content.

No tool restores an old version in one step. To go back, read the old one with `artifact_get` and `version`, then
save its content with `artifact_update`. That becomes the newest version, and the history stays intact.

When the person isn't the owner, the update is refused. Don't work around it silently. Offer the two real options:
ask the owner to make the change, or create a new artifact of their own based on the content, and say that it will
be a separate copy with its own link.

## Share

An artifact is shared for viewing. Sharing never lets someone else edit it.

| `visibility` | Who can open it |
| --- | --- |
| `private` | The owner, plus the people and groups named. |
| `organization` | Everyone in the workspace. |
| `public` | Everyone in the workspace, and anyone on the internet with the public link, without signing in. |

`artifact_share_get` with `artifactId` shows the current state: `generalAccess`, the `shares` (people, groups,
everyone) and `publicLink` (`allowed`, and the `url` when there is one).

`artifact_share_set` with `artifactId` and at least one of:

- `visibility`: one of the three above.
- `userIds`: the people who can view it. Ids come from `member_list`.
- `groupIds`: the groups who can view it. Ids come from `group_list`.

**The lists replace; they don't add.** `userIds: [12]` means "exactly this one person", and whoever was there
before loses access. To add someone, call `artifact_share_get`, take the current people, add the new one and send
the whole list. An empty list removes everyone of that kind. People and groups are separate lists: leave one out
and it stays as it is.

Public links:

- An admin can switch public links off for the whole workspace. Then `publicLink.allowed` is false and going
  `public` is refused; offer `organization` instead, or say that an admin controls the setting. Switching it off
  also ends every existing public link, and switching it on again doesn't bring them back.
- When an artifact is public, its `url` is the public link. When it leaves `public`, that link stops working, and
  making it public again creates a **new** link. Tell the person, because links they sent out earlier won't come
  back.
- Going back to `private` removes the everyone share and the public link but keeps the named people and groups.

Confirm before widening access. Making something visible to the whole workspace, or to the internet, is hard to
take back once people have read it. Say plainly who will be able to see it and wait for a yes. For `public`, check
that the content holds nothing internal: customer names, figures, anything the person wouldn't post on a website.

## Delete

`artifact_delete` with `artifactId`. Only the owner can delete. The artifact leaves every list, and its link and
public link stop working for everyone it was shared with. No tool brings it back, so delete only when the person
asks for it, and confirm the title first. If they just want it out of other people's sight, setting it to `private`
and clearing the shares does that and keeps the content.

## Judgment

- **Start private, share on purpose.** Create the artifact, show the person the link, then share it with the
  people they name. Don't pick `organization` or `public` because it is convenient.
- **Update rather than duplicate.** One artifact with a history beats five near-copies.
- **Say what you changed.** After an update, give the link and a line on what is different, so the person doesn't
  have to compare versions.
- **Artifacts made by agents** are in the same library. One made in a private chat belongs to the person who was
  chatting. One made in a shared place, such as a Slack channel or a scheduled run, belongs to the agent's owner
  and is visible to the workspace unless the agent chose otherwise.

## Related skills

- `sharing`: groups, members, admin rights, and how sharing works across all resources.
- `brain`: finding the company facts that go into a document.
- `agents`: agents create artifacts too.
- `controller-ai`: when to confirm, and how the workspace fits together.
