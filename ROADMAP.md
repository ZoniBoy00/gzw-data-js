# GZW Data Client Roadmap

This roadmap covers `@zoniboy/gzw-data-client`, the zero-dependency JavaScript/TypeScript client for the GZW Data API.

## Current status

- **Package manifest version:** `0.9.10`
- **npm publication:** `0.9.10` is published by the matching tag workflow; verify its completed Release run and `npm view @zoniboy/gzw-data-client@0.9.10 version`.
- **Runtime:** `0.8.x` and `0.9.x` support Node.js 22+ and modern browsers; published `0.7.3` remains compatible with Node.js 18+
- **Runtime dependencies:** 0
- **API default:** `https://gzw-data.dev/api/v1`
- **Verification:** use the current GitHub Actions run; test counts are not maintained as static roadmap data.
- **License:** MIT

## Completed

- [x] Typed generic dataset resources with extensible `GzwRecord` fallback.
- [x] Typed models for common datasets including weapons, ammunition, armor, tasks, keys, medical, and provisions.
- [x] Versioned production API default.
- [x] Pagination and async iteration.
- [x] AbortSignal cancellation.
- [x] Direct single-record route support.
- [x] Stable `GzwApiError` fields and error codes.
- [x] Retry handling for network errors, server errors, and rate limits.
- [x] Retry-After parsing and delay caps.
- [x] Optional safe debug hooks without response bodies.
- [x] Search, stats, health, images, OpenAPI, metadata, and API-root helpers.
- [x] Type tests and malformed-response tests.
- [x] Published package inspection and live contract smoke-test commands.
- [x] Zero runtime dependencies.
- [x] `CONTRIBUTING.md` with SDK development and npm release guidance.

## Next priorities

Only prioritize work backed by a real compatibility, maintenance, or consumer need. Dataset names, metadata, and records come from the live API; new data alone is not an SDK release trigger. Framework adapters and extra convenience APIs are not release goals by themselves.

### 1. API contract synchronization — `0.5.0`

- [x] Add a documented API/SDK compatibility matrix.
- [x] Add a separate 429 contract test.
- [x] Detect breaking response-shape changes before release.
- [x] Document the implemented health, version, metadata, search, stats, dataset, export, image-index, and OpenAPI helpers.
- [x] Add release notes for public API contract changes.

### 2. Generated types

- [x] Add a deterministic `generate-types` command from OpenAPI and live metadata.
- [x] Generate known dataset names and endpoint metadata into reviewable source.
- [x] Keep the generated name/metadata snapshot optional for autocomplete; runtime dataset discovery remains API-driven.
- [x] Keep dynamic datasets usable without requiring an SDK release.
- [x] Keep generated stable types separate from the extensible fallback type.

### 3. Convenience APIs

- [x] Add typed convenience accessors only for high-value datasets.
- [x] Add `metadata()` and `dataset().info()` helpers.
- [x] Add typed smart-route helpers only when their server contracts are stable.
- [x] Keep request logic shared rather than duplicating it for each dataset.

### 4. Performance and composition

- [x] Add optional in-memory GET caching with an explicit TTL.
- [x] Cache only successful requests and keep caching disabled by default.
- [x] Add cache invalidation and clear methods.
- [x] Add typed batch loading with bounded concurrency.
- [x] Add optional in-flight request deduplication.
- [x] Preserve shared retry and cancellation behavior for batch requests.

### 5. Future framework integrations — `1.0.0`

- [ ] Consider a separate `@zoniboy/gzw-data-react` package only when a real consumer needs it.
- [ ] Keep framework dependencies out of the core package.
- [ ] Add examples for Vite, React, Next.js, Python consumers, and Node CLI usage.

### 6. Release and maintenance

- [x] Add release notes guidance and a release checklist to the repository.
- [x] Define and document semantic versioning.
- [x] Add a CI tarball smoke test for the packed package.
- [x] Add a published-package installation smoke command.
- [x] Add release automation: tag, CI, package inspection, npm publish, and GitHub release.
- [x] Add published-package installation smoke tests.
- [ ] Add SDK version information to a safe client header if the API has a documented use for it.

### Version targets

The SDK follows semantic versioning. The version targets are milestones, not promises to publish a release without a verified need.

#### `0.4.x` — performance and composition line

- Stable generic dataset access.
- Stable pagination, iteration, retries, cancellation, and typed errors.
- Versioned `/api/v1` default.
- Zero runtime dependencies.
- Backward-compatible fixes and small additions only.

This section records historical `0.4.x` scope; it is not the current release status.

#### `0.3.0` — typed datasets and ergonomics

- [x] Stable shared types for high-value datasets.
- [x] Typed models for weapons, ammunition, armor, tasks, keys, medical, and provisions.
- [x] Extensible fallback type for unknown scraper fields and newly discovered datasets.
- [x] Type tests for public declaration behavior.
- [x] Add deterministic `generate-types` from OpenAPI and live metadata.
- [x] Generate known dataset names and endpoint metadata into reviewable source.
- [x] Keep generated stable types separate from dynamic `GzwRecord` data.
- [x] Add typed helpers for stable high-value smart routes.

#### `0.4.0` — performance and composition

- [x] Add optional in-memory GET caching with an explicit TTL.
- [x] Cache successful requests only and never cache aborted or failed requests.
- [x] Include query parameters in cache keys.
- [x] Add cache invalidation and clear methods.
- [x] Document that the cache is process-local and not persistent storage.
- [x] Add typed batch loading with bounded concurrency.
- [x] Add optional in-flight request deduplication.
- [x] Test cache hits, invalidation, deduplication, cancellation, and batch behavior.

#### `0.5.0` — contract and developer tooling milestone

- [x] API/SDK compatibility matrix.
- [x] Codegen-ready OpenAPI responses.
- [x] Deterministic generated dataset-name and type output.
- [x] Metadata and schema helpers.
- [x] Stronger contract tests for errors, pagination, search, and rate limits.
- [x] Release notes for public contract changes.

React and other framework adapters are intentionally deferred until the stable `1.0.0` line.

#### `0.6.0` — release readiness and ecosystem integration (released)

- [x] Release automation validates the package version, runs CI, publishes to npm, and creates a GitHub release.
- [x] Published-package installation smoke test passed against npm `0.6.0` (install, import, and live API call).
- [x] API/SDK compatibility matrix is published and maintained.
- [x] Metadata, schema, stats, health, readiness, changes, search, and smart-route helpers have consistent typed contracts.
- [x] Cross-repository integration checks cover scraper output, API metadata, OpenAPI, and SDK declarations.
- [x] Documentation and examples cover the main Node.js, browser, TypeScript, and bot use cases.

npm `0.6.0` and [GitHub release v0.6.0](https://github.com/ZoniBoy00/gzw-data-js/releases/tag/v0.6.0) are published. Its original publication workflow details are historical; the current release and provenance status is recorded under `0.7.2` below.

#### Production hardening and performance — already implemented in 0.6.0 (not a 0.7.0 release)

The features below were present in the SDK before the 0.6.0 release and are included in it. Their completed checkboxes do not mean that package version `0.7.0` was created or published.

- [x] Optional client-side caching has explicit TTL, invalidation, and query-aware cache keys.
- [x] Batch loading uses bounded concurrency and preserves cancellation/retry behavior.
- [x] In-flight request deduplication is tested if implemented.
- [x] Rate-limit, retry, malformed-response, and cancellation behavior are covered by contract tests.
- [x] Published-package smoke tests run from a clean temporary project.
- [x] No runtime dependency is added to the core package without a documented reason.

#### `0.7.0` — request control and typed batch outcomes (released)

- [x] Add optional per-attempt `timeoutMs` with abort and no-retry timeout semantics.
- [x] Type cross-dataset search results for known datasets while preserving dynamic datasets.
- [x] Add `getMany({ continueOnError: true })` ordered fulfilled/rejected outcomes.
- [x] Add regression tests and document the public behavior.

Implementation, tag `v0.7.0`, npm publication, clean published-package installation/import/API smoke test, and GitHub release are verified. The release workflow passed; package publication was completed from the authenticated npm session after the first workflow publish attempt returned HTTP 404.

#### `0.7.1` — invalid signal validation (released)

- [x] Validate AbortSignal-like inputs at the request boundary and during retry waits.
- [x] Return a clear TypeError for invalid runtime arguments before making a network request.
- [x] Add a regression test for invalid signal arguments.

The fix is published as npm `0.7.1`; tag `v0.7.1`, the GitHub release, CI, and a clean published-package smoke test are verified. The release workflow's npm publish step returned HTTP 404, so the package was published from the authenticated npm session; npm metadata does not show a verified provenance attestation.

#### `0.7.2` — package metadata for bundlers and provenance (released)

- [x] Mark the package as side-effect-free so bundlers can safely omit unused exports.
- [x] Declare the source repository so npm can validate GitHub Actions provenance.
- [x] Upgrade the release workflow to Node.js 22 and npm 11.5.1 for npm Trusted Publishing via GitHub Actions OIDC.
- [x] Verify the OIDC-backed publish, npm provenance, and clean published-package smoke test.

Published npm `0.7.2` with a verified SLSA provenance attestation. The release workflow, cross-repository checks, and published-package installation/import/API smoke test passed; GitHub release [v0.7.2](https://github.com/ZoniBoy00/gzw-data-js/releases/tag/v0.7.2) was created.

#### `0.7.3` — refreshed generated dataset metadata (released)

- [x] Regenerate the exported dataset-name list, record counts, and field metadata from current API metadata.
- [x] Verify generated output, package tests, API contract, and live API/scraper integration.
- [x] Publish the package with provenance and verify the exact npm artifact.

Published npm `0.7.3` with verified SLSA provenance. The clean published-package install/import/API smoke test passed, and the release workflow completed successfully. See [GitHub release v0.7.3](https://github.com/ZoniBoy00/gzw-data-js/releases/tag/v0.7.3).

#### `0.8.0` — numeric projections and Node.js 22+ (released)

- [x] Add optional `NumericValue` and `GzwRecord.numeric_values` declarations in published `0.8.0`.
- [x] Target Node.js 22+ in `0.8.0` and verify CI commands on Node.js 22 and 24.
- [x] Decide whether a release candidate is warranted by actual consumer feedback or an intentional public-contract freeze; don't cut one merely to follow a version target. (Joni requested a new npm package for the public type and Node.js floor changes.)
- [x] Review every exported runtime symbol, declaration, response envelope, and error code; document any known breaking change and migration path. (No runtime method or response behavior changed; `0.8.0` adds `NumericValue` typing and raises the minimum runtime to Node.js 22.)
- [x] Keep generated autocomplete snapshots optional and deterministic; runtime dataset discovery must remain API-driven.
- [x] Confirm release automation and npm provenance using a real candidate workflow run. (The exact npm version reports a SLSA provenance attestation; the release workflow and published-package smoke passed.)
- [x] Verify install, API compatibility, error/retry/cache/cancellation docs against current behavior.
- [x] Pass `npm run check`, contract checks, tarball smoke, and a clean install/import test of the candidate package; record the actual results. (Node.js 22/24 checks, live contract/integration, runtime tarball smoke, and a clean-consumer declaration compile passed.)

Published npm `0.8.0` with verified provenance. [GitHub release v0.8.0](https://github.com/ZoniBoy00/gzw-data-js/releases/tag/v0.8.0), tag `v0.8.0`, and the exact-version installation/import/API smoke test are verified.

#### `0.8.1` — refresh generated metadata and tooling (patch)

- [x] Refresh the generated autocomplete snapshot (`numeric_values` field metadata) and verify `npm run check:generated`.
- [x] Fix `tarball:smoke` on Windows. No runtime or public API change.

Released through the automated tag workflow; verify the exact version with `npm run published:smoke -- 0.8.1` after publishing.

#### `0.9.0` — item context helper

- [x] Add `client.itemContext(id)` for `GET /api/v1/items/{id}/context`; it returns `undefined` for a missing item.
- [x] Export the `GzwItemContext` type, document the helper in the README and compatibility matrix, and add a regression test.

Additive minor release: no existing method, type or error behavior changed. Verify the exact version with `npm run published:smoke -- 0.9.0` after publishing.

#### `0.9.1` — refresh generated dataset names (patch)

- [x] Refresh the generated autocomplete snapshot for the datasets added to the API in October 2026 and verify `npm run check:generated`.
- [x] No runtime or public API change.

Released through the automated tag workflow; verify the exact version with `npm run published:smoke -- 0.9.1` after publishing.

#### `0.9.4` — refresh generated dataset metadata (patch)

- [x] Regenerate the dataset metadata snapshot with current API fields and record counts.
- [x] Include binocular `image` and `slots`, disassembly-material `manufacturer` and handguard `reload_speed` metadata.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `0.9.5` — game-file datasets (patch)

- [x] Regenerate the dataset metadata snapshot with the 39 new `gamedata_*` datasets.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `0.9.6` — game-file datasets retired (patch)

- [x] Regenerate the dataset metadata snapshot after the API retired the `gamedata_*` datasets.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `0.9.7` — autocomplete snapshot refresh (patch)

- [x] Regenerate the dataset metadata snapshot after the scraper merged the singular `Handguard` wiki category into `handguards` and dropped fields the wiki no longer provides.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `0.9.8` — new dataset snapshot (patch)

- [x] Regenerate the dataset metadata snapshot after the API added `assault_scope`, `iron_sight`, `magnifier` and `receiver`.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `0.9.10` — autocomplete snapshot refresh (patch)

- [x] Add the `event_content` and `miscellaneous` datasets to the metadata snapshot.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `0.9.9` — autocomplete snapshot refresh (patch)

- [x] Regenerate the dataset metadata snapshot after the December scraper update dropped a few optional fields.
- [x] Preserve runtime API behavior and zero runtime dependencies.

#### `1.0.0` — stable public SDK and framework integrations

Publish `1.0.0` only when the public client contract is intentionally stable and documented, and there is a clear reason to leave pre-1.0.0 status:

- [ ] State the stability promise and breaking-change policy in public documentation.
- [ ] Complete the `0.8.0` release-candidate checks above and document migration notes for any breaking changes.
- [ ] Confirm maintainers can support the compatibility commitment and that the release is justified by real usage or downstream integration needs.
- [ ] Build framework adapters only when a real consumer/use case justifies their separate maintenance cost. If React demand exists, keep it in a separate package and test cancellation, stale requests, and SSR without browser globals.

### Semantic versioning policy

- **Patch:** bug fixes, documentation, test improvements, and internal changes with no public behavior break.
- **Minor:** backward-compatible methods, optional fields, helpers, and supported dataset types.
- **Major:** removed or renamed public methods, changed return semantics, incompatible error behavior, or other breaking client changes.
- Newly discovered datasets should remain available through the dynamic fallback without forcing a release.

## Feedback and support

Use [GitHub Issues](https://github.com/ZoniBoy00/gzw-data-js/issues) for reproducible bugs and concrete feature requests. Include the package version, Node.js/browser runtime, a minimal reproduction, expected behavior, and actual behavior; never include API keys, tokens, or private data. For API/data problems rather than SDK-client behavior, report them in the [GZW Data repository](https://github.com/ZoniBoy00/gzw-data/issues).

## Release checklist

Before publishing a version:

```bash
npm run check
npm pack --dry-run
```

Then:

1. Review the public declarations.
2. Review package contents.
3. Run a controlled, read-only live smoke test.
4. Update the GitHub release notes and version according to semver.
5. Publish only from a clean reviewed branch.
6. Install the published tarball in a clean temporary project.
7. Verify the npm version and public import.

## Design constraints

- Keep the runtime package dependency-free.
- Use `/api/v1` in all new examples.
- Do not hide non-record API errors as `undefined`.
- Do not duplicate the entire API dataset inside the SDK.
- Do not require a client release for every newly discovered scraper dataset.
