# REST API

Routes start with the prefix set in `API_PREFIX`, which is `api` by default.

| Method | Route | Authentication | Description |
|--------|-------|----------------|-------------|
| `GET` | `/api` | None | Health check |
| `POST` | `/api/:index/_search` | None | Search |
| `GET` | `/api/:index/_source/:id` | None | One document |
| `GET` | `/api/export` | Bearer token | Rebuild the index |

`:index` is ignored. The exporter always uses the alias set in `ELASTICSEARCH_ALIAS`.

## Search

The body is an [Elasticsearch search request](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-search) limited to these keys: `query`, `aggs`, `aggregations`, `from`, `size`, `sort`, `highlight`, `_source`, `track_total_hits` and `post_filter`. `size` is at most 1000.

| Status | Meaning |
|--------|---------|
| 201 | Elasticsearch response |
| 400 | A key that is not allowed, or a `size` above 1000 |

## One document

`:id` is the URL-encoded `@id` of the document.

| Status | Meaning |
|--------|---------|
| 200 | The document |
| 404 | No document has this `@id` |

## Export

Send the header `Authorization: Bearer <AUTH_API_TOKEN>`.

| Status | Meaning |
|--------|---------|
| 200 | Rebuild finished. The body has `message`, `graphs`, `indexed` and `rejected` |
| 401 | The header is missing, malformed or has the wrong token |
