# GitHub

GitHub with a personal access token, browser sign-in or a device code.

Maintained independently from [Switchboard](https://github.com/tader/switchboard).

## Installation

Open **Plugins → Community** in Switchboard and install **GitHub**. Alternatively use **Install from GitHub** with repository `tader/switchboard-plugin-github` and path `plugins/github`. Review the dependency preview and apply it.

Use Switchboard 0.26.0 or later for isolated host APIs. Review the listed destinations before approval. There are no plugin dependencies.

## Existing installations

Re-enter OAuth settings and create new connections after upgrading. Replace references to the old connections in saved calls and integrations. Revoke unused tokens at the provider.

A personal token works without an OAuth app. For browser sign-in, save the OAuth app client ID and secret in plugin settings and register the displayed callback URL. Device sign-in requires the client ID and device flow enabled on the app. Choose the smallest set of approved scopes under Advanced.

The host sends authenticated requests to api.github.com and allows POST uploads to uploads.github.com. The API reference comes from raw.githubusercontent.com. Redirects are returned to the caller. Never forward a token to a download URL. Activity output previews are unavailable in this version.

## Development

Use Node.js 24 and run `npm ci` and `npm run check`. The active entry point is `isolated.ts`. Switchboard reads the API and sign-in rules from `plugin.json`.

Keep `plugin.json` and `package.json` versions in sync. Commit version changes before tagging a release; `gh release create` does not bump versions. Switchboard follows the branch, tag or commit selected during installation.

## Releases

Release-please opens version and changelog pull requests from Conventional Commits. Merge the release PR to publish its tag and GitHub release. Plugin manifests are updated with their package versions. Family repositories maintain an independent version for each plugin.
