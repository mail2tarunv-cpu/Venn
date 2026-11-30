# Testing

[GitHub Actions](https://github.com/mail2tarunv-cpu/Venn/actions/workflows/test.yml) runs Node and Python tests on pushes and pull requests.

| Suite | Coverage examples |
| --- | --- |
| [Token tests](../tests/tokens.test.cjs) | Normalization, aliases, cycles, mode handling, supported formats, diff classification |
| [Plugin tests](../tests/plugin.test.cjs) | Shared parser parity, no writes during check, selection, alias writes, stale state, rollback and receipt URL guard |
| [Backend tests](../tests/backend.test.cjs) | Classification and unconfigured/unauthorized request guards |
| [Browser tests](../tests/test_browser.py) | Browser workflow using Playwright |

```sh
npm run test:tokens
npm run test:plugin
npm run test:backend
npm run test:browser
npm test
```

Plugin tests use simulated Figma APIs; browser tests are not a substitute for manual end-to-end verification inside Figma Desktop. See the [sample guide](GETTING_STARTED.md) for that workflow.

Additional regression cases cover wrong-file/stale receipts, incomplete rollback, concurrent variable creation, incompatible rows, normalized names, unsupported values and read-only checks. The plugin ZIP is checked against its source in CI.
