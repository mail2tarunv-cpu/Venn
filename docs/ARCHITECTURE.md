# Architecture

![Venn architecture](../demo/assets/architecture.svg)

## Active prototype

| Component | Responsibility |
| --- | --- |
| [Web application](../app.js) | Fetch GitHub token history, compare against a baseline, render visual diffs, import receipts and persist browser-local workspace state. |
| [Token parser](../tokens.js) | Flatten supported formats, normalize values, resolve references, and diff by name and mode. |
| [Plugin build](../scripts/build-plugin.cjs) | Embed the shared parser and package the Figma plugin. |
| [Figma plugin](../figma-plugin/code.js) | Read a local collection, check selected differences, apply approved values, verify writes, attempt rollback and generate receipts. |
| [Plugin interface](../figma-plugin/ui.html) | Setup, visual review, selection and confirmation. |

The site polls GitHub approximately every two minutes while visible. It compares the latest commit affecting the token file with the selected baseline commit. The plugin independently reads actual Figma variables; the website does not read Figma directly.

## Write and verification sequence

1. Check one Figma variable collection against the source commit.
2. Select differences and explicitly confirm.
3. Recheck the GitHub head and selected existing variables for stale state.
4. Create missing variables before writing plain values and aliases.
5. Read each selected write back; alias verification checks the alias target.
6. Emit a plugin receipt. On failure, attempt to restore prior values and remove created variables.

Rollback is not an atomic database transaction: recovery operations may themselves fail. A receipt is not signed or independently audited. If differences remain (including blocked rows), or the file identity is unavailable, the web app does not advance the baseline. Receipts must identify the latest checked commit and selected file/collection.

## Optional backend (not part of the public demo)

[api/index.js](../api/index.js) contains GitHub sign-in, signed webhook handling and workspace endpoints; [supabase/schema.sql](../supabase/schema.sql) defines storage. It requires configuration described in [.env.example](../.env.example). The public workflow is static and works without this backend.

See [tests](TESTING.md) and [known boundaries](LIMITATIONS.md).

A read-only check can also create a receipt without writes. The parser reports unsupported values and unresolved references as warnings; skipped values are explicitly outside the supported-value verification claim.
