# LTI ATS — Project Implementation Record

> Full chronicle of decisions, prompting strategies, phases of work, and issues encountered from inception to a fully running system.

---

## 🛠️ Final Technology Stack

| Category | Technology | Version |
|---|---|---|
| **IDE** | Visual Studio Professional | 2026 (v18.4.1) |
| **AI Assistant** | GitHub Copilot Pro | Agent mode (chat + inline) |
| **Language** | C# | 14 |
| **Runtime** | .NET | 10 |
| **Backend framework** | ASP.NET Core Web API | 10 |
| **ORM** | Entity Framework Core + Npgsql | 10.0.5 |
| **Frontend framework** | ASP.NET Core Blazor (interactive server) | 10 |
| **UI library** | Bootstrap | 5 |
| **Database** | PostgreSQL | 18 (Docker) |
| **Container orchestration** | Docker Compose | — |
| **Unit / integration tests** | xUnit + Moq | — |
| **E2E tests** | Microsoft Playwright for .NET (NUnit runner) | — |
| **Shell** | Windows PowerShell | 5.1 (not PowerShell Core) |
| **Version control** | Git + GitHub CLI (`gh`) | — |
| **Solution format** | `.slnx` (new .NET 10 XML format) | — |

### Port map

| Service | URL |
|---|---|
| Backend API | `http://localhost:5000` / `https://localhost:5001` |
| Blazor Frontend | `http://localhost:5002` |
| PostgreSQL 18 | `localhost:5435` |

---

## 📌 Context & Starting Point

The project started from a greenfield repository (`AI4Devs-applicant-tracking-system-LTI`) that had only an `ai-specs/` folder inherited from a previous reference project (`AI4Devs-LTI-extended`) — a Node.js/TypeScript/React/Prisma stack — and an empty `README.md`.

The initial idea was captured in `ArchitectATS.txt`, a rich prompt describing the full ATS hiring cycle, the desired tech stack, and the expected deliverables (backend, frontend, database, E2E tests, documentation).

---

## 🧠 Before `setup-prompt.md` — The Meta-Prompt Phase

Before any code was written, the project went through a **meta-prompt evolution cycle** using the `ai-specs/.commands/meta-prompt.md` agent command. This command's role is to iteratively refine and upgrade the governing prompt from one version to the next, locking in precise technical decisions.

The prompt went through multiple versions:

| Version | Key Changes |
|---|---|
| v1 | Basic ATS outline, Node.js/Express/React/Cypress (inherited from reference project) |
| v2 | Introduced C#/.NET and Blazor as the target stack; kept Cypress for E2E |
| v3 | Upgraded to .NET 9, PostgreSQL 17; replaced Cypress with Playwright for .NET |
| v4 (final) | Locked to **C# 14 / .NET 10 / PostgreSQL 18 / Playwright NUnit**; defined exact ports, folder structure, NuGet packages, and 3-phase execution plan |

**Prompting strategies applied at this stage:**

- **Constraint locking** — each iteration explicitly said "keep section structure, update content only" to avoid drift in the spec documents
- **Decision table format** — all tech choices were expressed as key/value tables, making them unambiguous for the agent to consume
- **Port and URL pinning** — ports (`5000`, `5002`, `5435`) and URLs were stated explicitly to prevent the agent from defaulting to framework-generated values
- **Phase gating** — the prompt mandated `dotnet build` as a hard gate between phases, ensuring no broken state was carried forward

The final result was saved as `setup-prompt.md` at the repository root — a self-contained, executable spec that any AI agent could pick up and run without needing conversational context.

---

## ⚙️ Phase 0 — Migrate `ai-specs/` to the .NET 10 Stack

**What happened:**
The `ai-specs/specs/` folder contained five files fully describing the old Node.js stack. Every code example, every tool reference, every script was TypeScript/npm/Prisma/Jest/Serverless.

**Prompting strategy:**
- Files were updated one at a time with explicit instructions: *"preserve section structure, heading hierarchy, and `alwaysApply` front-matter — only replace stack-specific content"*
- A verification scan (`Select-String` for old keywords) was run after all five files to confirm zero remaining references to `Node.js`, `npm`, `Prisma`, `Jest`, `React`, `Serverless`, `Express`

**Files updated:**

| File | What changed |
|---|---|
| `backend-standards.mdc` | All code examples TypeScript → C#; Prisma → EF Core; Jest → xUnit/Moq; Serverless → Docker Compose section |
| `frontend-standards.mdc` | React/TSX → Razor components; Axios → `HttpClient`; Cypress → Playwright; `useState` → Blazor `@code{}` pattern |
| `data-model.md` | ORM references Prisma → EF Core 10; migration commands updated |
| `development_guide.md` | `npm install / npx prisma` → `dotnet restore / dotnet ef`; clone URL updated |
| `api-spec.yml` | `servers[0].url`: `http://localhost:3000` → `http://localhost:5000`; description updated |

**Issues in Phase 0:** None. Clean execution.

---

## 🏗️ Phase 1 — Scaffold the Clean Architecture Solution

**What happened:**
The full solution was created from scratch using `dotnet` CLI:

- `.slnx` solution file (new format introduced in .NET 10 — not `.sln`)
- 5 backend projects wired with Clean Architecture references (`Api → Application → Domain ← Infrastructure`)
- 1 Blazor frontend project
- 1 Playwright NUnit E2E project
- `docker-compose.yml` with PostgreSQL 18
- `AppDbContext.cs` (minimal, ready for entity additions)
- `appsettings.Development.json` with the PostgreSQL connection string

**Prompting strategy:**
- Commands were chained with `;` separators to minimise round-trips
- Each scaffold step was verified before moving to the next
- A `dotnet build` gate was run at the end — **0 errors, 0 warnings across all 7 projects**

**Notable detail:** `dotnet new sln` in .NET 10 generates a `.slnx` file by default (new XML-based format). `dotnet build AI4Devs-applicant-tracking-system-LTI.sln` fails; the correct invocation is `dotnet build` (auto-discovers `.slnx`).

**Issues in Phase 1:** None. Clean execution.

---

## 🖥️ Phase 2 — Frontend & E2E Setup

**What happened:**
- 5 ATS cycle Razor pages created (`Jobs`, `Candidates`, `Applications`, `Assessments`, `Interviews`)
- `ApiClient` typed `HttpClient` service registered in `Program.cs`
- `NavMenu.razor` updated with ATS navigation links
- Playwright smoke tests written (6 tests, one per page — navigate + assert `<h1>` visible)

**Prompting strategy:**
- Blazor page scaffolding was batched (5 `create_file` calls in one message)
- `Program.cs` was updated with a focused `replace_string_in_file` targeting only the registration block, leaving the rest untouched
- The `NavMenu.razor` replacement was done as a full-block swap to avoid partial-match issues

**Issues in Phase 2:** None during scaffolding. Issues surfaced during the setup and run phase below.

---

## 🐛 Post-Phase 2 — Setup & Run Issues

Everything below happened after the user started following the README setup instructions for the first time on their machine. Each issue was resolved by describing the exact terminal error to GitHub Copilot and receiving a targeted fix.

---

### Issue 1 — Wrong port typo (5335 → 5435)

**Symptom:** Port was set to `5335` instead of the intended `5435`.  
**Root cause:** Typo when dictating the port correction.  
**Resolution:** Prompted Copilot to correct both `docker-compose.yml` and `appsettings.Development.json` in one shot via `multi_replace_string_in_file`.

---

### Issue 2 — `dotnet ef` command not found

**Error:**
```
Could not execute because the specified command or file was not found.
dotnet-ef does not exist.
```
**Root cause:** The EF Core global CLI tool is a separate install, not bundled with the .NET SDK.  
**Resolution:** Copilot ran:
```bash
dotnet tool install --global dotnet-ef
```
Installed as v10.0.5. Verified with `dotnet ef --version`.

---

### Issue 3 — `AppDbContext` not registered in `Program.cs`

**Error:** EF could not discover the `DbContext` for migrations.  
**Root cause:** `Program.cs` was scaffolded minimal — no DI registrations. `AddDbContext<AppDbContext>()` was missing.  
**Resolution:** Copilot added the full `UseNpgsql` + connection string validation block to `backend/LTI.ATS.Api/Program.cs`:
```csharp
using LTI.ATS.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;

var connectionString = builder.Configuration.GetConnectionString("DefaultConnection")
    ?? throw new InvalidOperationException("Connection string 'DefaultConnection' not found.");

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(connectionString));
```

---

### Issue 4 — `Microsoft.EntityFrameworkCore.Design` missing from API project

**Error:**
```
Your startup project 'LTI.ATS.Api' doesn't reference Microsoft.EntityFrameworkCore.Design.
```
**Root cause:** The Design package was added only to `LTI.ATS.Infrastructure` during Phase 1. The startup project also needs it at design time for `dotnet ef` to function.  
**Resolution:** Copilot ran:
```bash
dotnet add backend/LTI.ATS.Api package Microsoft.EntityFrameworkCore.Design
```

---

### Issue 5 — PostgreSQL 18 Docker container kept restarting

**Error:** `docker-compose ps` showed `Restarting (1)`. Container logs:
```
Error: in 18+, these Docker images are configured to store database data in a
format which is compatible with "pg_ctlcluster" ...
Counter to that, there appears to be PostgreSQL data in: /var/lib/postgresql/data
```
**Root cause:** PostgreSQL 18 introduced a **breaking change in its official Docker image** — the volume mount point changed from `/var/lib/postgresql/data` to `/var/lib/postgresql`. The old path is now rejected at startup.  
**Resolution:** Copilot identified the breaking change from the container logs, updated `docker-compose.yml`:
```yaml
volumes:
  - lti_pgdata:/var/lib/postgresql   # ✅ PostgreSQL 18+
```
Then recreated the volume:
```bash
docker-compose down -v
docker-compose up -d
```

---

### Issue 6 — Confusing `fail:` log during first `database update`

**Output:**
```
fail: Microsoft.EntityFrameworkCore.Database.Command[20102]
      Failed executing DbCommand ... SELECT "MigrationId" FROM "__EFMigrationsHistory"
...
Done.
```
**Root cause:** EF Core logs the missing `__EFMigrationsHistory` table query at `fail` level even though it immediately recovers, creates the table, and applies the migration. Misleading but harmless.  
**Resolution:** Copilot explained this is expected first-run behaviour. Confirmed with `dotnet ef migrations list` — `InitialCreate` listed as applied. No code change needed.

---

### Issue 7 — `dotnet run` — project path not found

**Error:**
```
The provided file path does not exist: frontend/LTI.ATS.Blazor
```
**Root cause:** Command was run from `Documents\Github\` instead of the repository root.  
**Resolution:** Copilot identified the wrong working directory. Fix:
```bash
cd "C:\Users\<you>\Documents\Github\AI4Devs-applicant-tracking-system-LTI"
dotnet run --project frontend/LTI.ATS.Blazor
```

---

### Issue 8 — `pwsh` not recognised when installing Playwright browsers

**Error:**
```
The term 'pwsh' is not recognized as the name of a cmdlet, function, script file...
```
**Root cause:** PowerShell Core (`pwsh`) is not installed. The system runs Windows PowerShell (`powershell`).  
**Resolution:** Copilot provided the Windows PowerShell equivalent:
```powershell
powershell tests/LTI.ATS.E2E/bin/Debug/net10.0/playwright.ps1 install
```
`README.md` and `development_guide.md` updated to document both variants.

---

### Issue 9 — All 6 E2E tests `ERR_CONNECTION_REFUSED` on port 5002

**Error:**
```
Microsoft.Playwright.PlaywrightException : net::ERR_CONNECTION_REFUSED at http://localhost:5002/
```
**Root cause:** Two compounding issues:
- The Blazor template auto-assigned port `5297` (random), not `5002`
- Playwright does not self-host the app — the frontend must be running externally before `dotnet test` is called

**Resolution:** Copilot fixed `frontend/LTI.ATS.Blazor/Properties/launchSettings.json`:
```json
"applicationUrl": "http://localhost:5002"
```
And clarified in `README.md` that the frontend must run in a separate terminal simultaneously with `dotnet test`.

---

### Issue 10 — Blazor HTTPS redirect warning in console

**Warning:**
```
warn: Microsoft.AspNetCore.HttpsPolicy.HttpsRedirectionMiddleware[3]
      Failed to determine the https port for redirect.
```
**Root cause:** `app.UseHttpsRedirection()` was placed unconditionally in `Program.cs`. In development only HTTP is bound (`localhost:5002`), so ASP.NET Core cannot resolve where to redirect HTTPS traffic.  
**Resolution:** Copilot moved `UseHttpsRedirection()` and `UseHsts()` inside the production-only guard:
```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    app.UseHsts();
    app.UseHttpsRedirection();
}
```

---

## ✅ Final State

| Component | Status | URL |
|---|---|---|
| PostgreSQL 18 | ✅ Running | `localhost:5435` |
| Backend API | ✅ Running | `http://localhost:5000` |
| Blazor Frontend | ✅ Running | `http://localhost:5002` |
| EF Core migration | ✅ Applied | `InitialCreate` |
| Playwright E2E | ✅ 6/6 passing | — |
| `dotnet build` | ✅ 0 errors / 0 warnings | — |

---

## 🔑 Key Takeaways

| Area | Lesson |
|---|---|
| PostgreSQL 18 Docker | Volume mount path changed to `/var/lib/postgresql` — a silent breaking change vs. all previous versions |
| EF Core CLI | `dotnet-ef` is a separate global tool install — not bundled with the SDK; must be installed once per machine |
| EF Design package | Must be referenced by the **startup project** (`LTI.ATS.Api`), not only by the Infrastructure project |
| Blazor ports | Default template assigns a random port — always pin it explicitly in `launchSettings.json` |
| Playwright | Not self-hosted — requires the target app running independently before test execution |
| `.slnx` format | .NET 10 generates `.slnx` by default; `dotnet build` auto-discovers it, but explicit `dotnet build *.sln` fails |
| PowerShell | Windows PowerShell (`powershell`) ≠ PowerShell Core (`pwsh`) — Playwright scripts use `pwsh` by default, must substitute |
| EF first-run `fail:` log | Expected behaviour — not a real error; always check for `Done.` at the end |
