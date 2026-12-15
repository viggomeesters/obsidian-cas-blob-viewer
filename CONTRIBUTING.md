# Contributing

Open or reuse an issue describing expected behavior and a synthetic reproduction. Work on a branch and submit a focused PR. Run `./scripts/check.sh` and include actual host evidence for rendering/lifecycle changes. Keep code compatible with the declared Obsidian API minimum, preserve settings and keep all data access inside the selected vault.

Do not add GitHub Actions. Do not commit authentic vault data, local paths, credentials or generated settings. Mark controlled mocks, actual host tests and platform coverage separately.

## Local check

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, the type check and the Community preflight. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.
