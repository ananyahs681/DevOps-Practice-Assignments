# Docker Task 3: MySQL Data Persistence using Named Volumes

## 1. Objective

The objective of this task is to demonstrate persistent data storage in Docker using named volumes.

A MySQL database is deployed inside a Docker container with a named volume mounted to its data directory. Sample records are inserted into the database, and the original container is then removed.

A new MySQL container is started using the same named volume to verify that the database records remain available even after the original container is deleted.

## 2. Technologies Used

- Docker
- MySQL
- Docker Named Volumes
- MySQL CLI

## 3. Project Structure

```text
Task-03-MySQL-Volumes/
├── README.md
└── screenshots/
    ├── 01-volume-created.png
    ├── 02-mysql-container.png
    ├── 03-database-records.png
    ├── 04-original-container-removed.png
    ├── 05-new-container.png
    └── 06-data-persistence.png
```

## 4. Docker Volume Creation

A named Docker volume called `mysql-data` was created to store the MySQL database files independently of the container lifecycle.

Command:

```bash
docker volume create mysql-data
```

The volume was verified using:

```bash
docker volume ls
```

## 5. Run the Initial MySQL Container

A MySQL container named `mysql-container` was started with the following configuration:

- MySQL root password: `root`
- Database name: `test_db`
- Named volume: `mysql-data`
- MySQL data directory: `/var/lib/mysql`

Command:

```bash
docker run -d \
  --name mysql-container \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=test_db \
  -v mysql-data:/var/lib/mysql \
  mysql:latest
```

The container status and startup logs were checked to ensure MySQL was ready to accept connections.

## 6. Create Database and Insert Records

Connected to the MySQL container:

```bash
docker exec -it mysql-container mysql -u root -p
```

Selected the database and created a `users` table:

```sql
USE test_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255)
);
```

Inserted sample records:

```sql
INSERT INTO users (name)
VALUES ('Alice'), ('Bob'), ('Charlie');
```

Verified the records:

```sql
SELECT * FROM users;
```

The database contained the following records:

| ID | Name |
|---:|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

## 7. Remove the Original Container

After verifying the records, the original MySQL container was stopped and removed.

```bash
docker stop mysql-container
docker rm mysql-container
```

The named volume `mysql-data` was intentionally retained.

Removing a container does not remove a separately managed named volume. Therefore, the database files remain available in the volume.

## 8. Start a New Container Using the Same Volume

A new container named `new-mysql-container` was started with the same named volume mounted to the MySQL data directory.

```bash
docker run -d \
  --name new-mysql-container \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=test_db \
  -v mysql-data:/var/lib/mysql \
  mysql:latest
```

Waited for MySQL to become ready before connecting to the new container.

## 9. Verify Data Persistence

Connected to the newly created container:

```bash
docker exec -it new-mysql-container mysql -u root -p
```

Selected the database and retrieved the existing records:

```sql
USE test_db;

SELECT * FROM users;
```

The records for Alice, Bob, and Charlie were successfully retrieved from the new container.

This confirmed that the data persisted even after the original MySQL container was removed.

## 10. Screenshots and Verification

The `screenshots/` directory contains evidence of the implementation:

| Screenshot | Description |
|---|---|
| `01-volume-created.png` | Creation and verification of the `mysql-data` named volume |
| `02-mysql-container.png` | Initial MySQL container |
| `03-database-records.png` | Database table and inserted records |
| `04-original-container-removed.png` | Removal of the original MySQL container |
| `05-new-container.png` | New MySQL container using the existing volume |
| `06-data-persistence.png` | Verification of records after container replacement |

## 11. Result

Successfully demonstrated MySQL data persistence using Docker named volumes.

Verified that:

- A named volume called `mysql-data` was created.
- MySQL was deployed with the named volume mounted at `/var/lib/mysql`.
- A database and sample records were created.
- The original MySQL container was stopped and removed.
- A new MySQL container was started using the same named volume.
- All previously inserted records remained available.

**Docker Task 3 completed successfully.**
