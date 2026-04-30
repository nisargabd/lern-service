# ADR-0001: Migrate from Elasticsearch 7.10.2 to OpenSearch 2.19.5

## Status

Accepted

## Context

`lern-service` (unified LMS + UserOrg + Notification platform) uses Elasticsearch 7.10.2 as its search backend. All read and write paths go through `ElasticSearchRestHighImpl.java` in `core/sunbird-es-utils`, which wraps the `elasticsearch-rest-high-level-client` REST client.

Elasticsearch 7.10.2 was the last release under the Apache 2.0 license before Elastic relicensed under SSPL. It receives no community bugfixes, no security patches, and no new features. It predates the k-NN / vector search capabilities required for AI-driven content discovery.

The current search infrastructure uses TF-IDF / BM25 keyword matching exclusively, which fails in two scenarios:

1. **Vocabulary mismatch:** A learner searching "mathematics for beginners" does not find a course titled "Introduction to Arithmetic" because no lexical overlap exists.
2. **Intent mismatch:** Natural language queries like "help my child learn shapes" return no results against a keyword index.

The root cause is architectural: Elasticsearch 7.10.2 has no native Approximate Nearest Neighbor (ANN) index structure (`knn_vector` field type, HNSW graph). Enabling semantic or hybrid search requires a search server that ships k-NN as a first-class feature.

### Indices and Actors

| Class / Actor | Index Accessed | Operation |
|---|---|---|
| `UserDaoImpl` | `user_alias` | search, getDataByIdentifier |
| `EsSyncBackgroundActor` | `user_alias` | save (on profile sync) |
| `LocationDaoImpl` | `location` | search |
| `NotesDaoImpl` | `usernotes` | search, getDataByIdentifier |
| `OrgDaoImpl` | `org_alias` | search |
| `OrganisationBackgroundActor` | `org_alias` | upsert |
| `CourseBatchDao` (LMS) | `course-batch` | search, save, update, delete |
| `UserCoursesDaoImpl` (LMS) | `user-courses` | search, save, update |
| `UserFeedDaoImpl` (UserOrg) | `userfeed` | search, save, delete |
| `EsExecutor` (observability) | `user_alias` | search — range count + date histogram aggregation |

---

## Decision

Migrate to **OpenSearch 2.19.5** and replace `elasticsearch-rest-high-level-client` 7.10.2 with `opensearch-rest-high-level-client` 2.19.5.

OpenSearch forked Elasticsearch at 7.10.2, preserving the REST High Level Client API surface under the `org.opensearch.*` namespace. It ships k-NN via HNSW/IVF, `knn_vector` field type, Hybrid Query DSL combining BM25 and vector similarity, and an active Apache 2.0-licensed maintenance track.

This is not a pure package rename. Three additional API-level changes are required:

### 1. `_doc` type removal

OpenSearch 2.x removed the type system. The three-argument constructors `new IndexRequest(index, type, id)`, `new UpdateRequest(index, type, id)`, `new GetRequest(index, type, id)`, and `new DeleteRequest(index, type, id)` do not exist. Every call site is updated to the two-argument form.

### 2. `GetIndexRequest` class path change

The ES 7.x admin-layer class `org.elasticsearch.action.admin.indices.get.GetIndexRequest` maps to `org.opensearch.client.indices.GetIndexRequest` in OpenSearch — a different sub-package. The constructor signature also changes from a builder-style `.indices()` method to a varargs constructor.

### 3. `ActionListener` package change

In OpenSearch 2.x, `ActionListener` was moved to the `opensearch-core` module. The correct import is `org.opensearch.core.action.ActionListener` — not `org.opensearch.action.ActionListener`. A simple `org.elasticsearch` → `org.opensearch` substitution is insufficient for this class.

### 4. Transport client and dead code removal

`ElasticSearchHelper.getTransportSearchBuilder()` and `ElasticSearchHelper.addAggregations(SearchRequestBuilder, ...)` are the only consumers of the legacy `transport` artifact. Both methods have zero call sites in the codebase (confirmed by full source search). The `transport` artifact does not exist in OpenSearch. Both methods, their two dedicated imports (`SearchRequestBuilder`, `TransportClient`), and the `_DOC` constant are removed.

### What does not change

- `ElasticSearchRestHighImpl` business logic — query construction, response mapping, async `ActionListener` pattern
- `ElasticSearchHelper` query-building methods (match, term, terms, range, exists, fuzzy, nested, aggregations)
- `ConnectionManager` connection lifecycle — env var configuration, shutdown hook, port 9200
- `EsExecutor.scala` query logic — only imports change
- Index mappings, index names, `externalresource.properties`
- `ElasticSearchService` interface method signatures
- `SUNBIRD_ES_IP`, `SUNBIRD_ES_PORT`, `SUNBIRD_ES_CLUSTER` environment variable names

---

## Consequences

### Positive

- Unblocks Hybrid Search initiative (k-NN vector indexing, Hybrid Query DSL)
- Active Apache 2.0-licensed maintenance track — security patches, bugfixes
- API parity with ES 7.10.2 REST High Level Client — minimal code churn

### Negative / Risks

- OpenSearch security plugin is enabled by default; `plugins.security.disabled=true` required for local/dev without TLS
- `RestHighLevelClient` is deprecated in OpenSearch's own roadmap in favour of `opensearch-java` client — a follow-up migration will be needed eventually

### Follow-up work (Phase 4)

- Rename Kubernetes / Helm service from `elasticsearch` to `opensearch`
- Migrate from `RestHighLevelClient` to `opensearch-java` typed client
- Add `knn_vector` field to `user_alias` and content-facing index mappings
- Extend write paths to include dense vector embeddings

---

## Implementation

### System Context

```
┌──────────────────────────────────────────────────────────────────┐
│                         lern-service                             │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ modules/userorg/service                                   │   │
│  │  UserDaoImpl · LocationDaoImpl · NotesDaoImpl             │   │
│  │  OrgDaoImpl · EsSyncBackgroundActor                       │   │
│  │  OrganisationBackgroundActor · UserFeedDaoImpl            │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                          │                                       │
│  ┌──────────────────────┴───────────────────────────────────┐   │
│  │ modules/lms/course-mw                                     │   │
│  │  CourseBatchManagementActor · UserCoursesDaoImpl          │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                          │                                       │
│  ┌──────────────────────┴───────────────────────────────────┐   │
│  │ modules/lms/observability                                 │   │
│  │  EsExecutor.scala  (direct SearchRequest on user index)   │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                          │                                       │
│  ┌──────────────────────┴───────────────────────────────────┐   │
│  │ core/sunbird-es-utils                                     │   │
│  │  ElasticSearchRestHighImpl · ElasticSearchHelper          │   │
│  │  ConnectionManager (RestHighLevelClient singleton)        │   │
│  └──────────────────────┬───────────────────────────────────┘   │
└─────────────────────────┼────────────────────────────────────────┘
                           │ REST / port 9200
               ┌───────────▼──────────────┐
               │  Search Server            │
               │  ES 7.10.2 → OS 2.19.5   │
               └───────────────────────────┘
```

### Changed Files

| File | Change |
|---|---|
| `core/pom.xml` | Version property rename: `elasticsearch.version` → `opensearch.version=2.19.5` |
| `core/sunbird-es-utils/pom.xml` | Dependency swap; remove `transport` artifact |
| `core/sunbird-platform-common/pom.xml` | Dependency swap |
| `ElasticSearchService.java` | Remove `_DOC` constant |
| `ElasticSearchRestHighImpl.java` | Import rename; `GetIndexRequest` path + constructor; 7 CRUD constructor sites; `ActionListener` to `org.opensearch.core.action` |
| `ElasticSearchHelper.java` | Import rename; remove `_DOC`; remove dead `getTransportSearchBuilder` and `addAggregations(SearchRequestBuilder)` |
| `ConnectionManager.java` | 2 import renames |
| `EsExecutor.scala` | 6 import renames |
| `ElasticSearchHelperTest.java` | 5 import renames |
| `ConnectionManagerTest.java` | 8 import renames |
| `docker-compose.yml` | Image, volume path, `plugins.security.disabled=true` |

### CRUD Constructor Changes

| Method | Before | After |
|---|---|---|
| `save` | `new IndexRequest(index, _DOC, identifier).source(data)` | `new IndexRequest(index).id(identifier).source(data)` |
| `update` | `new UpdateRequest(index, _DOC, identifier).doc(data)` | `new UpdateRequest(index, identifier).doc(data)` |
| `getDataByIdentifier` | `new GetRequest(index, _DOC, identifier)` | `new GetRequest(index, identifier)` |
| `delete` | `new DeleteRequest(index, _DOC, identifier)` | `new DeleteRequest(index, identifier)` |
| `bulkInsert` | `new IndexRequest(index, _DOC, id).source(data)` | `new IndexRequest(index).id(id).source(data)` |
| `upsert` (index) | `new IndexRequest(index, _DOC, identifier).source(data)` | `new IndexRequest(index).id(identifier).source(data)` |
| `upsert` (update) | `new UpdateRequest(index, _DOC, identifier).upsert(...).doc(...)` | `new UpdateRequest(index, identifier).upsert(...).doc(...)` |

### GetIndexRequest Change

```java
// Before — ES 7.x admin-layer builder style
GetIndexRequest indexRequest = new GetIndexRequest()
    .indices(ProjectUtil.EsType.courseBatch.getTypeName(), ProjectUtil.EsType.user.getTypeName())
    .indicesOptions(IndicesOptions.fromOptions(true, true, true, false));

// After — OpenSearch client.indices varargs constructor
GetIndexRequest indexRequest = new GetIndexRequest(
    ProjectUtil.EsType.courseBatch.getTypeName(),
    ProjectUtil.EsType.user.getTypeName())
    .indicesOptions(IndicesOptions.fromOptions(true, true, true, false));
```

---

## Testing

### Compilation

```bash
mvn clean install -DskipTests -pl core/sunbird-es-utils -am
mvn clean install -DskipTests -pl core/sunbird-platform-common -am
mvn clean install -DskipTests -pl modules/userorg/service -am
mvn clean install -DskipTests -pl modules/lms/observability -am
mvn clean install -DskipTests
```

### Unit Tests

```bash
mvn test -pl core/sunbird-es-utils
mvn test -pl modules/userorg/service -am
mvn test -DreuseForks=false
```

`-DreuseForks=false` prevents Mockito classloader contamination across test classes.

### Smoke Tests (Local Docker)

```bash
docker compose up -d elasticsearch
./scripts/init-elasticsearch.sh

# Confirm OpenSearch 2.19.5
curl http://localhost:9200
# Expected: "version": { "distribution": "opensearch", "number": "2.19.5" }

curl http://localhost:9200/_cluster/health?pretty
curl http://localhost:9200/_cat/indices?v
```

---

## Rollout

| Phase | Scope |
|---|---|
| 1 — Local | Apply code changes, update Docker, compile + unit test + smoke test |
| 2 — Staging | Deploy OpenSearch 2.19.5 to staging Kubernetes; preserve Helm service name `elasticsearch` to avoid downstream config diff; validate all 8 indices and document counts |
| 3 — Production | Snapshot ES 7.10.2 indices; stand up OpenSearch alongside ES (dual-stack); restore snapshot (natively compatible); deploy updated image; monitor 24h; decommission ES |
| 4 — Follow-up | Rename Helm service; migrate to `opensearch-java` typed client; add `knn_vector` fields; extend write paths for dense vector embeddings |
