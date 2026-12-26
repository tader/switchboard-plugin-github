# Calling the GitHub API

## Sign-in and permissions

A personal token works without an OAuth app. For browser sign-in, save the OAuth app client ID and secret in plugin settings and register the displayed callback URL. Device sign-in requires the client ID and device flow enabled on the app. Choose the smallest set of approved scopes under Advanced.

The host sends authenticated requests to api.github.com and allows POST uploads to uploads.github.com. The API reference comes from raw.githubusercontent.com. Redirects are returned to the caller. Never forward a token to a download URL. Activity output previews are unavailable in this version.

## Finding REST operations

The plugin uses GitHub's upstream REST OpenAPI document directly, without a plugin-defined subset. Use `search_operations`, inspect the result with `get_operation`, then use `call_operation` with its exact operation ID.

Search requires every query word to match the operation's method, path, summary, operation ID, tag or description. Results are limited (20 by default, at most 100); check `total` and narrow the query. A missing search result does not establish that an endpoint is unavailable.

For an endpoint absent from the loaded reference, use raw `call` with the method and REST path from GitHub's documentation. Raw calls do not require an OpenAPI operation ID. Relative paths resolve against `https://api.github.com`; absolute HTTPS URLs must use `api.github.com` or `uploads.github.com`. GitHub still enforces the connection's permissions.

## File contents

To read a file as plain text, send `Accept: application/vnd.github.raw+json` with
`GET /repos/{owner}/{repo}/contents/{path}`. Without it, the response is JSON with
base64 `content`.

## GraphQL and scopes

Raw `call` can send `POST /graphql`: it resolves to `https://api.github.com/graphql`, an allowed host. Put the GraphQL request in `body` as a JSON object; Switchboard sends JSON as `application/json` and adds the connection's credentials. This route does not need an entry in the REST OpenAPI reference. Query syntax and authorization are governed by GitHub's GraphQL API.

GraphQL can read several files from one repository in a single call, which also
works when the token cannot list organization data:

```graphql
query { repository(owner: "octo-org", name: "example") {
  readme: object(expression: "main:README.md") { ... on Blob { text } }
  config: object(expression: "main:package.json") { ... on Blob { text } } } }
```

Some settings have no REST endpoint, for example approving a ruleset bypass
request. Tell the user to do those on github.com.

Browser sign-in and device-code connections default to `repo read:user`; `read:org` is not included by default. These scopes are configurable on the connection. Personal access tokens use the permissions granted when the token was created. API reachability does not imply permission to read an organization or repository.

## Redirects and Actions logs

Downloads can return a short-lived signed URL in the Location header. Use it without sending account credentials.

After upgrading from an earlier version, re-enter OAuth settings and create new connections. Update saved calls to use the new connections.
