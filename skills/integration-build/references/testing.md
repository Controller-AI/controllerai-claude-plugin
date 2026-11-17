# Testing and publishing an integration

## Contents

- What a test is
- Run a test
- Read the result
- The publish gate
- Testing writes safely
- Testing triggers
- Common failures

## What a test is

`integration_test` runs one operation of one version for real, against the app, without a workflow. There is no dry
run: a read reads the real account, a write changes it. The result is recorded on that version, and those records are
what `integration_publish` checks. A trigger test runs one poll the way the platform would, but starts no workflow
run.

## Run a test

`integration_test` arguments:

- `integrationId`: from the draft result or `integration_list`.
- `operation` or `trigger`: exactly one, the key from the definition (the bare key, without the slug).
- `inputs`: literal values by input name. For a trigger, its settings. A dropdown takes its value (an id), not its
  label. Unknown inputs and missing required ones are refused with the list.
- `connectionId`: which account to use. Omitted, the person's default account for this integration.
- `version`: omitted, the latest.

Tests use only the person's **own** working account for this integration, never one a teammate shared. So the person
you are working with must have connected the draft themselves. An integration with `auth.type: "none"` needs no
account.

Order the tests so each one feeds the next: list operations first (they also give you real ids), then gets with one
of those ids, then writes, then triggers.

## Read the result

- `status`: `passed` or `failed`, with `error` on failure.
- `itemCount`, `outputShape` (the keys and types of the output) and `sample` (a short excerpt).
- `connectionId`: the account it ran against.
- `publishGate`: `{ready, passed, failed, untested, failedAfterPass}`.
- `note`: when the gate is ready, it says to publish.

A pass means the request succeeded, not that the output is right. Check `outputShape` against what the work needs: a
list operation should return the list of items, not an envelope with paging fields around it (fix with
`response.itemsPath` or `rootPath`); the fields a workflow will use should be present. An empty result passes too, but
proves little; test with inputs that return real data.

If the response echoes the credential back (an echo or debug endpoint), the shape, sample and error are withheld. Test
a real endpoint instead.

## The publish gate

`integration_publish` refuses until the version is valid, passes lint, and every operation and every trigger has a
current passing test.

- The **latest** result counts. A failure after an earlier pass blocks publishing and is listed in `failedAfterPass`.
  Rerun it once the cause is fixed.
- A new version keeps the passing tests of operations whose content didn't change, so after an edit only the changed
  operations appear in `untested`.
- `integration_get` shows, per version, how many operations pass and the stored test results, if you need to see where
  an integration stands without running anything.

## Testing writes safely

A `write` or `destructive` test acts on the real account, so decide the target with the person before running it:

- Ask for a safe target: a test contact, a sandbox project, a private channel, their own email address.
- Tell them exactly what the test will create, change or delete, and wait for a yes.
- Create first, then update or delete the thing you created. That tests the whole set and leaves nothing behind.
- Afterwards say what was changed and what, if anything, is left in the account.

If no safe target exists for a destructive operation, say so and let the person choose between a real target and
leaving the operation out. Don't guess one.

## Testing triggers

Pass `trigger` instead of `operation`, with the trigger's settings in `inputs`. One poll runs and nothing is started.
The result adds `dedupe`, which reports whether the polled items carry the `dedupeKey` and the cursor value the
trigger needs. Test with settings that return real items, so those paths and the item shape are checked against real
data. Publishing needs a passing test for every trigger as well as every operation.

## Common failures

| What happens | Likely cause | Fix |
| --- | --- | --- |
| `validation.errors` names an unknown key | Objects are strict; a field is misspelled or in the wrong place | Move or rename it per `definition.md`; check with `integration_validate` |
| Draft create refused because of `icon` | The definition includes an icon | Remove it; use `integration_icon_set` |
| Draft create says the slug exists | Someone already started this integration in the same scope | Continue the one named in the error (`integration_get`), or pick another slug |
| Lint error about credentials | A key, token or `Authorization` header is in an operation's headers or query, or written as a literal | Move it to `auth.fields` and `auth.apply` |
| `connection_connect_url` says the draft can't be connected yet | The draft isn't valid | Fix `validation.errors` first; `connect.ready` turns true |
| `connection_connect_url` refused for access | An admin's rules don't allow this person the integration | An admin changes the rule (`integration-actions`) |
| Connect page asks for an OAuth app | `oauth2` integration without an app | `oauth-apps.md` |
| Test refused: no connection / "only uses your own connections" | The person has no working account of their own for this integration | They connect one; a teammate's shared account doesn't count for tests |
| Test fails with 401 or 403 | Wrong key, the key lacks a permission or scope, or `auth.apply` uses the wrong header name or prefix | Compare `auth.apply` with the docs (some APIs want no `Bearer` prefix); have the person check the key's permissions and reconnect |
| Test fails with 404 | Wrong `baseUrl` or `path`, or an API version missing from the path | Check the docs; the path is appended to `baseUrl` |
| Test fails with 400 / validation message from the app | A body field has the wrong name or type | Match the docs; use a single-placeholder value so numbers and objects keep their type |
| Passes, but `outputShape` is an envelope | No `itemsPath` / `rootPath` | Point them at the list or object inside the response |
| Passes with `itemCount` far below what exists | Pagination isn't set, or its paths are wrong | Add the right pagination style; check `nextCursorPath` against a real response |
| A 200 response that is really an error passes | The API reports errors in the body | Set `response.errorPath` |
| Test times out | Too many pages or a slow endpoint | Lower `maxPages`, add a filter input, ask for a smaller page |
| Result withheld | The response echoes the credential | Test a different endpoint |
| Publish refused: untested or failed | The gate isn't ready | Run or fix the tests listed in `publishGate` |
| Publish refused: `failedAfterPass` | The latest test of an operation failed after an earlier pass | Fix the cause and rerun that test |
| Publish refused over a new host | The version sends credentials to a host the last one didn't, and other people have accounts connected | Keep the hosts, or build a separate integration |
| `integration_deprecate` refused on a draft | Only published integrations can be deprecated | `integration_draft_delete` |
| After promoting to the workspace, steps still use the personal one | Promotion makes a separate workspace integration | Connect accounts on the workspace slug and point steps at it |
| Published, but a teammate can't use it | They have no account for it, or an admin rule excludes them | They connect one (`connections`), or an admin allows them (`integration-actions`) |

If a tool behaves in a way none of this explains, report it with `feedback_submit` and tell the person.
