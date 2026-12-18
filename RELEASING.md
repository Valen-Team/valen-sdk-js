# Releasing @valen-team/sdk

`@valen-team/sdk@0.4.0` was published on 2026-11-10 from `npm-v0.4.0` through [GitHub Actions](https://github.com/Valen-Team/valen-sdk-js/actions/runs/42819331384), with Trusted Publishing and provenance. Public SHA512, `latest` and installed-package smoke tests passed; see `validation/npm-0.4.0.json`.

`@valen-team/sdk@0.3.0` was published on 2026-10-31 from `npm-v0.3.0` through [GitHub Actions](https://github.com/Valen-Team/valen-sdk-js/actions/runs/41156099763), with Trusted Publishing and provenance. Public SHA512, `latest` and installed-package smoke tests passed; see `validation/npm-0.3.0.json`.

`@valen-team/sdk@0.2.1` was published on 2026-10-30 from tag `npm-v0.2.1` through GitHub Actions with npm Trusted Publishing and provenance ([workflow](https://github.com/Valen-Team/valen-sdk-js/actions/runs/40990770510)). Provenance requires `repository.url` in `package.json` to match the GitHub repository's case exactly (`Valen-Team/valen-sdk-js`).

## Initial 0.2.0 scope migration (historical)

0.2.0 was initially published on [npm](https://www.npmjs.com/package/@valen-team/sdk/v/0.2.0) as `@valen-team/sdk@0.2.0` (`latest` now tracks the most recent release above). Registry integrity matches the reviewed artifact; see `validation/npm-0.2.0.json`. The npm package name is `@valen-team/sdk`. The original `@valen` scope was unavailable. The existing GitHub `v0.2.0` tag is preserved; the `npm-v0.2.0` tag records the new scope. Change dependency names and imports to `@valen-team/sdk`. Inference source and dependency versions are unchanged.

For that initial 0.2.0 manual bootstrap before Trusted Publishing was configured, the reviewed tarball from `npm pack --ignore-scripts` was published once with interactive 2FA, and verified against `https://registry.npmjs.org/@valen-team%2fsdk/0.2.0`. All subsequent releases use the automated workflow below.

## Later releases

Releases publish from GitHub Actions through [`.github/workflows/publish.yml`](.github/workflows/publish.yml) with npm Trusted Publishing, so no npm token or browser 2FA is needed.

One-time setup: on npmjs.com, open `@valen-team/sdk` → Settings → Trusted Publisher, choose GitHub Actions and enter organization `Valen-Team`, repository `valen-sdk-js`, workflow `publish.yml` and environment `npm`. Create the `npm` environment under the repository's Settings → Environments.

For each release:

1. Set the version in `package.json`, `package-lock.json` (two root entries) and `VERSION` in `src/index.js`; `npm test` checks that `VERSION` matches `package.json`.
2. Add the release to `CHANGELOG.md` and update the install commands in both READMEs.
3. Commit, then tag and push `npm-vX.Y.Z`. The workflow runs the tests and type checks and publishes with provenance.

Python `valen-sdk` publishes separately on PyPI.
