# EmDash upgrade work order

This file is the handoff for upgrading the project at `/home/dan/github/emdash-plugin-r2/hosts/web-node` to the npm `latest` release. The updater resolved the direct packages, changed and installed them where needed, refreshed the project EmDash skills, and compared the installed core migration manifests. It did not edit application code, apply a database migration, or deploy the site.

## Package changes

- `@emdash-cms/sandbox-workerd`: `0.9.8` → `0.9.10` (`0.9.8` → `0.9.10` in the `default` pnpm catalog)

The updater changed pnpm catalog entries in `pnpm-workspace.yaml`. The new versions apply to every workspace package that uses those catalog entries.

## Release entries to assess

These are the complete authored major, minor, and patch entries crossed by the direct EmDash packages in this project. Changesets dependency-bump entries and attribution wrappers have been removed. Check whether each entry affects code or configuration in this project. Do not adopt an unrelated feature merely because it appears here.

### Change 1

Applies to: `@emdash-cms/sandbox-workerd@0.9.10` (patch)  
Source: [#5302](https://github.com/emdash-cms/emdash/pull/5302)

Fixes the Node.js workerd sandbox so a sandboxed plugin that fails to start no longer stops every other sandboxed plugin from running. When the shared workerd process cannot start, the runner starts each plugin on its own to find the ones that fail, leaves those out, and starts the rest. Hooks and routes of a plugin that was left out fail with `SandboxUnavailableError`, and the server log names the plugin. The runner tries it again the next time a sandboxed plugin is installed, updated, enabled or removed, or when the server restarts.

### Change 2

Applies to: `@emdash-cms/sandbox-workerd@0.9.9` (patch)  
Source: [#5158](https://github.com/emdash-cms/emdash/pull/5158)

Fixes links into the public site on sites that set Astro's `base` (for example `/blog`). These links now include the base instead of 404ing:
  
  - Preview links from the admin and the preview URL API, when they come from the collection's URL pattern or the default `/{collection}/{id}` path. A `pathPattern` in the request or `EMDASH_PREVIEW_PATH_PATTERN` is still used exactly as given.
  - Menu items that point to content, taxonomy terms, and collection archives. Custom menu URLs are unchanged.
  - The admin's View Site, Live View, View published, and calendar View live links.
  - Links you insert with the editor's link picker from now on. Links already saved in your content keep their old paths.
  - URLs returned by the plugin content API's `getPublicUrl()`, for trusted and sandboxed plugins.
  
  If you worked around this, remove the workaround after upgrading, or the base will appear twice:
  
  - A base written into a collection's URL pattern.
  - A template that puts the base in front of `item.url` from `getMenu()`.
  - A plugin that adds the base to what `getPublicUrl()` returns.

### Change 3

Applies to: `@emdash-cms/sandbox-workerd@0.9.9` (patch)  
Source: [#5086](https://github.com/emdash-cms/emdash/pull/5086)

Fixes the Node.js sandbox runner creating its temporary `emdash-workerd-*` directory and generated plugin wrapper files with the default permissions, which let other accounts on the same host read them. The directory is now accessible only to the user running the site. No configuration changes are required.

## Agent skills

The updater ran:

```sh
npx --yes skills@1.7.0 add emdash-cms/skills -y
```

Use the refreshed `upgrading-emdash` skill for this work order. If the skills command reported a conflict or failure, resolve that before continuing.

## Core database migrations

Installed EmDash changed from `1.7.1` to `1.7.1`.

No core migrations were added by this upgrade.

Build the upgraded project and inspect the exact database target:

```sh
pnpm build
pnpm exec emdash migrate --status
```

If the status reports pending migrations, stop before starting or deploying the upgraded application. Follow [Backups and recovery](https://docs.emdashcms.com/guides/backups/) to create a restorable recovery point. A JSON backup is not a recovery point. After a human has reviewed the target and backup, apply the pending migrations:

```sh
pnpm exec emdash migrate
```

The command shows the target and asks for confirmation. In a non-interactive shell, add `--expected-target-fingerprint` with the target fingerprint that the status command printed for the reviewed database.

Deploy the same build artifact with the project's deployment workflow, without rebuilding it. On Cloudflare Workers, run `wrangler deploy`.

Verify the deployed database against that artifact:

```sh
pnpm exec emdash migrate --check
```

## Verification

1. Assess every release entry above and make the project changes it requires.
2. Run the project's format, tests, typecheck, and build commands.
3. Inspect the migration target and pending names before applying them.
4. Verify the public site, admin sign-in, content editing, media reads, and encrypted plugin settings after deployment.
