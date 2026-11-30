# Token compatibility

| Format or feature | Current support |
| --- | --- |
| W3C/DTCG-style JSON | $value, $type, inherited types, supported 2025.10 sRGB colour objects |
| Style Dictionary | value, type |
| Tokens Studio | sets (including under values), set order and $themes |
| Colours | Opaque supported hex and rgb/rgba values |
| Numbers | Numeric values and supported dimensions in px or rem |
| Aliases | Reference chains; cyclic references are skipped |
| Modes | Supported theme and extension-mode values |
| Figma names | Normalized comparison across case, separators and spaces |

Composite typography, shadows, transparent colours and unsupported types are skipped. Numeric sub-properties can be supported independently of composite tokens. This is not a claim of full specification conformance.

The original development README recorded checks against NangoHQ/nango (435 values, Light and Dark) and highlight/highlight (127 colours). These are historical checks, not current integration certifications.

[Parser](../tokens.js) · [Parser tests](../tests/tokens.test.cjs)

Unsupported recognized token values and unresolved/cyclic aliases now produce warnings. Object dimensions accept only px/rem. Rem conversion assumes a 16px base. Tokens Studio theme sets not selected by any theme are excluded; complex theme groups are not fully modeled.
