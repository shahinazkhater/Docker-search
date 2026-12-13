//================= 1 Redis ================

Cache Invalidation: Cached data becomes outdated Solve it using TTL or deleting outdated entries

Cache Penetration: Requests for non-existing data repeatedly hit the database Solve it by caching empty results or using a Bloom Filter

Cache Stampede: Many requests hit the database at the same time when cached data expires Solve it by controlling cache updates

Example: If a user updates their profile, we delete or update the old cached data


//================= 2 Redis Persistence ================

RDB: Saves Redis data to disk at specific intervals

AOF: Logs every write operation so Redis can replay them after restarting

Example: If Redis restarts, it can restore data using RDB snapshots or AOF logs


//================= 3 Docker ================

Image: A read-only template containing everything needed to run an application

vs

Container: A running instance of an image

Multi-stage Builds: Reduce image size by copying only the necessary files into the final image, leaving build tools behind

Example: A Nodejs application can be built in one stage, then only the production files are copied into the final image


//================= 4 Docker Volume ================

Docker Volume: A storage mechanism managed by Docker to store data outside the container

Example: Storing PostgreSQL database files in a volume so they remain available after removing the container


//================= 5 Docker Network ================

Docker Network: A mechanism that allows containers to communicate with each other

Example: A Nodejs container communicates with a PostgreSQL container through a Docker Network


//================= 6 Docker Compose ================

We use named volumes like pgdata to keep database data separate from the container

If the container is removed or recreated, the data remains stored in the volume This prevents losing important database data

Example: In Docker Compose, we can use a named volume called pgdata to store PostgreSQL data