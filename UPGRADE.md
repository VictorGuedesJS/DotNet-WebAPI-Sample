# .NET 8 to .NET 10 Upgrade Report

**Status: the solution builds on .NET 10 on Windows and Linux, and all 12 tests pass (8 unit, 4 integration). The Docker image works, and the main API calls return the same responses as on .NET 8.**

- Project: [dotnet-webapi-sample](https://github.com/SaraRasoulian/dotnet-webapi-sample) by Sara Rasoulian, MIT License
- Starting point: commit `f5a81cb`
- This is a public practice upgrade, not client work.

## Summary

The solution has 8 projects targeting .NET 8, which reached end of support on November 10, 2026. The application code needed no C# changes. One test setup file changed because of the Testcontainers update. Reading the code also turned up issues that existed before the upgrade.

## Changes

| Area | Before | After |
| --- | --- | --- |
| Target framework, 8 projects | net8.0 | net10.0 |
| EF Core | 8.0.6 | 10.0.16 |
| EF Core Relational, explicit reference | none | 10.0.16 |
| Npgsql EF Core provider and NodaTime | 8.0.4 | 10.0.4 |
| JwtBearer, Mvc.Testing | 8.0.6 | 10.0.16 |
| Redis cache | 8.0.7 | 10.0.16 |
| Microsoft.Extensions abstractions | 8.0.0, 8.0.1 | 10.0.16 |
| IdentityModel and JWT packages | 7.6.2 | 8.25.0 |
| Newtonsoft.Json | 13.0.3 | 13.0.4 |
| Microsoft.Bcl.Cryptography, explicit reference | 10.0.2 (transitive, first build) | 10.0.16 |
| Testcontainers (PostgreSQL, Redis) | 3.9.0 | 4.17.0 |
| Images used by integration tests | postgres:latest, redis:latest | postgres:17, redis:7 |
| Swashbuckle | 6.4.0 | 10.3.1 |
| FluentAssertions | 6.12.0 and 7.0.0-alpha.4 | 7.2.2 |
| Docker base images | 8.0 | 10.0 |
| Path to WebAPI.csproj | src\WebApi | src\WebAPI |

FluentAssertions stays on 7.x because 8.x requires a paid license for commercial use.

## Findings

| # | Finding | Risk | Status |
| --- | --- | --- | --- |
| 1 | The solution and one test project point to `src\WebApi`, but the folder is `src\WebAPI`. Restore fails on Linux with MSB3202. | High for Linux CI | Fixed, restore and build confirmed on Linux |
| 2 | `GlobalExceptionHandler` is registered, but `Program.cs` never calls `UseExceptionHandler`. The handler does not run. | High | Existed before, not changed |
| 3 | If finding 2 is fixed on .NET 10, handled exceptions no longer produce default diagnostics when `TryHandleAsync` returns `true`. `SuppressDiagnosticsCallback` restores them. | Medium | Decision needed |
| 4 | Passwords are stored and compared in plain text. | Critical in production | Existed before, not changed |
| 5 | The handler returns `exception.Message` to the caller, which can expose internal details. | Medium | Existed before, not changed |
| 6 | `postgres:latest` and `redis:latest` can change between test runs. | Medium | Pinned in the tests, docker-compose not changed |
| 7 | The base images move to a different Linux distribution. | Low here | Dockerfile installs no system packages |
| 8 | A prerelease Mapster package (7.4.1-pre01) is still in use. | Low | Review |
| 9 | The README says pgAdmin is on port 8080, but docker-compose uses 8000. | Low | Existed before, not changed |
| 10 | Two EF Core Relational versions (8.0.4 and 8.0.6) conflict in the integration test build, warning MSB3277. | Medium | Fixed, warning gone in the .NET 10 build |
| 11 | On one Windows machine, the Application unit tests ended with no test executed and no reported failure. On a second machine, all 3 passed. | Medium | Specific to that machine, cause not confirmed. The test script now flags zero tests |
| 12 | EF Core Design 10.0.16 needs Newtonsoft.Json 13.0.4 or later, but the project pins 13.0.3. The build stops with NU1605. | High, blocks the build | Fixed |
| 13 | The .NET 10 SDK audit (NU1903) flags a high severity vulnerability in Microsoft.Bcl.Cryptography 10.0.2, a transitive package. | High | Fixed, no longer flagged |
| 14 | The same audit flags two high severity vulnerabilities in SSH.NET 2023.0.0, which comes with Testcontainers 3.9.0. Test projects only. | Medium | Fixed, no longer flagged. The integration tests pass with the new version |

EF Core 9 and later raise an error when the model has changes missing from the last migration. That does not happen here: `dotnet ef migrations has-pending-model-changes` found no changes, and the existing migration ran on an empty PostgreSQL 17 database.

## Results

| Check | .NET 8 | .NET 10 |
| --- | --- | --- |
| Build | passed, 8 warnings | passed, 6 warnings |
| Domain unit tests | 5 passed | 5 passed |
| Application unit tests | 3 passed | 3 passed |
| Application integration tests (Docker) | 2 passed | 2 passed |
| WebAPI integration tests (Docker) | 2 passed | 2 passed |
| Build and unit tests on Linux | not run | passed, 6 warnings, 8 tests passed |
| Docker image build | passed | passed |
| Migration on an empty database | not run | passed |
| High severity package warnings (NU1903) in the build | not compared | none after the fixes |

The 6 remaining warnings are nullable reference warnings (CS8600, CS8604, CS8618) in the existing code. Results come from a Windows machine with .NET SDK 10.0.405, on December 28, 2026.

### API calls compared

Both images ran against PostgreSQL 17 and Redis 7, each with its own Redis. Responses were the same on both versions:

| Call | .NET 8 | .NET 10 |
| --- | --- | --- |
| Login with valid data | token returned | token returned |
| Login with a wrong password | 204 | 204 |
| Login with a password under 6 characters | 500 | 500 |
| Read user without a token | 401 | 401 |
| Read user | 200 | 200 |
| Add points | 200 | 200 |
| Add points to a user that does not exist | 500 | 500 |

The 500 and 204 responses to invalid input existed before the upgrade and were not changed.

## Rollback

Redeploy the previous image or return to commit `f5a81cb`. The upgrade adds no database migration.

## Not verified

- Integration tests on a Linux host
- The full docker-compose setup, including pgAdmin
- Behavior under real traffic, performance and memory

## References

- [.NET 10 breaking changes](https://learn.microsoft.com/en-us/dotnet/core/compatibility/10)
- [ASP.NET Core 10 exception diagnostics](https://learn.microsoft.com/en-us/aspnet/core/breaking-changes/10/exception-handler-diagnostics-suppressed)
- [EF Core 9 breaking changes](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-9.0/breaking-changes)
- [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
