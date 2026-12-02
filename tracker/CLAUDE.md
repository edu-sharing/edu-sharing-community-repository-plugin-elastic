# CLAUDE.md — tracker module

The tracker is a standalone Spring Boot 4.0.x CLI service (Java 17) that indexes and synchronizes
Alfresco nodes into Elasticsearch. This file captures the non-obvious architecture; conceptual docs
(migrations, modes, indices) live in `README.md` in this directory.

## Entry point

- `Edu_SharingElasticsearchTracker.java` — `@SpringBootApplication`, `CommandLineRunner`, also
  `@EnableCaching` / `@EnableScheduling`. Imports `AutoConfigurationTracker`.
- `CLI.java` — picocli command handling (e.g. `--drop-index`).

## Package layout (`org.edu_sharing.elasticsearch.*`)

- `elasticsearch/config` — Spring config & ES client (`ElasticsearchConfig.java`), plus
  `config/mode` (mode-specific configurations) and `AutoConfigurationTracker.java` (default beans).
- `elasticsearch/core` — `WorkspaceService` (main search/index logic), `AdminService` (index
  create/delete + mappings), `StatusIndexService` (tracking-state persistence).
- `tracker/*` — the tracker framework plus ~28 concrete trackers (`main`, `acl`, `auth`, `content`,
  `collection`, `statistics`, `preview`, `relation`, `suggestions`, …).
- `edu_sharing/api` + `edu_sharing/client` — edu-sharing REST integration (uses generated client, see below).
- `alfresco/client` — Alfresco webscript/REST clients and model classes.
- `migrations`, `jobs`, `metric`, `cache` — index migrations, scheduled jobs, metrics context, caching.

## Tracker framework (core pattern)

`Tracker<STATUS>` / `TrackerConfig<PROPS,STATUS>` implemented via `AbstractTracker`. Trackers are
collected in `TrackerRegistry` and driven periodically by `TrackerScheduler`. Each tracker's progress
state is persisted into the `transactions` index through `StatusIndexService`.

## Bean naming convention (CRITICAL)

The configuration relies heavily on Spring's **qualifier** concept: beans of the same type are
resolved by name (bean name defaults to the `@Bean` factory method name; injection resolves by
member/field name when no `@Qualifier` is present). **Do not casually rename beans** — it silently
breaks configuration wiring. `AutoConfigurationTracker.java` defines default beans that are overridden
by `mode` configurations re-declaring the same bean name. (See `README.md` "Hints".)

## Modes & migrations

- The `mode` property selects behavior (e.g. `migration-only`). Mode configs live under
  `elasticsearch.config.mode` (e.g. `DefaultConfiguration`, `MigrationConfiguration`).
- Index migrations are declared as `MigrationInfo` beans (with `@Order`) in `migrations/Migrations.java`.
  These track **structural** index changes only, versioned manually. Full migration flow in `README.md`.

## Repository readiness (non-obvious)

The container `entrypoint.sh` waits only for **Elasticsearch**, not the edu-sharing repo. Repo
readiness is awaited **lazily inside the app**, right before the repo is actually used — so the
ES-only work (reindex, callbacks, startup hooks) starts immediately while the repo is still booting.
`RepositoryAvailabilityProbe` (`edu_sharing/api`) probes via `aboutApi.about()` (`GET /_about`),
polling every `repository.readiness.pollInterval` (default 5s). In `migration-only`,
`DocumentsMigrationJob.onProgressState()` calls `waitUntilAvailable()` (only if trackers must be
migrated); in `default`, the `repositoryReady` flag in `DefaultApplicationState.canTrack()` is set by
`WaitForRepositoryJob` (async, mirrors `WaitForMigrationJob`). Version-aware routing (tracker talks
only to the matching repo version) is intentionally K8s infrastructure, **not** tracker code.

Because of this, **no bean may access the repo eagerly during context startup** (constructor /
`@PostConstruct` / field init) — that would crash the context while the repo is still booting.
`WorkspaceService` therefore resolves its `homeRepoId` lazily (`getHomeRepoId()`), not in its
constructor. `@PostConstruct` work that only touches Elasticsearch (index/synonym creation) is fine.

## Generated code (do not edit by hand)

edu-sharing REST clients are generated at build time by `openapi-generator-maven-plugin` into
`target/generated-sources/openapi`, package
`org.edu_sharing.generated.repository.backend.services.rest.client.*`. Regenerate via a Maven build
after API spec changes — never edit the generated sources.

## Elasticsearch client

`co.elastic.clients:elasticsearch-java` + `org.elasticsearch.client:elasticsearch-rest-client` (8.19.x),
configured in `ElasticsearchConfig.java`. Connection props (`elastic.host`, `elastic.port`, …) live in
`src/main/resources/application.properties`, with profile overrides
`application-k8s.properties` / `application-debug.properties` / `application-dev.properties`.

The client versions are pinned explicitly in `tracker/pom.xml` and must match the major version of the
Elasticsearch server (8.x) — the Spring Boot 4 BOM manages the 9.x client, which does not support an 8.x
server. The client is built by hand (low-level `RestClient` + `JacksonJsonpMapper` with Jackson 2); Boot's
Elasticsearch auto-configuration and its `elasticsearch` health component are not used.

## Spring Boot 4 specifics (non-obvious)

- **Jackson:** Boot 4 auto-configures only a **Jackson 3** mapper (`tools.jackson.databind.json.JsonMapper`).
  There is no Jackson 2 `ObjectMapper` bean — inject `JsonMapper` (e.g. `EduSharingService`,
  `SuggestionTracker`), or build an own Jackson 2 mapper where Jackson 2 is required (`ElasticsearchConfig`,
  `AlfrescoWebscriptClient`, the generated REST client). Jackson annotations stay in
  `com.fasterxml.jackson.annotation` for both versions.
- **Generated REST client:** `openapi-generator-maven-plugin` runs with `useSpringBoot4=true` (Spring Framework 7
  API, e.g. `HttpHeaders` is no `MultiValueMap` anymore) and keeps Jackson 2 for the generated models.
- **Security pins:** the version pins in `tracker/pom.xml` (tomcat, jackson, log4j) are imported before
  `spring-boot-dependencies` and win over the BOM — keep them at least at the BOM versions when bumping Boot,
  otherwise they downgrade. Netty is intentionally not pinned (reactor-netty of Boot 4 requires netty 4.2).

## Tests

JUnit Jupiter + Mockito + AssertJ (via `spring-boot-starter-test`; Boot 4 brings JUnit 6, Mockito 5 mocks
inline by default — no `mockito-inline`). Tests under `src/test/java` and
`src/test/groovy`.

Always build/test with the `dev` profile (`-Pdev`).

- From repo root: `mvn -s .mvn/settings.xml -Pdev -pl tracker test`
- From this module: `mvn -s ../.mvn/settings.xml -Pdev test`
