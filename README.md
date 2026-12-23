# modernization-pipeline

Tools, templates and a stage driver that rebuild a Microsoft Access application as a Django web app on PostgreSQL and SQL Server, and then check the new app against the original. The work runs as Claude Code workflows: each of seven stages (S0 to S6) is one run of [`.claude/workflows/run-stage.js`](.claude/workflows/run-stage.js), driven by [`pipeline.json`](pipeline.json), and ends at a gate where a person reviews the pull requests and approves the stage before anything is merged. An equivalence harness compares the new app's query outputs with reference outputs recorded by running the original's queries in UCanAccess. Excel VBA workbooks are planned as a second source, but that path has not run.

## Status and remaining work

_As of 2026-12-23._

**In short:** the pipeline has run end to end once, on one Microsoft sample database (Northwind, 611 rows of data), not on a client project. The Excel VBA path has not run, client (delivery) mode has never run, and the pipeline needs Linux and Claude Code. The table under "Remaining work" lists what is not done.

**Done and proven**

- **One demo engagement ran end to end.** `northwind-demo` is Microsoft's Northwind 2.0 Developer Edition, an Access template with 28 tables, 65 saved queries, 40 forms, 15 reports and 6,886 non-blank lines of VBA. It went through all seven stages, S0 to S6, on 2026-10-16 and 2026-10-17, in 16 stage runs (several stages needed a second or later attempt) and 3 operator workflows outside the driver (two fixes and a PR text review). Every gate is approved in [gates.json](engagements/northwind-demo/gates.json). Every stage run, retry and operator fix is in [log.md](engagements/northwind-demo/log.md), with the run records in [runs/](engagements/northwind-demo/runs/).
- **Bootstrap mode.** The demo ran in bootstrap mode: the agents built the toolkit as the stages ran. The finished toolkit has not been run on a second app yet.
- **The result** is in [access-excel-to-django](https://github.com/thomas-sodon/access-excel-to-django): a Django app with four areas kept (orders, inventory, purchasing, reports), 122 kept business rules, on PostgreSQL and SQL Server. From its [equivalence report](https://github.com/thomas-sodon/access-excel-to-django/blob/main/northwind/docs/equivalence-report.md):
  - 54 kept saved queries were compared with reference outputs on the original data and on 3 synthetic datasets, each on PostgreSQL and SQL Server: 428 of 428 checks passed, 214 per database. (2 queries had no rows on one synthetic dataset, so that dataset has 52 checks per database.) The gate is 0.90 in every dataset and database cell; the lowest cell is 1.0.
  - Rule tests passed 157 of 157 on each database. End-to-end browser tests passed 5 of 5, on PostgreSQL only.
- **Stage 1.** S3 loaded the Northwind tables into PostgreSQL and SQL Server, with row counts and per-table digests that match the source ([Stage 1 report](https://github.com/thomas-sodon/access-excel-to-django/blob/main/northwind/docs/stage1-report.md)).
- **CI** passes on `main`: the toolkit tests, ruff, the file guard and the driver tests.

**What the demo does not show**

- The reference outputs were recorded by UCanAccess 5.1.8, an open-source engine that reads Access files, not by Microsoft Access. 7 of the 54 queries use date, formatting or app functions that UCanAccess may evaluate differently, and they were never confirmed on Access.
- No Windows machine with Access was used, so the Stage 1 relink of the Access front end to the new database was not rehearsed. The demo app was not deployed to a host.
- There was no real client: the operator answered the open questions and approved every gate, and the quote was simulated.
- It is one Microsoft sample, not a client project.
- Excel: the `.xlsm` parser exists with tests on hand-written fixtures, but the Excel reference engine is not built and the Excel demo (`invoicegen-demo`) has not started.
- Client start: a client's stages run only on a pinned release that holds the S6 gate of the demo for the client's source kind (`kind_demos` in `pipeline.json`, [docs/runbook.md](docs/runbook.md) section 1.12). `northwind-demo` passed S6 on 2026-10-17, so that gate is open for an Access client; an Excel client waits for `invoicegen-demo`. No client engagement has run.

**Remaining work**, most important first. Size: S is under a day, M a few days, L a week or more. Owner: **pipeline** means a code or doc change in this repository; **operator** means it needs the person who runs the pipeline (a machine, an account, a decision or a client).

| # | Remaining | Why it matters | Size | Owner |
|---|---|---|---|---|
| 1 | **Excel VBA path.** Build the Excel reference engine (formula recompute and self-check), the workbook wireframes and the PDF, xlsx and e-mail document renderers. Then run `invoicegen-demo` through S6 ([engagement.json](engagements/invoicegen-demo/engagement.json); [toolkit/commands/reference.py](toolkit/commands/reference.py) still answers "not built yet" for xlsm). | Excel is half the stated scope, and an Excel client can't start until `invoicegen-demo` has passed S6. The `.xlsm` parser has only read hand-written fixtures, and the harness has never compared a formula output or a document. | L | pipeline; operator at each gate |
| 2 | **Run on Windows with Microsoft Access.** Confirm the 7 query outputs flagged `needs_access_confirmation`, and add a way to record that run ([toolkit/report.py](toolkit/report.py)). Rehearse the Stage 1 relink of the Access front end. Check that current Access can still save an app as an `.accdt` template. Read a real msaccess-vcs-addin export ([toolkit/sources/vcs_export.py](toolkit/sources/vcs_export.py)). | Every Access-fidelity result rests on UCanAccess. The vcs-export reader is the only way to get forms and VBA out of an `.accdb`, and it has only read [hand-written fixtures](toolkit/tests/fixtures/parse/vcs/). | M-L | operator (a Windows machine with Access); pipeline (recording the run) |
| 3 | **Real client files.** A bare `.accdb` or `.mdb` gives tables and queries only ([toolkit/sources/accdb.py](toolkit/sources/accdb.py)), and the reader has only read small files built by the tests. Password-protected or encrypted files and databases with more than one data back end are not supported (custom work). `.accde` and `.mde` files are refused. | Most client databases are plain or split `.accdb` files, often with a password. None has been run. | M | pipeline; operator (real files to test with) |
| 4 | **Client (delivery) mode** ([docs/runbook.md](docs/runbook.md) section 1, steps 1.5 to 1.13). Never run with a real client. Not yet exercised: the worktree, the local records repo, the client's target repo, the pinned toolkit release, the client-session settings and Bash hook, the consent and AI-terms checks, the cutover, staging and go-live loads, and a real purge. | This is the path that handles client data. Only mocked driver tests cover it, and the demo ran the purge as a dry run. | L | operator and a first client; pipeline |
| 5 | **Two safety defects.** (1) The SQL Server owner pre-check builds `Uid=` and `Pwd=` without braces, fails to parse, and skips the `mpdata_` owner check ([toolkit/dataplane.py](toolkit/dataplane.py)). (2) Entra sign-in defaults the tenant to `organizations` and creates an account at the first sign-in ([base.py.j2](templates/django-overlay/project/config/settings/base.py.j2), [adapters.py.j2](templates/django-overlay/package/users/adapters.py.j2)). | (1) is a data-plane safety check that never runs on SQL Server. (2) lets any Microsoft work or school account create an account in a generated app (with no role) unless the deployer sets a tenant. | S | pipeline |
| 6 | **Other defects found in the Northwind reviews.** (1) An unexpected pass (xpass) counts as passed ([toolkit/results.py](toolkit/results.py)). (2) The redactor keeps any skip reason that starts with `not-implemented: ` ([harness/redact.py](harness/redact.py)). (3) `stage1 --require-rows` passes with zero tables ([toolkit/stage1.py](toolkit/stage1.py)). (4) The XML row reader drops rows whose fields are all NULL ([`toolkit/sources/__init__.py`](toolkit/sources/__init__.py)). (5) `import_dataset --database` writes to the default database ([loader.py](templates/django-overlay/core/loader.py)). (6) The reference engine types `ToSell` as decimal where Access gives an integer. (7) The relink scan and stage1 disagree on a column default ([toolkit/relink.py](toolkit/relink.py)). (8) The cutover smoke checklist runs real transactions on the live database with no cleanup ([stage1-cutover.md](templates/docs/stage1-cutover.md)). (9) The generated CI passes `--eq-allow-not-implemented` ([workflow.yml.j2](templates/django-overlay/_repo/workflow.yml.j2)). | Every reuser inherits them. | M | pipeline |
| 7 | **Access report layouts and report-level totals** are not compared with the original: the Access adapter's `render_document` is not implemented ([toolkit/report.py](toolkit/report.py)). | Reports are checked only by the new app's own tests. | L | pipeline; operator (a Windows machine with Access) |
| 8 | **Supported host.** The runbook is Linux-only: Linux on x86-64 (Ubuntu), bubblewrap, rootless Docker, apt-based fixes and GNU tools (the `environment` list in [pipeline.json](pipeline.json)). Not yet tested on a second host. macOS and Windows hosts are not decided. | Mac and Windows users can't run it. | M (state and test), L (port) | pipeline; operator decides the scope |
| 9 | **Claude Code is required.** The stage driver is a Claude Code Workflow-tool script ([run-stage.js](.claude/workflows/run-stage.js)), and "Dynamic workflow size" has to be raised to at least 20 agents. No guide shows how to use the toolkit commands without the driver. | Nothing runs without Claude Code. | M (docs), L (other runner) | pipeline; operator decides on another runner |
| 10 | **Setup is tied to this owner and machine.** Runbook section 0 creates `thomas-sodon` repos and copies the plan from planning notes that are not in this repo. The owner and repo names are hard-coded in `pipeline.json`, the engagement files, the app-template answers and the schema `$id` URLs. | A reuser has to fork and edit many files, and section 0 can't be followed from a clone (only 0.9 can). | S-M | pipeline |
| 11 | **Licence text in generated files.** Generated apps always get `license = "Not open source"` (the app-template answers in `pipeline.json`). The handover templates still say Microsoft publishes Northwind "without a licence", and they fill in absolute host paths. | The next demo would contradict its MIT licence again, and re-running a stage would undo the hand fixes in the demo repo. | S | pipeline |
| 12 | **Missing decisions document.** Comments in [CLAUDE.md](CLAUDE.md), `pipeline.json`, `scripts/` and the tests cite "decisions L…", a document that is not in this repo. | Readers can't follow those references. | S | pipeline |
| 13 | **No client agreement templates** (consent and data-processing terms). The driver refuses a client run until a consent document and an AI-terms check date are recorded ([`engagements/_template/engagement.json`](engagements/_template/engagement.json)). | A client engagement can't start without them. | M | operator |
| 14 | **Deployment never tried.** The hosting templates ([Azure App Service, DigitalOcean, Fly, Render](templates/docs/handover/deploy/)) have never been rendered or deployed. Entra sign-in has never been tried against a tenant. The go-live load and the backup-restore drill have never run. | These are what a client would run in production. | M | pipeline; operator (hosting accounts) |
| 15 | **Effort data from one engagement only.** The human-time columns in [log.md](engagements/northwind-demo/log.md) were not filled in (0 or pending), and the estimate's coefficients change only after 3 engagements. | Real effort per engagement is not known yet. | S (backfill), L (more engagements) | operator |
| 16 | **Known design gaps**, listed in [docs/proposal.md](docs/proposal.md) sections 11 and 12. There is no care-plan stage. The hostile-agent risks were accepted, not fixed. Encrypted sources are not specified end to end, schema blocks accept unknown keys, and the SSH tunnel is untested. Dependencies are frozen at 2026-10-16, and the move to Django 6.2 LTS is pending. | Limits to know before relying on the pipeline. | M | pipeline |

## How it works

| Stage | What it produces | Human gate |
|---|---|---|
| S0 Intake and health check | scrubbed object model of the app, inventory, one-page health check (object names and counts, no data values) | Health check delivered |
| S1 Assessment | business-rules spec, keep/drop list, interfaces, fixed quote | Assessment signed; the rules are frozen after this, and only an approved change order changes them |
| S2 Characterization | Access SQL for the saved queries, 3 synthetic datasets, reference outputs (goldens) recorded with UCanAccess, the equivalence harness | Behaviour recorded: at least 90% of kept queries characterized, at most 25% empty |
| S3 Stage 1 data move (Access only) | schema and data in PostgreSQL and SQL Server with row counts and digests checked, a scan for problems relinking the Access front end to them, runbook and cutover plan | Data moved |
| S4 App foundation | Django project from cookiecutter-django plus an overlay, legacy models, data import, equivalence adapter, roles, CI on both databases | Foundation green |
| S5 Features | one Django app per kept area, rule tests, end-to-end browser tests, screenshots | Runs on test data: every dataset and database cell at 0.90 or more, rule and end-to-end tests at 100% |
| S6 Proof and handover | equivalence report, runbook, deploy checklist, data policy, notices, before pictures of the original's forms | Accepted |

**One stage run.** An orchestrating Claude Code session follows [docs/runbook.md](docs/runbook.md). For each stage it runs the environment preflight (the `environment` list in `pipeline.json`), writes a launcher with `make-launcher.py`, dry-runs it, then runs the driver with the Workflow tool. The driver runs the build tasks in dependency order, then two reviewer agents with different lenses, at most one fix round, and an integrate agent that runs every exit criterion and commits. Agents must report every command verbatim with its exit code; a missing or reworded command makes the task blocked. The session asks the operator before every GitHub action, shows the gate checklist, records the approval in `gates.json` and squash-merges with a head-commit check, so nothing pushed after the approval is merged. For client engagements the driver refuses a stage whose prerequisite gate is not approved.

**Equivalence harness.** [harness/](harness/README.md) is a pytest plugin that needs only pytest, datacompy and pytest-regressions, and is copied into each target repository so anyone can re-run it without this toolkit. Every kept query is a unit; its output from the new app is put in a canonical form and compared with the golden. Goldens on the original data are committed only as HMAC-SHA256 digests keyed by the data file, failures on that data are redacted, and test runs refuse to rewrite goldens.

## How client data is handled

These rules come from [CLAUDE.md](CLAUDE.md), `pipeline.json` and the runbook; the driver, the scripts, the hooks and the generated session settings enforce them. The client path has been exercised only in tests, not with a real client (remaining work item 4).

- **Two zones.** Each engagement's private directory has a design zone (the scrubbed model, review scratch, synthetic outputs), which agents may read, and a data zone (sources, datasets, goldens, results, logs and the scrub map), which only `mp-data` reads. Nothing in it is committed.
- **mp-data and mp-run.** `mp-data` is the only reader of the data zone. Each call is one standalone command that prints a single JSON summary with counts, hashes and column names, never values, and runs its tool under bubblewrap, where it can write only the data zone, a temporary directory and its declared outputs. Every other agent command runs through `mp-run`, also under bubblewrap, where the data zone reads empty and the secrets file and Docker sockets are hidden. For clients, `mp-data` runs a reviewed toolkit release that the operator pins.
- **Client sessions.** Generated settings deny Read, Edit and Write on the data zone, other engagements and the secrets file, and a PreToolUse hook allows a Bash call only when it is exactly one `mp-run` or `mp-data` call. Client work never runs in a cloud session.
- **Databases.** Engagement rows go only into `mpdata_` databases, which refuse the agents' database login.
- **Scrub and guard.** Before any agent reads the model, credentials, emails, phone numbers and secret-like strings become tokens such as `<SECRET-1>`. Pre-commit hooks refuse Access and Excel source files, exports and rendered outputs, and the guard copy-checks the repositories' text against the source.
- **Consent and AI terms.** The driver refuses a client run unless execution is local, redaction is always on, the client's consent date and the AI-terms check date are recorded, and the operator attests that the host is approved for client data.
- **What this does not do.** These measures stop accidental exposure by agents that follow their prompts; they do not contain a deliberately hostile agent (residual risks: [docs/contracts.md](docs/contracts.md) section 1 and [docs/proposal.md](docs/proposal.md) section 11). What agents do see (the scrubbed design, synthetic data and counts) goes to Anthropic's model.

## Requirements

- Linux on x86-64 with bubblewrap and Docker; the preflight's fixes use apt packages, so Ubuntu or Debian. The demo's environment record is Ubuntu 26.04 LTS with rootless Docker; CI runs on Ubuntu 24.04. The environment preflight installs everything else below in user space, without sudo; for Docker, bubblewrap, the GitHub CLI login, the workflow size and (for clients) the demo gate it only checks.
- uv 0.13.1 with a uv-managed Python 3.13, and jq 1.7 or 1.8.
- A JDK (Temurin 21) for UCanAccess and Jackcess, which the toolkit runs through JPype.
- Docker containers for PostgreSQL 16 (`mp-pg16`) and SQL Server 2022 Developer edition (`mp-mssql22`), created by the preflight.
- Playwright 1.58.0 with Chromium for the end-to-end tests, and the GitHub CLI logged in with a file-stored token.
- Claude Code with the Workflow tool, with "Dynamic workflow size" raised to at least 20 agents.
- Access sources: a `.accdt` template is preferred. A bare `.accdb` or `.mdb` gives tables, data and query SQL only; forms, reports and VBA then need an export made on Windows with Access. Compiled-only files (`.accde`, `.mde`) are refused, and encrypted files and databases with more than one data back end are not supported yet.

CI runs the toolkit tests without Docker: `uv sync --locked --all-groups`, `uv run toolkit fetch --jars`, `uv run ruff check .`, `uv run pytest -q`, `uv run toolkit guard --hooks-only --repo .` and `node tests/driver/run-stage.test.mjs` (Java 21, Node 22 and bubblewrap installed).

## Where to start

- [docs/runbook.md](docs/runbook.md): the procedure. Section 0 sets up a machine, section 1 an engagement, section 2 runs a stage; later sections cover gates, change orders, publishing a demo and purging data.
- [docs/contracts.md](docs/contracts.md): every file format, CLI contract, path rule and command form. Read it before changing any of them.
- [docs/proposal.md](docs/proposal.md): the decisions and the reasons for them, written as the October 2026 plan. Where it and `pipeline.json`, `contracts.md` or `runbook.md` disagree, those files win.
- [pipeline.json](pipeline.json): stages, tasks, the environment preflight, the 27 rules every agent follows, and the pinned stack.
- [docs/business-plan.md](docs/business-plan.md): why the pipeline exists and what it offers, trimmed from the original plan.

## Repository layout

```
.claude/workflows/  run-stage.js (the stage driver) and make-launcher.py
pipeline.json       stages S0-S6, tasks, environment preflight, agent rules, pinned versions
toolkit/            the `toolkit` CLI: parse, inventory, rules checks, synth, reference, golden,
                    stage1, guard, report, purge and more; schemas/ and tests/
harness/            the equivalence harness (pytest plugin), vendored into each target app
templates/          the Django overlay, the feature-app and end-to-end templates, document templates
scripts/            mp-data, mp-run, mp-bash-hook, install-mp-data.sh, client-settings.sh, dev_db.sh
java/               reusable UCanAccess functions (none yet)
engagements/        _template for clients, northwind-demo records, invoicegen-demo (not started)
tests/driver/       Node tests of the driver
docs/               runbook, contracts, proposal, formats/, and the business plan (thesis and offer)
```

## Licence

MIT, in [LICENSE](LICENSE), for this repository's own work. Third-party material keeps its own licence. Some files in `templates/django-overlay/` are adapted from cookiecutter-django, and the overlay's `core/vbacompat.py` reimplements Jackcess behaviour (notice in [templates/django-overlay/core/THIRD_PARTY.md](templates/django-overlay/core/THIRD_PARTY.md)). The main tools are fetched at setup rather than stored here: `toolkit fetch --jars` downloads UCanAccess 5.1.8 and Jackcess 5.1.7 (Apache-2.0) and HSQLDB 2.7.4 (BSD-style) into the ignored `vendor/` folder, Python packages come from PyPI (the SQL Server driver package bundles Microsoft's ODBC Driver 18 under Microsoft's licence), and S4 clones cookiecutter-django (BSD-3-Clause) at a pinned tag, which `templates/django-overlay/` is laid over. Microsoft, Access, Excel and Northwind are trademarks of the Microsoft group of companies; this project is not affiliated with or endorsed by Microsoft.

## Contact

Thomas Sodon: [thomassodon.com](https://thomassodon.com)
