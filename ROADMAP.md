# Roadmap

## Next

- **Release 0.4.9.** `main` is pushed with the version already at 0.4.9; only the
  tag is missing (last tag `v0.4.8`). Pushing `v0.4.9` runs `release.yml`, which
  publishes to the VS Code Marketplace and Open VSX. This ships the bundled
  hledger-lsp 0.8.0 server, which picks up external edits to unopened journals
  (hledger-lsp#31).
- **Dependabot #138: `vscode-languageclient` 11 → 12** (major, needs a manual
  look). #139 (`glob` 13 → 14, dev) is also a major, so it isn't auto-merged.

## Notes / TODO

- `CHANGELOG.md` stops at 0.1.5, but the extension is at 0.4.9. Either backfill it
  or drop it in favour of GitHub releases.
