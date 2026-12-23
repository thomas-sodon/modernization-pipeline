# Viability plan: AI-assisted modernization of small-business legacy software (US, Django)

_Trimmed on 2026-12-23 for this public repository. This is the plan the pipeline was built from in October 2026, cut down to why the pipeline exists and what it offers: the thesis, the evidence, the standard target, the delivery pipeline, the trust measures, the offer and the public demo. The customer and channel plan (§5), the validation timeline and gates (§8), the financial model (§9), the risk table (§10) and the original build steps ("Next steps" and "Verification") were internal and are not published, and internal planning details were removed from the kept sections too. Section numbers are unchanged, so references from [proposal.md](proposal.md) and `pipeline.json` still point to the right place; a few of them cite the removed sections. What was actually built differs from this plan in places: [proposal.md](proposal.md) records the decisions._

## Context
The plan was written for an experienced developer who knows **Django** best, building this as a long-term bet and selling in the **US**. From five researched ideas, this one was chosen:

> Fixed-price migration of small and mid-size businesses' MS Access databases, Excel VBA workbooks and VB6 apps to modern web apps. It starts as a service and becomes a tool later.

The open questions were:
- What exactly are we migrating into? (§3)
- Where do customers come from? (§5, not published)
- Why would a stranger be trusted with a business-critical system? (§6)

## 1. Thesis
Thousands of US small businesses run core operations on Access, VBA or VB6 apps that nobody understands anymore. Their options today:
- **Manual consultancies:** about $15–50k and 3–4 months.
- **Enterprise tools:** GAPVelocity outputs .NET only, priced per line of code.
- **Microsoft's Dataverse path:** moves the data; the logic has to be rewritten.

**The offer:** recover the business rules first, then deliver a standard Django web app that is *proven* to behave the same. Proof comes from characterization tests: tests built from the client's real data that record what the old app currently does. Fixed price, about half what consultancies charge, delivered in weeks, and the client owns all the code.

## 2. Evidence (research, Oct 2026)

**Demand**
- Third-party trackers count 30k–109k companies using Access; the counts are inconsistent.
- VBA and VB6 use is under-counted because it is internal.

**Triggers**
- Office LTSC 2021, including Access, reached end of support on 13 Oct 2026.
- Office blocks macros in files from the internet by default.
- VB6's development environment is unsupported on Windows 11.
- Access developers are retiring.

**Gap**
- GitHub Copilot app modernization doesn't cover VB6, VBA or Access.
- Devin/Cognition and Google target mainframes and COBOL.
- AWS Transform custom targets enterprise pipelines.
- GAPVelocity is .NET-only and aimed at enterprises.
- No AI startup focused on Access or VBA was found.

**Weak spots**
- Market-size data is vague.
- Hidden business logic makes fixed price risky.
- Clients could do it themselves with AI coding agents.

## 3. What we migrate into (the standard target)
**Stage 1: move the data off the Access file** (1–2 weeks)
- **What it is:** move tables to **Postgres**, or to **SQL Server/Azure SQL** for clients already on Microsoft 365. The Access screens keep working through ODBC links, so users see no change.
- **Tools:** Microsoft's free SSMA for Access handles SQL Server; for Postgres, use psqlODBC plus scripted schema and data migration.
- **What it fixes right away:** the 2GB limit, corruption, slowness with several users, and no backups.
- **Why offer it:** a low-risk first step that builds trust.

**Stage 2: replace the screens with a web app**
- **Framework:** Django 5.x LTS with HTMX for interactive forms. Use Django admin for internal maintenance screens and custom views for the main workflows.
- **Database:** Postgres by default. Use **mssql-django** (Microsoft-maintained) when the client's database is SQL Server.
- **Reports:** Access reports become HTML/PDF via WeasyPrint plus Excel exports via openpyxl, because users still want "the Excel".
- **Background jobs:** cron or Celery-lite (django-q2) for macros and scheduled VBA.
- **Excel VBA workbooks:** a small Django app on the same stack, or a scheduled Python job if no screen is needed.
- **Hosting:**
  - Clients on Microsoft: the client's own Azure App Service.
  - Otherwise: a managed host such as Render, Fly or DigitalOcean, run on the care plan.
  - Code is always in the client's own GitHub org.
- **Default build:** the same project template for every client: auth with Microsoft 365 single sign-on via django-allauth or MSAL, audit log, backups, CI and docs. Reuse is how margins grow.
- **Offered on request only** (not the default): Power Apps, Retool-style builders, .NET.

## 4. Delivery pipeline (becomes the product)
1. **Extractor:** dumps an `.accdb`/`.mdb` file's schema, queries, forms, reports, macros and VBA to text, using mdbtools or Jackcess, plus the VBA source exported from Access itself. For `.xlsm` workbooks, use oletools/olevba.
2. **Rule recovery:** an LLM pass turns VBA, form events and queries into a readable business-rules spec that the client signs off.
3. **Characterization tests:** run queries and reports against a snapshot of the data and save the outputs as golden tests that the Django app must pass under pytest.
4. **Generation:** an agent writes models, migrations, views, forms and reports into the standard template. A human reviews every change.
5. **Equivalence report and handover:** test pass rate, known differences, documentation and a runbook. This is what the client is paying for.

**Data rule:** only code and schema go to model APIs. Client data stays on the client's systems or in an encrypted local copy, and is anonymised for any AI step. Confirm Anthropic's commercial and zero-retention terms first.

## 6. Trust: built into the offer
- **Small first step:** a free health-check report, then a paid assessment that is credited toward the migration. They see that you understand their app before committing.
- **The old app keeps running in parallel** until they sign off. There is no big-bang switch.
- **Payment tied to proof:** payments follow the stages, and the last one is due when the equivalence tests pass and the client accepts the app. Any mismatch with the agreed spec is fixed at no cost.
- **No dependence on you:** standard Django, code in their own GitHub, documentation and a runbook. Any Django developer can take over. Say this explicitly; it answers "what if you disappear".
- **Visible proof:**
  - Public before-and-after migrations of Microsoft's Northwind and 1–2 community sample databases, each with a sample equivalence report.
  - Case studies and reviews from past clients.
- **Clear terms:** a master services agreement (MSA), statement of work (SOW) and data processing agreement (DPA), and a one-page data policy.
- **Pitch the outcome, not the AI:** "Your system, modernized, proven identical, for about half the usual price, and you own it." AI is how you deliver that, not what you sell.

## 7. Offer
| Tier | Scope |
|---|---|
| Health check | Automated scan and a 1-page report |
| Assessment (credited toward the migration) | Inventory, keep/drop list, rules spec, fixed quote |
| Stage 1: data off the Access file | Move tables to Postgres or SQL Server, re-link the Access screens, backups |
| Stage 2: small web app | 1 app, up to ~20 forms and reports |
| Stage 2: standard web app | Several modules, integrations |
| Care plan | Hosting, fixes, small changes |

Prices and target hours per tier are example defaults in `pipeline.json` `pricing_tiers` and `pricing`; whoever runs the pipeline sets their own.

## 11. Public demo: proof of the delivery pipeline
**Demo inputs (chosen from research)**
- **Access: Microsoft Northwind 2.0 Developer Edition** (Apr 2023, v2.2).
  - **Size:** 28 tables, 65 queries, 40 forms, 15 reports, 18 VBA modules and about 5,800 lines of VBA, plus 75 data-macro files.
  - **Workflows:** order → invoice → shipping, inventory, purchase orders, login.
  - **Why it works as a demo:** buyers recognise it, and it is realistic enough to show off the pipeline.
  - **Download:** `https://binaries.templates.cdn.office.net/support/templates/en-us/tf22238896_win32.accdt` (12.9 MB).
  - **Key finding:** an `.accdt` file is a zip of plain text (table schemas as XSD, data as XML, forms, reports, queries and modules as Access SaveAsText files, data macros as `.axl`). That means the **whole app can be parsed on Linux** with no Access install.
  - **License:** Microsoft's copyright, offered under Microsoft's terms, not an open-source licence. **Never commit or redistribute the `.accdt`, its data or verbatim VBA.** A script downloads it locally, and only the Django output and analysis are published. Get a quick legal check before marketing it.
- **Excel: `MaxineXiong/InvoiceGenerator`** (MIT).
  - Contents: an `.xlsm` workbook with userforms, modules, PDF/Excel invoices, Outlook drafts and a dashboard.
  - Its VBA is already exported in the repo. Extract it with oletools/olevba.
- **Fallbacks with clean licenses:**
  - `cod-e-ash/SalesInvoice` (Apache-2.0): has both an `.accdb` and an `.xlsm`.
  - Classic Northwind schema and data from `microsoft/sql-server-samples` (MIT).

**Extraction from real client `.accdb` files (beyond the demo)**
- **Linux:** mdbtools or Jackcess cover tables, data and query SQL; `jetdb` may also read VBA (unverified).
- **Windows + Access:** forms, reports and VBA need msaccess-vcs-addin. Budget for a Windows VM build box.

**Demo deliverables** (the original list; what was built differs: the toolkit, harness and stage driver are in this repository, and the Northwind app is in the public demo repository [access-excel-to-django](https://github.com/thomas-sodon/access-excel-to-django); see [proposal.md](proposal.md) §2.3)
1. `extractor/`: Python CLI. Unzips `.accdt`, parses tables, queries, forms, reports and modules into a JSON inventory, and produces a complexity report. The same code powers the free health-check scanner later.
2. `analysis/`: generated business-rules spec (Markdown) for Northwind's order, inventory and PO workflows.
3. `tests/golden/`: characterization tests (recordings of what the old app does).
   - Northwind's saved queries are run against its sample data in SQLite or Postgres. The SQL is translated from Access dialect, and the outputs are recorded as golden fixtures.
   - VBA rules (e.g. order status transitions, inventory checks) are encoded as expected-behavior tests taken from the spec.
4. `northwind_django/`: the standard Django 5.x LTS project template.
   - Stack: Postgres, HTMX, Django admin, WeasyPrint PDF reports, openpyxl exports, login.
   - It implements Orders, Inventory, Purchase Orders and the key reports.
   - pytest runs the golden tests against it.
5. `docs/equivalence-report.md`: pass rate, known differences, before/after screenshots.
6. `docs/software-modernization-viability.md`: this plan.
7. Phase 2: the same flow for the InvoiceGenerator workbook.

## 12. Verify before committing
- Check Anthropic API retention and zero-retention terms.
- Check how mdbtools/Jackcess handle forms and reports. The VBA source and form/report definitions may need export via Access's automation interface on a Windows VM: plan for a Windows build box.
