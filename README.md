# cloudnative-vectorchord

> [!WARNING]
> The whole purpose of this image is to provide a way to migrate from vecto.rs to VectorChord.
> It was only made to migrate an existing [immich](https://github.com/immich-app/immich) database using vecto.rs.



Container images for [cloudnative-pg](https://cloudnative-pg.io/) with [pgvecto.rs](https://github.com/tensorchord/pgvecto.rs) and [VectorChord](https://github.com/tensorchord/VectorChord) extensions installed.

## Example 

From pgvecto.rs 0.3.0

```diff
apiVersion: postgresql.cnpg.io/v1
 kind: Cluster
 spec:
   (...)
-  imageName: ghcr.io/tensorchord/cloudnative-pgvecto.rs:16.5-v0.3.0@sha256:be3f025d79aa1b747817f478e07e71be43236e14d00d8a9eb3914146245035ba
+  imageName: ghcr.io/grzesjam/cloudnative-vectorchord-pgvecto.rs:16.16-1.1.1-v0.3.0@sha256:9fb447ff8c9bea1102d0e36b97976fe9b93a97372594ef33583158ef742fb658
   postgresql:
     shared_preload_libraries:
       - "vectors.so"
+      - "vchord.so"
   bootstrap:
     initdb:
       postInitSQL:
         - ALTER SYSTEM SET search_path TO "$user", public, vectors;
         - CREATE EXTENSION IF NOT EXISTS "vectors";
+        - CREATE EXTENSION IF NOT EXISTS vchord CASCADE;
```

## Image tags

Images are published to `ghcr.io/grzesjam/cloudnative-vectorchord-pgvecto.rs` for Postgres 16 and 17. Tags:

| Tag | Example | Notes |
|---|---|---|
| `<postgres>-<vectorchord>-<pgvecto.rs>` | `17.12-1.1.1-v0.3.0` | Fully pinned, recommended |
| `<major>-<vectorchord>-<pgvecto.rs>` | `17-1.1.1-v0.3.0` | Latest Postgres minor for that combination |
| `<postgres>` | `17.12` | Moving tag |
| `<major>` | `17` | Moving tag |

Current versions are listed in [`versions.yaml`](versions.yaml).

## Updating VectorChord

Switching to an image with a newer VectorChord does not update the extension inside the database. After the new image is running, connect to the database and run:

```sql
ALTER EXTENSION vchord UPDATE;
```

Then reindex as described in the [immich docs](https://docs.immich.app/administration/postgres-standalone#updating-vectorchord). Take a backup first.

## Building

To build the Dockerfile locally, you need to pass the `CNPG_TAG`, `PGVECTORS_TAG` and `VECTORCHORD_TAG` args. For example:  
`docker build . --build-arg="CNPG_TAG=16.16" --build-arg="PGVECTORS_TAG=v0.3.0" --build-arg="VECTORCHORD_TAG=1.1.1"` 
