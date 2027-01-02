# Protorke

A custom web accounting ERP for a Mexican trading company. Its main user is an accountant, and the
first module covers bookkeeping and financial statements.

[Versión en español](README.md)

> This repository is a showcase: it describes the project and does not include the code, which is
> private. The screenshots come from a local installation with sample data. The interface is in
> Spanish only. Some internal labels were hidden in the screenshots.

**Video:** [a 1 minute 46 second tour](https://aaronfloresdotnet.github.io/protorke-vitrina/), in
Spanish with Spanish subtitles. It is a slideshow of the screenshots below, not a live recording.
The voice is synthetic and there is no music. The
[file](video/protorke-demo.mp4) (7 MB) and its [script](guion-de-video.md) are here too.

## The problem

The books started from an Excel master sheet and from electronic invoices (CFDI, Mexico's XML
format) that had to be matched against the banks and the monthly taxes. Protorke brings that work
into one system: every invoice, payment and bank movement ends up in a balanced journal entry, and
the reports are built from those entries.

## What it does

- **Journal entries:** data entry, drafts, attachments and cancellation by reversing entry. A
  posted entry is never deleted or edited in place.
- **CFDI invoices:** batch XML import, duplicate detection and a proposed draft entry.
- **Accruals and payments:** bills to pay, due dates, partial payments and tax withholdings.
- **Banks:** movements, monthly reconciliation and bank position.
- **Periods:** opening balances, recurring entries, month-end close and year-end close.
- **Financial statements:** trial balance, ledgers, balance sheet, income statement, cash flow,
  sources and uses of funds, and consolidation across companies.
- **Taxes:** cash-basis VAT compared three ways (books, XML and the tax authority, SAT),
  withholdings, monthly taxes and the DIOT file (Mexico's report of supplier transactions).
- **Initial load:** reads the Excel file, reviews it row by row and applies it month by month.
- **Administration:** users, roles and an audit vault.

Reports can be exported to Excel and PDF.

## How it is built

It is a modular monolith with Clean Architecture: a single deployment, separate modules, and
dependencies between layers that an automated test enforces.

```mermaid
flowchart TD
    N[Browser: HTMX and Tabulator] --> W[Web: Razor Pages]
    W --> A[Application: use cases]
    W --> I[Infrastructure: EF Core]
    W --> S[Identity, Audit and Reports]
    I --> A
    A --> D[Accounting domain]
    A --> F[Tax: CFDI reader]
    I --> B[(SQL Server with row-level security)]
```

- **Stack:** .NET 10, Razor Pages, HTMX, Tabulator, EF Core 10 and SQL Server. Tests use xUnit and
  Playwright.
- **Tenant isolation:** applied in three places: EF Core filters, a check on save, and SQL Server
  row-level security.
- **Security:** mandatory second factor for every user, per-operation permissions, a content
  security policy without inline scripts, and PDF reading in an isolated process.
- **Audit:** the vault is append-only, and each event is chained to the previous one with a hash.
- **Azure:** App Service, Azure SQL, Key Vault and Blob Storage, described in Bicep and connected
  through managed identity, without passwords. Only the test environment ever existed.
- **Automation:** secret scanning on every commit, a test gate, a screen walkthrough with
  screenshots, and a PDF manual. All of it ran on a local machine.

Technical detail: [stack, design patterns, Azure, automation and security](ARQUITECTURA.en.md).

## How the work was done

1. **Specs before code.** Each piece started with a written specification. Only Aarón could
   approve it.
2. **Coordinated AI agents.** A coordinating agent handed out narrow assignments; others wrote
   code, read the changes and walked through the screens.
3. **Tests in three layers.** Logic and architecture, integration against SQL Server, and screens
   in a real browser. Every change had to come with its test.
4. **Security and data reviews.** An internal audit against OWASP ASVS 5.0, levels 1 and 2, and
   design reviews based on *Designing Data-Intensive Applications* (DDIA).
5. **Decision log.** Each decision was written down with its date and author.

The tests ran on a local machine; there was no continuous integration in the cloud.

## Figures

Measured on 2027-01-01 on the main branch of the private repository.

| What | Figure |
|---|---|
| Working period | 2026-10-27 to 2027-01-01 |
| Commits on the main branch | 7,196 |
| Projects in the solution | 14 (10 product and 4 test) |
| Product C#, excluding migrations | 493 files, 102,667 lines |
| Migration C#, almost all generated | 191 files, 207,591 lines |
| Test C# | 1,486 files, 248,608 lines |
| Database migrations | 94 |
| Razor pages with their own route | 55 |
| Specs implemented | 20 of 21 |
| DDIA design reviews | 22 |

Last full test run, on 2027-01-01. None failed; 36 of 8,977 were skipped.

| Group | Passing |
|---|---|
| Architecture | 1,035 of 1,036 |
| Unit | 3,167 of 3,171 |
| Integration | 4,051 of 4,082 |
| Screen | 584 of 584 |
| Smoke (short end-to-end runs) | 104 of 104 |
| **Total** | **8,941 of 8,977** |

That run does not include mutation tests or one quarantined test, which is not run. It was done on
a local machine, not in the Azure test environment.

Internal ASVS 5.0 audit: of 253 requirements reviewed, 186 apply to the system. Of those 186, 144
are met, 17 are not met and 25 were left unverified. This is not an external certification.

## Screenshots

**Sign-in.** Email and password, the first step to get in.

![Sign-in](pantallas/01-inicio-de-sesion.jpg)

**Second factor.** A time-based code, mandatory for every user.

![Second factor](pantallas/02-segundo-factor.jpg)

**Dashboard.** What is pending this month: drafts, due dates, reconciliation and balance check.

![Dashboard](pantallas/03-tablero.jpg)

**Payment entry.** Professional fees with income tax and VAT withheld, and the DIOT breakdown.

![Payment entry with withholdings](pantallas/04-poliza-de-pago-con-retenciones.jpg)

**XML import.** The result of a batch, with the proposed draft entry.

![Invoice XML import](pantallas/05-importar-facturas-xml.jpg)

**Accruals.** Bills to pay, with their balance and due date.

![Bills to pay](pantallas/06-provisiones-por-pagar.jpg)

**Bank reconciliation.** System items against bank items, with a zero difference.

![Bank reconciliation](pantallas/07-conciliacion-bancaria.jpg)

**Month-end close.** Warnings about what is missing, and the balance check before closing.

![Month-end close](pantallas/08-cierre-de-periodo.jpg)

**Trial balance.** Balances and movements by account.

![Trial balance](pantallas/09-balanza-de-comprobacion.jpg)

**Balance sheet.** Assets, liabilities and equity.

![Balance sheet](pantallas/10-balance-general.jpg)

**Income statement.** Revenue, costs and expenses, with a chart.

![Income statement](pantallas/11-estado-de-resultados.jpg)

**Cash flow.** Money in and out of banks and cash boxes.

![Cash flow](pantallas/12-flujo-de-efectivo.jpg)

**Three-way VAT.** Compares books, XML and SAT; the SAT column has not been filled in here.

![Three-way VAT](pantallas/13-iva-tres-vias.jpg)

**Monthly taxes.** VAT, withholdings and provisional income tax, month by month.

![Monthly taxes](pantallas/14-impuestos-del-mes.jpg)

**Excel load.** Each row is classified and explained before the month is applied.

![Excel load](pantallas/15-carga-desde-excel.jpg)

**Audit vault.** Who did what and when; nobody edits or deletes what is recorded.

![Audit vault](pantallas/16-boveda-de-auditoria.jpg)

## Status

The project is suspended. The MVP was finished in a test environment on Azure, with seeded data.
That environment was shut down on 2027-01-01, when the project was suspended. The accountant did
not get to validate it.

The one spec of 21 not implemented covers deployment and observability. At the end there were no
open high-level defects; some medium- and low-level items remained open.

## What Aarón did

Aarón directed the project: set the scope and the working rules, decided the architecture, approved
the specs, settled business questions and reviewed the results. AI agents wrote the code and the
tests under those rules.
