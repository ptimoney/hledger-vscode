# Roadmap

## Next

- **Dependabot #138: `vscode-languageclient` 11 → 12** (major, needs a manual
  look). #139 (`glob` 13 → 14, dev) is also a major, so it isn't auto-merged.

## Notes / TODO

- `CHANGELOG.md` stops at 0.1.5, but the extension is at 0.4.9. Either backfill it
  or drop it in favour of GitHub releases.
- The packaged extension includes `CLAUDE.md` and `ROADMAP.md`; add them to
  `.vscodeignore` before the next release.
- Releasing = push a `v*` tag; `release.yml` publishes with the `VSCE_PAT` and
  `OVSX_PAT` secrets. `VSCE_PAT` is an Azure DevOps token (dev.azure.com, All
  accessible organizations, Marketplace: Manage) and expires: when a release
  fails with "expired Personal Access Token", make a new one, set it with
  `gh secret set VSCE_PAT`, and re-run the release run.
