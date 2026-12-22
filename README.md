# @zoniboy/gzw-data-client

[![npm version](https://img.shields.io/npm/v/%40zoniboy%2Fgzw-data-client?label=npm)](https://www.npmjs.com/package/@zoniboy/gzw-data-client)
[![CI](https://github.com/ZoniBoy00/gzw-data-js/actions/workflows/ci.yml/badge.svg)](https://github.com/ZoniBoy00/gzw-data-js/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/ZoniBoy00/gzw-data-js)](https://github.com/ZoniBoy00/gzw-data-js/blob/main/LICENSE)

A zero-dependency, typed JavaScript/TypeScript client for the free [Gray Zone Warfare API](https://gzw-data.dev/). Build weapons databases, mission trackers, loot tools, Discord bots and dashboards without managing an API key. See the [online SDK guide](https://gzw-data.dev/docs/sdk/) for the quick start, dynamic dataset discovery, and type-checked integration examples.

- Node.js 22+ and modern browsers (current release `0.9.10`). Published `0.7.3` remains compatible with Node.js 18+.
- TypeScript declarations included
- Abortable requests and async pagination
- Retry handling for rate limits, server errors and transient network failures
- Typed dataset lookups with a compatible `get(id)` helper
- Bounded dataset exports through `dataset.export()`
- Typed batch loading with bounded concurrency through `dataset.getMany()`
- Optional process-local in-memory caching with TTL, invalidation and in-flight deduplication
- OpenAPI, health/readiness, stats, image and cross-dataset search helpers
- Typed metadata, schema, version and snapshot-change helpers
- Item context lookup (item, vendors and textual references) through `itemContext()`
- Typed stable smart-route helpers for armor, weapon parts and helmet mods
- Generated autocomplete for published dataset names with a dynamic fallback for new datasets
- API data refreshed by the public scraper workflow

## Changelog

### 0.9.10 — autocomplete snapshot refresh (December 2026)

- Add the new `event_content` and `miscellaneous` datasets to the generated autocomplete snapshot.
- No runtime behavior change in the client.

### 0.9.9 — autocomplete snapshot refresh (December 2026)

- Refresh the generated autocomplete snapshot after the December scraper update: a few optional fields (for example `weapon_handling`, `caliber` and `magnification` in some datasets) are no longer present in the API data. They were never required, so code that read them as optional keeps working.
- No runtime behavior change in the client.

### 0.9.8 — new dataset snapshot (December 2026)

- Add the new `assault_scope`, `iron_sight`, `magnifier` and `receiver` datasets to the generated autocomplete snapshot and refresh the fields of several attachment datasets. Fields such as `weapon_handling`, `slot` and `accepted_ammunition` are no longer present in some datasets; they were never required.
- The runtime already served the new datasets through `dataset(name)`; no runtime behavior change in the client.

### 0.9.7 — autocomplete snapshot refresh (November 2026)

- Refresh the generated autocomplete snapshot after the scraper data update: `stopped_by_armor_class_source`, `buy_price_source`, `weapon_handling`, `inventory` and a few handguard fields (`grid_size`, `reload_speed`, `slot`) are no longer present in the API data. They were never required, so code that read them as optional keeps working.
- Ammo `durability_modifier` and `accuracy_modifier` now follow the wiki sign convention (for example `-15 %` where the old data had `+15 %`).
- No runtime behavior change in the client.

### 0.9.6 — game-file datasets retired (November 2026)

- The API (4.7.0) retired the out-of-date `gamedata_*` datasets, so they leave the generated autocomplete snapshot. Code that called `client.dataset("gamedata_...")` now gets a not-found error from the API.
- Item values now come from GZW Items where it covers an item; fields such as `sell_price` may carry a `<field>_source: "gzwitems.com"` marker.
- No runtime behavior change in the client.

### 0.9.5 — game-file datasets (November 2026)

- Refresh the generated autocomplete snapshot with the 39 new `gamedata_*` datasets taken from the game files: `gamedata_<category>` item datasets (weight or `base_weight`, grid size, base price, vendors, sell prices, stats, slots, images), `gamedata_loot_tables`, `gamedata_loot_by_item`, `gamedata_hideout_*` (recipes, devices, rooms, storage, quests) and `gamedata_compatibility`.
- No runtime behavior or public API change; the new datasets are reachable with `client.dataset("gamedata_ammo")` and friends as generic `GzwRecord` datasets.

### 0.9.4 — client identification and package metadata (released November 2026)

- Outside browsers the client now sends `X-Client: gzw-data-js` so the API can count usage per client anonymously. Pass `headers: { "X-Client": "my-app" }` to name your own app instead.
- Add `homepage` and `bugs` to the package metadata so the npm page links to <https://gzw-data.dev/>.

### 0.9.3 — refresh generated dataset metadata (November 2026)

- Refresh the generated metadata snapshot from the current API, including binocular images and slots, disassembly-material manufacturers and handguard reload speed.
- Refresh record counts, including the corrected crafting materials and vendor stock.
- Runtime dataset access continues to fetch current data from the API.

### 0.9.2 — new datasets (released October 2026)

- Refresh the generated autocomplete snapshot with `vendor_stock`, `hideout_modules`, `experience_levels`, `experience_actions` and `disassembly_recipes`.
- Add typed records `VendorStock`, `HideoutModule` and `ExperienceLevel`; `client.dataset("vendor_stock")` and friends now return them.
- No runtime behavior change.

### 0.9.1 — refresh generated dataset names (released October 2026)

- Refresh the generated autocomplete snapshot with the new datasets `hideout`, `game_systems`, `task_guides`, `evidence`, `building_material`, `crafting_material`, `production_material`, `disassembly_material` and `uncategorized`.
- No runtime behavior or public API change.

### 0.9.0 — item context helper (released October 2026)

- Add `client.itemContext(id)` for `GET /api/v1/items/{id}/context`; it returns `undefined` when the item does not exist.
- Export the `GzwItemContext` type. No existing method, type or error behavior changed.

### 0.8.1 — refresh generated dataset metadata and tooling (released October 2026)

- Refresh the generated dataset-name list and field metadata so it includes the `numeric_values` field added in data 4.6.
- Make the tarball smoke script work on Windows. No runtime behavior or public API change.

### 0.8.0 — numeric projections and Node.js 22+ (released October 2026)

- Add typed optional `numeric_values` projections to `GzwRecord`.
- Require Node.js 22+ for the release; the previously published `0.7.3` remains compatible with Node.js 18+.
- Published to npm with GitHub Actions provenance; exact-version install/import and live API smoke passed.

### 0.7.3 — refresh generated dataset metadata (October 2026)

- Refresh the exported dataset-name list, record counts, and field metadata from the current GZW Data API metadata.
- Include newly available datasets and remove stale dataset/field metadata.

### 0.7.2 — package metadata for bundlers and provenance (October 2026)

- Mark the package as side-effect-free so bundlers can safely omit unused exports.
- Declare the source repository so npm can validate the GitHub Actions provenance statement.

### 0.7.1 — clearer invalid signal errors (September 2026)

- Reject non-`AbortSignal` values with a clear `TypeError` before starting a request or retry wait.


### 0.7.0 — bounded requests and batch outcomes (September 2026)

- Added the optional `timeoutMs` request timeout; timeout failures use `GzwApiError` code `TIMEOUT` and are not retried.
- Typed cross-dataset search results by known dataset while retaining dynamic dataset compatibility.
- Added `getMany(..., { continueOnError: true })` with ordered fulfilled/rejected outcomes; missing records remain fulfilled with `value: undefined`.


### 0.6.2 — cache invalidation and behavior documentation (September 2026)

- `clearCache(path)` now clears all cached query variants for that path without matching longer paths.
- Documented in-flight deduplication and AbortSignal behavior, iterator `maxPages`, and export count limits.

### 0.6.1 — non-JSON HTTP error handling (September 2026)

- Classify non-JSON 429 and 5xx responses from their HTTP status.
- Preserve `Retry-After` and rate-limit error metadata for non-JSON 429 responses.
- Keep malformed JSON on successful responses classified as `INVALID_RESPONSE`.

### 0.6.0 — API contracts and ecosystem integration (September 2026)

- Added typed readiness, dataset schema, and snapshot-change helpers.
- Added scoped/fuzzy search options while preserving the existing positional `AbortSignal` call.
- Tightened metadata, health, OpenAPI, version, and smart-route response types.
- Added source-to-API-to-SDK integration checks and CI coverage across the API and scraper repositories.
- Expanded Node.js/TypeScript, browser, and Discord bot documentation.

## Install

```bash
npm install @zoniboy/gzw-data-client
```

No API key is required.

## Quick start

```ts
import { GzwDataClient } from "@zoniboy/gzw-data-client";

const gzw = new GzwDataClient();

const weapons = await gzw.dataset("weapons").list({
  page: 1,
  perPage: 20,
});

console.log(weapons.data);
console.log(`${weapons.total} total weapons`);
```

## Dataset operations

Datasets are auto-discovered by the API, so new wiki categories are available without a client release. Filters are scoped to the dataset resource they are called on:

```ts
const weapons = gzw.dataset("weapons");

await weapons.list();
await weapons.list({ page: 2, perPage: 25 });
await weapons.search("AK-74");
await weapons.filter({ caliber: "5.45x39mm" });

const keys = gzw.dataset("keys");
await keys.filter({ type: "Keycard" }, { all: true });

// Fetch one record through the dedicated API route.
const item = await weapons.get("ak-74");

// Download a bounded server-side JSON export.
const exportResult = await weapons.export({ search: "AK", limit: 25 });

// Load multiple records with at most four requests in flight.
const records = await weapons.getMany(["ak-74", "ak-12"], { concurrency: 4 });

// Keep per-record failures without failing the whole batch.
const outcomes = await weapons.getMany(["ak-74", "missing"], { continueOnError: true });
for (const outcome of outcomes) {
  if (outcome.status === "fulfilled") console.log(outcome.value?.name);
  else console.error(outcome.reason.code);
}
```

`get(id)` calls `/api/v1/<dataset>/<id>` directly. The API may resolve a reviewed
legacy ID to the canonical record; returned records keep their current `id`.
A missing record returns `undefined`, while other API errors are exposed as
`GzwApiError` instances.

The current API can add an optional `numeric_values` map to records while keeping
source strings unchanged. Each entry is `{ value: number, unit: string }`; only
unambiguous unit-bearing values are projected. `GzwRecord` exposes this map as an
optional typed property, including for dynamically discovered datasets.

`dataset.export({ limit })` requests a bounded export, but the API controls its own maximum: `export.maxRecords` reports the server-side cap, not necessarily the requested `limit`. `export.count` reports the number of records returned for that request.

### Async iteration

Iterate through all pages without manually managing pagination:

```ts
for await (const weapon of gzw.dataset("weapons").iterate({ perPage: 50 })) {
  console.log(weapon.name);
}
```

The iterator stops at `totalPages`, an empty page, or an incomplete page. If it reaches the configurable `maxPages` safety limit before completion, it throws a `RangeError` rather than silently returning partial data. Pass an `AbortSignal` as the second argument to cancel it:

```ts
const controller = new AbortController();
const iterator = gzw.dataset("tasks").iterate({ perPage: 100 }, controller.signal);
controller.abort();
```

Known datasets receive stable TypeScript models while scraper-dependent fields remain optional. Unknown or newly discovered datasets continue to use the extensible `GzwRecord` fallback:

```ts
const weapons = gzw.dataset("weapons");
const response = await weapons.list();
const first = response.data[0];

first.caliber;          // string | undefined
first.fire_rate;        // string | undefined
first.future_wiki_field; // unknown
```

Use `GzwDataset` for dataset names with autocomplete for known datasets while still accepting new string names. Use `DatasetRecord<Name>` when building typed adapters around a dataset name.

The generated `KnownGzwDataset` union is a compile-time autocomplete snapshot; exported `generatedDatasetInfo` is static metadata. Neither is the runtime registry, and their counts and field lists can lag the API. For current data, use `gzw.metadata()`, `gzw.dataset(name).info()`, or dataset responses. New API datasets and fields can be queried without an SDK release; unknown record fields use the extensible `GzwRecord` type.

You can also provide a project-specific record type:

```ts
import { GzwRecord } from "@zoniboy/gzw-data-client";

type CustomWeapon = GzwRecord & {
  caliber?: string;
  fire_rate?: string;
};

const customWeapons = gzw.dataset<CustomWeapon>("weapons").list();
```


## API helpers

```ts
const stats = await gzw.stats();
const health = await gzw.health();
const ready = await gzw.ready();
const api = await gzw.endpoints();
const version = await gzw.version();
const fullMetadata = await gzw.metadata();
const weaponMetadata = await gzw.metadata("weapons");
const weaponSchema = await gzw.schema("weapons");
const changes = await gzw.changes();
const images = await gzw.images();
const context = await gzw.itemContext("advanced-tracking-tag"); // item + vendors + references, or undefined
const matches = await gzw.search("Mosin", {
  datasets: ["weapons"],
  fields: ["name"],
  fuzzy: true,
  limit: 5,
});
const openApi = await gzw.spec();
```

`gzw.search(query, options, signal)` supports dataset and field scoping, fuzzy matching, and a result limit. The earlier `gzw.search(query, signal)` form remains supported.

`gzw.metadata()` returns the full registry with field types, optionality, nullability, examples, and capabilities. `gzw.metadata(dataset)` and `gzw.dataset(dataset).info()` return detailed metadata for one dataset; `gzw.schema(dataset)` returns the API's machine-readable schema metadata.

## Browser apps

Use the package through a browser bundler such as Vite. The SDK uses the browser's native `fetch` and does not require an API key:

```ts
import { GzwDataClient } from "@zoniboy/gzw-data-client";

const gzw = new GzwDataClient();
const result = await gzw.search("AK-12", { datasets: ["weapons"], limit: 5 });

for (const weapon of result.results.weapons ?? []) {
  console.log(weapon.name, weapon.id);
}
```

Keep API calls bounded in user-facing views by setting `limit` or using dataset pagination. For long-running requests, pass an `AbortSignal` and abort it when the view is disposed.

## Discord bots

Use Discord.js for commands and embeds while the SDK handles API requests and typed errors. Defer the interaction before awaiting the API:

```ts
import { GzwDataClient, GzwApiError } from "@zoniboy/gzw-data-client";
import { EmbedBuilder, type ChatInputCommandInteraction } from "discord.js";

const gzw = new GzwDataClient();

async function replyWithWeapon(interaction: ChatInputCommandInteraction, id: string) {
  await interaction.deferReply();
  try {
    const weapon = await gzw.dataset("weapons").get(id);
    if (!weapon) return interaction.editReply(`No weapon found for ID: ${id}`);

    const embed = new EmbedBuilder()
      .setTitle(weapon.name ?? weapon.id ?? "Weapon")
      .setDescription(`Caliber: ${weapon.caliber ?? "unknown"}`)
      .setColor(0xd9775f);
    return interaction.editReply({ embeds: [embed] });
  } catch (error) {
    const detail = error instanceof GzwApiError ? error.code : "REQUEST_FAILED";
    return interaction.editReply(`Could not load GZW data (${detail}).`);
  }
}
```

The Discord bot token belongs in the bot's local secret store or environment—not in SDK configuration or messages sent to the GZW API. A complete Discord.js example is also maintained in the [GZW Data API repository](https://github.com/ZoniBoy00/gzw-data/tree/main/examples/discord-bot).

## Configuration

```ts
const gzw = new GzwDataClient({
  baseUrl: "https://gzw-data.dev/api/v1",
  retries: 2,
  timeoutMs: 15_000,
  retryDelayMs: 250,
  maxRetryDelayMs: 30_000,
  cache: {
    ttlMs: 30_000,
    maxEntries: 100,
  },
  onRequest: ({ attempt, url }) => {
    console.log("request", attempt, url);
  },
  onResponse: ({ status, ok, url }) => {
    console.log("response", status, ok, url);
  },
  onRetry: ({ attempt, delayMs, status, url }) => {
    console.log(`Retry ${attempt} in ${delayMs}ms`, status, url);
  },
  headers: {
    "X-Client": "my-gzw-tool",
  },
});
```

Outside browsers the client sends `X-Client: gzw-data-js` by default. Set your own `X-Client` value, as above, so the API's anonymous usage counters can tell your app apart from other users. It is optional and no IP addresses or URLs are stored.

`cache` is disabled by default (`ttlMs: 0`). When enabled, only successful GET responses are cached. Cache keys include the complete request URL and query string, the cache is process-local and memory-only, and it is not a persistent storage layer. `clearCache("/weapons")` invalidates that path and all of its query variants; passing a path with a query string invalidates only that exact URL. Calling `clearCache()` clears the complete cache. Concurrent requests for the same URL share one in-flight request; its network request is controlled by the first caller's `AbortSignal`, and later callers cannot cancel their wait independently.

`dataset.getMany(ids, { concurrency })` loads records in input order while bounding the number of concurrent requests. It uses the same retry, cache, deduplication and cancellation behavior as individual requests.

For tests or server-side adapters, inject a custom fetch implementation:

```ts
const gzw = new GzwDataClient({ fetch: mockedFetch });
```

All methods accept an optional `AbortSignal` as their final argument. Passing another value at runtime throws `TypeError("signal must be an AbortSignal")` before a network request starts:

```ts
const controller = new AbortController();
const request = gzw.dataset("tasks").list({}, controller.signal);
controller.abort();
await request;
```

Dataset responses expose `dataVersion` when the API has scraper metadata available. It identifies the data snapshot used for the response and is separate from the response-time `timestamp`.

## Metadata and version helpers

```ts
const metadata = await gzw.metadata("weapons");
const version = await gzw.version();
const weapons = await gzw.dataset("weapons").info();
```

The generated `KnownGzwDataset` names are a compile-time autocomplete snapshot. `GzwDataset` accepts arbitrary strings, and dataset names, metadata, and records are resolved at runtime from the API, so new scraper datasets work without an SDK release. To populate an application dropdown with the current registry, use `(await gzw.metadata()).datasets.map((dataset) => dataset.name)`. IDE autocomplete itself is compile-time and cannot be refreshed from a remote API while typing. Unknown dataset records use `GzwRecord`; their fields are available as `unknown` until a stable model is intentionally added to the SDK.

Stable smart routes have typed convenience methods:

```ts
const armor = await gzw.armor();
const parts = await gzw.weaponParts();
const helmetMods = await gzw.helmetMods();
```

Run `npm run generate-types` only when intentionally refreshing the autocomplete snapshot. This does not affect runtime dataset discovery, which uses the API metadata endpoints. A weekly workflow compares the snapshot with the live API and opens a pull request only when dataset names, fields or field types changed (record counts are ignored); it never publishes to npm.

## Errors and retries

The client retries rate-limited responses and server/network/invalid-response failures. Retry delays use exponential backoff, respect `Retry-After`, and are capped by `maxRetryDelayMs`. Aborted requests are never retried. Other HTTP failures throw `GzwApiError`:

```ts
import { GzwApiError } from "@zoniboy/gzw-data-client";

try {
  await gzw.dataset("weapons").list();
} catch (error) {
  if (error instanceof GzwApiError) {
    console.error(error.status, error.code, error.requestUrl);
    console.error(error.isRateLimited, error.isServerError);
  }
}
```

`timeoutMs` defaults to disabled (`0`); when set, each network attempt is aborted at the deadline and throws `GzwApiError` with code `TIMEOUT` without retrying. Caller cancellation remains an `ABORTED` error. `GzwApiError` exposes the request URL, method, status text, safe response details, stable error code, and parsed `Retry-After` value. API errors use codes such as `RECORD_NOT_FOUND`, `DATASET_NOT_FOUND`, `INVALID_REQUEST`, and `RATE_LIMITED`; the complete error payload is available through `error.details`. Use `onRequest`, `onResponse`, and `onRetry` for observability without logging response bodies.

The runtime package has **zero dependencies**. TypeScript, `tsx` and Node types are development-only dependencies.

## Development

```bash
npm install
npm run check
npm run contract:check
npm run live:smoke
npm run contract:live
GZW_DATA_REPO=../gzw-data GZW_SCRAPER_REPO=../gzw-scraper npm run integration:check
npm run tarball:smoke
```

`npm run check` builds declaration files and runs the mocked HTTP test suite. `npm run live:smoke` performs a small health/data verification against the production API. `npm run contract:live` checks the API–SDK response contract; `npm run integration:check` checks the scraper-generated data against API metadata, verifies metadata/OpenAPI consistency, and exercises dataset discovery through the live SDK. Live checks are opt-in locally and run in CI and the scheduled API compatibility workflow.

The API/SDK compatibility boundary is documented in [docs/API-SDK-COMPATIBILITY.md](./docs/API-SDK-COMPATIBILITY.md). Use `npm run contract:check` for the release-gate response-shape checks and `npm run tarball:smoke` to install and exercise the packed package in a clean temporary project.

## Feedback and support

Found an SDK bug or have a concrete feature request? [Open an issue](https://github.com/ZoniBoy00/gzw-data-js/issues/new/choose) with the package version, runtime, a minimal reproduction, and expected versus actual behavior. Please don't include API keys, tokens, or private data. For API or dataset problems rather than SDK behavior, use the [GZW Data repository](https://github.com/ZoniBoy00/gzw-data/issues).

## Roadmap

The [roadmap](./ROADMAP.md) lists release-readiness criteria and possible future work. Priorities depend on real compatibility issues and consumer needs; framework integrations are not commitments absent a concrete use case.

## Related links

- [Online JavaScript/TypeScript SDK guide](https://gzw-data.dev/docs/sdk/)
- [Runnable SDK examples](./examples/sdk/)
- [GZW Data Console](https://gzw-data.dev/)
- [API Quick start](https://gzw-data.dev/docs/#quickstart)
- [API examples](https://gzw-data.dev/docs/examples/)
- [GZW Data API](https://gzw-data.dev/api)
- [GZW Data repository](https://github.com/ZoniBoy00/gzw-data)
- [Python client](https://pypi.org/project/gzw-data/) for the same API (`pip install gzw-data`, [guide](https://gzw-data.dev/docs/python/))

## License

MIT
