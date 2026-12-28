# .NET 10 Upgrade Assessment: Sample Report

> **About this sample.** It shows the format and depth of a fixed-price assessment. The subject is a public project, [dotnet-webapi-sample](https://github.com/SaraRasoulian/dotnet-webapi-sample) by Sara Rasoulian (MIT License), at commit `f5a81cb`. This is practice work, not a client engagement. The project is a demo, so the risk levels describe what each issue would mean in a production system.

Prepared by Victor Guedes, December 28, 2026

## 1. Summary

- **Current state:** 8 projects on .NET 8, which stopped receiving security patches on November 10, 2026.
- **Recommendation:** upgrade directly to .NET 10, the current long-term support version. No application code needs to change.
- **Main upgrade risk:** package conflicts that stop the build. They were fixed in a practice branch, where all tests pass.
- **Estimated effort:** 6.5 to 13 hours for the upgrade. The other recommended fixes add 6.5 to 12 hours and can be done separately.
- **Fix first, whatever you decide about .NET 10:** any signed-in user can add points to any account (B1), and passwords are stored in plain text (B2).

## 2. Inventory

| Area | Found |
| --- | --- |
| Application projects | WebAPI, Application, Domain, Infrastructure |
| Test projects | 2 unit, 2 integration |
| Target framework | `net8.0` in all 8 projects, no .NET Framework |
| Data | PostgreSQL through EF Core 8.0.6 and Npgsql 8.0.4, one migration |
| Cache | Redis, through `IDistributedCache` |
| Authentication | JWT bearer tokens, signed with a shared key |
| Containers | One Dockerfile, plus docker-compose with API, PostgreSQL, pgAdmin and Redis |
| SDK pinning | No `global.json` |
| CI pipeline | None in the repository |

Packages that need a decision:

| Package | Current | Suggested | Why |
| --- | --- | --- | --- |
| EF Core, ASP.NET Core and Extensions | 8.0.x | 10.0.x | Match the new runtime |
| Npgsql EF Core provider | 8.0.4 | 10.0.x | Must match the EF Core major version |
| Newtonsoft.Json | 13.0.3 | 13.0.4 | Required by EF Core Design 10.0.16 |
| Testcontainers | 3.9.0 | 4.17.0 | The old version brings in a vulnerable SSH.NET |
| FluentAssertions | 6.12.0 and 7.0.0-alpha.4 | 7.2.2 | 8.x requires a paid license for commercial use |
| Mapster | 7.4.1-pre01 | Review | Prerelease version in production code |

## 3. Findings

**How it was checked:** *Build* means the issue appeared in a real build. *Code* means it was found by reading the code and has not been reproduced at runtime. *Run* means it was tested with the application running in containers, on the .NET 10 practice branch, where this code is unchanged.

### A. Affects the upgrade

| # | Issue and location | Impact | Risk | Checked by | Suggested fix |
| --- | --- | --- | --- | --- | --- |
| A1 | `Newtonsoft.Json` pinned to 13.0.3, `Infrastructure.csproj:22` | Restore stops with NU1605 after moving to EF Core 10 | High | Build | Move to 13.0.4 |
| A2 | Path written as `src\WebApi`, but the folder is `src\WebAPI`. `CustomerLoyalty.sln:20`, `Application.Tests.Integration.csproj:32` | The solution does not restore on Linux (MSB3202), which blocks most CI runners | High | Build | Correct the two paths |
| A3 | Vulnerable indirect packages: SSH.NET 2023.0.0, and Microsoft.Bcl.Cryptography 10.0.2 after the first package update | The .NET 10 SDK audit reports high severity warnings (NU1903) | High | Build | Update Testcontainers and reference Microsoft.Bcl.Cryptography 10.0.16 |
| A4 | Two versions of EF Core Relational, 8.0.4 and 8.0.6, in the integration tests | Warning MSB3277. The tests may load a different version than expected | Medium | Build | Reference one version explicitly |
| A5 | The test setup replaces the database by removing `DbContextOptions`, `IntegrationTestWebApplicationFactory.cs:51-60` | Since EF Core 9, the original configuration is also kept and applied. Both use PostgreSQL and the test one is registered last, so it should still win. The 4 integration tests pass on .NET 10 | Low | Run | None needed |
| A6 | Tests create the database with `EnsureCreatedAsync`, `IntegrationTestWebApplicationFactory.cs:36` | Migrations are never tested. EF Core 9 and later stop with an error when the model and the last migration differ. No difference was found, and the migration ran on an empty database | Low | Run | Add a migration check to the release process |
| A7 | `postgres:latest` and untagged `redis`, `docker-compose.yml:22,54` | A new major PostgreSQL version will not start on the existing data volume | Medium | Code | Pin the major versions |
| A8 | Base images on 8.0, `Dockerfile:1,5` | The default .NET 10 images use Ubuntu instead of Debian. This Dockerfile installs no system packages, so little should change. The .NET 10 image builds and runs | Low | Run | Move to 10.0 |

### B. Already there, not caused by the upgrade

| # | Issue and location | Impact | Risk | Checked by | Suggested fix |
| --- | --- | --- | --- | --- | --- |
| B1 | `POST /api/users/{userId}/earn` accepts any `userId` and does not compare it with the signed-in user, `UsersController.cs:30-37`. `GET /api/users/{userId}` has the same gap | Any signed-in user can add points to any account and read other users' data | Critical | Run | Check ownership or require a specific role |
| B2 | Passwords stored and compared in plain text, `UserRepository.cs:26-30`. The cached user also includes the password, `UserRepository.cs:49` | A leak of the database or of Redis exposes every password | Critical | Run | Hash passwords and cache only the fields you need |
| B3 | JWT signing key and database password in `appsettings.json:3,39` | Anyone who can read the repository can create valid tokens if the key is reused | High | Code | Move to environment variables or a secret store, and replace the values |
| B4 | `GlobalExceptionHandler` is registered, but `UseExceptionHandler` is never called, `Program.cs:41` | The custom error response is never used. Errors return status 500 with an empty body | High | Run | Add the middleware together with B5 |
| B5 | The handler returns `exception.Message`, `GlobalExceptionHandler.cs:23`, and answers validation errors with status 500 | Once B4 is fixed, internal details would reach the caller | Medium | Code | Return a generic message, and status 400 for validation errors |
| B6 | Adding points does not clear the cached user, `EarnPointsHandler.cs:24-26` | The balance shown can be up to 10 minutes old | Medium | Run | Remove the cache entry after saving |
| B7 | docker-compose does not set the Redis address, so the API container uses `localhost:6379`, `docker-compose.yml:13-15` | Reading a user fails with status 500 after about 6 seconds. Tested with the same API settings, without docker-compose itself | Medium | Run | Set `ConnectionStrings__Redis` |
| B8 | Login with a wrong password returns status 204 with no body, `IdentityController.cs:21-26` | Clients may treat a failed login as a success | Medium | Run | Return status 401 |

After B4 is fixed on .NET 10, exceptions handled by `TryHandleAsync` no longer produce the default diagnostics. If your monitoring depends on them, set `SuppressDiagnosticsCallback`.

### C. Checked, no action needed

- No use of `WebHost`, `WebHostBuilder`, `IPNetwork`, `KnownNetworks`, `WithOpenApi`, `IActionContextAccessor`, `BackgroundService` or `ExecuteUpdateAsync`, all affected by .NET 10 changes.
- Every `PackageReference` has a version.

## 4. Plan

Hours are estimates for one developer who knows .NET but not this codebase. They are not time tracked on this project.

| Step | Work | Hours | Done when |
| --- | --- | --- | --- |
| 1 | Run all tests on .NET 8 and record the results | 1 to 2 | There is a baseline to compare with |
| 2 | Fix paths and version conflicts while still on .NET 8 (A2, A4) | 0.5 to 1 | The solution restores on Linux |
| 3 | Move the 8 projects and their packages to .NET 10 (A1, A3) | 2 to 3 | The build has no errors and unit tests pass |
| 4 | Run the integration tests and the migration (A5, A6) | 1 to 3 | Same results as step 1 |
| 5 | Update the container images and test the main endpoints (A7, A8) | 1 to 2 | Login, read user and add points work in the container |
| 6 | Release to staging, then production | 1 to 2 | Error rate, response time and memory stay close to the baseline |
| | **Upgrade total** | **6.5 to 13** | |

Recommended fixes, which can be separate from the upgrade:

| Fix | Hours |
| --- | --- |
| Ownership check on user endpoints (B1) | 1 to 2 |
| Password hashing, including existing users (B2) | 3 to 5 |
| Secrets and error handling (B3, B4, B5, B8) | 1 to 2 |
| Cache after adding points (B6) | 1 to 2 |
| Redis address in docker-compose (B7) | 0.5 to 1 |
| **Total** | **6.5 to 12** |

**Rollback:** keep the .NET 8 image tagged and redeploy it if step 6 fails. The upgrade adds no database migration, so the database does not need to be restored. Release the B fixes separately, because password hashing changes stored data and needs its own rollback plan.

**Stop and review if:** integration tests give different results in step 4, or the migration reports model changes.

## 5. Not verified

| Item | Why |
| --- | --- |
| Integration tests on a Linux host | They ran on Windows with Docker Desktop |
| The full docker-compose setup | The API, PostgreSQL and Redis were tested in separate containers |
| Findings marked *Code* | Found by reading, not reproduced at runtime |
| Performance and memory | Needs a running environment and real traffic |

## Tested so far

A practice branch already applies the upgrade: [upgrade/net10](https://github.com/VictorGuedesJS/DotNet-WebAPI-Sample/tree/upgrade/net10). It builds on .NET 10 with 0 errors on Windows and Linux, and all 12 tests pass (8 unit, 4 integration). The Docker image works, and the main API calls return the same responses as on .NET 8. The section B issues are unchanged there. Details are in [UPGRADE.md](https://github.com/VictorGuedesJS/DotNet-WebAPI-Sample/blob/upgrade/net10/UPGRADE.md).

## References

- [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [.NET 10 breaking changes](https://learn.microsoft.com/en-us/dotnet/core/compatibility/10)
- [ASP.NET Core 10 exception diagnostics](https://learn.microsoft.com/en-us/aspnet/core/breaking-changes/10/exception-handler-diagnostics-suppressed)
- [EF Core 9 breaking changes](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-9.0/breaking-changes)
