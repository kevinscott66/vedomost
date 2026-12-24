# Vedomost

[English](README.en.md) · [Русский](README.md)

A small tuition-payment register for an education center: students, payments, and outstanding balances by calendar month. Built as a demonstration project with a responsive web interface, FastAPI and SQLite. It does not process real payments.

[Open the demo (English)](https://dobropalm.tech/demos/vedomost/?lang=en) · [Portfolio](https://dobropalm.tech/#vedomost) · [Direct Cloudflare demo](https://vedomost-demo.dobropalm.workers.dev/demos/vedomost/)

The public demo gives each visitor an isolated session. Continued visits renew the session; data is deleted after 90 days without a visit. Use fictional data only. See the [demo architecture and deployment notes](docs/cloud-deployment.md).

![Vedomost showing balances, a payment form and an activity log, with fictional data](docs/current-desktop-light.jpg)

Public demo capture from November 1, 2026. [Dark theme](docs/current-desktop-dark.jpg) · [Mobile interface](docs/mobile.png).

## What the application does

- Create, list, edit and delete student records with a name, phone, group and monthly fee.
- Record payments in UZS, RUB or USD and review the student's payment history.
- Calculate the selected month's charge, payment total and remaining balance. Partial payments accumulate, overpayments do not carry into another month, and no debt accrues before the student's start month.
- Preserve payment history: voiding a payment requires a reason; the original amount, date and rate remain in the record. A correction first voids the old payment, then offers a new payment form for separate confirmation.
- Show a monthly debtors list and an activity log. Old events from before the log was introduced are not reconstructed.
- Switch between Russian, Uzbek (Latin script) and English, light and dark themes, and reference display currencies independently. Preferences stay in the browser; names and group values are not translated.

The base currency is UZS. Payments retain the original amount and currency, a fixed UZS equivalent and the conversion-rate metadata. The current reference display rate does not rewrite a recorded payment. Foreign-currency payments require a fresh official server-side rate; UZS can be recorded offline. Daily rates are not live market quotes. Current fees also affect earlier months; fee history and pro-rata charging are not implemented.

## Architecture and local run

The local server uses FastAPI and SQLite with a responsive HTML/CSS/JavaScript interface. No frontend build or Node.js runtime is needed to run it. The public demo is separately deployed on Cloudflare Workers/D1.

Python 3.11+ is required (tested with 3.13):

```bash
git clone https://github.com/kevinscott66/vedomost.git
cd vedomost
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8773
```

Open <http://127.0.0.1:8773>. On Windows, activate the environment with `.venv\\Scripts\\activate`. The database is empty on first launch, persists at `data/school.sqlite3`, and is excluded from Git. Set `DATABASE_PATH` to use another path.

Optional fictional data for an empty database:

```bash
python -m app.demo
```

The command inserts four students and three payments for the current month only if the database is empty. Repeating it does not create duplicates.

## API and verification

- `/students`, `/students/{id}`: student CRUD.
- `/payments`, `/payments/{id}/void`: record and void a payment.
- `/students/{id}/payments`, `/students/{id}/statement?month=2026-10`: history and monthly statement.
- `/debtors?month=2026-10`, `/activity?before=51`, `/exchange-rates`: monthly debts, activity log and exchange rates.
- `/case`, `/try`, `/docs`, `/openapi.json`: project page, fictional interactive exercise, API documentation and schema.

The interactive API documentation makes real requests to the local demonstration database. Keep test data fictional. The same `Idempotency-Key` with the same payment body returns the original payment; reuse with a different body returns HTTP 409. Clients without that header still create a new payment on each POST.

The development lockfile fixes app, test and lint dependencies. CI uses Python 3.11 and 3.13 with Node.js 22:

```bash
python -m pip install -r requirements-lock.txt
python -m pytest -q
python -m ruff check app tests
python -m ruff format --check app tests
# Проверки JavaScript (Node.js 22, как в CI):
node --test tests/*.test.cjs
```

Tests cover CRUD, payment totals, partial payments, rounding and date boundaries, invalid inputs, fee recalculation, persistence, the page and API. See [verified scenarios](docs/verification.md), [architecture](docs/architecture.md), [implementation plan](docs/implementation-plan.md) and [AI work log](docs/ai-worklog.md).

## Scope and limits

This is a demo, not an authorized school accounting system. It has no user authentication or payment processing. Do not expose the local SQLite server to the internet or enter real personal data. Local host and origin restrictions, JSON validation and idempotency do not replace authentication for a public service. The privacy, terms and rights notices are examples for the demo, not production policies for an actual education center. Language choice does not determine applicable law.

Possible next steps include role-based access, fee history, transactional corrections, filters and pagination, backup and reconciliation exports. See the [readiness assessment](docs/readiness.md).

The repository is source-available for inspection and evaluation, not open source. Commercial use and distribution require written permission: [LICENSE.txt](LICENSE.txt).

This English overview summarizes the existing [full Russian technical README](README.md), where the complete business rules, API examples, rate-source behavior and deployment details remain available.
