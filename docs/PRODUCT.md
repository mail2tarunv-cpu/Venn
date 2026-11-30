# Product and design rationale

Venn explores a code-first design-system workflow. Its motivation is a common collaboration gap: production tokens change, while design libraries must be updated deliberately.

## Product loop

Detect a change in GitHub → inspect visual differences → review actual Figma variables → apply selected updates → verify and record.

## Interaction decisions

- **Show visual specimens, not only raw values.** A colour or radius is easier to judge in a visual comparison.
- **Group by change type and commit.** This preserves the distinction between what changed and when it changed.
- **Keep a baseline visible.** A commit comparison is not proof of current Figma state. The plugin provides that direct check.
- **Ask for approval.** Automatic writes could overwrite intended local edits. Extra Figma variables are not deleted.
- **Use a sample first.** The Penny repository and Figma file demonstrate the workflow without requiring the visitor's own design system.

## Evaluation

The [November 19 scenario-based walkthrough](../demo/screens/AUDIT.md) documents internal inspection, screenshots and iterative fixes. It is not participant research or evidence of measured user impact.

## Scope

The goal is a focused design-token workflow, not a general two-way component synchronization platform. See [limitations](LIMITATIONS.md).
