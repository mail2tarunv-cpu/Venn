<p align="center">
  <img src="demo/assets/venn-header.svg" alt="Venn — Keep design and code in sync. A design token changes from green to blue." width="960">
</p>

# Venn

**Review design changes before they reach Figma.** Venn is a GitHub-first design token review tool: see what changed in code, choose what to apply, and verify supported values in Figma.

[Try the live demo](https://venn-peach-eight.vercel.app) · [Watch the 54-second walkthrough](demo/venn-walkthrough.mp4) · [Sample Figma file](https://www.figma.com/community/file/1705291296527885452) · [Technical documentation](docs/ARCHITECTURE.md)

![Tests](https://github.com/mail2tarunv-cpu/Venn/actions/workflows/test.yml/badge.svg?branch=main)

## Why Venn?

When a team changes a shared design value in code — a brand colour, spacing or a corner radius — its Figma library can fall behind. A developer might change a green button to blue, while designers continue working with the old green button.

Venn makes that difference visible, explains which commit introduced it, and lets the designer decide what to update. Code is the starting point; Figma changes are deliberate, not automatic.

<p align="center">
  <img src="demo/screens/09-desktop-overview-23-changes.png" alt="Venn dashboard with 23 sample token changes, before-and-after swatches and commit history" width="760">
</p>

*Dashboard from the November 19 development walkthrough. The sample compares GitHub against a baseline commit; the plugin checks the actual Figma variables.*

## See the workflow

| 01 · Detect | 02 · Review | 03 · Apply and verify |
| --- | --- | --- |
| Read the token file and its commit history. Compare the latest values with a baseline. | Show colour and numeric changes visually. In Figma, check the actual variable collection and select updates. | Write the selected values or aliases, read them back and record a receipt in the dashboard. |

<p align="center">
  <img src="demo/screens/39-plugin-4-all-selected.png" alt="Earlier plugin review with before-and-after component previews and selected changes" width="310">
  <img src="demo/screens/42-plugin-7-applied.png" alt="Earlier plugin verification screen with Record in Venn action" width="310">
</p>

*Development captures of review and verification. Counts reflect those earlier test runs, not the final public sample.*

## Try it yourself

**Explore in your browser:** open [Venn](https://venn-peach-eight.vercel.app) and choose **Try the sample**. The prepared Penny design system contains 23 differences across four pushes. No repository setup is needed to explore the dashboard.

**Try the full Figma workflow:** duplicate the [sample Figma file](https://www.figma.com/community/file/1705291296527885452), install the [development plugin](https://venn-peach-eight.vercel.app/figma-plugin.zip), choose **Use the sample**, review and apply changes, then select **Record in Venn**. See the [step-by-step guide](docs/GETTING_STARTED.md).

## Design decisions

| Decision | Reason |
| --- | --- |
| GitHub first | Start with the changes engineers actually commit. |
| Visual diffs | Show what a changed colour or radius means without reading JSON. |
| Explicit approval | A designer decides what enters the Figma library. |
| Baseline vs. actual state | The dashboard estimates drift from commits; the plugin inspects actual variables before applying. |
| Read-back and recovery | Verify selected writes; attempt to undo changes if the operation fails. |

[Read the design rationale](docs/PRODUCT.md) · [Competitive context and evaluation plan](docs/EVALUATION.md) · [Development walkthrough](demo/screens/AUDIT.md)

## Under the hood

<p align="center">
  <img src="demo/assets/architecture.svg" alt="GitHub token history feeds a shared parser used by the browser dashboard and Figma plugin. The plugin reads and writes Figma variables, then returns a receipt." width="860">
</p>

- A [shared parser](tokens.js) normalizes supported token formats, resolves aliases, compares values and handles modes. The plugin build embeds the same parser.
- The [web dashboard](app.js) reads public GitHub history and stores the workspace and receipts in the browser.
- The [Figma plugin](figma-plugin/code.js) checks variables, guards against stale selected changes, creates missing variables, writes aliases and verifies the result. Rollback is best effort.
- [Automated tests](docs/TESTING.md) cover parsing, plugin behaviour, backend guards and browser flows.

[Architecture and trade-offs](docs/ARCHITECTURE.md) · [Token compatibility](docs/TOKEN_COMPATIBILITY.md)

## Project status

Working prototype. Verification is a snapshot, not live monitoring of Figma. Public repositories, opaque colours and supported numeric tokens only. One Figma variable collection per run. The web dashboard does not directly read Figma; plugin receipts are local records, not independent audits. The optional backend is not configured for the public demo. See [limitations](docs/LIMITATIONS.md).

## Development

```sh
git clone https://github.com/mail2tarunv-cpu/Venn.git
cd Venn
python3 -m http.server 8000
# Open http://localhost:8000
```

[Development setup, tests, plugin build and deployment](docs/GETTING_STARTED.md) · [Changelog](CHANGELOG.md)

Designed and developed by [Tarun Venkatesan](https://tarunvenkatesan.com), with AI-assisted development. Independent prototype; not affiliated with Figma or GitHub.
