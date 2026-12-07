# Run locally with Docker Compose

Docker Compose runs the infrastructure and the exporter runs on your computer.

You need Docker, Node.js 22 and pnpm 10.

1. Create `.env` and install the dependencies:

    ```bash
    make setup
    ```

2. Generate the Prisma client:

    ```bash
    pnpm exec prisma generate
    ```

3. Start Fuseki, Elasticsearch, PostgreSQL and Redis, and run the database migrations:

    ```bash
    make start:dev
    ```

4. Start the exporter in watch mode:

    ```bash
    pnpm run start:dev
    ```

5. Check that it answers:

    ```bash
    curl http://localhost:3000/api
    ```

Fuseki starts without data. Write harmonised graphs to `http://localhost:3030/eden/data` with the [repository harvester](https://github.com/EOSC-EDEN/wp2-repo-harvester). Use this address, which is the Fuseki proxy, so that the exporter notices each write.

Stop the infrastructure with `make stop:dev`.
