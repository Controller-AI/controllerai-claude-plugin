# OAuth apps for `oauth2` integrations

An integration with `auth.type: "oauth2"` signs each person in at the provider. The provider only allows that through
an **OAuth app** registered with it: a client ID and a client secret. The definition never contains them. They are
stored separately, encrypted, and no tool ever returns the secret.

Whose app is used:

- **Workspace (`org`) integration:** the workspace's app, set by an organization admin. Every member then connects
  their own account through it.
- **Personal integration:** the author's own app, set by the author.

The OAuth app tools work only for built `oauth2` integrations. Native integrations use the platform's own apps.

## Set it up

1. `integration_oauth_app_get` with `integrationId`. Read:
   - `configured`: true means an app is saved and people can connect.
   - `canManage` and `manageScope`: whether this person may set the app, and who can.
   - `redirectUrl`, `authHost`, `tokenHost`, `scopes`: what the app at the provider must be registered with.
   - `needsReconfirm`: the sign-in or token host changed since the app was saved (`savedHosts`); it must be saved
     again before it is used.
2. If `canManage` is false, tell the person who can do it and give them the steps below to pass on. Don't work around
   it.
3. Check the hosts with the person who will register the app. People sign in at `authHost`; the client secret, sign-in
   codes and tokens are sent only to `tokenHost`. Both must belong to the provider. If `tokenHost` isn't the
   provider's, stop and fix the definition, because that host receives the secret.
4. They register an app at the provider (its "create an OAuth app / client / integration" page), with:
   - the redirect (callback) URL exactly as `redirectUrl`: same scheme, host and path;
   - the scopes in the definition;
   - when the provider offers a choice of how the client authenticates at the token endpoint, the one matching the
     definition's `tokenAuthMethod`.
5. Save the client ID and secret. The secret should stay out of the conversation where possible:
   - A published integration has an OAuth app form in its connect dialog in the Controller AI app. That is the
     preferred place; the admin pastes both values there.
   - Otherwise `integration_oauth_app_set` saves them: `integrationId`, `clientId`, `clientSecret`, and `authHost` and
     `tokenHost` exactly as `integration_oauth_app_get` returned them (the save checks them, and refuses a host that
     moved). Use it when the admin chooses to give you the values. Don't ask for the secret unprompted; explain both
     routes and let them pick.
   - When saving again with the same `clientId` (after `needsReconfirm`, say), omit `clientSecret` to keep the stored
     one.
6. Confirm with `integration_oauth_app_get` (`configured: true`), then connect an account with
   `connection_connect_url`; the link opens the provider's sign-in.

## Remove or replace it

`integration_oauth_app_remove` with `integrationId` deletes the saved app. Accounts connected through it stop
refreshing, and people must connect again once a new app is set. Do it only on the request of someone who may manage
the app, and say that first.

## When sign-in fails

- **The provider shows a redirect or callback error:** the URL registered at the provider differs from `redirectUrl`.
  It must match exactly.
- **Sign-in works but the first test returns 401 or 403:** the scopes are too narrow, or `auth.apply` doesn't send the
  token the way the API expects. Compare both with the provider's docs.
- **The connect page says an app is needed:** none is saved, or `needsReconfirm` is true.
- **Accounts stop working some time after connecting:** the provider's tokens expire and `refresh` is `false` in the
  definition, or the app was removed or replaced.
- **"does not use OAuth":** the integration's `auth.type` isn't `oauth2`; there is no app to set.
