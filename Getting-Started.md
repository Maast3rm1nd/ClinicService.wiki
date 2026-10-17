# Getting started

[Русский](Getting-Started-RU)

## Requirements

- .NET SDK 10
- Node.js with npm (the project is pinned to npm 11)
- Optional: SQL Server or PostgreSQL. SQLite works out of the box.

## 1. Run the API

```bash
cd CSBackEnd/WS_ClinicService
dotnet run --launch-profile https
```

The API listens on `http://localhost:5226`.

| Address | What you get |
|---|---|
| `/health` | Status and the API version |
| `/scalar` | Interactive API reference |
| `/openapi/v1.yaml` | OpenAPI document (Development only) |

On start the API applies database migrations itself (`Database:AutoMigrate`). The default connection string points at the SQLite file `DataBase/clinic.db`.

### Configuration

Settings live in `appsettings.json` and can be overridden with environment variables (`Jwt__Secret`) or user secrets.

| Key | Meaning |
|---|---|
| `ConnectionStrings:Default` | Database. The provider is detected from the string: `Data Source=...` is SQLite, `Host=...` is PostgreSQL, `Server=...` or `Initial Catalog=...` is SQL Server |
| `Jwt:Secret` | Signing key, at least 32 bytes. **Required** outside a Debug build. A Debug build in the Development environment falls back to a built-in key |
| `Jwt:Issuer`, `Jwt:Audience` | Token issuer and audience |
| `Jwt:ExpiresMinutes` | Access token lifetime (15 by default) |
| `Auth:Bootstrap:Login` / `Password` / `FullName` | Creates the first administrator on start. Set both login and password |
| `Database:AutoMigrate` | Apply migrations on start |

Example for a first run in a Release build:

```bash
export Jwt__Secret="change-me-to-a-random-string-of-32+bytes"
export Auth__Bootstrap__Login="admin"
export Auth__Bootstrap__Password="a-long-initial-password"
dotnet run -c Release --project CSBackEnd/WS_ClinicService
```

## 2. Run the web app

```bash
cd CSFrontEnd
npm install
npm start
```

Open `http://localhost:4200`. The development build talks to `http://localhost:5226` (see `src/environments/environment.ts`); the API allows CORS from `localhost:4200` only.

## 3. Sign in

Sign in as the administrator you bootstrapped. Create doctors under **New user**. The administrator sets an initial password; the user is asked to replace it at the first sign-in (see the [user guide](User-Guide)).

## Database utility

`CSBackEnd/ClinicServiceDBTools` is a console utility for preparing SQL Server and PostgreSQL databases. It prints its version in the banner.

## Docker

`CSBackEnd/WS_ClinicService/Dockerfile` builds the API image (ports 8080 and 8081).
