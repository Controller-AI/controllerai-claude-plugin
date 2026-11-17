# Integration definition format

The definition is one JSON object. Objects are strict: an unknown key is an error, and `integration_validate` names
the exact path of each problem. Maximum size 512 KB.

## Contents

Top level · Auth · Operations · Inputs · Templates · Pagination · Transforms · Polling triggers · Limits at run time ·
Worked example · Variations (GraphQL, no auth, OAuth)

## Top level

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | yes | App name shown to people, up to 80 characters. |
| `slug` | yes | 2-48 characters: lowercase letters, digits, `_`, starting with a letter. The platform adds the scope prefix (`o<orgId>_` or `u<userId>_`). It can't change after the draft is created. |
| `description` | yes | What the integration covers, up to 2000 characters. |
| `categories` | no | Up to 5 short labels, such as `CRM`. |
| `baseUrl` | yes | Literal `https://` URL that every operation `path` is relative to. No placeholders. |
| `allowedHosts` | yes | 1-10 literal lowercase hostnames the API requests, redirects and next-page links may reach. Must include the `baseUrl` host. |
| `oauthHosts` | `oauth2` only | 1-5 hostnames of `auth.authUrl` and `auth.tokenUrl`. Kept apart from `allowedHosts`: sign-in codes, the client secret and refresh tokens go only here, API calls only to `allowedHosts`. |
| `auth` | yes | How an account connects. |
| `operations` | yes | 1-100 operations. |
| `triggers` | no | Up to 20 polling triggers. |
| `transforms` | no | Named JavaScript sources that operations and triggers refer to. |
| `icon` | no | Never set by hand. Only `integration_icon_set` writes it; a draft create that includes it is refused. An update may omit it (the stored icon is kept). |

Not supported: webhook triggers (the app calling in) and file inputs. For a file, take its URL in a `short_text`
input.

## Auth

`auth.type` is one of:

| `type` | Credentials | How they are sent | What the person does to connect |
| --- | --- | --- | --- |
| `none` | none | nothing | nothing; no account is needed |
| `api_key` | `fields` (default: one secret `apiKey`) | `apply` (required): `headers` and/or `query` using `{{auth.<field>}}` | types the key on the connect page |
| `bearer` | `fields` (default: one secret `token`) | `apply`, default `Authorization: Bearer {{auth.token}}` | types the token |
| `basic` | `username` and secret `password` (keep these two names; relabel with `displayName`) | the platform builds the `Authorization: Basic` header | fills the form |
| `custom_fields` | `fields` (required) | `apply` (required) | fills the form |
| `oauth2` | the account's `access_token` | `apply`, default `Authorization: Bearer {{auth.access_token}}` | signs in at the provider |

A field is `{ "name", "displayName", "description"?, "secret"?, "required"?, "defaultValue"? }`. Mark every credential
`secret: true`. `auth.displayName` and `auth.description` appear on the connect page: say where in the app the person
finds the key and which permissions it needs. `apply` may also carry fixed headers every request needs (an API version
header, `accept`).

`auth.test` is one cheap authenticated request that proves the credentials: `{ "method" (GET or POST), "path", "query"?, "body"?,
"expectStatus"?, "identityPath"?, "errorPath"?, "errorMessagePath"? }`. `identityPath` reads the account's email or
name from the response to label the connection. Add one for every type except `none`; the validator warns without it.

`oauth2` fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `authUrl` | required | The provider's authorization page, on an `oauthHosts` host. |
| `tokenUrl` | required | The token endpoint, on an `oauthHosts` host. |
| `scopes` | `[]` | One entry per scope, spelled as the provider spells it. |
| `scopeSeparator` | `" "` | How scopes are joined in the URL: `" "`, `","` or `"+"`. |
| `pkce` | `true` | Sends an S256 challenge. Set `false` only if the provider rejects PKCE. |
| `extraAuthParams` | none | Fixed extra parameters on the authorization URL (literals only). |
| `tokenAuthMethod` | `"body"` | How the client authenticates at `tokenUrl`: `"body"` or `"header"` (HTTP Basic). Follow the provider's docs. |
| `refresh` | `true` | Whether the provider issues refresh tokens. `false` for tokens that don't expire. |
| `accessTokenPath` | `access_token` | Where the token response keeps the access token, when nested. |

The definition never holds a client ID or secret. Those belong to the OAuth app: see `oauth-apps.md`.

## Operations

| Field | Required | Meaning |
| --- | --- | --- |
| `key` | yes | Lowercase snake_case, unique. The catalog key becomes `<slug>-<key>`. |
| `name`, `description` | yes | What it does and what it returns. Under 25 characters draws a warning. |
| `kind` | yes | `read`: only retrieves or computes, even with POST or when the vendor bills per call. `write`: creates, updates, sends one message, posts or uploads. `destructive`: deletes, cancels, revokes, overwrites, moves money, starts a bulk send or campaign, or can't be undone. If any input value can make it destructive, it is destructive. |
| `inputs` | no | Up to 60 typed inputs. |
| `request` | yes | `{ "method": "GET" \| "POST" \| "PUT" \| "PATCH" \| "DELETE", "path", "query"?, "headers"?, "body"? }`. |
| `response` | no | `rootPath` (the result inside the body), `itemsPath` (the list in each page), `errorPath` (a non-empty value here fails a 2xx response), `errorMessagePath` (where an error body keeps its message), `binary: true` with optional `fileName` (store the body as a file). |
| `pagination` | no | One of the styles below. |
| `transforms` | no | `{ "prepareRequest"?, "processResponse"?, "nextPage"?, "options"? }`, each the name of a top-level transform. |

The validator warns when a `GET` isn't `read` or a `DELETE` isn't `destructive`.

## Inputs

An input is `{ "name", "displayName", "type", "description"?, "required"?, "defaultValue"?, "options"?, "min"?,
"max"? }`. Give every required input a description; the validator warns otherwise.

| `type` | Value sent |
| --- | --- |
| `short_text`, `long_text` | text |
| `number` | a number (`min` / `max` are enforced) |
| `checkbox` | `true` or `false` |
| `json` | the parsed object or list |
| `date_time` | ISO 8601 text |
| `short_text_array`, `number_array` | a list |
| `dropdown` | the chosen value |
| `multi_select` | a list of chosen values, from literal `options` |

Dropdown `options` are either literal, `[{ "value", "label" }]`, or loaded live from a `read` operation of the same
definition: `{ "fromOperation", "itemsPath"?, "valuePath", "labelPath", "searchParam"?, "input"? }`. `valuePath` and
`labelPath` are dot paths inside each item; `itemsPath` finds the list in the result (omit it when the source
operation is paginated, since that already returns the list); `searchParam` names a text input of the source that
receives what the person types; `input` gives fixed values for the source's other inputs. A live dropdown makes the
action's field appear in `action_describe` `optionFields`.

## Templates

Requests are templates. `{{input.<name>}}` may appear in `path`, `query`, `headers` and `body`. `{{auth.<field>}}` may
appear only in `auth.apply`. A body value that is exactly one placeholder keeps the input's type (number, boolean,
object, list), and the key is dropped when the input has no value. Text around a placeholder interpolates as a string.

Filters follow a `|`: `{{input.tags | join:","}}`, `encodeURIComponent`, `formatDate:"YYYY-MM-DD"`,
`default:"value"`. Nothing else runs in a template; anything more is a transform.

## Pagination

Each page's list is read at `response.itemsPath` and the pages are collected into one list, up to `maxPages`
(default 5, at most 50). Keep `maxPages` to what the work needs: all pages of one run share a time limit.

| `type` | Fields |
| --- | --- |
| `cursor` | `cursorParam`, `nextCursorPath`, `hasMorePath`? |
| `offset` | `offsetParam`, `limitParam`, `limit`, `start`?, `hasMorePath`? |
| `page` | `pageParam`, `start`?, `limitParam`?, `limit`?, `hasMorePath`? |
| `link_header` | none; follows the `Link` header's `rel="next"` |
| `custom` | `cursorParam` and a `nextPage` transform that returns the next cursor or `null` |

`in` is `query` (default) or `body`. For `body` the parameter is a dot path into the JSON body, such as
`variables.after`.

## Transforms

A transform is the source text of an ES module whose default export is a function. It runs in a sandbox with JSON in
and JSON out: no network, no files, and it never sees credentials. Limits: 50 KB per source, 200 KB and 50 transforms
per definition.

| Hook | Called with | Returns |
| --- | --- | --- |
| `prepareRequest` | `(input, request)` after templating, before auth is applied | `{ path?, query?, headers?, body? }`; each part replaces the rendered one |
| `processResponse` | `(response, input)` after `rootPath`, `errorPath` and pagination | the operation's result |
| `nextPage` | `(page, input)` once per page, for `custom` pagination | the next cursor, or `null` |
| `options` | `(result, input)` when the operation feeds a dropdown | `[{ value, label }]` |

```json
"transforms": {
  "slimContacts": "export default contacts => contacts.map(c => ({ id: c.id, email: c.email, name: c.first_name + ' ' + c.last_name }))\n"
}
```

An operation uses it with `"transforms": { "processResponse": "slimContacts" }`.

## Polling triggers

A trigger starts a workflow when the app has something new. Definitions support polling only: on an interval the
platform runs one of the definition's read operations with the trigger creator's account and starts a run for each
item it hasn't seen.

| Field | Required | Meaning |
| --- | --- | --- |
| `key` | yes | Lowercase snake_case, different from every operation key (both become `<slug>-<key>`). |
| `name`, `description` | yes | Say what starts a run. |
| `type` | yes | `"polling"`. |
| `operation` | yes | A `read` operation of this definition that lists the items, newest first where the API allows. |
| `inputs` | no | Names of that operation's inputs to show as the trigger's settings (which list to watch). Other inputs take their `defaultValue`. |
| `dedupeKey` | yes | Dot path to a stable id in each item. |
| `cursor` | no | `{ "path", "compare": "time" \| "number" \| "string", "sinceInput"? }`. `path` is a field such as `created_at` (for "new item") or `updated_at` (for "item changed"). `sinceInput` names an input of the operation that receives the newest value seen, so each poll asks only for newer items. |
| `order` | no | `"newest_first"` (default) or `"oldest_first"`: which end of the list is newest. |
| `extractItems` | no | Name of a transform `(response, input) → items[]` when the operation's result isn't already the list. |
| `interval` | no | At least 60 seconds, at most 24 hours; default 5 minutes. |

A workspace can have at most 50 polling triggers. Once published, the trigger is found with `trigger_search` and
created like any other (`workflow-build`).

## Limits at run time

- Requests are https only, to `allowedHosts`; redirects are followed only to allowed hosts.
- One request times out after 30 seconds; a response may be up to 5 MB.
- All pages of one run, and of one `integration_test`, share 60 seconds, 5000 items and 20 MB. Past the time limit the
  run fails; it doesn't return the pages it got.

## Worked example

A small CRM with an API key in a header, a cursor-paged list, and a write whose `listId` is a dropdown fed by another
operation. The app and its API are made up; take every real value from the app's own docs.

```json
{
  "name": "Acme CRM",
  "slug": "acme_crm",
  "description": "Read contact lists and contacts, and add contacts, in Acme CRM.",
  "categories": ["CRM"],
  "baseUrl": "https://api.acme.example/v2",
  "allowedHosts": ["api.acme.example"],
  "auth": {
    "type": "api_key",
    "displayName": "API key",
    "description": "In Acme CRM open Settings > API keys, create a key with contact access and paste it here.",
    "fields": [{ "name": "apiKey", "displayName": "API key", "secret": true }],
    "apply": { "headers": { "X-Api-Key": "{{auth.apiKey}}", "accept": "application/json" } },
    "test": { "method": "GET", "path": "/account", "identityPath": "email" }
  },
  "operations": [
    {
      "key": "list_lists",
      "name": "List contact lists",
      "description": "List the account's contact lists with their id, name and contact count.",
      "kind": "read",
      "inputs": [],
      "request": { "method": "GET", "path": "/lists" },
      "response": { "itemsPath": "lists" }
    },
    {
      "key": "list_contacts",
      "name": "List contacts",
      "description": "List the contacts of one list, newest first, with id, email, name and created_at.",
      "kind": "read",
      "inputs": [
        {
          "name": "listId", "displayName": "List", "type": "dropdown", "required": true,
          "description": "The contact list to read.",
          "options": { "fromOperation": "list_lists", "itemsPath": "lists", "valuePath": "id", "labelPath": "name" }
        }
      ],
      "request": { "method": "GET", "path": "/lists/{{input.listId}}/contacts", "query": { "sort": "-created_at" } },
      "response": { "itemsPath": "contacts" },
      "pagination": { "type": "cursor", "cursorParam": "after", "nextCursorPath": "paging.next", "maxPages": 5 }
    },
    {
      "key": "create_contact",
      "name": "Create contact",
      "description": "Add a contact to a list and return the new contact's id, email and name.",
      "kind": "write",
      "inputs": [
        {
          "name": "listId", "displayName": "List", "type": "dropdown", "required": true,
          "description": "The contact list to add the contact to.",
          "options": { "fromOperation": "list_lists", "itemsPath": "lists", "valuePath": "id", "labelPath": "name" }
        },
        { "name": "email", "displayName": "Email", "type": "short_text", "required": true,
          "description": "The contact's email address." },
        { "name": "fields", "displayName": "Fields", "type": "json",
          "description": "Other contact fields as JSON, such as {\"first_name\": \"Ann\"}." }
      ],
      "request": {
        "method": "POST",
        "path": "/lists/{{input.listId}}/contacts",
        "body": { "email": "{{input.email}}", "fields": "{{input.fields}}" }
      },
      "response": { "rootPath": "contact" }
    }
  ],
  "triggers": [
    {
      "key": "new_contact",
      "name": "New contact",
      "description": "Starts when a contact is added to the chosen list.",
      "type": "polling",
      "operation": "list_contacts",
      "inputs": ["listId"],
      "dedupeKey": "id",
      "cursor": { "path": "created_at", "compare": "time" }
    }
  ]
}
```

What to notice: the key appears only in `auth.apply`; `auth.test` names the account by its email; `itemsPath` and
`rootPath` return the useful part of each response; `fields` is a `json` input sent as an object, and is dropped from
the body when empty; the trigger reuses the list operation and exposes `listId` as its setting.

## Variations: GraphQL, no auth, OAuth

**GraphQL.** Every operation is a POST to the one endpoint with the query text and variables in the body. Set
`response.errorPath` to `errors` so a 200 that carries GraphQL errors fails, reach the result with `rootPath`
(`data.issueCreate.issue`), and page with `"pagination": { "type": "cursor", "in": "body", "cursorParam":
"variables.after", "nextCursorPath": "data.items.pageInfo.endCursor", "hasMorePath": "data.items.pageInfo.hasNextPage" }`.

**No auth.** `"auth": { "type": "none" }` has no fields, `apply` or `test`. Nobody connects anything; tests and steps
run without an account. `allowedHosts` still applies.

**OAuth.** Add `oauthHosts` and the `oauth2` fields:

```json
"oauthHosts": ["acme.example"],
"auth": {
  "type": "oauth2",
  "displayName": "Acme account",
  "description": "Sign in with Acme and allow access to your contacts.",
  "authUrl": "https://acme.example/oauth/authorize",
  "tokenUrl": "https://acme.example/oauth/token",
  "scopes": ["contacts.read", "contacts.write"],
  "test": { "method": "GET", "path": "/me", "identityPath": "email" }
}
```
