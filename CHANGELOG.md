# Changelog

All notable changes to `babelqueue/symfony` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The envelope wire format is versioned separately by `meta.schema_version`
(currently **1**) — see the contract at [babelqueue.com](https://babelqueue.com).

## [Unreleased]

## [1.5.2] - 2026-12-29

PATCH. No source, public API or wire change; the envelope stays at `schema_version: 1`.

### Changed

- Metadata only: the package description, keywords and the README introduction use the canonical BabelQueue wording.

## [1.5.1] - 2026-12-09

Conformance v1.13.0 vendored (tests only); no source change. The runner now covers the
`payload_schema_keywords` section (66 cases, pass) and the `identity_verdict` section (127 cases: 125 pass, 2 listed in
`conformance-known-gaps.json`). The two gaps ("identity with wrong typed attempts" / "wrong typed data", ADR-0036
decision 4, ADR-0037 "Remaining known gaps") exist because the runner mirrors only the identity step of
`BabelQueueSerializer::decode()`; the serializer applies no strict typed-member pass, so a body with a valid `meta` and a
wrongly typed `attempts`, `data` or `trace_id` still reaches the handler (a numeric-string `attempts` becomes the retry
count). Closing them is a serializer behaviour change and is left to a user decision. `BQ_CONFORMANCE_VERSION` is 1.13.0
in `ci.yml` and `release.yml`; the `fetch.sh` checksum is unchanged.

### Changed
- Requires `babelqueue/php-sdk` `^1.29.0` (was `^1.24.0`): the `payload_schema_keywords` conformance runner uses `MapProvider::warnings()`
  and the K-17 validator behaviour that arrive with php-sdk 1.29.0. Raising the floor ships with the next release.

## [1.5.0] - 2026-12-03

Conformance v1.6.0 vendored (tests only); no source change. `conformance-known-gaps.json` is empty.
`BQ_CONFORMANCE_VERSION` is 1.6.0 in `ci.yml` and `release.yml`.

### Changed
- **Requires PHP 8.3+** (was `^8.2`; PHP 8.2 reaches end of security support on 2026-12-31, ADR-0042). Composer keeps
  PHP 8.2 users on the previous release. No API or wire change; `schema_version` stays 1.
- Dev dependency `phpunit/phpunit` is now `^11.5|^12.5` (PHPUnit 12 requires PHP 8.3).
- CI matrix is PHP 8.3 / 8.4 (8.2 dropped); the lowest and highest dependency jobs use 8.3 as the floor.

### Tests
- Regression test for invalid UTF-8 (the invalid-UTF-8-is-poison rule of broker-bindings §1.1, applied in spirit — §1.1 binds
  the Redis transport, not Messenger): `BabelQueueSerializer::decode()` already fails an envelope that is
  not valid UTF-8 with `MessageDecodingFailedException` (no source change), so it never reaches a handler
  and follows Messenger's own reject path rather than a BabelQueue DLQ.
- `poison_dlq` (ADR-0035) is reported as skipped with a reason: the adapter writes no poison DLQ record of its own
  (an undecodable body goes to Messenger's failure transport), so `results.json` covers every v1.6.0 core section.

## [1.4.0] - 2026-10-19

Requires `babelqueue/php-sdk` ^1.24.0 (ASCII trim and the non-string `job` rule, ADR-0032).

### Added
- **Conformance known-gaps gate (tests/CI only).** `conformance-known-gaps.json` (currently empty); CI and
  release fail on a stale gap, an unlisted `fail`, or a gap reason without an `ADR-NNNN` / `.ssot/plans/`
  reference.

## [1.3.1] - 2026-10-17

PATCH: no source change. The envelope stays at `schema_version: 1`.

### Changed
- Requires `babelqueue/php-sdk` `^1.23.0` (ADR-0031: extension keys preserved on re-emit, forbidden keys
  rejected on encode).
- Vendors conformance v1.4.0 and adds a passthrough test that unknown top-level and `meta` keys survive the
  retry and failure paths.

## [1.3.0] - 2026-10-10

MINOR: new public API (`BabelEnvelopeStamp`) alongside the fixes below.

### Added
- `BabelEnvelopeStamp` — a Messenger stamp that `decode()` attaches to carry what the typed message
  cannot express (unknown top-level and `meta` keys, the original `meta.id` / `meta.lang`), so
  `encode()` can restore them on a retry (see Fixed).

### Fixed
- **Absent or unsupported `meta.schema_version` is now rejected on consume.**
  `BabelQueueSerializer::decode()` throws `MessageDecodingFailedException` for an envelope whose
  `meta.schema_version` is missing or not `1` (contract: "consumers MUST reject (or quarantine)
  versions they do not understand"; same rule as the php-sdk core and the other SDKs), so a
  handler never runs. As for any `MessageDecodingFailedException`, Messenger's receiver contract
  has the transport reject the message; keeping it for inspection depends on the transport's own
  dead-letter / retention settings, not on Messenger's failure transport.
- **A retry no longer drops what the typed message cannot express.** Re-encoding an envelope
  rebuilt it from the message, losing unknown top-level keys, unknown `meta` keys and rewriting
  `meta.id` / `meta.lang`. `decode()` now attaches a `BabelEnvelopeStamp` carrying them and
  `encode()` restores them (forbidden keys are still never emitted; `bq-message-id` uses the
  preserved id; the `bq-source-lang` header follows the preserved `meta.lang`).

### Changed
- Raised the `babelqueue/php-sdk` floor to `^1.17.0` (forbidden-key warnings, list-shaped `data`
  rejection and `{}` encoding, K-15).

### Tests / CI
- **Cross-SDK conformance suite vendored and run through the adapter path.** The canonical
  suite (`CONFORMANCE_VERSION`, `manifest.json`, `fixtures/`, `schema/` — v1.0.0) now lives
  byte-for-byte under `tests/conformance/`. `tests/Messenger/SerializerConformanceTest.php`
  feeds the fixtures through `BabelQueueSerializer::decode()` / `encode()` (stamps, retry
  attempts, trace id, `data` shape, forbidden keys, rejection of invalid cases). A new
  `conformance` CI job verifies the vendored copy has not drifted from the canonical
  repository and gates `ci-green`.

## [1.2.1] - 2026-10-03

### Changed
- **Release workflow: Packagist credentials moved out of the URL.** The optional
  "Notify Packagist" step now sends `Authorization: Bearer USERNAME:API_TOKEN`
  (Packagist's documented scheme) to `https://packagist.org/api/update-package`
  instead of passing `username` / `apiToken` as query parameters, so the token can
  no longer surface in request logs, proxies or curl error output. Secret names are
  unchanged (`PACKAGIST_USERNAME`, `PACKAGIST_TOKEN`).
- Added `.github/dependabot.yml` (weekly `composer` and `github-actions` updates).
- **Documented: retries on Amazon SQS are Messenger's.** The README now states
  that on SQS, Messenger's retry strategy re-sends a failed message (with a
  `DelayStamp`) and deletes the original rather than calling
  `ChangeMessageVisibility`. It recommends a Messenger `failure_transport` for
  messages that exhaust their retries, and states that an undecodable (poison)
  body never reaches the failure transport: the SQS receiver rejects it, which
  by default is `DeleteMessage`, so it is lost and an SQS RedrivePolicy cannot
  catch it. On Symfony 7.4+ `delete_on_rejection: false` plus a RedrivePolicy
  keeps it (with Messenger retries off and no `failure_transport` on that
  transport, which would otherwise collect one copy per receive). The Unknown URN note no longer claims
  that such a message is routed to the failure transport. No code change.

## [1.2.0] - 2026-06-21

### Added
- **Idempotent message handling (ADR-0022).** An opt-in Messenger middleware,
  `BabelQueue\Symfony\Messenger\IdempotencyMiddleware`, deduplicates a redelivered
  BabelQueue message on its canonical `meta.id` so a handler runs once per logical
  message under the broker's at-least-once delivery. It is the Symfony-idiomatic
  wrapper around the core `BabelQueue\Idempotency\Idempotent::wrap()` /
  `ClaimingDispatch::wrap()` helpers (from `babelqueue/php-sdk`), adapted to the
  Messenger stack:
  - Acts only on the **receive** path (a delivery carrying a `ReceivedStamp`); a
    fresh outbound dispatch passes through untouched. A first delivery is handled
    once and recorded; a duplicate is **acked without re-handling**; a thrown
    handler leaves the id unrecorded so Messenger's retry / failure transport (and
    DLQ) still apply; an id-less message is handled unchanged (fail-open).
  - When the configured store implements `BabelQueue\Idempotency\ClaimingStore`
    (the persistent `PdoStore` / `RedisStore`), the stronger atomic
    claim/commit/release lifecycle is used: exactly one of N concurrent deliveries
    of the same id runs the handler, and a delivery that loses to an in-flight peer
    is **parked** (it throws `ClaimParkedException`, so Messenger does not ack it
    and the broker redelivers later). Still at-least-once, never exactly-once.
  - Configured under the `babelqueue.idempotency` key (`enabled` — default `false`,
    so behavior is unchanged when off; `store` — a service id, defaulting to a
    bundled in-memory store for single-process / test use; `ttl` — the in-flight
    claim TTL honoured by a `ClaimingStore`). Exposed for the bus as the public
    alias `babelqueue.messenger.idempotency_middleware`.
- The serializer now surfaces the envelope's `meta.id` on decode as a
  `BabelQueue\Symfony\Messenger\Stamp\BabelMessageIdStamp`, so consume-side
  middleware can deduplicate on the stable per-message identity. The frozen wire
  envelope is unchanged (`schema_version` stays **1**) — this is a consume-side
  artifact only.

### Changed
- Bumped the `babelqueue/php-sdk` requirement to `^1.15.0` (the version that ships
  the `BabelQueue\Idempotency` stores and claim helpers this adapter wires).

## [1.1.1] - 2026-06-14

### Fixed
- **The bundle now boots in a real Symfony kernel under the `babelqueue` config key.**
  `BabelQueueBundle` did not override `getContainerExtension()`, so on a real kernel boot the
  auto-derived extension alias (`babel_queue`) did not match the `babelqueue` config key and the
  kernel threw a `LogicException`. The bundle now returns `BabelQueueExtension` explicitly. (The
  prior tests exercised the extension directly and never booted a kernel, so they missed it.)

### Internal
- Added a **bundle integration test** that boots a minimal test kernel registering `BabelQueueBundle`
  and asserts the serializer/middleware services resolve and the `babelqueue` config (default queue +
  URN message registry) is read.
- **CI:** `release.yml` now runs the **≥90% coverage gate** (mirroring `ci.yml`).

## [1.1.0] - 2026-06-14

### Changed
- **Aligned the Messenger serializer's transport headers to the canonical `bq-` projection.**
  `BabelQueueSerializer::encode()` now emits `bq-job` (URN), `bq-trace-id`, `bq-message-id`,
  `bq-schema-version`, `bq-source-lang` and `bq-attempts` — the same `bq-` header set the
  Kafka/SQS/Pulsar bindings use — instead of the non-standard `X-Babel-Urn` / `X-Babel-Trace-Id` /
  `X-Babel-Schema-Version` (which also omitted source-lang, attempts and message-id). This makes
  Symfony-produced headers **consistent with the rest of the ecosystem** and lets a transport that
  maps serializer headers onto native broker headers (e.g. a Kafka Messenger transport) carry the
  §6-style `bq-` metadata, so a cross-language consumer can route on `bq-job` without decoding the
  body. The **wire envelope is unchanged** (`schema_version: 1`, byte-identical body) — interop has
  always been **body-authoritative**, so consumers that decode the body are unaffected; only the
  redundant transport-header *names* changed. **Migration:** if you read `X-Babel-*` headers off the
  transport, switch to the `bq-*` names. Note: for transports where the native projection is owned
  by Messenger itself (AMQP `type`, SQS `MessageAttributes`), routing stays body-authoritative
  regardless of these serializer headers.

## [1.0.0] - 2026-06-07

**1.0.0 — the public API is now SemVer-stable**: breaking changes require a MAJOR,
following the deprecation policy. The wire envelope is unchanged
(`schema_version: 1`). Full reference at [babelqueue.com](https://babelqueue.com).

### Changed
- Require `babelqueue/php-sdk ^1.0`.

### Internal
- CI runs **PHPStan (level 9)** over `src` and enforces a **>=90% line-coverage
  gate** (`bin/check-coverage.php`); added a DI test for the bundle extension.
  Decode now hardens mixed JSON values (URN via the core `EnvelopeCodec::urn`,
  guarded `attempts`/`trace_id`) — no behaviour change for valid envelopes.

## [0.3.0] - 2026-06-06

### Added
- `Messenger\TracePropagationMiddleware` — **automatic** `trace_id` propagation:
  while a received message is handled, any follow-up message dispatched on the bus
  inherits its `trace_id` (unless it pins its own stamp or implements `HasTraceId`).
  Registered as `babelqueue.messenger.trace_middleware`.

### Changed
- Raise the core dependency to `babelqueue/php-sdk ^0.3`.

### Notes
- The version jumps to **0.3.0** to align the PHP packages (`php-sdk`, `laravel`,
  `symfony`) on one version line. The serializer/codec foundation below shipped
  across 0.1.0–0.2.0; this changelog began per-version sections at 0.3.0.

## [0.1.0] - 2026-06-06

### Added
- `Messenger\BabelQueueSerializer` — a Symfony Messenger transport serializer that
  encodes/decodes the canonical BabelQueue envelope via the shared core codec
  (`babelqueue/php-sdk`), so Symfony interoperates with the other SDKs.
- `Contracts\PolyglotMessage` — message contract (`getBabelUrn()`, `toPayload()`,
  `fromBabelPayload()`).
- `Messenger\MessageRegistry` — URN → message-class map for decoding.
- `Messenger\Stamp\BabelTraceStamp` — carries `trace_id` through the pipeline;
  attached on decode, honoured on encode (trace continuation).
- Redelivery ↔ `attempts` bridge (Messenger `RedeliveryStamp` ⇄ envelope `attempts`).
- `BabelQueueBundle` + DI: registers the serializer as
  `babelqueue.messenger.serializer`, configured under the `babelqueue` key.

### Notes
- Pre-1.0: the public API may change before the `1.0.0` tag.
- Requires PHP `^8.2`, `babelqueue/php-sdk ^0.1`, and Symfony `^6.4 | ^7.0`.
- Routing/worker/retry remain Messenger's responsibility; this package only owns
  the wire format.

[Unreleased]: https://github.com/BabelQueue/symfony/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/BabelQueue/symfony/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/BabelQueue/symfony/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/BabelQueue/symfony/compare/v0.3.0...v1.0.0
[0.3.0]: https://github.com/BabelQueue/symfony/compare/v0.2.0...v0.3.0
[0.1.0]: https://github.com/BabelQueue/symfony/releases/tag/v0.1.0
