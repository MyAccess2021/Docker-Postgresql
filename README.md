# 📄 PostgreSQL Docker Deployment Guide (Production)

---

## 🔧 1. Prerequisites

Ensure the following are installed on your server:

* Docker: [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)
* Docker Compose v2: [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)
* PostgreSQL client tools:

```bash
sudo apt update
sudo apt install postgresql-client -y
```

---

## 📁 2. Directory Structure

```bash
/
├── pgdata/                   # Persistent PostgreSQL data (mounted inside container)
└── ~/pg-prod/                # Deployment project directory
    ├── docker-compose.yml
    └── .env
```

---

## 🛠 3. Create Persistent Data Directory

```bash
sudo mkdir -p /pgdata
sudo chown -R 999:999 /pgdata   # Ensure ownership by postgres user inside container
```

---

## 🔐 4. Create `.env` File (in `~/pg-prod/`)

```bash
cd ~/pg-prod
nano .env
```

Add:

```env
POSTGRES_DB=mydatabase
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mysecurepassword
```

> ✅ Make sure this file is not exposed. Use `chmod 600 .env`.

---

## 🐳 5. Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16
    container_name: postgres_prod
    restart: always
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - /pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"
```

---

## 🚀 6. Start PostgreSQL Container

```bash
cd ~/pg-prod
docker compose --env-file .env up -d
```

---

## ✅ 7. Verify Setup

```bash
docker ps                          # Confirm container is running
docker logs postgres_prod          # Check logs for startup messages
sudo ls /pgdata                    # Check for PostgreSQL data files
```

---

## 🔄 8. Access the Database

### CLI (via Host)

```bash
psql -h localhost -p 5432 -U myuser -d mydatabase
```

Or:

```bash
PGPASSWORD=mysecurepassword psql -h localhost -p 5432 -U myuser -d mydatabase
```

---

## 🧰 9. Backup & Restore

### 🔁 Backup

```bash
docker exec -t postgres_prod pg_dump -U myuser mydatabase > ~/mydatabase_backup_$(date +%F).sql
```

To automate:

```bash
crontab -e
```

Add (daily at 2 AM):

```cron
0 2 * * * docker exec -t postgres_prod pg_dump -U myuser mydatabase > /root/db_backups/mydb_$(date +\%F).sql
```

### ♻️ Restore

```bash
cat ~/mydatabase_backup.sql | docker exec -i postgres_prod psql -U myuser -d mydatabase
```

---

## 🧪 10. Common Troubleshooting

| Issue                                  | Solution                                          |
| -------------------------------------- | ------------------------------------------------- |
| `psql: command not found`              | Run `sudo apt install postgresql-client`          |
| Permission denied on `/pgdata`         | Run `sudo chown -R 999:999 /pgdata`               |
| PostgreSQL container exits immediately | Run `docker logs postgres_prod` for error details |
| Cannot connect to database             | Ensure port 5432 is not blocked by firewall       |
| Password auth failed                   | Confirm `.env` values match login                 |
| Want to change password                | Update `.env` and manually reset inside container |

---

## 🔐 11. Security Recommendations

* Use a secure password in `.env`
* Set `.env` permission: `chmod 600 .env`
* Do not expose port 5432 publicly (use UFW or security groups)
* Use SSL if connecting remotely
* Regularly rotate passwords and backup data

---

## ✅ 12. Maintenance Commands

| Task              | Command                                                      |
| ----------------- | ------------------------------------------------------------ |
| Start             | `docker compose up -d`                                       |
| Stop              | `docker compose down`                                        |
| View Logs         | `docker logs postgres_prod`                                  |
| Access Shell      | `docker exec -it postgres_prod bash`                         |
| PostgreSQL Shell  | `docker exec -it postgres_prod psql -U myuser -d mydatabase` |
| Pull Image Update | `docker compose pull`                                        |
