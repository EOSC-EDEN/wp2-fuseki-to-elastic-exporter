# How synchronisation works

Fuseki holds the data, and the search index can be rebuilt from it at any time. The exporter updates the index in three ways.

## Events

A proxy in front of Fuseki forwards every request. After a successful write to a harmonised graph, or a delete, it publishes an event to Redis. The exporter then updates the documents of that graph.

```mermaid
sequenceDiagram
    Harvester->>Proxy: write graph
    Proxy->>Fuseki: write graph
    Proxy->>Redis: publish event
    Redis->>Exporter: event
    Exporter->>Fuseki: read graph
    Exporter->>Elasticsearch: update documents
```

Fuseki has no write notifications of its own, so writes must go through the proxy.

## Reconciliation

Events can be lost, for example while the exporter is down. Every 10 minutes the exporter compares the graphs in Fuseki with the graphs it has indexed, and handles new, changed and deleted graphs.

It recognises a change by the number of triples in a graph. This takes one query for all graphs. An edit that keeps the number of triples the same is only noticed through an event.

## Full rebuild

The exporter rebuilds the whole index when there is no active index, when reconciliation fails, or on request through the [export route](../reference/rest-api.md#export). Automatic rebuilds wait at least 30 minutes after the previous automatic one.

A rebuild fills a new index and then moves the alias to it. Search keeps working on the old index until then. If the rebuild fails, the new index is deleted.

## Stored state

PostgreSQL holds the name of the active index and, for each graph, the documents it produced. The exporter needs this list to remove documents that are no longer in a graph.
