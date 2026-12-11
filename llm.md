# LLM Guidelines for NeetoPlanner Docs

## Important Rules

1. **Never make direct changes to the `bundled` folder.** The `bundled` folder is auto-generated and should not be edited manually.

2. **Always make OpenAPI changes in the `docs` and `schemas` folders.** The API reference is generated from the OpenAPI sources in `docs`, which reference the shared fragments in `schemas`; that is where those edits belong. Prose pages live outside them, in their own top-level directories (`getting-started`, `cli`, `cli-reference`, `mcp`).

3. **After making changes, run `yarn build`.** That bundles OpenAPI into `bundled/` and regenerates CLI snippets from `cli/catalog.json`. `yarn build:dev` only watches YAML and does not run `cli:build`.

4. **Generated output must be committed with its source.** After OpenAPI edits, check in `docs/`, `schemas/` and `bundled/`. After CLI catalog edits, check in `snippets/cli/**` and `cli-reference/overview.mdx`.

## CLI Documentation Rules

1. **Never edit `snippets/cli/**` or `cli-reference/overview.mdx` by hand.** They are auto-generated from `cli/catalog.json` by `scripts/generate-cli-reference.mjs`. Hand edits are overwritten on the next build.

2. **Refresh `cli/catalog.json` from the CLI, not by hand.** Run `yarn cli:catalog` (with the `neetoplanner` binary on your `PATH`) to snapshot `neetoplanner commands`, then `yarn cli:build` to regenerate the flag-table snippets and the commands overview. Build the binary from the latest `main` of [neeto-planner-cli](https://github.com/neetozone/neeto-planner-cli) so newly added commands are not silently dropped.

3. **Leave out the unimplemented task stubs.** `neetoplanner commands` lists `neetoplanner tasks show` and `neetoplanner tasks done`, but both only return a "Not implemented yet" error. After `yarn cli:catalog`, remove them from `cli/catalog.json` before `yarn cli:build` (the README has the command), until the CLI hides or implements them. Never document them. To complete a task, use `neetoplanner tasks update` with `--completed`.

4. **Hand-written CLI content lives in `cli/**` (guides) and `cli-reference/*.mdx` (per-resource pages).** The reference pages import the generated flag tables from `snippets/cli/**`; add human-readable headings, usage examples, sample output, and tips there.

5. **New top-level command groups need a page mapping.** Add them to `groupToPage` in `scripts/generate-cli-reference.mjs` (or to `utilityGroups` for CLI-only commands) and to the `Commands` group in `docs.json`, otherwise the generator warns, links them to the utility page, and exits non-zero.

## MCP Documentation Rules

1. **Edit `mcp/**` by hand.** There is no generator and no `tools.json`. Do not invent tool names, arguments, config keys, or error messages.

2. **Fact-check `mcp/**` against the NeetoPlanner app and neeto-commons-backend.** In the neeto-planner-web repo, `app/tools/*.rb` and `app/tools/concerns/` define the NeetoPlanner tools, their arguments and their output, and `config/initializers/mcp.rb` holds the server instructions and the documentation URL. Tool error messages come from `config/locales/en.yml` (keys under `external.*`). The neeto-commons-backend gem provides the rest of the server: the endpoint (`https://connect.neetoplanner.com/mcp/messages`), sign-in, the shared `ListWorkspaces` and `ReportFeedback` tools, the optional `workspace` argument on every tool, and the shared error handling.

3. **Check per-client setup against the public MCP page once it is live.** [neeto.com/neetoplanner/mcp](https://www.neeto.com/neetoplanner/mcp) is not published yet and redirects to the general AI tools page. When it is live, keep the server URL, the per-client config file paths and the JSON keys in step with it.
