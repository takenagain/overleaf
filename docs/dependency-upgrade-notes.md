# Dependency refresh, 23 November 2026

Baseline: origin/staging 1f21414b0d, which already contains upstream main
e039ad26c5. Work is on `maintenance/2026-11-23-dependencies`; nothing is pushed.

## Versions and pins

Node.js 26.13.1 and bundled npm 12.2.3 are the newest 26.x and npm releases.
The Phusion base moves to `resolute-1.0.26`, MongoDB to `9.0.8`, and the
Emscripten image to `7.0.1`; all are pinned by tag and `@sha256` digest. The
Redis image is unchanged at `8.10.3-alpine`, now also pinned by digest. Hunspell
1.7.6 and the five GitHub Actions in `build-and-push-ghcr.yml` were already at
their latest releases and are unchanged.

## npm and Java

Direct dependencies, overrides and resolutions were moved to the newest release
published before Yarn's `npmMinimalAgeGate: 3d` cutoff, 2026-11-20T06:55Z.
Versions newer than the cutoff were quarantined by Yarn and are held back as
listed below. The lockfile was then refreshed with `yarn up -R` for those
direct names, so transitive packages also move within their declared ranges.

Major updates: `@google-cloud/storage` 8 to 9 (object-persistor, docstore,
filestore, history-v1, web), `connect-redis` 10 to 11 (real-time, web),
`range-parser` 1 to 2 (filestore), `@testing-library/jest-dom` 7 to 8 (web),
`eslint-plugin-unicorn` 79 to 80 (root, web) and
`stylelint-config-standard-scss` 17 to 18 (web). `range-parser` 2 has no default
export and returns `{ code, type, ranges }`; `_getRange` in filestore's
`FileController.js` now uses the named `parse` export and that shape. The
connect-redis 11 client methods are the ones the `redis-wrapper` adapter already
provides.

`postman-request` moves from 2.88.1-postman.52 to .53 in web, chat and the root
resolution. An earlier pin to the `8-beta.1` prerelease was caught before commit.

Java: six minor or patch bumps in `services/git-bridge/pom.xml` (commons-lang3,
logback-classic, AWS SDK v2 `s3`, mockserver, bouncycastle, netty-bom). No stable
Maven major was taken; the newer majors found are pre-releases.

Held by the age gate (newest release published after the cutoff, so the
previous or next-older release is in use):

- `@aws-sdk/client-s3` 3.1173.0 (newest 3.1175.0 published after the cutoff)
- `@aws-sdk/lib-storage` 3.1173.0 (newest 3.1175.0 published after the cutoff)
- `@aws-sdk/s3-request-presigner` 3.1173.0 (newest 3.1175.0 published after the cutoff)
- `utf-8-validate` 6.0.6 (newest 6.1.0 published after the cutoff)
- `eslint-plugin-cypress` 7.1.0 (newest 7.2.0 published after the cutoff)
- `@lezer/common` 1.5.5 (newest 1.5.6 published after the cutoff)
- `i18next` 27.2.2 (newest 27.2.4 published after the cutoff)
- `@aws-sdk/client-ses` 3.1173.0 (newest 3.1175.0 published after the cutoff)
- `knip` 6.46.1 (newest 6.48.0 published after the cutoff)
- `@customerio/cdp-analytics-node` 0.8.2 (newest 0.8.4 published after the cutoff)
- `isomorphic-git` 1.44.17 (newest 1.44.18 published after the cutoff)
- `@babel/core` 8.1.2 (newest 8.1.3 published after the cutoff)
- `@babel/plugin-transform-modules-systemjs` 8.1.0 (newest 8.1.3 published after the cutoff)
- `webpack-dev-middleware` 8.6.1 (newest 8.6.3 published after the cutoff)
- `@ai-sdk/google-vertex` 5.0.142 (newest 5.0.144 published after the cutoff)
- `@ai-sdk/mcp` 2.0.101 (newest 2.0.103 published after the cutoff)
- `@ai-sdk/openai` 4.0.121 (newest 4.0.122 published after the cutoff)
- `@aws-sdk/client-sesv2` 3.1173.0 (newest 3.1175.0 published after the cutoff)
- `ai` 7.0.177 (newest 7.0.179 published after the cutoff)
- `bowser` 2.15.0 (newest 2.15.1 published after the cutoff)
- `mongoose` 9.12.2 (newest 9.12.3 published after the cutoff)
- `nodemailer` 10.6.0 (newest 10.6.1 published after the cutoff)
- `@ai-sdk/react` 4.0.181 (newest 4.0.184 published after the cutoff)
- `@babel/plugin-transform-typescript` 8.0.6 (newest 8.1.3 published after the cutoff)
- `@sentry/browser` 11.15.0 (newest 11.16.0 published after the cutoff)
- `@storybook/addon-a11y` 10.6.7 (newest 10.6.8 published after the cutoff)
- `@storybook/addon-docs` 10.6.7 (newest 10.6.8 published after the cutoff)
- `@storybook/addon-links` 10.6.7 (newest 10.6.8 published after the cutoff)
- `@storybook/addon-styling-webpack` 3.0.2 (newest 3.0.3 published after the cutoff)
- `@storybook/cli` 10.6.7 (newest 10.6.8 published after the cutoff)
- `@storybook/react-webpack5` 10.6.7 (newest 10.6.8 published after the cutoff)
- `@tanstack/react-virtual` 3.14.26 (newest 3.14.28 published after the cutoff)
- `dompurify` 3.4.18 (newest 3.5.0 published after the cutoff)
- `eslint-plugin-storybook` 10.6.7 (newest 10.6.8 published after the cutoff)
- `focus-trap` 8.2.5 (newest 8.2.6 published after the cutoff)
- `postcss-loader` 8.2.1 (newest 8.2.2 published after the cutoff)
- `sass-loader` 17.1.0 (newest 17.1.1 published after the cutoff)
- `storybook` 10.6.7 (newest 10.6.8 published after the cutoff)
- `stylelint` 18.0.0 (newest 18.1.0 published after the cutoff)

Patches: `router` 2.2.0 is replaced by a patch for 2.3.0
(`router-npm-2.3.0-69494b990b.patch`). The lockdown hunk that touches
`parentParams` and `restore` was adjusted for the `matchedRoute` argument that
2.3.0 adds. `prettier` 3.9.10's patch is dropped because 3.10.1 already contains
the format-cache invalidation it added. The `deepmerge` backport is kept: GitHub
marked its advisory withdrawn on 2026-11-16, but a withdrawal is not an upstream
fix, so removing the patch is left for a separate decision.

Forks: `socket.io` 0.9.19-overleaf-12 and `socket.io-client` 0.9.17-overleaf-6
are the newest tags. The CodeMirror forks and `@overleaf/dictionaries` v0.0.3
are at their default-branch heads or latest tag. `diff-match-patch` and
`node-fast-crc32c` remain at commits on their default branches, which are newer
than their latest tags.

## Verification

Run on this branch and on a detached worktree of origin/staging (the baseline),
with Node 26.13.0, Yarn 4.18.1, `NODE_ENV=test TZ=UTC`:

- `yarn install` regenerated the lockfile; `yarn install --immutable` passes.
- `yarn format` fails on both trees before and after the change: the root script
  has no file arguments and Prettier reports "cannot be used when formatting
  stdin". Prettier `--check` passes on every changed JSON, YAML and Markdown file.
- `yarn lint` fails on both trees: no ESLint configuration is tracked.
- Per-package `types:check` and `test:unit` exit codes match the baseline for
  every library, service and tools package. Failure counts and TypeScript error
  messages are identical. Failures that already exist on the baseline: types in
  mongo-utils, o-error, object-persistor, overleaf-editor-core, validation-tools;
  unit tests in logger (1), metrics (2), mongo-utils, settings (1), docstore (3),
  document-updater (12), history-v1 (missing `redis.history` config), and clsi
  (test:unit exceeds the 900 s timeout). `services/chat` has no unit tests and
  project-history passes 613 tests. The four mocha services that reference
  `$TEST_NAME_PATTERN` were rerun with it set empty: project-history, document-updater
  and history-v1 give the same result on both trees.
- Web unit tests (`vitest run`): 5270 passed and 64 failed on both trees, with
  the same failing test set. The `bin/test_unit_run_dir` runner is absent from
  this checkout, so the suite was run through vitest directly.
- Web `tsc --noEmit` reports the same 40 errors on both trees, all from private
  modules absent from this checkout.
- `test:frontend` does not load on either tree (`lezer-latex/latex.terms.mjs` is
  missing), so frontend tests are not verified.
- Java: `mvn` is not installed and only JDK 17 is present, so the bridge was not
  compiled or tested. The pom is XML-valid and the new coordinates exist on Maven
  Central.
- Docker images were not built or scanned; Docker and Podman were not used. The
  digests were resolved through the registry API, and the MongoDB and Redis
  digests were rechecked.

Database and deployment notes: see [runtime-upgrades.md](runtime-upgrades.md).
The MongoDB 9.0.8 default still requires the staged procedure there for existing
data.

The security review is in [cve-review-2026-11-23.md](security/cve-review-2026-11-23.md).

# Dependency refresh, 10 November 2026

The upstream/main commit is unchanged at e039ad26c5; origin/main matches it and
staging already contains it. All 28 npm manifests, overrides and recursive
resolutions were refreshed against current stable registry releases. New major
updates include glob 14, minimatch 11, i18next 27, react-i18next 18, jsdom 31,
Stylelint 18, esmock 3, Emscripten 7 and google-java-format 2. Node is now
26.13.0, bundled npm 12.2.2, Hunspell 1.7.6, Redis 8.10.3 Alpine and the Phusion
base resolute-1.0.24. Java keeps Java 21 bytecode compatibility; Guava, Jackson
and Netty are aligned to current secure releases.

Security/compatibility changes retain CSRF validation with cookie 2, prevent
deepmerge prototype poisoning with a local backport, preserve Babel root paths
with glob 14, and update Smithy to remove a credential-redaction defect.
The obsolete esmock PnP patch was removed because this branch uses node_modules.
The updated Cypress reporter keeps its Mocha 12 compatibility patch.
An asynchronous email-form assertion now waits for the button state update.
CE realtime CORS now defaults to the configured site origin, retaining explicit
admin overrides and matching IPv6/ports literally.

See the [CVE review](security/cve-review-2026-11-10.md) for current findings,
component versus official-image fixes, source/bundled scope and test limitations.
The database maintenance steps remain in [runtime-upgrades.md](runtime-upgrades.md).

The earlier baseline report follows for historical context.

# Dependency upgrade, 25 October 2026

The fork's `main` tracks upstream `overleaf/overleaf:main`. Fork configuration
and dependency migrations live on `staging` so the existing fast-forward sync
remains possible.

## Versions and compatibility

All 28 current npm manifests and their overrides were checked against the
registry's latest releases. The lockfile was refreshed recursively as well.
The upgrade includes React 19, Express 5, Mongoose 9, MongoDB driver 7,
Redis client 6, connect-redis 10, PDF.js 6, Uppy 6, Babel 8, Vitest 5,
Cypress 16 and current GitHub Actions pinned to release commit hashes.

The application now runs Node.js 26 (verified with 26.12.1), Yarn 4.18.1,
Ubuntu 26.04 and TeX Live 2026. Compose declares MongoDB 9.0.4 and Redis
8.8.3. Hunspell 1.7.5 was rebuilt with Emscripten 6.0.13.
See [runtime-upgrades.md](runtime-upgrades.md) before upgrading existing data.
No running deployment or persistent volume was upgraded during this work.

Type checks use the native TypeScript 7.0.2 compiler through
`tools/type-check.mjs`. ESLint's current parser still needs the TypeScript 6
JavaScript API, supplied separately through the official `@typescript/typescript6`
alias. The Java bridge retains Java 21 bytecode compatibility and was verified
with Maven 3.10.0, JDK 27 and Git 2.53.0. Its formatter dependency is updated for
JDK 27's compiler API.

The custom Overleaf Socket.IO protocol forks remain at their latest Overleaf
release tags; dictionaries and editor forks use their current supported source
revisions. These are intentionally different packages/protocols from the npm
Socket.IO implementation. Transitive libraries retain the API versions required
by their owners, including the legacy XML signature API used inside SAML.
Both XML signature versions have explicit XML MIME types and signature/tampering
regression checks. The deprecated `request` entry now aliases the maintained
`postman-request` implementation, also used by the upgraded retry wrapper.

## Application and publishing changes

The former GHCR build extended a released ShareLaTeX image and did not include
this repository's source. The workflow now builds the native base and application
from the checkout, connects stages by immutable image digests, installs the
fork's TeX extras, checks the image and then publishes its branch/SHA tags.

Compatibility migrations preserve request validation, OAuth/SAML parsing,
Redis session TTL and NX/XX safeguards, editor layout persistence, legacy
translation plural resources, uploads, PDF destruction, and ZIP downloads.
Obsolete dependency patches are removed; retained patches are rebased and
covered by focused integration tests.

## Validation boundaries

Verification includes immutable Yarn installation, production webpack and Pug
compilation, real Hunspell spelling, PDF parsing, ZIP extraction, OAuth redirects
and callbacks with request protection on/off, XML signing and tamper rejection,
HTTP error handling, Redis adapter/session tests, and MongoDB-backed rate limits.
The Java bridge passes all 130 tests and its formatting/package checks.

The available frontend run passes 1,599 tests, with one existing pending test.
Ten additional tests expect private settings/sidebar modules absent from the
public upstream repository. Other full-suite and TypeScript checks also reference
absent SaaS modules, story helpers, and `webpack.config.dev`; those checks are
not reported as passing. No private features, fake production implementations,
or committed test exclusions were introduced to hide these limitations.

Use the repository's unit commands with `NODE_ENV=test` and `TZ=UTC`. Mongo
cleanup helpers require the database name `test-overleaf`; use disposable test
instances. The normal deployment configuration must not be used for tests.
