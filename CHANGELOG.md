# Changelog

## 1.1.0 - 2026-12-09

- Bunny's specs updated. New: scoped API keys (`Bunny::core()->scopedApiKeys()` lists, reads, creates, copies and deletes them, and lists the permissions they can be granted); pull zone tags (`PullZone::listPullZoneTags()`, `addPullZoneTags()`, `removePullZoneTags()` and `listTagsAcrossPullZones()`); Edge Script logs from `scripting-logging.bunny.net` (`Bunny::edgeScripting()->logs()`: `listEdgeScriptLogs()` for today, `listByDate()`); Magic Containers' `Applications::getApplicationLogs()`, `listApplicationLogLabels()`, `getApplicationLogLabelValues()` and `requestContainerExecSession()`, `Volumes::setVolumeMounts()`, and the `LogLabel`, `RollingUpdateFailurePolicy` and `Sorting` enums; and an optional `$timezone` on `LegacyLogs::getDailyLog()`.
- Database API (`@experimental`): Bunny replaced its `/v1` and `/v2` endpoints with `/v3`, and the client follows. `Database` and `Configuration` call `/v3`. `Database::list()` takes `$page`, `$search` and `$perPage` instead of `$groupId`, `readDatabase()` and `createDatabase()` are now `read()` and `create()`, and `update()`, `statistics()`, `aggregatedUsage()` and `activeStats()` are new. Gone: `databaseGroup()` and `databaseV2()` with their resources, `Database::previewFork()`, `previewListVersions()` and `previewDestructiveRestore()`, and `LiveMetrics::liveMetricsDBs()` and `liveMetricsGroups()`, which `liveMetricsOfDatabases()` replaces. The `Authorization`, `Authorization2` and `Authorization3` enums are deprecated for `AuthorizationV3`.
- `ApiClient` sends a path that is an absolute URL as it is, for endpoints on another host than the API's.
- Generator: an operation whose path declares its own server is sent there, and `paramNames` in `generator/config.php` names a parameter as `methodNames` names an operation. Experimental APIs no longer keep the operations Bunny removes: one kept there can hold the name of the operation that replaced it, which stopped `composer generate`.
- The weekly specs pull request also shows the output of `composer update-specs`, which lists the operations it keeps.

## 1.0.1 - 2026-11-04

- `CachingChoices::PAGE_TIMES` offers `0` and `60`. At `0` a browser asks every time, while the edge goes on keeping the response.
- `composer.json` has a `funding` entry pointing at [Vallic Cloud](https://vallic.com/cloud).
- Bunny's specs updated. New: `StreamVideoLibrary::resetWebhookSigningSecret()` and `resetLiveAutoCreateStreamKey()`, `Applications::getApplicationStatisticsCharts()`, which deprecates `getApplicationStatistics()`, GPU filters on `Regions::listRegions()` and `getOptimalBaseRegion()`, the `oci` registry type, and the `EnvironmentVariableSuggestionSource` and `FindContainerImageRegistryStatus` enums.
- Four Partner enum cases take Bunny's new names, with the old ones kept as deprecated constants: `PartnerContractBillingType::PostPaid` is now `PostPaidPayAsYouGo`, `PartnerCustomerContractCurrency::UsDollar` and `Euro` are `Usd` and `Eur`, and `PartnerCustomerProductType::EdgeScripting` is `Scripting`.

## 1.0.0 - 2026-10-27

The first stable release; from here, releases follow the rules in the README's Versioning section.

- A scheduled workflow downloads Bunny's specs every Monday, regenerates the client and opens a pull request with the changes and the release they need.

Everything below came in the `1.0.0-alpha` pre-releases.

- `Caching\ZoneCaching`: caching choices (`CachingChoices`: Smart Cache, varies, blocked countries, paths never cached, session cookies, browser times) as a pull zone's settings and Edge Rules, read back from a zone, and planned as the Edge Rule calls that bring a zone in line (`EdgeRulePlan`). `SessionCookies` holds frameworks' default session cookies.
- `RedisTokenBucket`: Bunny's purge limits shared by every process through Redis or Valkey (phpredis or Predis), so workers don't each spend the whole account limit. Falls back to counting in the process if the server stops answering.
- Logging API: `Bunny::logging()` searches a pull zone's CDN access logs (`logs()->queryLogs()`) and downloads a day's raw log (`legacyLogs()->getDailyLog()`, a stream). Generated from `specs/logging.json`; the generator's new `baseUrl` option supplies the host its spec leaves out.
- Partner Portal API: `Bunny::partner()` creates, invites and lists customers, and reads their pricing, products, contract, billing and audit log, using a partner account's key. Generated from `specs/partner.json`; `@experimental`.
- `PullZone::addPullZone()` returns the new pull zone (`PullZoneModel`), as Bunny answers, instead of nothing. The generator's new `responseSchemas` option declares a JSON response the spec leaves out.
- Tag purges always count against Bunny's Exact rate-limit bucket, as Bunny's docs say, including `HashedTagList`'s wildcard values. They were counted against the Prefix bucket, which allows a tenth as many.
- `Purger` can send purges concurrently: `concurrency` on `Bunny::purger()`, with `Http\GuzzleConcurrentClient` (or any client implementing `Http\ConcurrentClient`). Each request takes a rate-limit token first; a 429'd item is retried first.
- `Purger` builds every request before sending any, so a tag the format refuses throws before anything is purged.
- `Purger`'s constructor takes the Core `ApiClient` instead of `CoreApi`. `Bunny::purger()` is unchanged.
- `ApiClient::createRequest()` builds a request without sending it, and `ApiClient::sendAll()` sends several, returning each failure in its place.

- `HashedTagList` writes URL-safe base64 tokens instead of 12 hex characters. `hashLength` is 3 to 8, default 5, which fits 170 tags in `CDN-Tag` instead of 78. Tokens change, so purge the pull zone once after upgrading.

- API client for Core, Edge Scripting, Shield, Stream, Edge Storage, Magic Containers, Database and Origin Errors, generated from bunny.net's OpenAPI specs in `specs/` by `generator/`. Request and response arrays are typed with PHPStan shapes; named enums are PHP enums.
- `Http\ApiClient` transport on PSR-18/PSR-17; throws `ApiException` and `RateLimitedException` with Bunny's error details and `Retry-After`.
- `Bunny` entry point, with `StorageRegion` for Edge Storage endpoints.
- `Purger`: tag, URL and full pull-zone purges within Bunny's per-account rate limits, deferring what doesn't fit.
- `InMemoryTokenBucket` rate limiter with Bunny's default limits, overridable.
- `HashedTagList` and `SingleTag` formats for the `CDN-Tag` header.
- `EdgeScriptDeployer`: upserts variables and secrets, uploads code, publishes a release.
- Generated method names, parameter names and parameter order are pinned in `generator/api.lock.json`, so spec updates within a major version only add to the API. Operations and enum cases bunny.net removes stay available, marked `@deprecated`, until the next major version. The Database API is `@experimental`.
- Requires PHP 8.3 or later; tested on 8.3, 8.4 and 8.5.
