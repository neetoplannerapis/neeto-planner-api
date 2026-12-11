# NeetoPlanner API Docs

Read this [KB](https://neetozone.neetokb.com/p/a-38cdb178) to see how things are setup.

This repository contains the documentation for the [NeetoPlanner APIs](https://apidocs.neetoplanner.com/api/introduction), built using [Mintlify](https://mintlify.com/).

## Development Setup

1. ### Install Mintlify CLI globally

   ```bash
   npm i -g mint
   ```

2. ### Install project dependencies

   This project uses Yarn 4 through Corepack. Enable Corepack once per machine, then install:

   ```bash
   corepack enable
   yarn install
   ```

3. ### Make code changes in docs folder

4. ### Preview the changes

   ```bash
   yarn docs:preview
   ```

   A local preview will be available at `http://localhost:3000`. You can customize the port using the `--port` flag:

   ```bash
   yarn docs:preview --port 3333
   ```

   DO NOT MAKE CODE CHANGES IN BUNDLED FOLDER.

5. ### Build the API

   After OpenAPI changes run `yarn build` (or `yarn build:dev` to watch YAML).
   That updates `bundled/`, which is what Mintlify uses. `yarn build` also
   regenerates CLI snippets. You should NEVER make changes to the `bundled`
   folder directly.

   Refer to [llm.md](llm.md) for more info.

## CLI command reference

The pages under `cli-reference/` are part generated. `cli-reference/overview.mdx` and
everything under `snippets/cli/` are written by `scripts/generate-cli-reference.mjs` from
`cli/catalog.json`, which is a snapshot of the CLI's own command catalog. Never hand-edit
those files; the next build overwrites them.

The per-resource pages next to the overview (`cli-reference/projects.mdx`, `sections.mdx`,
`tasks.mdx`, `config.mdx` and `utility.mdx`) are hand-written. All but `config.mdx` import the
generated flag tables; the `config` commands take no flags, so there is no snippet for them.

To refresh after the CLI gains a command or a flag, with a `neetoplanner` binary built from
the latest `main` of [neeto-planner-cli](https://github.com/neetozone/neeto-planner-cli) on
your `PATH`:

```bash
yarn cli:catalog   # re-snapshot cli/catalog.json from the binary
# remove the tasks show and tasks done stubs (see the note below)
jq '(.[] | select(.command == "neetoplanner tasks") | .subcommands) |=
  map(select(.command != "neetoplanner tasks show" and .command != "neetoplanner tasks done"))' \
  cli/catalog.json > cli/catalog.tmp.json && mv cli/catalog.tmp.json cli/catalog.json
yarn cli:build     # regenerate the snippets and the overview
```

`cli/catalog.json` leaves out `neetoplanner tasks show` and `neetoplanner tasks done`. The CLI
lists both, but they only return a "Not implemented yet" error. Remove them again after every
`yarn cli:catalog` until the CLI hides or implements them.

`yarn build` runs `cli:build` but not `cli:catalog`, so CI never needs the binary and the
docs are never pinned to whatever version a builder happens to have installed.

Every top-level command group needs an entry in `groupToPage` (or in `utilityGroups`) in
`scripts/generate-cli-reference.mjs`. An unmapped group falls back to the utility page,
which will not describe it, so the generator prints a warning and exits non-zero. That
fails `yarn build`, and with it CI, rather than silently filing a new resource under
utility.

## Publishing

Production documentation is published by synchronizing `origin/main` to the private GitHub repository connected to
Mintlify. Pushes to `main` also trigger that sync in CI (`.neetoci/sync-docs.yml`). `yarn docs:publish` is a manual
re-sync of the same `origin/main` commit; it does not publish the current branch or uncommitted changes.

### Publisher one-time setup

1. Install and sign in to the [1Password CLI](https://developer.1password.com/docs/cli/get-started/), then enable the
   desktop app integration in 1Password under **Settings > Developer > Integrate with 1Password CLI**.

2. Confirm the checked-in `.env` contains the shared 1Password reference for `GITHUB_PAT`. That value is the GitHub
   personal access token for [neetoplannerapis](https://github.com/neetoplannerapis), which owns the public repository
   connected to Mintlify. The reference uses vault, item, and field IDs. Do not replace the `op://` reference with the token itself.

### Validate without publishing

Verify 1Password CLI access and the shared publishing credential, then run the build and documentation checks against
the latest `origin/main` without pushing:

```bash
yarn docs:publish:check
```

### Publish

Run:

```bash
yarn docs:publish
```

Authenticate when 1Password prompts. The command fetches and validates `origin/main`, safely updates the Mintlify
repository, verifies the pushed commit, and prints the documentation URL. A push to the connected repository triggers
Mintlify's deployment.

During publishing, the GitHub token is injected only into the final Git push process after validation succeeds. During
the check command, it is injected only into a small credential checker that verifies the value without printing it. The
token is not made available to dependency installation or documentation checks, and is not stored in the repository,
Git remote, shell history, or Git credential helpers. Do not run the internal push script directly with a plaintext
`GITHUB_PAT`.
