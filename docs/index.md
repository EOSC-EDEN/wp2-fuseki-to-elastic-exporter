# Fuseki to Elastic Exporter

The exporter keeps the search index of the EDEN Registry up to date. It reads the harmonised descriptions of repositories and their services from the Fuseki triple store, turns them into flat documents, and writes these to Elasticsearch. It also provides the search API that the registry website uses.

## Scope

The exporter only reads from Fuseki. The [repository harvester](https://github.com/EOSC-EDEN/wp2-repo-harvester) collects and harmonises the data, and the [registry knowledge base](https://github.com/EOSC-EDEN/wp2-registry-kb) defines profiles and memberships. The exporter indexes named graphs whose IRI contains `/harmonized/`.

## Status

Work in progress, developed for the beta release of the EDEN Registry (MS7).

## Where to start

| I want to | Go to |
|-----------|-------|
| Search the registry from the command line | [First search with curl](tutorials/first-search-curl.md) |
| Run the exporter on my computer | [Run locally with Docker Compose](how-to/docker-compose.md) |
| Rebuild the search index | [Rebuild the index](how-to/rebuild-index.md) |
| Look up an API route | [REST API](reference/rest-api.md) |
| Look up a setting | [Configuration](reference/configuration.md) |
| Understand how changes reach the index | [How synchronisation works](explanation/synchronisation.md) |
