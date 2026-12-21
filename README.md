# paclite-publish (GitHub Action)

Publish pre-built Debian `.deb` packages to a [Paclite](https://paclite.dev) APT
repository from CI — the `mix hex.publish` equivalent for your apt repo.

A composite action: it globs your `.deb` files and uploads each to
`POST /api/repos/:owner/:repo/packages` with a repo-scoped token. One glob
covers every architecture you built (amd64, arm64, …).

Full guide: [paclite.dev/docs/github-action](https://paclite.dev/docs/github-action)

## Usage

```yaml
name: Release
on:
  push:
    tags: ["v*"]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # ... build your .deb(s) into dist/ (dpkg-deb, nfpm, etc.) ...

      - uses: xlabs-hq/paclite-publish@v1
        with:
          repo: jtippett/dust
          token: ${{ secrets.PACLITE_TOKEN }}
          files: dist/*.deb
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `repo` | yes | — | Paclite repo as `owner/slug` (e.g. `jtippett/dust`). |
| `token` | yes | — | Repo-scoped API token with the `publish` capability. Store as a secret. |
| `files` | yes | — | Glob of `.deb` files (e.g. `dist/*.deb`). Matches every arch you built. |
| `base-url` | no | `https://paclite.dev` | Override for self-hosted / staging. |
| `rebuild` | no | `false` | Set `true` to ask Paclite to rebuild the apt index after uploading. Publishing already rebuilds the index, so this is a belt-and-braces option for release pipelines. Since v1.1.0. |

## Behaviour

- Uploads each matched `.deb`; the package lands in **all enabled apt targets**
  on the repo (e.g. your `stable` suite). Configure targets once with
  `add_apt_target` / the Paclite UI.
- **Idempotent:** re-publishing a version that already exists returns HTTP 409
  and is treated as a skip (not a failure), so re-running a release job is safe.
- Fails the step on auth errors (401/403) or any non-2xx/409 response, printing
  the server's message.

## Getting a token

Create a repo-scoped token with the `publish` capability (Paclite UI or the
`create_repo_api_token` MCP tool) and add it to your repository as the
`PACLITE_TOKEN` Actions secret.

## Not yet supported (deferred)

- **Wrap mode** (upload a raw binary, let Paclite build the `.deb`) — pre-built
  upload covers the common CI flow first.
- **OIDC trusted publishing** (no stored secret) — token auth for now.
