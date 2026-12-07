# Configuration

The exporter reads these environment variables and refuses to start if a value is missing or invalid.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `NODE_ENV` | Yes | | `development`, `production` or `test` |
| `API_PORT` | No | `3000` | Port of the API |
| `API_PREFIX` | No | `api` | Prefix of all routes |
| `FUSEKI_ENDPOINT` | Yes | | URL of the Fuseki dataset, such as `http://localhost:3030/eden` |
| `FUSEKI_USERNAME` | No | | User for HTTP basic authentication |
| `FUSEKI_PASSWORD` | No | | Password for HTTP basic authentication |
| `ELASTICSEARCH_URL` | Yes | | URL of Elasticsearch |
| `ELASTICSEARCH_ALIAS` | Yes | | Alias that search uses |
| `ELASTICSEARCH_USERNAME` | No | | Elasticsearch user |
| `ELASTICSEARCH_PASSWORD` | No | | Elasticsearch password |
| `DATABASE_URL` | Yes | | PostgreSQL connection string |
| `REDIS_HOST` | No | `localhost` | Redis host |
| `REDIS_PORT` | No | `6379` | Redis port |
| `REDIS_PASSWORD` | No | | Redis password |
| `AUTH_API_TOKEN` | Yes | | Token for the export route, at least 32 characters |

## Fuseki proxy

The proxy in `docker/fuseki-proxy` has its own variables.

| Variable | Default | Description |
|----------|---------|-------------|
| `FUSEKI_BACKEND_HOST` | `fuseki-backend` | Host of Fuseki |
| `FUSEKI_BACKEND_PORT` | `3030` | Port of Fuseki |
| `PROXY_PORT` | `3030` | Port of the proxy |
| `REDIS_URL` | `redis://redis:6379` | URL of Redis |
| `REDIS_CHANNEL` | `fuseki:graph-changed` | Channel for write events; the exporter listens only to the default |
