# Protorke: technical detail

This document expands on the [README](README.en.md) for readers who want to see what was built and
how. It describes the system without including its code, which is private.

[Versión en español](ARQUITECTURA.md)

Contents:

1. [Stack](#1-stack)
2. [Architecture](#2-architecture)
3. [Design patterns](#3-design-patterns)
4. [Azure](#4-azure)
5. [Automation](#5-automation)
6. [Security](#6-security)
7. [How the AI agents worked](#7-how-the-ai-agents-worked)
8. [What it does not have](#8-what-it-does-not-have)

## 1. Stack

Versions pinned in the repository as of 2027-01-01.

| Area | Technology | Version |
|---|---|---|
| Platform | .NET SDK | 10.0.113 |
| Web | ASP.NET Core with Razor Pages | .NET 10 |
| Identity | ASP.NET Core Identity on EF Core | 10.0.16 |
| Data | Entity Framework Core for SQL Server | 10.0.16 |
| Data | Microsoft.Data.SqlClient | 7.1.2 |
| Client | htmx | 2.0.11 |
| Client | Tabulator (grids) | 6.6.1 |
| Client | Apache ECharts (charts) | 6.1.0 |
| Client | SweetAlert2 (dialogs) | 11.26.25 |
| Client | qrcode-generator (second-factor enrollment) | 2.0.4 |
| Excel reading | Open XML SDK | 3.1.1 |
| Excel writing | ClosedXML | 0.105.1 |
| PDF reading | PdfPig | 0.1.16 |
| PDF writing | QuestPDF | 2026.9.1 |
| Azure | Azure.Identity | 1.18.0 |
| Azure | Azure.Storage.Blobs | 12.29.2 |
| Tests | xUnit v3 | 3.2.2 |
| Tests | Playwright for .NET | 1.63.0 |
| Tools | dotnet-ef | 10.0.14 |
| Tools | gitleaks (secret scanning) | 8.30.1 |

CFDI invoices (Mexico's electronic invoices, in XML) are read with .NET's own XML reader, without a
third-party library, and with document type definitions and external entities prohibited.

Build and dependency rules:

- Compiler warnings are treated as errors, and nullable reference types are on.
- The .NET analyzers run on every build, at their recommended level.
- NuGet packages have an exact version and a declared source.
- Browser libraries live in the repository, with their SHA-256 digest in a manifest that a test
  checks. Pages load nothing from an external network.

## 2. Architecture

It is a modular monolith: a single deployment, with accounting at its core. That core follows Clean
Architecture: the domain knows nothing about the database or the web.

### Product projects

| Project | What it does |
|---|---|
| Shared | Common types: result, tax ID, company, branch and tenant |
| Accounting domain | Journal entries, periods, banks and their rules |
| Accounting application | Use cases and the interfaces they need |
| Accounting infrastructure | EF Core, migrations, attachment storage and Excel reading |
| Identity | Users, roles, second factor and permission policies |
| Audit | Event vault, and removal of sensitive data from logs |
| Reports | Generic report engine that knows no report in particular |
| Tax | Reading of CFDI invoices and tax documents in PDF |
| Isolated reader | Separate program that opens PDFs outside the web process |
| Web | Pages, JSON endpoints and the wiring of every part |

There are also 4 test projects: architecture, unit, integration and screen.

### Dependencies

```mermaid
flowchart TD
    W[Web] --> AP[Accounting application]
    W --> IN[Accounting infrastructure]
    W --> ID[Identity]
    W --> LA[Isolated reader]
    IN --> AP
    IN --> DO[Accounting domain]
    AP --> DO
    AP --> AU[Audit]
    AP --> FI[Tax]
    ID --> AU
    LA --> FI
    AU --> RE[Reports]
    DO --> CO[Shared]
    FI --> CO
    RE --> CO
```

The diagram leaves out arrows that do not change the picture: almost every project uses Shared, and
Web, Application and Identity also use Reports.

### How the rules are enforced

The architecture rules do not depend on someone remembering them. A test project checks them
against the assemblies, the project files, the EF Core model and the text of the code. In the last
run, 1,035 of 1,036 of those tests passed; 1 was skipped. Some examples:

- Each project can only depend on the ones its row in a matrix allows.
- Shared, Domain, Reports, Tax and Isolated reader cannot use EF Core or ASP.NET Core.
- Every accounting entity belongs to a tenant, and every unique index includes it.
- Code cannot ask the system for the time directly.
- Views carry no inline scripts or styles.
- The Bicep compiles without warnings and does not open the database to all of Azure.

### Path of an operation

1. The page receives the form and turns it into a command. It holds no accounting rules.
2. The use case validates, loads the entities and applies the rule in the domain.
3. If the change is audited, a decorator records the intent in the vault. Editing a draft is not.
4. If the vault accepts it, the accounting change is saved. If not, nothing is saved.
5. If the save then fails, a second event says so.

The two records live in different databases and do not share a transaction. A crash right between
steps 3 and 4 leaves an intent event with no outcome; in that case, the accounting ledger rules.

## 3. Design patterns

Only patterns that are in the code are listed.

### Structure

- **Use cases with commands and queries.** Each write is a command with its own use case; reports
  and grids use separate queries. Pages and JSON endpoints share the same use cases.
- **Ports and adapters.** The application defines interfaces and the infrastructure fulfills them.
  Attachment storage, for example, is a folder in development and Azure Blob Storage elsewhere.
- **Repository and unit of work.** Each operation saves only once, so an accounting change goes in
  whole or not at all.
- **Decorator.** Auditing wraps the write use cases instead of being repeated in each one.
- **Explicit result.** A rejected rule comes back as a result with its messages. Exceptions are
  left for unexpected failures.

### Data

- **Tenant isolation in three layers.** EF Core filters each read, a check reviews each save, and
  SQL Server applies row-level security. The tenant is set when the connection opens and cannot be
  changed during the session.
- **Optimistic concurrency.** A row version detects that someone else changed the record. The
  second user gets a notice and reloads, instead of overwriting.
- **Named locks.** SQL Server serializes operations that must not overlap, such as chaining events
  in the vault.
- **Idempotency.**
  - The fiscal ID of each CFDI is unique per tenant, so an invoice does not go in twice.
  - A key per operation avoids a duplicate bank transaction if the request is sent again.
  - In the Excel load, the file's digest warns if it was already uploaded, and the digest of each
    row prevents applying it twice.
- **Snapshot reads.** A report that needs several queries runs them against the same picture of the
  data, so its totals agree.
- **Validity dates in catalogs.** A catalog item is retired with a date, without erasing its
  history.

### Accounting and audit

- **Reversing entry instead of deletion.** A posted journal entry is cancelled with another one that
  reverses it. It can also go back to draft, but only while the period is open and with the same
  number.
- **Invariant in the domain.** An entry can only be posted if its debits equal its credits. A draft
  can be saved out of balance, and it shows the difference.
- **Append-only log.** Each event stores a SHA-256 hash calculated with the previous event's hash.
  A verifier walks the chain and points to where it breaks. The hash carries no secret: it detects
  an isolated deletion or change, not a full rewrite of the chain.
- **Injected clock.** Time comes in as a dependency and is stored in UTC. Tests can set the date of
  a period close without touching the machine.

### Reports and files

- **A single report engine.** Each report declares its columns, filters, permission and totals. The
  grid, the Excel file and the PDF come from that same definition.
- **Export strategy.** Excel and PDF are two implementations of one interface. If the report
  exceeds the row limit, it is rejected before the file is started.
- **Isolated process for reading PDFs.** It keeps a damaged or malicious file from taking down the
  web application. The child program receives no secrets, has at most 15 seconds, and only 2 run at
  a time.
- **Streaming Excel reads.** The load file is read in parts, without opening the whole workbook, to
  limit memory use.

## 4. Azure

There was a test environment in Azure. It was shut down on 2027-01-01, when the project was
suspended. The production infrastructure was written in Bicep and left switched off by a
parameter.

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| A[App Service]
    A -->|managed identity| S[(Azure SQL: operations)]
    A -->|managed identity| V[(Azure SQL: audit)]
    A -->|managed identity| B[Blob Storage]
    A -->|managed identity| K[Key Vault]
    A -->|logs| L[Log Analytics]
```

### Services in the test environment

| Service | Tier | Use |
|---|---|---|
| App Service | B1, Linux | The web application, without its own container |
| Azure SQL Database | 2 S0 databases | One for operations and one for auditing |
| Key Vault | Role-based permissions | The key that encrypts the session keys |
| Blob Storage | Local redundancy | Attachments and encrypted session keys |
| Log Analytics | 30 days | Application logs, with a daily cap |
| Application Insights | Created, unused | The application never sent it telemetry |
| Budget | Monthly | Alerts at 80% and 100% spent, and at 100% forecast |

### Identity and secrets

- The application reaches SQL, Blob Storage and Key Vault with a managed identity. Connection
  strings carry no password.
- The SQL server only accepts Microsoft Entra accounts. SQL usernames and passwords are turned off.
- The screen that reads the vault uses a second identity, which can only read.
- Blob Storage accepts neither account keys nor public access.
- Permissions are granted per container and per key, not on the whole account.
- The SQL firewall only admits the application's outbound addresses and the administrator's. Those
  addresses are shared with other Azure customers: they narrow access, they do not isolate it.

### Operation

- **Health.** One route says whether the process is alive, and another whether both databases open.
  Azure watches the first: if the database goes down, it does not restart the application in a loop.
- **Logs.** Outside development, each line is written as JSON, with UTC time and an identifier that
  links it to the response and to the audit event.
- **Retention.** The databases can be restored to any point in the last 35 days. Deleted files are
  kept for 35 days.

### Infrastructure as code

Everything is in Bicep: one main file and 6 modules. Before anything is created or changed, Azure's
preview (*what-if*) is run, and the project owner authorizes based on that output. Automated tests
check the Bicep; for example, that no connection string carries a password and that production stays
switched off.

### Release process

1. The migration bundles and the application package are generated from one commit.
2. A deployment identity applies the migrations. The application never migrates at startup, and its
   database user cannot change the schema.
3. A script publishes the package. It then checks the deployment, the new container, the size of
   the main file and the health route.
4. Rolling back means publishing the previous package. If there were migrations, production would
   also need a database restore; in the test environment, reseeding was enough.

The release process was used in the test environment. The rollback was written down, but **there is
no record of it being tested**.

### What was only written

| Item | Status |
|---|---|
| Production environment, with its own plan | In Bicep; never deployed |
| Monthly backups kept for 12 months | In Bicep, production only |
| Locks against deleting the databases | In Bicep, production only |
| Alerts: 1 for health and 3 for logs | In Bicep, production only |
| Antivirus on file upload | In Bicep, production only |
| Azure SQL's own auditing | In Bicep, switched off |
| Key Vault network rules | In Bicep, switched off |
| Telemetry to Application Insights | Specified, no code |
| Private network between services | Does not exist; ruled out because of cost |

The deployment and observability spec was not finished. Some of its parts were implemented:
attachments in Blob Storage, session keys encrypted with Key Vault, and JSON logs.

## 5. Automation

There was no continuous integration. Everything below ran on a local machine.

### On each commit

A git hook stops the commit if any of its steps fails:

1. Only records go into the main branch directly; code goes through a branch.
2. gitleaks looks for secrets in what is about to be saved.
3. The whitespace format of the modified C# files is checked.
4. If the coordination tools or the local tools change, their own tests run.

Another hook regenerates the documentation and the Gantt chart after each merge.

### Test gate

Before a package of changes is merged, everything runs in series: a build without warnings,
architecture, unit, integration against SQL Server, screen and format. The smoke tests (short
end-to-end runs) go separately.

- Long test runs are split into chunks. If one is interrupted, only that one is repeated, and at the
  end a check confirms that the chunks add up to the full list.
- Screen tests are not retried. An intermittent test goes to quarantine with a logged follow-up.
- A script fails if a skipped test appears that is not on the allowed list.
- A generator makes up a full accounting year: balances, XML files, bank transactions and 30 errors
  planted on purpose. That year goes through the whole flow, with 150 and with 900 rows per month.

The last full gate took 2 h 03 min: 8,941 of 8,977 tests passed, 36 were skipped and none failed. It
did not include mutation testing or the one test in quarantine.

### Screens

- **Walkthrough with screenshots.** Playwright scripts follow the user's guide on a freshly seeded
  database. The last one completed 113 of 113 steps without errors and left 356 screenshots.
- **PDF manual.** Another script combines the text of the guide with those screenshots, using a map
  that assigns each image to its exercise.
- **Browser probes.** Short scripts check on screen whether a specific defect was fixed. They ran
  locally and in the test environment. Some are inconclusive when the seeded data lacks the case.
- **Video tour.** A tool walks through the application, highlights each step, narrates it with a
  synthetic voice and records the screen.

### Data and releases

- Scripts to drop, recreate and seed the local database. They refuse to run against another server.
- A script that wipes and reseeds the test environment's database. It has a dry-run mode and
  requires typing a confirmation phrase.
- A script that generates the migration bundles and refuses if there are uncommitted changes in git.

### Controls on the AI agents

- A hook reviews each assignment before an agent is launched. It rejects it if, for example, the
  model, the module's open items or the security part is missing.
- Another one blocks merging a code change whose summary lacks the security and data results.
- Two more log the coordinator's promises and remind it of earlier decisions.

## 6. Security

### Access

- **Mandatory second factor** with time-based codes (TOTP). Anyone without it can only reach the
  enrollment screen.
- **Deny by default.** A page with no declared permission requires a session with a second factor.
  The rest use named policies, and a test looks for any that are missing.
- **Passwords** of at least 12 characters. They are checked against a public service of leaked
  passwords, which only receives the first 5 characters of the digest.
- **Lockout** of 15 minutes after 5 failed attempts.

### Rate limiting

When a limit is exceeded, the system answers with code 429 and leaves an event in the audit vault.

| Request | Limit | Counted by |
|---|---|---|
| Submissions on the sign-in pages | 5 per minute | IP address |
| User administration | 10 per minute | IP address |
| Without a session | 300 per minute | IP address |
| Reads | 300 per minute | User |
| Writes | 60 per minute | User |
| Attachments | 20 per minute | User |
| Excel exports | 40 every 10 minutes | User |

The counters live in each instance's memory. With several instances, the effective limit grows.

### Browser

- The content security policy only allows resources from the site itself, without inline scripts or
  styles, and forbids showing the application inside another page.
- Every form carries protection against forged submissions. Cookies are marked as secure and are
  not accessible to scripts.

### Data and secrets

- The keys that protect the session are stored outside the process and encrypted with Key Vault.
- Uploaded files are checked by their content, not by the type the browser declares. They are
  stored outside the public folder.
- Technical logs go through a filter that removes sensitive data.
- The published build includes neither the seeders nor the OpenAPI document.

### ASVS 5.0 audit

All 17 chapters were audited, levels 1 and 2, against the official OWASP file. The project's own AI
agents did it: it is not an external certification.

| Result | Requirements |
|---|---|
| Met | 144 of 186 applicable |
| Not met | 17 of 186 applicable |
| Not verified | 25 of 186 applicable |
| Not applicable | 67 of 253 reviewed |

The 17 that are not met break down as follows: cryptography 4, data protection 4, authentication 2,
configuration 2, logging 2, validation 1, files 1 and session 1.

Also, from 2026-10-31 each new spec had to carry a design review based on *Designing
Data-Intensive Applications*, with seven dimensions. 22 reviews are on file.

## 7. How the AI agents worked

The agents wrote the code and the tests. Aarón set the rules, approved the specs and decided what
the agents could not decide.

| Role | What it does | Model |
|---|---|---|
| Coordinator | Hands out assignments, answers questions, runs the gate and merges | Claude Fable |
| Author | Writes specs, code and tests on its own branch | Claude Opus |
| Auditor | Reviews security, data and the close of each stage | Claude Opus |
| Reader | Reads another agent's change and looks for defects | Claude Sonnet |

Working rules:

- **Approved spec before code.** It applies to changes of more than 3 files, migrations or
  contracts. Only Aarón approves it. Small changes use a short form.
- **Bounded assignment.** Each one says which files the agent touches, what is forbidden and what it
  must report.
- **Test alongside the change.** In the last round, the high and medium defects that readers found
  in the final fixes and in the package were corrected with a test that was first seen to fail.
- **Independent reading.** Whoever reads a change is not whoever wrote it. In that same round, the
  readers found 1 high defect and 6 medium ones before the gate.
- **Decision log.** Each decision is recorded with its date and author. Those an agent made are
  marked for Aarón to review.
- **Mistakes in the open.** The log also keeps the coordinator's errors. One of them, in the last
  round, was ordering a wrong change in the DIOT (the report of transactions with suppliers); a
  reader caught it and it was undone.

These rules did not eliminate errors. At the close there were no known open high-level defects;
medium and low ones did remain.

## 8. What it does not have

So that nobody assumes otherwise:

- There is no continuous integration or continuous deployment.
- There are no microservices, message queue or data cache. The *outbox* pattern was left out until
  a case called for it.
- There is no mutation testing in the gate.
- There were no real users: the accountant did not get to validate it.
