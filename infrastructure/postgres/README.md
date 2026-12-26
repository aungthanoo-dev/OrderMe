# OrderMe local PostgreSQL for SIT

This Compose project runs PostgreSQL 18 with a single `OrderMeSIT` database for local SIT. The published port is bound to IPv4 loopback at `127.0.0.1:5432`.

## Start on Windows

Start Docker Desktop with the WSL 2 engine and run these commands in PowerShell from the OrderMe root.

```powershell
Set-Location infrastructure/postgres
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

For a new setup, replace the sample password in `.env` with a local development password. Keep existing credentials for an initialized volume. Start PostgreSQL with the following commands.

```powershell
docker compose up -d --wait
docker compose ps
```

The ASP.NET Core APIs and worker can read `ConnectionStrings:OrderMe` using `GetConnectionString("OrderMe")`. Set the local value through ASP.NET Core user secrets or the `ConnectionStrings__OrderMe` environment variable. Use the username and password from `.env`.

```text
Host=127.0.0.1;Port=5432;Database=OrderMeSIT;Username=<local username>;Password=<local password>
```

`OrderMe` is the connection string key in every environment. The [database naming convention](../../docs/architecture/database/database-design.md) maps SIT to `OrderMeSIT`, DEMO to `OrderMeDEMO`, and Production to `OrderMe`. Verify that `orderme-local` points to `OrderMeSIT` using read-only Microsoft PostgreSQL MCP inspection. Check the current database, schemas, and tables before applying migrations. The Compose database name applies when initializing an empty volume.

## EF Core migrations and UTC

Follow the [database design](../../docs/architecture/database/database-design.md) and [SIT migration plan](../../docs/architecture/database/orderme-sit-migration-plan.md). Use EF Core 11 and Npgsql for code-first migrations. Give each schema its own DbContext, default schema, migration set, and history table. Apply the initial migrations in order `sys`, `mst`, then `txn`. Configure each context with `modelBuilder.HasDefaultSchema(schema)` in `OnModelCreating` and register it as follows.

```csharp
options.UseNpgsql(connectionString,
    npgsql => npgsql.MigrationsHistoryTable("ef_migrations_history", schema));
```

Once the backend projects exist, generate each initial migration with `dotnet ef migrations add InitialCreate --context <SchemaDbContext>`. Review `EnsureSchema`, schema-qualified tables, keys, indexes, and checks. Verify that the SQL creates zero foreign keys. Test on a disposable database first. Before running `dotnet ef database update --context <SchemaDbContext>` for each context against SIT, confirm that the connection targets `OrderMeSIT` and the SQL has been reviewed. Pass `--project` and `--startup-project` when the migrations and startup project are in separate locations. EF Core migrations own schema and table creation.

Map instants such as creation and update times to PostgreSQL `timestamp with time zone` (`timestamptz`) and write UTC `DateTime` values or zero-offset `DateTimeOffset` values with Npgsql. The local PostgreSQL session timezone defaults to UTC. [Npgsql date and time handling](https://www.npgsql.org/doc/types/datetime.html)

## Docker commands

Run these from `infrastructure/postgres`.

| Command | Purpose |
| --- | --- |
| `docker compose config --quiet` | Validate the configuration without printing credentials. |
| `docker compose ps` | Check whether PostgreSQL is healthy. |
| `docker compose logs -f postgres` | Follow PostgreSQL logs. |
| `docker compose exec postgres sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'` | Open a SQL shell in the container. |
| `docker compose stop` | Stop PostgreSQL while keeping the container and data. |
| `docker compose down` | Remove the container and network while keeping the data. |
| `docker compose down --volumes` | Permanently delete the local database and its volume. Requires explicit approval. |

The named volume mounts at `/var/lib/postgresql`, the official PostgreSQL 18 image's volume location. The image applies the `.env` credentials when it initializes an empty volume. To change a password on an existing volume, use `\password` from the SQL shell and update `.env` and the API connection strings to match. [Official PostgreSQL image](https://hub.docker.com/_/postgres)
