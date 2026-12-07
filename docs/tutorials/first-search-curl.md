# First search with curl

In this tutorial you search the public EDEN Registry and read one record. You need `curl`.

## 1. Search by title

```bash
curl -X POST https://eden-registry.vm.fedcloud.eu/api/eden/_search \
  -H "Content-Type: application/json" \
  -d '{"query": {"match": {"dct:title": "AgroPortal"}}, "_source": ["@id", "dct:title", "_conformsTo"], "size": 1}'
```

The answer contains one hit. Its `_source` looks like this:

```json
{
  "@id": "https://agroportal.lirmm.fr/",
  "dct:title": "AgroPortal",
  "_conformsTo": ["FIDELIS network", "RDA Common Descriptive Attributes"]
}
```

## 2. Read the full record

Use the `@id` of the hit, URL-encoded:

```bash
curl https://eden-registry.vm.fedcloud.eu/api/eden/_source/https%3A%2F%2Fagroportal.lirmm.fr%2F
```

The answer is the complete document.

## 3. Count repositories and services

```bash
curl -X POST https://eden-registry.vm.fedcloud.eu/api/eden/_search \
  -H "Content-Type: application/json" \
  -d '{"size": 0, "aggs": {"categories": {"terms": {"field": "_category.keyword"}}}}'
```

The `aggregations` part of the answer gives the number of documents in each category.
