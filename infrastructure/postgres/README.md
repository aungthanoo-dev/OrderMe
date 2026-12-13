# OrderMe PostgreSQL

This Compose project runs PostgreSQL 18 with a single `orderme` database. The published port is bound to IPv4 loopback at `127.0.0.1:5432`.

## Start on Windows

Start Docker Desktop with the WSL 2 engine and run these commands in PowerShell from the OrderMe root.

```powershell
Set-Location infrastructure/postgres
Copy-Item .env.example .env
```

Replace the sample password in `.env` with a local development password, then run:

```powershell
docker compose up -d --wait
docker compose ps
```

Both ASP.NET Core APIs can read `ConnectionStrings:OrderMe` using `GetConnectionString("OrderMe")`. Set the local value through ASP.NET Core user secrets or the `ConnectionStrings__OrderMe` environment variable. Use the username and password from `.env`.

```text
Host=127.0.0.1;Port=5432;Database=orderme;Username=orderme;Password=<local password>
```

A future Aspire AppHost can reference a PostgreSQL database resource named `OrderMe` from both APIs and supply the same connection string key. AWS RDS can supply its own connection string through that key as well.

## EF Core migrations and UTC

Give each module its own DbContext, default schema, migration set, and history table. The planned schemas are `identity`, `merchant`, `catalog`, `ordering`, `delivery`, `integration`, and `audit`. Configure each context with `modelBuilder.HasDefaultSchema(schema)` in `OnModelCreating` and register it with:

```csharp
options.UseNpgsql(connectionString,
    npgsql => npgsql.MigrationsHistoryTable("__EFMigrationsHistory", schema));
```

Generate and review each module's initial migration for `EnsureSchema` and schema-qualified tables. Once the backend projects exist, run `dotnet ef migrations add InitialCreate --context <ModuleDbContext>` and `dotnet ef database update --context <ModuleDbContext>` for each context. Pass `--project` and `--startup-project` when the migrations and startup project are in separate locations. EF Core migrations own schema and table creation.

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
| `docker compose down --volumes` | Permanently delete the local database and its volume. |

The named volume mounts at `/var/lib/postgresql`, the official PostgreSQL 18 image's volume location. The image applies the `.env` credentials when it initializes an empty volume. To change a password on an existing volume, use `\password` from the SQL shell and update `.env` and the API connection strings to match. [Official PostgreSQL image](https://hub.docker.com/_/postgres)
