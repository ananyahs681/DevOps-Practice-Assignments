# Docker Task 8: PostgreSQL Named Volume Persistence

## Objective
Deploy a PostgreSQL database using a Docker named volume and verify that database records remain available after removing and recreating the container.

## Technologies Used
- Docker
- PostgreSQL 17
- Docker Named Volumes
- PostgreSQL SQL

## Configuration

| Setting | Value |
|---|---|
| Docker image | postgres:17 |
| Original container | postgres-db |
| Replacement container | postgres-db-new |
| Database | test_db |
| PostgreSQL user | admin |
| Named volume | postgres-data |
| Container data path | /var/lib/postgresql/data |

## Implementation

### 1. Create the named volume

```bash
docker volume create postgres-data
docker volume inspect postgres-data
```

### 2. Run the original PostgreSQL container

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin123 \
  -e POSTGRES_DB=test_db \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

The named volume `postgres-data` is mounted at `/var/lib/postgresql/data`, where PostgreSQL stores its database files.

**Note:** PostgreSQL 17 was used because this task uses the traditional `/var/lib/postgresql/data` mount path. PostgreSQL 18 changed its default data-directory layout.

### 3. Create a table and insert records

Connect to PostgreSQL:

```bash
docker exec -it postgres-db psql -U admin -d test_db
```

Execute:

```sql
CREATE TABLE test_table (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50)
);

INSERT INTO test_table (name)
VALUES ('Docker Volume Test');

INSERT INTO test_table (name)
VALUES
    ('PostgreSQL Persistence'),
    ('Docker Named Volume');

SELECT * FROM test_table;
```

Expected records:

| id | name |
|---|---|
| 1 | Docker Volume Test |
| 2 | PostgreSQL Persistence |
| 3 | Docker Named Volume |

### 4. Remove the original container

Exit PostgreSQL and remove the original container:

```bash
docker rm -f postgres-db
```

The container is removed, but the named volume remains intact.

Verify the volume:

```bash
docker volume ls
docker volume inspect postgres-data
```

### 5. Create a replacement container

Run a new PostgreSQL container using the same named volume:

```bash
docker run -d \
  --name postgres-db-new \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin123 \
  -e POSTGRES_DB=test_db \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

### 6. Verify data persistence

Connect to the replacement container:

```bash
docker exec -it postgres-db-new psql -U admin -d test_db
```

Execute:

```sql
SELECT * FROM test_table;
```

All three previously inserted records are available in the newly created container.

This confirms that the database data persisted independently of the original container because it was stored in the Docker named volume.

## Screenshots

| Screenshot | Description |
|---|---|
| 01-volume-created.png | Creation and inspection of the named volume |
| 02-postgres-container.png | Original PostgreSQL container |
| 03-database-records.png | Table creation and inserted records |
| 04-original-container-removed.png | Removal of the original container |
| 05-new-container.png | Replacement PostgreSQL container |
| 06-data-persistence.png | Verification of records after recreation |

## Conclusion

Successfully deployed PostgreSQL using a Docker named volume. Removed the original container, recreated a replacement container with the same volume, and verified that all database records remained intact.

This demonstrates persistent storage in Docker using named volumes.
