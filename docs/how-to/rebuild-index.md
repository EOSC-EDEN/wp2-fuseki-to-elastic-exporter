# Rebuild the index

Rebuild the index after a change in the exporter or the knowledge base that affects documents already indexed.

1. Call the export route with the value of `AUTH_API_TOKEN`:

    ```bash
    curl -H "Authorization: Bearer $AUTH_API_TOKEN" http://localhost:3000/api/export
    ```

2. Check the answer. The call returns when the rebuild is finished:

    ```json
    {"message": "Reindex completed successfully", "graphs": 113, "indexed": 362, "rejected": 0}
    ```

    The numbers depend on the data. If `rejected` is above 0, the log names each rejected document and the reason.

Search keeps using the old index until the new one is complete.
