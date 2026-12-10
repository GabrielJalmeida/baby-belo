> **Baby Belo — current local execution:** see [how to start, create your account and test](docs/EXECUCAO_LOCAL.md). The official interface uses the Baby Belo identity and the local database starts empty.

<p align="center">
  <img src="docs/assets/estoque-flex-hero.svg" alt="Estoque Flex — reliable control, flexible structure" width="100%" />
</p>

<p align="center">
  <strong>Reliable inventory control, with a structure prepared for different businesses.</strong><br />
  Modular API · Multi-company · Custom fields · React frontend
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-FastAPI-3776AB?style=for-the-badge&logo=fastapi&logoColor=white" alt="Python and FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Tests-468%20passed-22C55E?style=for-the-badge&logo=pytest&logoColor=white" alt="468 tests passed in the last local run" />
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React and Vite frontend" />
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#current-status-and-roadmap">Status and roadmap</a>
</p>

---

## Overview

**Estoque Flex** is a multi-company web inventory management system, designed for businesses that need traceability without giving up flexibility. The core maintains the operational inventory rules, while a configurable layer allows each company to describe its items without creating specific columns for each business.

> **CORE controls the inventory. CUSTOM describes the inventory. AUTH protects access.**

The project has a FastAPI API and an initial web interface in React/Vite. The interface has already been integrated with the main implemented flows and has undergone local validations. This README records the known status as of **13/10/2026**. Publication on the internet, migration of a copy of the database to a test environment and complete E2E validation are still pending.

## Capabilities

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>📦 CORE</h3>
      <p>Operational rules and structured data.</p>
      <ul>
        <li>Companies and units of measure</li>
        <li>Registration, querying and updating of items</li>
        <li>Activation and deactivation of items and units</li>
        <li>Recording of inbound, outbound and adjustments</li>
        <li>Querying balances and low stock</li>
        <li>Inventories, counts and completion/cancellation</li>
        <li>Movement history by item</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🧩 CUSTOM</h3>
      <p>Customization without inverse coupling to the core.</p>
      <ul>
        <li>Categories by company</li>
        <li>Custom fields by category</li>
        <li>Options for list-type fields</li>
        <li>Custom values by item</li>
        <li>Association of items with categories</li>
        <li>Validation of the JSON configuration and text limits</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🔐 AUTH</h3>
      <p>Identity, context and permissions.</p>
      <ul>
        <li>Login with JWT</li>
        <li>Querying the authenticated user</li>
        <li>Company context via <code>X-Company-ID</code></li>
        <li>OWNER, OPERATOR and VIEWER roles</li>
        <li>Access validation in the backend</li>
        <li>Data separation between companies</li>
      </ul>
    </td>
  </tr>
</table>

### Web interface

The first version of the frontend uses React, Vite and JavaScript. It already covers the interface flows developed for authentication/context, items, units, movements, details and custom field settings, in addition to permission-driven interface controls.

The frontend is a functional MVP base, not a statement that all administrative flows or production requirements are already complete. Global company management and the complete flow for an OWNER to create and administer employee accounts still need to be planned and implemented.

## Architecture

The backend follows a **modular monolith** architecture: modules separated by domain, an HTTP API and an application layer to coordinate operations that cross modules.

```mermaid
flowchart TD
    CLIENT[Frontend / HTTP client] --> ROUTER[FastAPI · Routers]
    ROUTER --> SCHEMA[Pydantic · Schemas]
    SCHEMA --> SERVICE[Services · Business rules]
    SERVICE --> ORM[SQLAlchemy 2.x]
    ORM --> DB[(PostgreSQL)]
```

### Dependency direction

```mermaid
flowchart BT
    CUSTOM[CUSTOM] --> CORE[CORE]
    AUTH[AUTH] --> CORE
    APP[APPLICATION · orchestration] --> CORE
    APP --> AUTH
    CORE --> DB[(PostgreSQL)]
    AUTH --> DB
    CUSTOM --> DB
```

The direction is intentional: **CORE does not import AUTH or CUSTOM**. Operations that require coordination between domains stay in the `application` layer. CUSTOM may depend on CORE, but the reverse is forbidden.

### Domain principles

- **Traceable balance:** movements support balance queries; the balance is not a manually editable field on the item.
- **Decimal precision:** operational quantities use precision compatible with `NUMERIC(18,4)`.
- **Preserved history:** movements must not be deleted to hide operational errors.
- **Multi-company:** protected queries and mutations must respect the company in context and validate related records.
- **Inventory integrity:** outbound movements are validated against the balance and domain rules; there is an automated test for a critical concurrency scenario.
- **CUSTOM without inverse coupling:** configurable fields extend the core without making CORE depend on CUSTOM.
- **Predictable PATCH:** omitted fields must not be changed; nullability follows the schema contract.

## Technologies

| Layer | Technologies |
|---|---|
| API | Python, FastAPI, Pydantic |
| Persistence | SQLAlchemy 2.x, PostgreSQL, project SQL scripts |
| Authentication | JWT/PyJWT, Argon2 |
| Backend tests | pytest, FastAPI TestClient and test HTTP client |
| Frontend | React, Vite, JavaScript, CSS |
| Development tools | Python, Node.js/npm, VS Code |

## Quality and status

| Area | Status | Note |
|---|---|---|
| Local database / Gate A | ✅ Completed | CORE, AUTH and CUSTOM structures applied and validated in the development environment. |
| Backend foundation | ✅ Implemented | FastAPI, configuration, persistence, security and tests. |
| AUTH and multi-company | ✅ Implemented | JWT, current user, membership, roles and company context. |
| CORE APIs | ✅ Implemented | Companies, units, items, movements, inventory and inventories. |
| CUSTOM API | ✅ Implemented | Categories, fields, options, values and association with items. |
| Pagination | ✅ Implemented in the selected lists | Validated limits and offsets; see the OpenAPI for the contract of each route. |
| Text limits | ✅ Implemented | Short text: 255; long text: 10,000; descriptions: 2,000; notes: 5,000 characters. |
| Field configuration | ✅ Validated | Serialized JSON object limited to 16 KiB, validated in the schema and in the service. |
| Outbound concurrency | ✅ Tested | Regression test verifies that two incompatible outbound movements do not leave the balance negative. |
| React/Vite frontend | ✅ Implemented at MVP level | Lint, build and manual tests recorded as passed. |
| Backend suite | ✅ 468 tests passed | Last recorded local run: `468 passed in 19.56s`. |
| Frontend lint and build | ✅ Passed | `npm run lint` and `npm run build` completed without errors in the last recorded validation. |
| Publication on the internet | ⏳ Pending | Backend and frontend environment and deployment variables still need to be configured. |
| Remote database for tests | ⏳ In preparation | Project created on Neon; export/import of local data not yet performed. |
| E2E tests | ⏳ Pending | Validate the main flows end to end. |
| Global administration and employee accounts | ⏳ Planned | Do not treat as already completed functionality. |

> **Note on readiness:** the preventive hardening of this phase was closed to allow the MVP to move forward. This does not mean that all production conditions are resolved. Concrete contract, permission, integrity or consistency problems must be reproduced and fixed with regression tests.

The numbers above record local runs reported during development; they do not, by themselves, represent a remote CI/CD status.

## Repository organization

```text
.
├── backend/
│   ├── app/
│   │   ├── application/   # Orchestration between domains
│   │   ├── auth/          # Authentication and authorization
│   │   ├── core/          # Fundamental inventory rules
│   │   ├── custom/        # Configurable categories and fields
│   │   ├── health/        # Health check
│   │   └── shared/        # Configuration, database and common utilities
│   ├── tests/             # Service and API tests
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/               # React interface and API client
│   └── package.json
├── database/
│   ├── core/
│   ├── auth/
│   ├── custom/
│   └── apply_all.sql      # Application to a new database
├── docs/
│   └── assets/            # Documentation visual resources
├── pytest.ini
└── README.md
```

The tree is summarized; see the directories to view all existing files.

## Run locally

This guide describes a new local installation on Windows using CMD, Python, PostgreSQL and Node.js. Follow the steps in order. Do not use production databases for tests.

### Prerequisites

Install Git, Python, PostgreSQL, Node.js and npm. The `psql` command must be available in CMD and the PostgreSQL service must be running.

### 1. Clone the repository and open it in VS Code

```bat
git clone https://github.com/GabrielJalmeida/baby-belo.git
cd baby-belo
code .
```

`code .` opens the current folder in VS Code. If CMD reports that `code` is not recognized, open VS Code manually and select **File → Open Folder**; choose the `baby-belo` folder created by the clone.

### 2. Create the Python environment

Run at the repository root:

```bat
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r backend\requirements.txt
```

Confirm that `(.venv)` appears at the beginning of the terminal line. If you open another terminal, activate it again with `.venv\Scripts\activate` before running Python commands.

### 3. Create and configure the `.env` file

At the project root, run:

```bat
copy backend\.env.example backend\.env
code backend\.env
```

The second command opens the local file for editing. **Do not share or publish `backend\.env`**: it contains private credentials.

Configure `DATABASE_URL` with your local PostgreSQL data. In the example below, `postgres` is the user and `password` is only a fictitious value:

```dotenv
DATABASE_URL=postgresql+psycopg://postgres:password@localhost:5432/estoque_flex_dev
TEST_AUTH_DATABASE_URL=postgresql+psycopg://postgres:password@localhost:5432/estoque_flex_auth_test
```

Replace `password` with the real password of the PostgreSQL user. It is the password you type when the `psql -U postgres ...` command asks for `Senha para o usuário postgres`. Keep the same user and password in both URLs, changing the database name at the end of each one.

If your installation uses another user, port or host, adjust those fields. If the password has reserved characters in a URL, such as `@`, `:`, `/`, `#` or `%`, encode them in URL format.

`SECRET_KEY` is also required. Generate a random key by running in the terminal:

```bat
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Copy the result and replace the illustrative `SECRET_KEY` value in `backend\.env`. Do not use the example text as a real key. For local use, keep `CORS_ALLOWED_ORIGINS` with the `localhost:5173` and `127.0.0.1:5173` origins.

### 4. Create the local databases

The example URLs use two databases: one for the application and another exclusively for authentication tests. Create them in PostgreSQL:

```bat
psql -U postgres -d postgres -c "CREATE DATABASE estoque_flex_dev;"
psql -U postgres -d postgres -c "CREATE DATABASE estoque_flex_auth_test;"
```

If CMD reports that a database already exists, **do not delete or recreate it without checking its data**. To do a validation installation on the same computer, choose new names, for example `estoque_flex_validacao` and `estoque_flex_auth_validacao`; change the final name in each URL in `.env` and use exactly those same names in the creation and installation commands below.

If your PostgreSQL user is not `postgres`, adapt the commands to your installation.

### 5. Apply the schema to both databases

At the repository root, apply the scripts to the main database:

```bat
psql -h localhost -p 5432 -U postgres -d estoque_flex_dev -v ON_ERROR_STOP=1 -f database\apply_all.sql
```

Then apply the structure to the auxiliary test database:

```bat
psql -h localhost -p 5432 -U postgres -d estoque_flex_auth_test -v ON_ERROR_STOP=1 -f database\apply_all.sql
```

If you chose alternative names in the previous step, replace `estoque_flex_dev` and `estoque_flex_auth_test` with the names configured in the two URLs.

The expected message at the end of each command is `Estoque Flex: schema aplicado com sucesso.` The script creates CORE, AUTH and CUSTOM structures, including tables, relationships, constraints, indexes, functions and triggers.

**Do not run `database\apply_all.sql` again on an already installed database without first assessing its state.** This script prepares a new database; it is not a general migration system.

### 6. Run the backend tests

With `(.venv)` active, run at the repository root:

```bat
python -m pytest backend\tests -q
```

The suite validates services, endpoints, authentication, isolation between companies, database integrity and concurrency. Run it only against local databases dedicated to development/tests, never against production. Some tests create temporary data and the cleanup of test scenarios temporarily disables protection triggers within the cleanup transaction.

### 7. Create the first account to enter the system

The frontend does not offer public user registration. After installing the database and running the tests, create the first local account using the initialization utility:

```bat
python backend\create_initial_user.py
```

Provide the name, email, name of the first company and a password. The password is requested without appearing on screen. The utility creates the user with a password hash, creates the first company and associates the user with it with the `OWNER` role.

For security, the utility only works when `DATABASE_URL` points to a local PostgreSQL. If there are already users in the database, it reports the number found and asks for confirmation. Type `CRIAR` only if the database indicated in `DATABASE_URL` is the correct local database and you want to add a new account with the `OWNER` role. Existing users will not be deleted or modified by this operation.

If the operation is canceled, no new user will be created. Use a valid email and a password of 8 to 128 characters. Keep the credentials to enter the system. Run the utility only on the local development database, never in production.

### 8. Start the API

At the project root, with `.venv` active, run:

```bat
uvicorn app.main:app --reload --app-dir backend
```

Keep the terminal open. The interactive documentation will be available at:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

### 9. Start the frontend

Open a second CMD terminal at the repository root and run:

```bat
cd frontend
npm install
npm run dev
```

Open the URL shown by Vite, normally `http://localhost:5173`. On the login screen, use the email and password created in the previous step. After logging in, select the company created by the utility.

If the interface does not connect to the API, check `frontend/src/api.js` and the Vite configuration to confirm the URL used by the frontend.

### 10. Validate the frontend

Still inside `frontend`, run:

```bat
npm run lint
npm run build
```

### Installation summary

1. Clone the repository and open the folder with `code .`.
2. Create `.venv` and install the Python dependencies.
3. Copy and configure `backend\.env`, including the real PostgreSQL password and a random `SECRET_KEY`.
4. Create the databases defined in the two URLs and apply `database\apply_all.sql` to each database.
5. Run the backend suite.
6. Run `python backend\create_initial_user.py` to create the initial `OWNER` account.
7. Start the API and frontend and log in with the newly created credentials.
8. Validate the frontend with lint and build.

## API

The API uses the `/api/v1` prefix. The main groups are:

| Group | Resources |
|---|---|
| AUTH | Login and querying the authenticated user (`/api/v1/auth/...`) |
| Companies | Creation, listing, querying and updating of companies |
| Units | Registration, listing, updating and activation/deactivation according to the implemented rules |
| Items | Registration, querying, updating and activation/deactivation according to the implemented rules |
| Movements | Inbound, outbound, adjustments and history by item |
| Inventory | Balances and items with low stock |
| Inventories | Opening, counting, completion, cancellation and querying the snapshot |
| CUSTOM | Categories, fields, options, values and association of categories with items |

Lists that have pagination use `limit` with a default of 50 and maximum of 100 and `offset` with a default of 0. The inventory detail preserves the complete snapshot of the items; it must not be truncated by the listing route limit. See `/docs` for the current paths, HTTP verbs, parameters, schemas and responses.

## Security and known limits

- Passwords are stored with a hash, not in plain text.
- JWT has expiration and signature validation; the key is validated according to the configured HMAC algorithm.
- Roles and membership are validated in the backend; visual controls in the frontend do not replace authorization in the API.
- `X-Company-ID` defines the company context for protected operations; the client is not the source of authorization.
- CORS must use explicitly configured origins, especially in the hosted environment.
- Per-field limits and JSON configuration do not replace a global HTTP body limit.
- Global HTTP body limit and structured logging for production still need to be defined according to the deployment infrastructure.
- There is not yet general idempotency for all movement requests. Resending a movement creation may generate a second valid operation; consider this behavior in the integration.
- Never log complete tokens, passwords, `SECRET_KEY` or database URLs with credentials.
- The hosted test environment must not be treated as a production system nor contain real sensitive data.

## Current status and roadmap

```mermaid
flowchart LR
    A[Database and backend] --> B[Frontend MVP]
    B --> C[Test publication]
    C --> D[Tester feedback]
    D --> E[Reproducible fixes and E2E]
    E --> F[UX improvements and new versions]
```

### Next milestone: web environment for testers

1. Confirm the local status and the commits in Git before changing the deployment.
2. Make a backup/export of the local PostgreSQL and import a copy to Neon, keeping the local database intact.
3. Host the FastAPI API and configure the necessary environment variables in the backend service, including the Neon URL.
4. Host the React/Vite interface and configure its API URL.
5. Validate login, company context, permissions, items, units, movements, inventories and CUSTOM over the internet.
6. Release the environment for tests and record the problems found before prioritizing new improvements.

The priority is to use a test copy with the relevant current data, allowing testers to create, change and remove the records that the system authorizes. Changes made in the remote database must not modify the local PostgreSQL.

### Planned evolution

- Observe real use and fix reproducible bugs, without restarting a general preventive audit without a concrete reason.
- Refine the visual hierarchy, responsiveness and clarity of loading, empty, success and error states.
- Expand E2E tests of the most important flows.
- Plan global company administration and the employee account creation/management flow.
- Reassess logging, global HTTP body limit and movement idempotency before uses that require additional guarantees.

The frontend must consume the API and not duplicate the domain rules. Translate `401`, `403`, `404`, `409` and `422` errors into understandable messages; do not indicate success when the API rejects an operation.

## Project resources

- [Database scripts and structure](database/)
- [Backend dependencies](backend/requirements.txt)
- [Example environment configuration](backend/.env.example)
- [API documentation after starting the backend](http://127.0.0.1:8000/docs)

---

<p align="center">
  <strong>Estoque Flex</strong><br />
  <sub>Stable structure for what is critical. Flexibility for what changes.</sub>
</p>

---

## Academic information

This section documents the system requirements as requested in the Software Engineering course. **Functional requirements (RF)** describe what the system does; **non-functional requirements (RNF)** describe the qualities and constraints with which it must do it.

### Functional requirements

| ID | Module | Requirement |
|---|---|---|
| RF01 | AUTH | The system must allow the user to log in with email and password, receiving a JWT token. |
| RF02 | AUTH | The system must allow querying the authenticated user's data. |
| RF03 | AUTH | The system must define the company context of each protected operation through the `X-Company-ID` header. |
| RF04 | AUTH | The system must control permissions by roles (OWNER, OPERATOR and VIEWER). |
| RF05 | AUTH | The system must allow creating the first user account, with the first company and the OWNER role, through an initialization utility. |
| RF06 | CORE | The system must allow creating, listing, querying and updating companies. |
| RF07 | CORE | The system must allow registering, listing, updating and activating/deactivating units of measure. |
| RF08 | CORE | The system must allow registering, querying, updating and activating/deactivating inventory items. |
| RF09 | CORE | The system must allow recording inbound, outbound and inventory adjustment movements. |
| RF10 | CORE | The system must allow querying the inventory balance of items and listing items with low stock. |
| RF11 | CORE | The system must allow querying the movement history of each item. |
| RF12 | CORE | The system must allow opening inventories, recording counts, completing or canceling the inventory and querying the item snapshot. |
| RF13 | CUSTOM | The system must allow creating item categories by company. |
| RF14 | CUSTOM | The system must allow defining custom fields by category, including list-type fields with their options. |
| RF15 | CUSTOM | The system must allow associating items with categories and recording the custom field values of each item. |
| RF16 | Frontend | The system must offer a web interface for authentication and company selection, items, units, movements, item details and custom field configuration. |
| RF17 | Frontend | The system must show or hide interface controls according to the user's role. |

### Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| RNF01 | Security | Passwords must be stored only as a hash (Argon2), never in plain text. |
| RNF02 | Security | Authentication must use JWT tokens with validated signature and expiration time. |
| RNF03 | Security | Permissions and the user's link to the company must be validated in the backend; the frontend's visual controls do not replace authorization in the API. |
| RNF04 | Security | One company's data must not be accessible by users of another company (multi-company isolation). |
| RNF05 | Security | CORS must accept only explicitly configured origins. |
| RNF06 | Integrity | The inventory balance must be derived from movements and cannot be manually edited on the item. |
| RNF07 | Integrity | Quantities must use decimal precision compatible with `NUMERIC(18,4)`. |
| RNF08 | Integrity | Movement history must be preserved, without deletion to hide operational errors. |
| RNF09 | Reliability | Concurrent outbound movements cannot leave the balance negative; this behavior is covered by a regression test. |
| RNF10 | Validation | Texts must respect size limits (short: 255; long: 10,000; descriptions: 2,000; notes: 5,000 characters), and the JSON field configuration is limited to 16 KiB. |
| RNF11 | Performance | Selected listings must be paginated, with a default `limit` of 50 and maximum of 100, and a default `offset` of 0. |
| RNF12 | Maintainability | The backend must follow a modular monolith architecture, in which CORE does not depend on AUTH or CUSTOM, and orchestration between domains stays in the `application` layer. |
| RNF13 | Maintainability | Partial updates (PATCH) must not change fields omitted in the request. |
| RNF14 | Testability | The backend must have automated tests with pytest (468 tests passed in the last local run), and the frontend must pass lint and build. |
| RNF15 | Usability | The frontend must translate API errors 401, 403, 404, 409 and 422 into understandable messages and not indicate success when the API rejects an operation. |
| RNF16 | Interoperability | The API must follow the REST standard under the `/api/v1` prefix, with interactive documentation (Swagger UI and ReDoc) generated by FastAPI. |
| RNF17 | Portability | The system must be executable locally on Windows with Python, PostgreSQL and Node.js, following the installation guide in this README. |