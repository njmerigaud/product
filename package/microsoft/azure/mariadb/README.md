# Azure Database for MariaDB

Product package for **Azure Database for MariaDB** in the ZeroBias catalog. Azure Database for MariaDB was a managed database service from Microsoft Azure, based on the community edition of MariaDB.

## Catalog notes

- Microsoft retired it on September 19, 2025. It recommended Azure Database for MySQL, which has its own entry, `microsoft.azure.mysql`.

## Key capabilities

| Capability | What it does |
|---|---|
| Managed servers | Ran MariaDB 10.2 and 10.3 servers. |
| Backups | Backed up servers and restored them to an earlier point in time. |
| Read copies | Created read-only copies of a server. |
| Network rules | Limited which networks and addresses could connect. |

## Official resources

| Resource | Link |
|---|---|
| Retirement notice | https://azure.microsoft.com/en-us/updates?id=azure-database-for-mariadb-will-be-retired-on-19-september-2025-migrate-to-azure-database-for-mysql-flexible-server |
| Documentation | https://learn.microsoft.com/en-us/previous-versions/azure/mariadb/overview |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-microsoft-azure-mariadb` |
| Package code | `microsoft.azure.mariadb` |
| Files | `index.yml` (product metadata), `logo.svg` |
