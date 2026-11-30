# Current limitations

- Public repositories only in the active prototype; private-repository backend integration is not configured.
- The dashboard compares GitHub commits, not a live read of Figma. Its initial baseline can be assumed.
- The Figma plugin must run in Figma Desktop for the documented import workflow. It does not run continuously in the background.
- One variable collection per run. Figma-only variables are left intact.
- Supported opaque colour and numeric values only; composite typography, shadows and transparent colours are skipped.
- Selected existing variables and the GitHub head are rechecked before writes. Concurrent edits and recovery failures remain possible; rollback is best effort.
- Receipts and workspace state are browser-local, not authenticated server audit records or cross-device synchronization.
- The development plugin has not been presented here as a published Community plugin.

The optional backend is a separate implementation path, not a deployed capability of the public prototype.

- A receipt with no Figma file key is recorded without advancing the baseline. A matching receipt is a snapshot, not continuous verification.

- Unsupported source tokens are reported as warnings (recognized token shapes only). The parser is not a complete DTCG validator; aliases, theme-set precedence, and mode combinations still need broader fixtures.
