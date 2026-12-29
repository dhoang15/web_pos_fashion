# B'TRIPLE POS

**Retail point-of-sale and inventory management web application**

`PHP 8.2` · `MySQL 8.4` · `Vanilla JavaScript` · `Bootstrap 5` · `Docker Compose`

B'TRIPLE POS brings checkout, product management, customers, receipts, and sales reporting into one browser-based workspace for a fashion retail store. It is an **academic team project** with a PHP JSON API, a same-origin frontend, and a reproducible local development configuration. It is not a production deployment.

[Quick start](#quick-start) · [Architecture](#architecture) · [API](#api) · [Verification](#verification) · [Hướng dẫn tiếng Việt](./PROJECT_GUIDE.vi.md)

## Capabilities

| Area | Implemented functionality |
| --- | --- |
| Point of sale | Product/barcode search, shopping cart, draft and completed orders, discounts, tax, receipts |
| Inventory | Product/catalog management, pricing and stock quantity |
| Customers | Customer lookup and paginated purchase history |
| Operations | Sales dashboard, invoice management, store settings and QR payment display |
| Access | Session-based authentication, administrative permissions, staff invitation and profile management |

Payment methods are recorded by the POS workflow. This project does not integrate a payment gateway to independently authorize or settle transactions.

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>HTML / CSS / JS"] -->|"HTTP + JSON"| APP["PHP web server<br/>dev-router.php"]
    APP -->|"Serve static files"| B
    APP -->|"Route /api/*"| API["API entry point<br/>Session + CSRF"]
    API --> C["Router + controllers<br/>Business rules"]
    C --> M["PDO model layer<br/>Prepared statements"]
    M --> DB[("MySQL")]
    C -.-> SMTP["SMTP<br/>Optional invitations"]
    C --> FILE["Upload volume<br/>Product and profile images"]
```

- **Frontend:** HTML, CSS, JavaScript, Bootstrap 5.3.3, Fetch API.
- **Backend:** PHP 8.2 in Docker; controllers, route definitions, middleware and reusable PDO model layer.
- **Database:** relational schema, indexes, foreign keys and seeded local sample catalog.
- **Deployment tooling:** two Compose services, local-only application port, named database/upload volumes.
- **Reliability:** order creation uses a database transaction and stock-row locking; access controls are enforced on backend routes, not only in the UI.

## Quick start

Application files and Compose configuration live inside [`source/`](./source). Requirements: Git, Docker Desktop (Windows/macOS) or Docker Engine with Compose v2 (Linux), and a browser. An internet connection is needed to download images and frontend CDN assets.

### 1. Clone and configure

```bash
git clone https://github.com/dhoang15/web_pos_fashion.git
cd web_pos_fashion/source
```

Create `.env` from the provided template **only if it does not already exist**:

```bash
# Linux / macOS / Git Bash
test -f .env || cp docker.env.example .env
```

```powershell
# Windows PowerShell
if (-not (Test-Path .env)) { Copy-Item docker.env.example .env }
```

Open `.env` in a text editor and supply non-empty, distinct local values for `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD`. Set `STAFF_TEMP_PASSWORD` to a separate local test value. Keep `SESSION_SECURE=0` and `APP_URL=http://127.0.0.1:8000` only for this loopback HTTP demo. SMTP configuration may be left blank unless testing invitations. Do not commit `.env`.

### 2. Start the stack

```bash
docker compose config --quiet
docker compose up --build -d
docker compose ps
```

Once both services are ready, visit **[http://127.0.0.1:8000](http://127.0.0.1:8000)**. Compose publishes the app on loopback; the database remains on the internal Compose network.

On first initialization, [`schema.sql`](./source/backend/database/schema.sql) creates the schema and [`seed.sql`](./source/backend/database/seed.sql) adds the documented local demo administrator and sample clothing catalog. For login details, see the [local demo account guide](./PROJECT_GUIDE.vi.md#14-tài-khoản-và-quyền-admin). Do not reuse demo credentials in a shared or deployed environment; change them before further use.

### 3. Stop or inspect

```bash
docker compose logs --tail=50 app db
docker compose down
```

Stopping with `docker compose down` preserves the named volumes. Schema and seed scripts run only on a new MySQL data directory; they are not migrations. See [Docker guide](./source/DOCKER.md) for additional commands and backup/recovery instructions. Run its Compose commands from `source/`.

## API

Local base URL: `http://127.0.0.1:8000/api`. See [route definitions](./source/backend/routes/api.php) for the complete implemented contract.

| Method | Resource | Purpose |
| --- | --- | --- |
| GET | `/auth/csrf-token` | Create/retrieve request token |
| POST | `/auth/login` | Authenticate |
| GET | `/auth/me` | Current session user |
| GET | `/products` | Product catalog |
| POST | `/products` | Add a product (admin) |
| GET, POST | `/orders` | List and create orders |
| GET, PUT | `/orders/{id}` | Read and update an order |
| GET | `/customers/lookup` | Find a customer |
| GET | `/customers/{id}/orders` | Paginated customer history |
| GET | `/reports/sales` | Sales report |

The frontend uses a session cookie and obtains a CSRF token from the API. Mutating requests include `X-CSRF-TOKEN`; authenticated routes require a session, and administrative writes require admin authorization. See [API client](./source/frontend/assets/js/api.js) and [API entry point](./source/backend/public/index.php).

Example response envelopes (illustrative, not execution results):

```json
{"data":{"csrf_token":"<token>"}}
```

```json
{"error":{"code":"UNAUTHENTICATED","message":"Vui lòng đăng nhập để tiếp tục.","details":{}}}
```

## Verification

These are suggested local smoke checks and expected outcomes, not a published automated test result.

- `docker compose ps` should show running app and database services.
- A fresh local visit should display the login screen and allow navigation using the seeded demo account.
- The unauthenticated `/api/auth/csrf-token` should return a JSON token; `/api/products` should return HTTP 401 without a session.
- A local completed order against sample inventory should appear in invoices and decrease its product stock; an order requesting more than available stock should be rejected.
- A staff account should be denied admin-only product mutations. A mutating request without a valid CSRF token should be rejected.

For a quick HTTP check (no authentication):

```bash
curl -i http://127.0.0.1:8000/api/auth/csrf-token
curl -i http://127.0.0.1:8000/api/products
```

## Repository layout

```text
web_pos_fashion/
├── README.md
├── PROJECT_GUIDE.vi.md
└── source/
    ├── frontend/                 # Static web pages, styles, JavaScript
    ├── backend/
    │   ├── config/               # Environment and database configuration
    │   ├── database/             # Schema and local seed data
    │   ├── routes/               # JSON API route definitions
    │   ├── public/               # PHP API entry and uploaded media
    │   └── src/                  # Controllers, middleware, model and core
    ├── compose.yaml
    ├── Dockerfile
    ├── docker.env.example
    └── DOCKER.md
```

## Current scope

- Local academic demonstration, not a hardened production service.
- Manual verification routes are documented; a complete automated test suite and CI status are not claimed.
- SMTP invitations need separate SMTP configuration.
- No frontend bundler or Node build is required for this static frontend.

## Documentation and attribution

- [Hướng dẫn chi tiết bằng tiếng Việt](./PROJECT_GUIDE.vi.md): non-Docker setup, environment configuration, full API table and contribution workflow.
- [Docker guide (Vietnamese)](./source/DOCKER.md): containers, volumes and troubleshooting.
- Developed as a collaborative university coursework project. Repository history records the team contributions; functionality is presented as team output rather than the work of a single maintainer.
