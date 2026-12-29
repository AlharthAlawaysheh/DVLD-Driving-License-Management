<!-- PARTIAL: Repository metadata (author, license) has not been supplied. Sections 14 (Author) and 15 (License) use placeholders. The reviewed source confirms the target stack: C#, .NET Framework, WinForms, ADO.NET, SQL Server (T-SQL). Database DDL, `.csproj`, `.sln`, `App.config`, and designer files were not included in the audited evidence. -->

# DVLD-Driving-License-Management — Driving License Management System

> Three-tier C# .NET Framework WinForms application on ADO.NET and SQL Server — 14 business entities and 94 parameterized SQL queries across 14 tables.

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-512BD4?style=flat&logo=dotnet&logoColor=white)
![WinForms](https://img.shields.io/badge/WinForms-5C2D91?style=flat)
![ADO.NET](https://img.shields.io/badge/ADO.NET-006400?style=flat)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Core Business Workflows](#core-business-workflows)
- [Architecture Overview](#architecture-overview)
- [Key Engineering Highlights](#key-engineering-highlights)
- [Tech Stack](#tech-stack)
- [Solution Structure](#solution-structure)
- [Security Implementation](#security-implementation)
- [Database & Persistence](#database--persistence)
- [Getting Started](#getting-started)
- [Design Decisions & Trade-offs](#design-decisions--trade-offs)
- [Honesty Note — What Is Not Claimed](#honesty-note--what-is-not-claimed)
- [Roadmap](#roadmap)
- [Author / Contact](#author--contact)
- [License](#license)

---

## Overview

**DVLD (Driving License Management)** is a desktop application that manages the full driving license lifecycle. It covers every stage from initial person registration through vision, written, and street tests to license issuance, renewal, damaged/lost replacement, detention, and release.

The system follows a strict 3-tier layered architecture — Business, DataAccess, and UI — with dependencies flowing downward only. Persistence is implemented via parameterized ADO.NET SQL against SQL Server, using the Table Data Gateway and Active Record patterns.

---

## Core Business Workflows

**First-time license issuance** — A local driving license application progresses through the three test stages (Vision → Written → Street). `clsLocalDrivingLicenseApplication.IssueLicenseForTheFirtTime` creates the `clsDriver` record if missing, creates the new `clsLicense`, then marks the base `clsApplication` complete via `SetComplete`.

**License renewal** — `clsLicense.RenewLicense` creates a new `clsApplication` of type `RenewDrivingLicense`, creates a new `clsLicense` copied from the current license class defaults (`clsLicenseClass.DefaultValidityLength` for expiration, `clsLicenseClass.ClassFees` for fee), then deactivates the old license via `DeactivateCurrentLicense`.

**License replacement (damaged / lost)** — `clsLicense.Replace` creates a new `clsApplication` of type `ReplaceDamagedDrivingLicense` or `ReplaceLostDrivingLicense`, creates a new `clsLicense` inheriting the old expiration date and notes (replacement licenses carry 0 fee), then deactivates the old license.

**Detention** — `clsLicense.Detain` creates a `clsDetainedLicense` with the fine amount and creating user, and links it to the license via `LicenseID`.

**Release** — `clsLicense.ReleaseDetainedLicense` creates a new `clsApplication` of type `ReleaseDetainedDrivingLicsense`, then calls `DetainedInfo.ReleaseDetainedLicense(ReleasedByUserID, Application.ApplicationID)` to mark the detention released.

**International license issuance** — `clsInternationalLicense.Save` (subclass of `clsApplication`) saves the base application first, then `AddNewInternationalLicense` deactivates any active international license for the same driver and inserts the new one in a single SQL batch.

---

## Architecture Overview

```mermaid
flowchart LR
    UI["DVLD_UI<br/>WinForms"]
    BLL["DVLD_Business<br/>Entities · Rules · Workflows"]
    DAL["DVLD_DataAccess<br/>SQL · ADO.NET"]
    DB[("SQL Server")]

    UI -->|"0 direct DAL references"| BLL
    BLL -->|"14 cls*Data dependencies"| DAL
    DAL -->|"94 parameterized queries"| DB
```

**Dependency direction:** UI → Business → DataAccess → SQL Server. No upward references, no dependency inversion, no interfaces — every call is a direct static or instance method against a concrete type.

### Layer Responsibilities

| Layer | Project | Responsibility |
|---|---|---|
| Presentation | `DVLD_UI` | WinForms screens · input validation · modal navigation · session state (`clsGlobal.CurrentUser`) · confirmation dialogs · image-copy orchestration. 32 forms, 11 UserControls. |
| Business | `DVLD_Business` | Domain entity modeling · 15 business-rule predicates · 5 domain enums · 2 inheritance hierarchies |
| Data Access | `DVLD_DataAccess` | Table Data Gateway (`cls*Data` per table) · parameterized SQL methods · `SCOPE_IDENTITY()` insert-ID retrieval · `DBNull.Value` guards |
| Database | SQL Server | 14 tables, 4 views. Persistence of applications, licenses, tests, drivers, users, persons, and detention records. |

---

## Key Engineering Highlights

| Area | Verified Implementation |
|---|---|
| Layering discipline | 0 direct UI→DAL references across all UI project source files |
| Domain model | 14 business entities modeled 1:1 across Business and DataAccess layers |
| Data access | 94 parameterized ADO.NET methods across 14 tables and 4 views — 100% SqlParameter, 0 SQL-injection surface |
| Multi-step workflows | 6 orchestrated workflows: issue, renew, replace, detain, release, international |
| Business rules | 15 predicate methods · 3-stage test sequence (Vision → Written → Street) |
| UI composition | 32 WinForms forms + 11 UserControls |

---

## Tech Stack

**Backend**
- C#
- .NET Framework
- `Task` / synchronous ADO.NET calls

**UI**
- Windows Forms (WinForms)
- `ErrorProvider` validation
- `DataGridView` binding

**Persistence**
- ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataReader`)
- SQL Server (T-SQL: `SCOPE_IDENTITY`, `TOP 1`, `ISNULL`, `INNER JOIN`, `CASE`)

**Architecture & Patterns**
- 3-Tier Architecture
- Table Data Gateway
- Active Record

---

## Solution Structure

```text
DVLD-Driving-License-Management/
├── DVLD_Business/                              # Business Logic Layer (namespace: DVLD_Buisness)
│   ├── clsApplication.cs
│   ├── clsApplicationType.cs
│   ├── clsCountry.cs
│   ├── clsDetainedLicense.cs
│   ├── clsDriver.cs
│   ├── clsInternationalLicense.cs
│   ├── clsLicense.cs
│   ├── clsLicenseClass.cs
│   ├── clsLocalDrivingLicenseApplication.cs
│   ├── clsPerson.cs
│   ├── clsTest.cs
│   ├── clsTestAppointment.cs
│   ├── clsTestType.cs
│   ├── clsUser.cs
│   └── Properties/AssemblyInfo.cs
├── DVLD_DataAccess/                            # Data Access Layer (namespace: DVLD_DataAccess)
│   ├── clsApplicationData.cs
│   ├── clsApplicationTypeData.cs
│   ├── clsCountryData.cs
│   ├── clsDataAccessSettings.cs
│   ├── clsDetainedLicenseData.cs
│   ├── clsDriverData.cs
│   ├── clsInternationalLicenseData.cs
│   ├── clsLicenseData.cs
│   ├── clsLicenseClassData.cs                  # (in LicenseClass.cs)
│   ├── clsLocalDrivingLicenseApplicationData.cs
│   ├── clsPersonData.cs
│   ├── clsTestData.cs
│   ├── clsTestAppointmentData.cs
│   ├── clsTestTypeData.cs
│   ├── clsUserData.cs
│   └── Properties/AssemblyInfo.cs
└── DVLD_UI/                                    # Presentation (assembly title: DVLD)
    ├── Program.cs
    ├── frmMain.cs
    ├── Global Classes/
    │   ├── clsFormat.cs
    │   ├── clsGlobal.cs
    │   ├── clsValidatoin.cs                    # (sic — typo preserved from source)
    │   └── util.cs                             # (class: clsUtil)
    ├── Login/frmLogin.cs
    ├── People/                                 # Forms + Controls subfolder
    ├── User/
    ├── Drivers/
    ├── Applications/
    │   ├── Application Types/
    │   ├── Controls/ctrlApplicationBasicInfo.cs
    │   ├── International License/
    │   ├── Local Driving License/
    │   ├── Renew Local License/
    │   ├── ReplaceLostOrDamagedLicense/
    │   └── Rlease Detained License/           # (sic — typo preserved from source)
    ├── Tests/
    ├── Licenses/
    │   ├── frmShowPersonLicenseHistory.cs
    │   ├── Controls/ctrlDriverLicenses.cs
    │   ├── Detain License/frmDetainLicenseApplication.cs
    │   ├── International Licenses/
    │   └── Local Licenses/Controls/ctrlDriverLicenseInfo.cs, ctrlDriverLicenseInfoWithFilter.cs
    └── Properties/AssemblyInfo.cs
```

> **Notes on preserved source typos:**
> - The BLL namespace is spelled `DVLD_Buisness` (typo preserved from the original source).
> - The UI assembly's `AssemblyTitle` is `DVLD`, not `DVLD_UI`.
> - 4 UI files have namespaces that do not match their folder paths.
> - Only `.cs` source files are shown. `.csproj`, `.sln`, `App.config`, and database scripts were not included in the audited evidence.

---

## Security Implementation

### Implemented Mechanisms

**Parameterized SQL** (`DVLD_DataAccess`)
- 94 of 94 DAL methods use `SqlParameter` (`AddWithValue`)
- No string concatenation of user input into SQL
- Zero SQL-injection surface

**Windows authentication for SQL Server** (`DVLD_DataAccess`)
- `Integrated Security=True;` in the connection string — no SQL credentials in source

**Login gate** (`DVLD_UI`)
- `frmLogin` calls `clsUser.FindByUsernameAndPassword` and rejects login when `IsActive == false`
- The DAL query does not filter on `IsActive`; the check is enforced at the UI layer

### Known Security Limitations (Disclosed)

- **Password storage is plaintext** — `clsUserData.AddNewUser`, `UpdateUser`, and `GetUserInfoByUsernameAndPassword` treat `Password` as a plain string. No hashing, no salt, no encryption anywhere in the Solution.
- **"Remember Me" writes plaintext credentials to disk** — `clsGlobal.RememberUsernameAndPassword` writes `Username + "#//#" + Password` to `data.txt` in `Directory.GetCurrentDirectory()`. `GetStoredCredential` reads it back; `frmLogin` prefills both fields from it.
- **Debug leak** — `clsGlobal.GetStoredCredential` contains `Console.WriteLine(line)` that echoes the full credential line to the console on every read.
- **No RBAC** — after login, every authenticated user can access every module. No roles, no permission model.
- **No lockout / throttling** — `frmLogin` has no failed-attempt counter, no delay, no lockout.
- **Hardcoded connection string** — `clsDataAccessSettings.ConnectionString = "Server=.;Database=DVLD;Integrated Security=True;"` — a compile-time constant. No `App.config`, no `ConfigurationManager`, no environment override.
- **`frmAddUpdateUser` prefills the password textbox** with the stored plaintext value when opening a user for edit.
- **No additional application-level encryption at rest** is evidenced in the reviewed source — SQL Server handles at-rest encryption by its own configuration.

**Audit trail:** 18 CRITICAL/HIGH issues (2 Business-layer logic bugs, 7 DataAccess-layer SQL/mapping bugs, 9 UI CRITICAL/HIGH issues), plus additional MEDIUM and LOW items, remain open — documented in the audit trail. The architecture is sound; the operational surface is not production-hardened.

---

## Database & Persistence

### Tables and Views

- **14 tables** referenced in DAL SQL: `ApplicationTypes`, `Applications`, `Countries`, `DetainedLicenses`, `Drivers`, `InternationalLicenses`, `Licenses`, `LicenseClasses`, `LocalDrivingLicenseApplications`, `People`, `Tests`, `TestAppointments`, `TestTypes`, `Users`.
- **4 views** referenced in DAL SQL: `ApplicationsList_View`, `Drivers_View`, `LocalDrivingLicenseApplications_View`, `TestAppointments_View`.
- **18 distinct SQL objects** referenced in total.

### Data Access Patterns

- **Public static DAL methods** across 14 `cls*Data` classes + 1 internal `clsDataAccessSettings`.
- **100% parameterized queries** — no string concatenation of user input.
- **13 `SCOPE_IDENTITY()` usages** — one per `AddNew*` insert method.
- **`DBNull.Value` handling** — null-checked on reads and `DBNull.Value` on writes (covering nullable columns such as `People.ThirdName`, `People.Email`, `People.ImagePath`, `Licenses.Notes`, `Tests.Notes`, `TestAppointments.RetakeTestApplicationID`, `DetainedLicenses.ReleaseDate`, `DetainedLicenses.ReleasedByUserID`, `DetainedLicenses.ReleaseApplicationID`).
- **2 multi-statement SQL batches** — `clsTestData.AddNewTest` (`INSERT Tests` + `UPDATE TestAppointments SET IsLocked = 1` + `SELECT SCOPE_IDENTITY()`) and `clsInternationalLicenseData.AddNewInternationalLicense` (`UPDATE InternationalLicenses SET IsActive = 0` + `INSERT` + `SELECT SCOPE_IDENTITY()`). Both run as a single `SqlCommand` — atomic at the SQL Server batch level.
- **Connection lifecycle** — every DAL method opens a `SqlConnection` and closes it in `finally`.
- **No ORM** — pure ADO.NET; no Entity Framework, no Dapper, no AutoMapper.

### Not Evidenced

- **0 transactions** — no `SqlTransaction`, no `TransactionScope`, no stored procedures anywhere in the DAL. Multi-step workflows orchestrated by the BLL span multiple DAL calls with no rollback on partial failure.
- **0 DDL / migrations in the repository evidence** — column definitions, primary keys, foreign keys, unique constraints, and cascade rules are not established. The 14 table names and 4 view names above are derived from SQL strings in the DAL.
- **94 empty `catch` blocks** — exceptions in the DAL are swallowed with a commented-out `Console.WriteLine`. The BLL receives `false` / `-1` / `null` / empty `DataTable` — indistinguishable from "not found".
- **0 logging** — no `Trace`, `Debug`, `EventLog`, or custom logger in any of the 3 projects.
- **0 automated tests** — no test project in any of the 3 projects.
- **No concurrency controls** — no optimistic / pessimistic locking; no row-version columns.
- **No pagination** — all 14 `GetAll*` methods return unbounded `DataTable`s.
- **Hardcoded connection string** — see Security Implementation above.

---

## Getting Started

### Prerequisites

- **.NET Framework** — exact target version is `<.NET_FRAMEWORK_VERSION>` (not established; `.csproj` is not included in the repository evidence).
- **SQL Server** — a local or reachable instance; Windows authentication (`Integrated Security=True`).
- **Visual Studio** `<VISUAL_STUDIO_VERSION>` or a compatible .NET Framework build environment.

### Configuration

The connection string is a compile-time constant in `DVLD_DataAccess/clsDataAccessSettings.cs`. The current hardcoded value from the source uses Windows authentication (no password):

```csharp
public static string ConnectionString =
    "Server=.;Database=DVLD;Integrated Security=True;";
```

To run against your own environment, edit this literal:

```csharp
public static string ConnectionString =
    "Server=<SQL_SERVER_INSTANCE>;Database=<DATABASE_NAME>;Integrated Security=True;";
```

There is no `App.config`-based configuration, no `ConfigurationManager`, and no environment-variable override in the audited evidence.

### Setup

1. Clone the repository.

   ```bash
   git clone https://github.com/AlharthAlawaysheh/DVLD-Driving-License-Management.git
   ```

2. Create the database and schema on your SQL Server instance.

   > **Not included in this repository:** the SQL schema DDL. The 14 tables and 4 views referenced in code must be created manually. See [Database & Persistence](#database--persistence) for the object names.

3. Update `DVLD_DataAccess/clsDataAccessSettings.cs` with your `<SQL_SERVER_INSTANCE>` and `<DATABASE_NAME>`.

4. Open the solution in Visual Studio, ensure the three project references are set as follows:

   - `DVLD_UI` references `DVLD_Business`
   - `DVLD_Business` references `DVLD_DataAccess`
   - `DVLD_DataAccess` has no project references (it uses `System.Data.SqlClient`)

5. Build and run `DVLD_UI`. The application starts on `frmLogin`; after a successful login the `frmMain` menu opens (4 menu items are marked "not implemented yet").

### Important notes

- No automated build script or `.sln` is confirmed in the audited evidence — expect to configure project references manually.
- There are no automated tests in any project; do not run `dotnet test`.
- The `.NET Framework` version, `Visual Studio` version, and SQL Server version are placeholders — set them for your environment.

---

## Design Decisions & Trade-offs

- **Decision:** Active Record pattern — Business entities own `Save()`, `Find()`, and `Delete()`. — **Trade-off:** simple and readable for CRUD-heavy WinForms apps; not testable without a database and not mockable. — Evidence: 13 per-entity `Save()` methods (`clsApplication`, `clsPerson`, …).

- **Decision:** Table Data Gateway pattern — one `cls*Data` class per table, with static SQL methods. — **Trade-off:** clear per-table ownership; no shared SQL helper, no query builder, no repository interface. — Evidence: 14 `cls*Data` classes, 94 static SQL methods.

- **Decision:** Static API instead of DI — no dependency injection container, no interfaces (`0 interfaces`, `0 abstract classes` in DAL). — **Trade-off:** less code, no container overhead; couples Business directly to concrete DAL methods and blocks unit testing. — Evidence: 24 static `Find*` methods + direct `cls*Data.*` calls in BLL.

- **Decision:** Multi-statement SQL batch for atomicity where the DAL owns both steps — `clsTestData.AddNewTest` and `clsInternationalLicenseData.AddNewInternationalLicense` combine two writes into one `SqlCommand`. — **Trade-off:** atomic at the SQL Server batch level; but multi-step BLL workflows that span more than one DAL call have no such protection. — Evidence: 2 batch methods; 0 transactions overall.

- **Decision:** `SCOPE_IDENTITY()` for insert IDs — correct under triggers and concurrent inserts. — **Trade-off:** safe identity retrieval; but the surrounding multi-step workflow still has no explicit transaction. — Evidence: 13 `SCOPE_IDENTITY()` usages, one per `AddNew*`.

- **Decision:** Modal `ShowDialog()` navigation — every form is opened as a modal dialog; state is scoped per modal lifetime. — **Trade-off:** simple flow, no cross-window orchestration; cannot show two views simultaneously. — Evidence: 32 modal transitions across 32 forms.

- **Decision:** Event-based UserControl decoupling — filter controls expose `Action<int>` events (`OnPersonSelected`, `OnLicenseSelected`) and a custom delegate (`DataBackEventHandler`) for parent-child communication. — **Trade-off:** clean decoupling without MVVM; loses `(sender, args)` clarity of classic `EventHandler<T>`. — Evidence: 3 custom event / delegate patterns.

- **Decision:** Static session field `clsGlobal.CurrentUser` — session state lives in a static field. — **Trade-off:** simple for a single-user desktop app; not thread-safe and not DI-friendly. — Evidence: `Global Classes/clsGlobal.cs`.

- **Decision:** `errorProvider1` per form for validation — WinForms `Validating` handlers + `ValidateChildren()` on save. — **Trade-off:** standard WinForms pattern; hard to unit-test; layout depends on designer configuration. — Evidence: 9 classes using `ValidateChildren()`, 25+ `Validating` event handlers.

- **Decision:** Plaintext "Remember Me" file — `clsGlobal.RememberUsernameAndPassword` writes `Username + "#//#" + Password` to `data.txt`. — **Trade-off:** quick implementation of a common feature; exposes plaintext credentials on disk and echoes the credential line to the console on read. — Evidence: 2 plaintext credential operations + 1 `Console.WriteLine` leak.

- **Decision:** Hardcoded connection string — `clsDataAccessSettings.ConnectionString` is a compile-time literal. — **Trade-off:** no `App.config` needed; but not deployable to non-default SQL Server instances without recompiling. — Evidence: 1 hardcoded connection string.

---

## Honesty Note — What Is Not Claimed

**This repository does not claim:** unit or integration tests (0 in all 3 projects), transaction management (`SqlTransaction` / `TransactionScope` / stored procedures — 0), password hashing (plaintext storage & comparison confirmed), dependency injection or a DI container, interface abstractions over DAL or service layer (0 interfaces in DAL), async / `Task`-based execution, structured logging (0 in all 3 projects), `App.config`-based configuration (`ConfigurationManager` not used), optimistic or pessimistic concurrency control, caching / retry / transient-fault handling, pagination on list queries, row-level security or RBAC, HTTP APIs / controllers / endpoints, or external service integrations. Only capabilities supported by the reviewed source code are described. Unverified items include the exact `.NET Framework` version (`.csproj` not submitted), designer files (`.Designer.cs`), database DDL and schema constraints (views, unique indexes, foreign-key cascade rules), `UseSystemPasswordChar` on password fields, `pbPersonImage.Load(...)` runtime behavior, and the existence of any test project.

**Confirmed issues disclosed:** 2 Business-layer logic bugs, 7 DataAccess-layer SQL/mapping bugs, 9 UI CRITICAL/HIGH issues, 10 UI MEDIUM issues, 10 UI LOW/INFO issues, 94 empty `catch` blocks in the DAL, hardcoded connection string, plaintext credential file with a `Console.WriteLine` leak, and zero test coverage. Total of 18 CRITICAL/HIGH issues across the Solution.

---

## Roadmap

The items below are derived strictly from verified gaps and pending verifications in the audit ledger. They are **planned improvements** — none of them are implemented in the current code.

### Short-Term

- **Add transaction support for the 6 multi-step workflows** — currently 0 transactions; multi-step BLL workflows (`RenewLicense`, `Replace`, `ReleaseDetainedLicense`, `IssueLicenseForTheFirtTime`, `LocalDrivingLicenseApplication.Delete`, and issue-international) can leave orphan records on partial failure.
- **Hash passwords in `clsUserData`** — currently plaintext storage and comparison; migrate existing `Users.Password` rows to a salted hash (e.g., PBKDF2).
- **Remove `Console.WriteLine(line)` from `clsGlobal.GetStoredCredential`** — removes the credential leak from the debug output.
- **Move the "Remember Me" credential storage off plaintext** — use DPAPI (`ProtectedData.Protect`) or remove the "Remember Me" feature.
- **Move connection string to `App.config` via `ConfigurationManager.ConnectionStrings`** — currently a compile-time constant.
- **Fix the 7 confirmed DAL SQL/mapping bugs** — including `clsDetainedLicenseData.ReleaseDetainedLicense` (parameter added, column never written), `clsLicenseData.GetLicenseInfoByID` (reads `DriverID` into `CreatedByUserID`), `clsUserData.ChangePassword` (parameter never added), and the two invalid `INSERT` statements in `clsTestTypeData.AddNewTestType` and `clsLicenseClassData.AddNewLicenseClass`.

### Medium-Term

- **Add structured logging** — currently 0 logging across all 3 projects; empty `catch` blocks in the DAL swallow every exception.
- **Add automated tests** — unit tests for Business-rule predicates, integration tests for DAL methods, smoke tests for UI forms. Currently 0 tests.
- **Extract interfaces over the DAL** — introduce `I*Data` abstractions and inject them into Business entities; enables unit tests without a database.
- **Fix the 2 Business-layer logic bugs** — `clsUser.FindByPersonID` (argument swap — passes `UserID` where `PersonID` is expected) and `clsDetainedLicense.ReleasedByUserInfo` (uses `FindByPersonID` on a user ID).
- **Fix the 9 UI CRITICAL/HIGH issues** — including `clsValidatoin.IsNumber(".")` crash in 3 forms, `ctrlDriverLicenses.Clear()` leaving the international grid populated, and the missing null guard in `frmTakeTest`.
- **Add input validation in the Business/DAL layers** — currently validation is UI-only; direct Business calls bypass it.

### Long-Term

- **Add optimistic concurrency control** — row-version columns plus `WHERE RowVersion = @RowVersion` guards in `Update*` methods.
- **Add pagination to list queries** — all 14 `GetAll*` methods currently return unbounded `DataTable`s.
- **Add RBAC** — role-based permissions per module; currently every authenticated user can reach every screen.
- **Add login throttling / lockout** — currently no failed-attempt counter or delay in `frmLogin`.
- **Add `DateTime` consistency** — currently `DateTime.Now` is used in Business, DataAccess, and UI, and DAL mixes in SQL `GetDate()` in one method (`GetActiveInternationalLicenseIDByDriverID`). Standardize on UTC or an `IDateTimeProvider`.
- **Consolidate duplicate `enGendor` enums** — one in `clsCountryData` (DAL), one in `frmAddUpdatePerson` (UI); both define `Male = 0, Female = 1`.
- **Rename the `DVLD_Buisness` namespace typo** — propagates through all 48 UI files and every Business file.

### Pending verification (external evidence required)

- **DB unique constraints** on `Users.UserName` and `People.NationalNo`.
- **DB column types** — particularly `People.Gendor` (`TINYINT` vs `SMALLINT`).
- **DB FK cascade rules** on delete for `People`, `Users`, `Applications`, `Licenses`, `Drivers`.
- **4 SQL view definitions** — `ApplicationsList_View`, `Drivers_View`, `LocalDrivingLicenseApplications_View`, `TestAppointments_View`.
- **`pbPersonImage.Load(...)` runtime behavior** — whether it updates `ImageLocation` on the target .NET Framework / WinForms version.

---

## Author / Contact

- **GitHub:** [@AlharthAlawaysheh](https://github.com/AlharthAlawaysheh)
- **LinkedIn:** [<YOUR_NAME>](https://www.linkedin.com/in/<YOUR_HANDLE>)
- **Email:** <YOUR_EMAIL>

---

## License

`<YOUR_LICENSE>` — no license is established for this repository. Add a `LICENSE` file at the repository root and update this section before distributing or reusing the code.
