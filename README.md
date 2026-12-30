# Pulonia

Pulonia is a network monitor for stores with a main and a backup internet line. A background worker pings the routers and devices of every active store, and an API reports how often each store was reachable per day. It is written in C# and built on the [C&#111;lumbina template](https://github.com/HanashiroYuriku/C&#111;lumbina).

> **Status:** on hold. The ping cycle, the ping history, the daily SLA report and login work. Saving the current state of a store, incidents and alerts are not built yet, see [Known Limitations](#known-limitations).

## Technical Specifications

* **Language:** [C# .NET](https://learn.microsoft.com/en-us/dotnet/), targeting .NET 8
* **Web Framework:** [ASP.NET Core Web API](https://learn.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-10.0)
* **Background Jobs:** .NET Worker Service
* **Database:** MySQL
* **ORM:** [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/) (via Pomelo.EntityFrameworkCore.MySql), with linq2db for bulk inserts
* **Architecture & Pattern:** Clean Architecture & CQRS via [Cortex.Mediator](https://medium.com/@eneshoxha_65350/cortex-mediator-a-free-open-source-alternative-to-mediatr-for-cqrs-in-net-59534e1305c7)
* **Configuration:** Native .NET appsettings.json
* **Validation:** [FluentValidation](https://docs.fluentvalidation.net/en/latest/)
* **Security & Auth:** JWT Bearer & BCrypt.Net
* **Logging & Monitoring:** Serilog & ASP.NET Core HealthChecks

## Features

1. **Ping cycle:** every 5 minutes the worker pings all active stores in parallel, up to 500 at once, with retries.
2. **Main and backup line:** the router of a line is pinged first, and the device behind it only when the router answers. A router shared by several stores is reused within the cycle.
3. **Ping history:** every result is saved with its status and latency, in bulk inserts.
4. **Automatic cleanup:** the ping history is split into one partition per day. A nightly job adds the next day and drops days older than 7 days.
5. **Daily SLA:** each cycle updates the total, the successful pings and the latency of a store for that day. The API returns the SLA percentage per store, in pages.
6. **Login:** access tokens, with a refresh token in an `HttpOnly` cookie, and logout.
7. **Roles:** a user is `HeadOffice` or `Branch`.
8. **Error handling:** errors follow the RFC 7807 standard (Problem Details).
9. **Validation and logging:** every command is validated, and every command and query is logged. Log lines of one ping cycle share an id.

## Architecture

The solution has the four layers of its template plus a worker. The API and the worker are two separate programs that share the use cases and the database.

### Dependency Direction

An arrow means "references".

```mermaid
flowchart TD
    API[Pulonia.API<br>Presentation / Entry Point] --> App[Pulonia.Application<br>Use Cases / CQRS]
    API --> Infrastructure[Pulonia.Infrastructure<br>External Services / DB]
    Worker[Pulonia.Worker<br>Background Services] --> App[Pulonia.Application<br>Use Cases / CQRS]
    Worker --> Infrastructure[Pulonia.Infrastructure<br>External Services / DB]
    Infrastructure --> App
    App --> Domain[Pulonia.Domain<br>Entities / Core Logic]
    Infrastructure --> Domain

    %% Custom Colors with Black Text (color:#333) for visibility
    style Domain fill:#ffd966,stroke:#333,stroke-width:2px,color:#333
    style App fill:#f4cccc,stroke:#333,stroke-width:2px,color:#333
    style Infrastructure fill:#cfe2f3,stroke:#333,stroke-width:2px,color:#333
    style API fill:#d9ead3,stroke:#333,stroke-width:2px,color:#333
    style Worker fill:#d9ead3,stroke:#333,stroke-width:2px,color:#333
```

### Request Flow

1. A controller in `Pulonia.API`, or the timer in `Pulonia.Worker`, sends a command or query to the mediator.
2. Pipeline behaviors log it and run its FluentValidation rules.
3. The handler in `Pulonia.Application` runs the use case, using only interfaces such as `IStoreRepository` and `INetworkService`.
4. `Pulonia.Infrastructure` implements them with EF Core, linq2db and the ping of the operating system.

## Project Structure

```text
Pulonia/
├── src/
│   ├── Pulonia.Domain/              # Domain layer, no dependencies
│   │   ├── Common/                  # BaseEntity
│   │   ├── Entities/                # Store, Branch, StorePingLog, DailySla, Incident, User, ...
│   │   ├── Enums/                   # Ping status, store status, role, ...
│   │   └── Exceptions/              # Domain exceptions
│   ├── Pulonia.Application/         # Use cases (CQRS, vertical slices)
│   │   ├── Common/                  # Behaviors, interfaces, models, ping settings
│   │   └── Features/
│   │       ├── Auth/                # Login, refresh, logout
│   │       ├── DailySlaApi/         # SLA report
│   │       ├── Users/               # Create and read users
│   │       └── Workers/             # Ping cycle, partition cleanup
│   ├── Pulonia.Infrastructure/      # Database and network
│   │   ├── Authentication/          # BCrypt hashing, JWT
│   │   ├── Data/                    # DbContext, configurations, repositories
│   │   ├── ExternalServices/        # NetworkService: the ping itself
│   │   └── Migrations/              # EF Core migrations
│   ├── Pulonia.API/                 # Entry point of the API
│   └── Pulonia.Worker/              # Entry point of the worker
├── tests/Pulonia.Tests/             # Test project, still empty
├── global.json                      # SDK version
└── Pulonia.sln
```

## Getting Started

**Prerequisites:** .NET SDK 8 (pinned in `global.json`) and MySQL.

```bash
git clone https://github.com/HanashiroYuriku/Pulonia.git
cd Pulonia
dotnet restore
dotnet tool install --global dotnet-ef
```

1. Create an empty MySQL database, for example `pulonia_db`.
2. Copy the settings template of both programs, then replace every `CHANGE_ME`, see [Configuration](#configuration):

   ```bash
   cp src/Pulonia.API/appsettings.example.json src/Pulonia.API/appsettings.json
   cp src/Pulonia.Worker/appsettings.example.json src/Pulonia.Worker/appsettings.json
   ```
3. Create the tables, from the root of the repository:

   ```bash
   dotnet ef database update --project src/Pulonia.Infrastructure --startup-project src/Pulonia.API
   ```

4. Start the API and the worker, each in its own terminal:

   ```bash
   cd src/Pulonia.API
   dotnet run
   ```

   ```bash
   cd src/Pulonia.Worker
   dotnet run
   ```

The API runs at `http://localhost:5098`. In development, Swagger is at `http://localhost:5098/swagger`. The health of the server and database is at `http://localhost:5098/api/health`.

Branches, stores and the first user have to be added in the database, see [Known Limitations](#known-limitations).

## Configuration

| File | Purpose | What to do with it |
| --- | --- | --- |
| [appsettings.example.json of the API](src/Pulonia.API/appsettings.example.json) | Template for the settings of the API | Copy it to `appsettings.json` beside it, then fill in the database account and a JWT secret |
| [appsettings.example.json of the worker](src/Pulonia.Worker/appsettings.example.json) | Template for the settings of the worker | Copy it to `appsettings.json` beside it, then use the same database as the API |

`appsettings.json` is ignored by git, so your own passwords and secrets stay on your machine.

Every setting can also come from an environment variable, with `__` between the levels, such as `JwtSettings__Secret`.

| Setting | Default | Purpose |
| --- | --- | --- |
| `ConnectionStrings:DefaultConnection` | `pulonia_db` on localhost, without an account | MySQL connection, needed by both programs |
| `PingSettings:MaxRetries` | `3` | Attempts before a ping counts as failed |
| `PingSettings:TimeoutMs` | `5000` | Time to wait for an answer |
| `PingSettings:MaxDegreeOfParallelism` | `500` | Stores checked at the same time |
| `JwtSettings:Secret` | none | Signs the tokens. Use a random text of at least 32 characters; login fails with the `CHANGE_ME` of the template |
| `JwtSettings:ExpiryMinutes` | `15` | Lifetime of an access token |
| `JwtSettings:RefreshTokenExpiryDays` | `7` | Lifetime of a refresh token |
| `CorsSettings:AllowedOrigins` | `http://localhost:3000`, `http://localhost:5173` | Frontends that may call the API |
| `Serilog` | console and a file per day in `logs/` | Log levels and outputs |

## API

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| POST | `/api/v1/auth/login` | Public | Returns an access token and sets the refresh token cookie |
| POST | `/api/v1/auth/refresh` | Refresh token cookie | Returns a new access token |
| POST | `/api/v1/auth/logout` | Logged in | Ends the session |
| POST | `/api/v1/user` | Logged in | Creates a user |
| GET | `/api/v1/user/{id}` | Head office | Returns one user |
| GET | `/api/v1/dailysla?date=2026-12-30&pageNumber=1&pageSize=10` | Logged in | SLA per store for one day, today by default |
| POST | `/api/v1/worker` | Public | Runs one ping cycle now, for testing |
| GET | `/api/health` | Public | Server and database health |

## Development

| Command | Purpose |
| --- | --- |
| `dotnet build` | Build the solution |
| `dotnet test` | Run the tests |
| `dotnet format` | Format the code |
| `dotnet ef migrations add <Name> --project src/Pulonia.Infrastructure --startup-project src/Pulonia.API` | Add a migration after changing an entity |
| `dotnet ef database update --project src/Pulonia.Infrastructure --startup-project src/Pulonia.API` | Apply the migrations |

### Pre-Push Checklist

Before committing and pushing, run the verification suite locally:

```bash
# 1. Format the code
dotnet format

# 2. Compile the application and run static analysis
dotnet build

# 3. Run the tests (no real tests yet)
dotnet test
```

## Known Limitations

* The current state of a store and its incidents are not saved yet, and nobody is notified when a store goes down. The tables exist, but the ping cycle does not fill them.
* There is no endpoint for stores and branches, and no first account is created. Both have to be added in the database.
* `POST /api/v1/worker` needs no login, and any logged in user can create users. Do not put the API on a public network as it is.
* There are no real tests yet.
* There is no Dockerfile or CI workflow.

## License

[MIT](LICENSE)

## Credits & Acknowledgements

* **Hanashiro Yuriku | Dionisius Geovanni Caesario**
* **Gemini** - *AI Pair Programmer*
  Served as a technical consultant and coding assistant, providing architectural insights and collaborative debugging throughout the development journey.
* **Claude Code** - *AI Pair Programmer*
  Checked this README against the code and brought it into the shared format.
* **Yuriku & Agents** - *Personal AI team, powered by Claude*
  Tokiha (Application Maintainer): checks this README against the shared format, and its entry in the shared project list.
* Based on the [C&#111;lumbina Template](https://github.com/HanashiroYuriku/C&#111;lumbina) by Hanashiro Yuriku.

**Disclaimer:** *The name Pulonia is inspired by a character from Genshin Impact. This project is open-source, purely for personal/educational purposes, and is not affiliated with, endorsed, or sponsored by HoYoverse/Cognosphere.*
