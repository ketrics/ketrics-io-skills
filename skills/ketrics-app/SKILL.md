---
name: ketrics-app
description: Scaffolds and builds Ketrics tenant applications with backend handlers, frontend React UI, and platform SDK integrations. Use when creating a new Ketrics app, adding backend handlers, organizing or refactoring the backend into domain-oriented files (splitting a monolithic index.ts), setting up database connections, DocumentDB storage, Excel exports, PDF generation, AI chat, Volume file storage, messaging, notifications to users (the per-user on/off switch and the link to the details that each one needs), comments, environment variables, shared configuration parameters, agent tools that Ketrics Agent ("Ask Ketrics") calls to answer questions (`agentTools`, read-only data functions, "MCP-style" tools), the in-app user guide ("guía de uso") every app ships behind an ⓘ header button, or deploying to the Ketrics platform.
---

# Ketrics Application Builder

Build tenant applications on the Ketrics platform. This skill covers project scaffolding, backend handler development, frontend React integration, and deployment.

## Architecture overview

A Ketrics app has two parts:

1. **Backend** (`backend/src/`): TypeScript handler functions organized across **domain-oriented files**, with `index.ts` acting as a thin re-export entry point. Uses the global `ketrics` object (typed by `@ketrics/sdk-backend`) with no imports needed. esbuild bundles the whole tree into a single `dist/index.js`. See [Backend file organization](#backend-file-organization) for the splitting pattern — apply it from day one rather than waiting for the file to grow.
2. **Frontend** (`frontend/src/`): React app (Vite + TypeScript) embedded as an iframe. Uses `@ketrics/sdk-frontend` for auth. Calls backend handlers via a service layer.

A `ketrics.config.json` at the project root declares the app name, runtime, entry point, the capabilities the app enforces (`actions`), the roles that grant them (`roles`), its handler names (`functions`), environment variables, resources, and optional data `scopes` that let a role reach only some values of a shared parameter. The app checks those scopes with `requestor.can()` before each data access; the platform does not enforce them.

## Project structure

```
my-ketrics-app/
├── ketrics.config.json          # App config (actions, roles, functions, environment, resources)
├── CLAUDE.md                    # Dev instructions
├── backend/
│   ├── package.json             # devDeps: @ketrics/sdk-backend, esbuild, typescript
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts             # Thin re-exports — bundle entry point
│       ├── types.ts             # Shared interfaces, no runtime code
│       ├── permissions.ts       # PERMISSIONS + typed requirePermission + getPermissions handler
│       ├── helpers.ts           # Cross-cutting utilities (env, dates, SQL escape)
│       └── <domain>.ts          # One file per domain (e.g., empresas.ts, libro.ts)
├── frontend/
│   ├── package.json             # deps: react, @ketrics/sdk-frontend, vite
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── index.html
│   └── src/
│       ├── App.tsx              # Main component (header ends with the ⓘ user-guide button)
│       ├── main.tsx             # React entry point
│       ├── types.ts             # Shared TypeScript interfaces
│       ├── components/
│       │   └── GuiaUsuarioDialog.tsx  # In-app user guide ("Guía de uso") — every app has one
│       ├── utils/
│       │   └── guia.ts          # The guide's content (sections, profiles, FAQ), testable without a DOM
│       ├── services/
│       │   └── index.ts         # callFunction service layer
│       └── mocks/
│           └── handlers.ts      # Dev-mode mock handlers
└── .github/
    └── workflows/
        └── deploy.yml           # CI/CD pipeline
```

## Step-by-step: Create a new app

### 1. Initialize the project

```bash
mkdir my-ketrics-app && cd my-ketrics-app
```

### 2. Create `ketrics.config.json`

**Decide before you write it.** Start from the capabilities the app enforces, then compose roles
from them. [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md) has the full decision guide; the short
version:

1. **`actions` = capabilities** — a handful of verbs the app enforces (`read`, `write`, `export`,
   `approve`), each guarded by at least one handler. Not handler names. Not role names.
2. **`roles` = jobs** — name them after what someone does, and compose capabilities into them.
3. **New capability only when a guard needs it.** If only the audience changes, add a role.
4. **`resources` vs `environment`** — the code of any Ketrics-managed resource is a `resources`
   entry, and there are seven kinds: `documentdb`, `volume`, `secret`, `parameter`, `connection`
   (SQL data connections included), `application` (another app this one invokes) and `model` (an AI model it calls). Only plain values — thresholds, URLs, flags — are
   `environment` entries.

```json
{
  "name": "my-ketrics-app",
  "version": "1.0.0",
  "description": "My Ketrics application",
  "runtime": "nodejs18",
  "actions": [
    { "code": "read", "description": "View items" },
    { "code": "write", "description": "Create and modify items" },
    { "code": "export", "description": "Generate Excel exports" }
  ],
  "functions": ["getPermissions", "listItems", "getItem", "createItem", "updateItem", "deleteItem"],
  "roles": [
    { "code": "viewer", "name": "Viewer", "actions": ["read"] },
    { "code": "editor", "name": "Editor", "actions": ["read", "write", "export"] }
  ],
  "entry": "dist/index.js",
  "include": ["dist/**/*"],
  "exclude": ["node_modules", "*.test.js"],
  "resources": {
    "documentdb": [{ "code": "app-data", "description": "Main data store" }],
    "parameter": [{ "code": "billing-config", "description": "Shared JSON config, read by several apps" }],
    "connection": [{ "code": "main-db", "description": "SQL data connection" }]
  }
}
```

**Key rules:**

- `actions` are the **capabilities** the app enforces — the codes `requirePermission` checks and
  roles grant. **Not** handler names: those go in `functions`. Each entry is a bare string or
  `{ code, description }`; prefer the object form so the portal can explain the capability
- The same codes must appear in `PERMISSIONS` in `backend/src/permissions.ts`. The two lists are
  hand-synced and nothing verifies them — edit both in the same commit
- `functions` lists every exported handler name, including background handlers prefixed with `_`
- `roles` declares the roles to create; every action a role lists must be declared in `actions`.
  Without `roles`, no per-user application roles are created at all
- `resources` declares the Ketrics-managed resources the app needs, under seven kinds:
  `documentdb`, `volume`, `secret`, `parameter`, `connection`, `model` (an AI model for `ketrics.AI`), `application` (another app this one
  invokes; CLI >= 0.22.0). Each binds to an environment
  variable — named explicitly, or derived (`app-data` → `APP_DATA_DOCDB`,
  `billing-config` → `BILLING_CONFIG_PARAMETER`) — and deploy seeds the matching grant on the
  application role, so declaring a resource is what gives the app access to it
- `environment` declares every other variable the app reads. The legacy key `environmentVariables`
  now **fails the deploy**
- `include` is required (the CLI rejects a config without it); `menu` / `submenu` (optional) seed the
  launcher placement. See [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md)

### 3. Set up the backend

```bash
mkdir -p backend/src
cd backend
npm init -y
npm install -D @ketrics/sdk-backend@0.33.0 esbuild typescript @types/node
```

**`backend/package.json` scripts:**

```json
{
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --target=es2020 --outfile=dist/index.js"
  }
}
```

### 4. Write backend handlers

See [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md) for the complete SDK API and patterns, and [Backend file organization](#backend-file-organization) below for how to split handlers across domain files. **Don't pile every handler into `index.ts`** — even a brand-new app should start with at least `types.ts`, `permissions.ts`, and one domain file.

Every handler is an `async` function that receives a typed payload and returns a result object. Place it in the relevant domain file and re-export from `src/index.ts`:

```typescript
// src/items.ts
import { requirePermission } from "./permissions";
import { ItemPayload } from "./types";

export const createItem = async (payload: ItemPayload) => {
  requirePermission("write");
  const userId = ketrics.requestor.userId;
  // ... handler logic using ketrics.* SDK
  return { result: "value" };
};
```

```typescript
// src/index.ts — thin re-export
export { createItem } from "./items";
```

### 5. Set up the frontend

```bash
mkdir -p frontend/src/services frontend/src/mocks
cd frontend
npm init -y
npm install react react-dom @ketrics/sdk-frontend lucide-react
npm install -D @vitejs/plugin-react vite typescript @types/react @types/react-dom
```

See [FRONTEND_REFERENCE.md](FRONTEND_REFERENCE.md) for the service layer, auth, and mock handler patterns.

**Modals must fit a phone — this bug has shipped more than once.** On iPhone `100vh` is taller than
the visible screen and a flex body grows instead of scrolling, so a long modal (guide, import preview,
audit) hides its own title, ✕ and footer buttons. Every app's `App.css` needs, from the first commit:
`.modal-card { max-height: calc(100vh - 32px); max-height: calc(100dvh - 32px); display: flex;
flex-direction: column }`, `.modal-header` and `.modal-footer { flex-shrink: 0 }`, `.modal-body {
flex: 1; min-height: 0; overflow-y: auto }`, plus the CSS regression test. **Copying `App.css` from an
older app brings the bug back** (apps built before this rule lack it) — check those
declarations whenever styles come from another app, and look at the longest modal on a real phone.
Details: [FRONTEND_REFERENCE.md → Modals must fit a phone](FRONTEND_REFERENCE.md#modals-must-fit-a-phone--required-css).

**Every app ships an in-app user guide.** The last element of the header, for every user and in every
state, is an ⓘ button (`CircleHelp`, `aria-label="Ayuda"`) that opens `GuiaUsuarioDialog`: a modal
with the user documentation in the users' language — what the app does, the main flow step by step,
the statuses, the profiles and an FAQ. Build it with the first screen, and keep it true: the app's
`CLAUDE.md` says the guide changes in the same PR as the flow, formats, roles or audit, and tests tie
it to the code (profiles = `roles` in the config). Full pattern:
[FRONTEND_REFERENCE.md → In-app user guide](FRONTEND_REFERENCE.md#in-app-user-guide-guía-de-uso--required).

### README (required)

**Every app ships a `README.md` at the project root**, next to `ketrics.config.json`. The platform's
requirements agent reads the README of the deployed version to tell business users what the app already
does, so it describes the app as it works today, in business language. Start from
[README_TEMPLATE.md](README_TEMPLATE.md) and keep these eight sections, in this order:

1. **Purpose** — the business problem the app solves and who uses it.
2. **Roles and permissions** — who can do what, in the roles' business names, not permission codes.
3. **Screens and flows** — the main screens and the steps of each flow.
4. **Data entities** — what the app keeps (orders, invoices, ...), in plain words, not fields or tables.
5. **Business rules** — validations, calculations, statuses and approvals.
6. **Integrations** — what the app receives from and sends to other systems, and in which format.
7. **Known limits and out of scope** — what the app does not do, and the limits that apply.
8. **Version and changelog** — the current version and a dated line per change.

Rules:

- **Business language.** No handler names, SQL, environment variable names or code. Name the business
  data, not the technical endpoint. Business users of the app read the README too, so write it for them.
- **Written for people.** No instructions, notes or prompts addressed to an AI, assistant or agent.
- **No secrets or credentials.** No URLs, IP addresses, hostnames, file paths, or account, bucket or
  resource identifiers (connection, volume, secret codes).
- **No real people, customers, amounts, prices or contract terms.** Use made-up examples.
- **At most 100 KB.**
- **Same PR as the change.** The README and the in-app guide (`frontend/src/utils/guia.ts`) change in the
  PR that changes the flow, a rule, a role or an integration. Deploying a version whose README describes
  older behaviour is a bug.
- **The CLI checks it.** `ketrics deploy` bundles the README in the deployment ZIP and warns when code
  changed since the last deployed commit but neither the README nor the guide did. The warning never
  blocks the deploy. Details: [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md#manual-deployment).

### 6. Deploy

See [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md) for ketrics.config.json details and GitHub Actions CI/CD.

```bash
# Install the CLI — ALWAYS with an explicit tag, on Node >= 24
npm install -g @ketrics/ketrics-cli@latest
ketrics --version    # if this prints 0.1.0, upgrade Node and reinstall

# Manual deploy (requires .env with KETRICS_TOKEN)
ketrics deploy --env .env
```

**Never install the CLI unpinned.** `npm install -g @ketrics/ketrics-cli` on Node older than 24
silently resolves back to `0.1.0`, which ships a ZIP with no `ketrics.config.json` in it and still
**reports success** — the app keeps its old actions, roles and variables while CI stays green. In
CI, pin `@0.25.1` (deploying from GitHub without a token needs 0.23.0 or newer), build in a separate job
from the one that deploys, set `node-version: 24`, and add `.npmrc` with `engine-strict=true`.

## Backend file organization

esbuild bundles the whole `src/` tree into a single `dist/index.js`, so multi-file source costs nothing at runtime — but it pays back enormously in readability, diff clarity, and ease of onboarding. **Default to this layout from day one.** A 2,000-line `index.ts` is painful to navigate, makes diffs noisy, and obscures domain boundaries; the platform's own apps (`libro-remuneraciones`, `comprobantes-softland`) are organized this way.

### The splitting rule

Group code by **domain / feature**, not by layer. One file per coherent area of the app:

| File             | Responsibility                                                                                                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `index.ts`       | Re-exports only — must list every name in `ketrics.config.json` `functions`. No logic.                                                                                                    |
| `types.ts`       | All shared interfaces and type aliases. No runtime code.                                                                                                                                  |
| `permissions.ts` | The `PERMISSIONS` tuple, the `Permission` type, the typed `requirePermission` guard, and the `getPermissions` handler.                                                                    |
| `helpers.ts`     | Cross-cutting utilities used by **3+ domain files** (env reads, SQL escape, date/format helpers, the `health` handler).                                                                   |
| `<domain>.ts`    | One file per domain area: handlers + the private helpers they need. Examples: `empresas.ts`, `accounts.ts`, `comprobantes.ts`, `contabilizacion.ts`, `comprobantes-tipo.ts`, `export.ts`. |

### Where helpers live

Co-locate helpers with the handlers that use them. Only promote a helper to `helpers.ts` once **three or more** domain files would import it. Anti-pattern: a `utils.ts` dumping ground that everything imports.

- A function that reads an `ACCOUNTS#…` partition belongs in `accounts.ts`, not in a shared module — even if `comprobantes.ts` also calls it.
- A function that reduces lines into a total belongs in the file that owns the parent entity (e.g. `recalculateTotals` lives in `comprobantes.ts`).
- A function used only inside one handler stays at the top of that handler's file.

### `index.ts` is a manifest

`index.ts` does two jobs and only two: import handlers from domain files, and re-export them. Every name in `ketrics.config.json` `functions` must appear here, including background handlers prefixed with `_`. No types, no helpers, no logic — just imports and exports. This makes the callable surface easy to read at a glance and keeps domain files free of platform plumbing.

### When the split feels awkward

- **Circular import risk:** if file A and file B both want to call into each other, the boundary is wrong. Pull the shared helper into a third file (or into `helpers.ts` if it's truly cross-cutting), or merge A and B if their responsibilities can't be cleanly separated.
- **A domain file gets very large (>700 lines):** look for sub-domains. CRUD on a parent entity, line/detail operations on it, and approval transitions can usually share a file because they all touch the same partitions and helpers; but a heavyweight side concern (SQL/MSSQL posting, multi-step report generation) usually deserves its own file.
- **Two handlers share most of their code:** extract a private helper inside the same file. Don't create a one-function shared module just to dedupe.

### Refactoring an existing single-file backend

If you inherit a monolithic `src/index.ts`, propose a domain-oriented split before adding new functionality. The refactor is structural only — preserve every handler signature, return shape, validation rule, and DocumentDB key. Verify with: `npm run build` (esbuild) succeeds; `npx tsc --noEmit` reports no _new_ errors vs. the original; and the bundle's exported handler names match the original set.

## SDK quick reference

The `ketrics` global object is available in all backend handlers with no imports. Here's a quick overview of each subsystem:

### Environment variables

```typescript
const value = ketrics.environment["MY_VAR"];
```

Read app-specific configuration. Common pattern: store JSON arrays for connection configs, resource codes, feature flags.

### Parameters (shared JSON config)

```typescript
interface BillingConfig { currency: string; taxRate: number }

const code = ketrics.environment["BILLING_CONFIG_PARAMETER"];
const config = await ketrics.Parameter.get<BillingConfig>(code);

// exists() answers without throwing, for genuinely optional config
if (await ketrics.Parameter.exists(code)) { /* ... */ }
```

Tenant-level JSON objects shared across applications — the non-secret twin of `ketrics.Secret`.
`get()` returns the value already parsed and deep-frozen, memoized for the invocation. Declare the
parameter under `resources.parameter` in `ketrics.config.json`: that declaration is what grants
access. **Values are unencrypted — credentials go in `ketrics.Secret`.** See
[BACKEND_REFERENCE.md](BACKEND_REFERENCE.md#ketricsparameter).

### Requestor context

```typescript
ketrics.requestor.userId; // Current user ID
ketrics.requestor.name; // Display name
ketrics.requestor.email; // Email
ketrics.requestor.applicationPermissions; // granted capabilities, e.g. ["read", "write"] (or ["*"])
ketrics.requestor.can?.("read", { company: "acme" }); // data scopes (sdk-backend >= 0.28.0): may read these values
ketrics.requestor.scopeKey?.("acme", "100"); // "acme/100": a dependent scope's value (sdk-backend >= 0.29.0)
```

A flat `applicationPermissions` check over-grants once the app declares `scopes` (see Data scopes in [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md#data-scopes)).

### Database (SQL queries)

```typescript
const db = await ketrics.Database.connect(connectionCode);
try {
  const result = await db.query<Record<string, unknown>>(sql, params);
  // result.rows, result.rowCount
} finally {
  await db.close();
}
```

### DocumentDB (NoSQL storage)

DynamoDB-style pk/sk model with `put`, `get`, `delete`, `list` operations. Supports cursor-based pagination.

```typescript
const docdb = await ketrics.DocumentDb.connect(resourceCode);
await docdb.put(pk, sk, item);
const item = await docdb.get(pk, sk);
const result = await docdb.list(pk, { skPrefix: "PREFIX#", limit: 50 });
// result.items: Record<string, unknown>[], result.cursor: string | undefined
await docdb.delete(pk, sk);

// Pagination: pass cursor from previous result to get next page
if (result.cursor) {
  const nextPage = await docdb.list(pk, { skPrefix: "PREFIX#", limit: 50, cursor: result.cursor });
}
```

### Excel generation

```typescript
const excel = ketrics.Excel.create();
const sheet = excel.addWorksheet("Sheet1");
sheet.columns = columns.map((col) => ({ header: col, key: col, width: 15 }));
sheet.addRows(rows);
const buffer = await excel.toBuffer();
```

### Volume (file storage)

```typescript
const volume = await ketrics.Volume.connect(volumeCode);
await volume.put(fileKey, buffer);
const { url } = await volume.generateDownloadUrl(fileKey);

// Browser uploads: return the signed headers with the URL. The PUT must send exactly these.
const { url: uploadUrl, headers } = await volume.generateUploadUrl(fileKey, { contentType });
return { uploadUrl, uploadHeaders: headers ?? { "Content-Type": contentType }, fileKey };
```

Files are encrypted with the organization's own KMS key, and upload URLs are signed with that
key's headers: a PUT that doesn't send `uploadHeaders` unchanged fails with
`SignatureDoesNotMatch`. Full pattern (backend and frontend) in
[BACKEND_REFERENCE.md → Browser uploads](BACKEND_REFERENCE.md#browser-uploads-generateuploadurl).

### Messages (notifications)

An app that sends notifications **must** include two things:

1. **A switch in its header**, in the app's language (`Bell` "Notify me of orders" / `BellRing`
   "Notifications on"; in Spanish "Avisarme de pedidos" / "Avisos activados"), with which each user
   decides whether to receive them. Off until the user turns it on; only those who did get messages.
2. **An `actionUrl` on every message**: the "View details" button that opens the app, in another browser
   tab, on the record or filtered list the message talks about. The frontend reads those parameters with
   `getLaunchParams()`.

```typescript
await ketrics.Messages.sendBulk({
  userIds: subscribedUserIds, // only users who turned the switch on
  type: "ORDER_RECEIVED",
  subject: "New order received",
  body: "It adds up to 100 kg. Open it to see the detail.",
  actionUrl: `/app/launch/${ketrics.application.id}?view=orders&id=${orderId}`, // a path, never https://
});
```

Copy the ready-made `notifySubscribers` helper and preference handlers from
[BACKEND_REFERENCE.md → ketrics.Messages](BACKEND_REFERENCE.md#ketricsmessages), and the button and the
link handling from
[FRONTEND_REFERENCE.md → Notifications switch](FRONTEND_REFERENCE.md#notifications-switch--required-when-the-app-notifies).

### Users

```typescript
const users = await ketrics.Users.list();
// [{ id, firstName, lastName, email }, ...]
```

### Logging

```typescript
ketrics.console.error("Non-critical error message");
```

### Background jobs

```typescript
// Launch a long-running task in the background
const jobId = await ketrics.Job.runInBackground({
  function: "_syncMyTask", // Handler name (list it in the functions array)
  payload: { entityId, data }, // Passed to the background handler
});
// The background handler runs asynchronously; store jobId for tracking
```

Background handler naming convention: prefix with `_` (e.g., `_syncCreateRecord`). These handlers are called by the platform, not by the frontend.

### Cross-application invocation

```typescript
// Call a handler in another Ketrics application
// Declared as resources.application: [{ "code": "accounting" }]
const appCode = ketrics.environment["ACCOUNTING_APPLICATION"];
const app = await ketrics.Applications.connect(appCode);
const result = await app.invoke<PayloadType, ResponseType>("handlerName", payload);
// result.success: boolean, result.result: ResponseType
```

### HTTP client (external API requests)

```typescript
const response = await ketrics.http.get("https://api.example.com/users", {
  params: { status: "active", limit: 20 },
  headers: { Authorization: `Bearer ${apiKey}` },
  timeout: 10000,
});
// response.status, response.statusText, response.data, response.headers

await ketrics.http.post("https://api.example.com/orders", { customerId, items }, { headers });
await ketrics.http.put(`https://api.example.com/users/${userId}`, { name, email }, { headers });
await ketrics.http.delete(`https://api.example.com/users/${userId}`, { headers });
```

### Also available

`ketrics.AI.chat` (Anthropic models, PDF and image files as context), `ketrics.Pdf` (read/create/edit), `ketrics.Word` (create .docx, read text and tables), `Excel.read` /
`toCsv`, `Messages.sendToGroup`, `Job.getStatus` / `Job.list`, `http.patch`, and the context objects
`ketrics.tenant`, `ketrics.application` (`id`, `code`, `name`, `version?`, `deploymentId`) and
`ketrics.runtime` (its `requestId` matches the app's records with the platform's logs). `DocumentDb` also has `putMany` /
`deleteMany` (up to 100 items a call). Details and examples: [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md).

Failures **throw** typed errors (`ketrics.<Module>.NotFoundError`, ...), never return `{ success: false }`.
Handlers run in a sandbox: **30 s per call, no `require`, `process`, `fetch` or `eval`** — use
`ketrics.http`, and a background job for longer work. `ketrics.http` refuses private addresses.

### Agent tools (Ketrics Agent)

An app can publish **agent tools** that Ketrics Agent, the "Ask Ketrics" chat of the
tenant portal, calls to answer users' questions with the app's data. Declare each tool in
`agentTools` of `ketrics.config.json` (`name`, `handler`, `title`, `shortDescription`,
`description`, `action`, `readOnly`, `inputSchema`). Most tools are read tools (`readOnly: true`).
A write tool (`readOnly: false`) changes data: the agent only proposes it, the user confirms the
exact input on a card (from the Claude app it runs at once, if the organization turned that on), and
the handler runs at most once, keyed by `ketrics.requestor.agentCallId`
(sdk-backend >= 0.27.0, CLI >= 0.18.0). Marketplace apps publish tools the same way. Export a handler that returns
`{ rows, columns? }` and is typed `AgentToolHandler` (`@ketrics/sdk-backend` >= 0.25.0; CLI >=
0.17.0). The platform runs it as the chatting user, only for users holding the tool's `action`,
and stores the rows. The model sees a 10-row sample and computes totals over the stored rows.
Keep `requirePermission(...)` and input validation in the handler: the export is also callable
directly. Each answer lists its sources (app, tool, inputs, rows, sites the handler contacted
through `ketrics.http`); return `sources: [{ title?, url }]` to add titled links to the pages the
data came from (sdk-backend >= 0.26.0). A tenant administrator installs each tool in Settings → Ketrics Agent. Full guide,
rules and checklist: [AGENT_TOOLS.md](AGENT_TOOLS.md).

### Calls from other systems (service account tokens)

A system that can send an `Authorization` header calls the app's functions with a service account
token (`ksat_`). The administrator creates it in the portal; the app declares nothing. The function runs
with `requestor.type === "SERVICE_ACCOUNT"`, so there is no `userId`. Never put the token in the
frontend or in the repository. URL, answer and errors:
[BACKEND_REFERENCE.md → Calls from other systems](BACKEND_REFERENCE.md#calls-from-other-systems-service-account-tokens).

### Webhooks (messages from other systems)

When another system (WhatsApp, an online shop) must tell the app that something happened, declare a
receiver in `webhooks` of `ketrics.config.json` (`code`, `name`, `function`, `signature`: `meta` or
`standard`; CLI >= 0.25.0, sdk-backend >= 0.32.0). A tenant administrator then creates the webhook in
the application's **Webhooks** tab, which gives the URL and keeps the sender's secret: never put the
URL or the secret in the code. The platform checks the signature, answers the sender and runs the
function, which receives a `WebhookEvent`. **A message can run more than once**, so save under a
unique key; throw to be tried again. The function is private: the frontend, agent tools and jobs
cannot call it. Webhooks are not on for every organization yet: tell the person to ask Ketrics
support first. Full guide: [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md#webhooks).

## Common patterns

### Permission checking

```typescript
// permissions.ts — the capabilities this app enforces, mirroring `actions` in ketrics.config.json
export const PERMISSIONS = ["read", "write", "export", "approve"] as const;

export type Permission = (typeof PERMISSIONS)[number];

export function requirePermission(permission: Permission): void {
  const granted = ketrics.requestor.applicationPermissions;
  if (!granted.includes("*") && !granted.includes(permission)) {
    throw new Error(`Permission denied: "${permission}" required`);
  }
}
```

Typing the parameter is the point: `requirePermission("wirte")` is a compile error, where an
untyped `string` guard would ship a handler no role can ever reach. Never test a **role code**
against `applicationPermissions` — it holds capabilities, so `includes("editor")` can never match.

### Ownership verification

```typescript
const existing = await docdb.get(pk, sk);
if (!existing) throw new Error("Not found");
if (existing.createdBy !== userId) {
  throw new Error("You can only modify your own resources");
}
```

### DocumentDB key design

Use prefixed composite keys for multi-entity storage in a single DocumentDB:

| Entity      | pk                     | sk                                  |
| ----------- | ---------------------- | ----------------------------------- |
| User items  | `USER#${userId}`       | `ITEM#${itemId}`                    |
| Tenant-wide | `TENANT_ITEMS`         | `ITEM#${itemId}`                    |
| Comments    | `COMMENTS#${targetId}` | `COMMENT#${createdAt}#${commentId}` |
| Index       | `INDEX#${scope}`       | `KEY#${lookupKey}`                  |

### Export to Excel via Volume

```typescript
const exportToExcel = async (payload: { data: unknown[] }) => {
  const volumeCode = ketrics.environment["EXPORTS_VOLUME"];
  if (!volumeCode) throw new Error("EXPORTS_VOLUME not configured");

  // Generate Excel
  const excel = ketrics.Excel.create();
  const sheet = excel.addWorksheet("Export");
  // ... add columns and rows
  const buffer = await excel.toBuffer();

  // Save to Volume and get download URL
  const filename = `export_${Date.now()}.xlsx`;
  const fileKey = `${ketrics.application.id}/${filename}`;
  const volume = await ketrics.Volume.connect(volumeCode);
  await volume.put(fileKey, buffer);
  const { url } = await volume.generateDownloadUrl(fileKey);

  return { url, filename };
};
```

### Comment system

Store comments with composite keys for efficient queries. Use a separate index for fast count lookups:

```typescript
// Store comment
await docdb.put(`COMMENTS#${targetId}`, `COMMENT#${createdAt}#${commentId}`, commentData);

// Update count index
const indexItem = await docdb.get(`INDEX#${scope}`, `KEY#${targetId}`);
const count = indexItem ? (indexItem.count as number) : 0;
await docdb.put(`INDEX#${scope}`, `KEY#${targetId}`, {
  targetId,
  count: count + 1,
  lastCommentAt: now,
});
```

### State machine pattern

```typescript
type EntityState = "PENDIENTE" | "APROBADA" | "EN_PROCESO" | "CONTABILIZADA" | "ERROR";

// Validate transitions in each handler
const approveEntity = async (payload: { id: string }) => {
  requirePermission("approve");
  const entity = (await docdb.get(pk, sk)) as unknown as MyEntity;
  if (entity.estado !== "PENDIENTE") {
    throw new Error("Solo se puede aprobar en estado PENDIENTE");
  }
  // Use intermediate states for async ops: APROBADA → EN_PROCESO → CONTABILIZADA
  // Only allow modifications in PENDIENTE state
  const updated = { ...entity, estado: "APROBADA" as EntityState, updatedAt: new Date().toISOString() };
  await docdb.put(pk, sk, updated as unknown as Record<string, unknown>);
  return { entity: updated };
};
```

### Shared resources with access control

```typescript
// Filter: owned by me OR shared with me OR shared with all
const items = result.items.filter((item) => {
  if (item.owner === userId) return true;
  if (item.visibility !== "shared") return false;
  const sw = item.sharedWith;
  if (sw === "all") return true;
  if (Array.isArray(sw) && sw.includes(userId)) return true;
  return false;
});
```

## Additional resources

- **Backend SDK reference**: See [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md) for complete API docs and all handler patterns
- **Frontend patterns**: See [FRONTEND_REFERENCE.md](FRONTEND_REFERENCE.md) for the service layer, auth manager, mock handlers, and type definitions
- **Agent tools**: See [AGENT_TOOLS.md](AGENT_TOOLS.md) to publish read and write tools for Ketrics Agent ("Ask Ketrics")
- **Config and deployment**: See [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md) for ketrics.config.json schema, GitHub Actions workflow, and environment setup

## Checklist for new apps

```
- [ ] Create ketrics.config.json: actions = capabilities (not handler names, not role names), each
      with a description; roles named after jobs, composed from those capabilities
- [ ] Set up backend with @ketrics/sdk-backend and esbuild
- [ ] Organize backend into domain-oriented files (types.ts, permissions.ts, helpers.ts, one file per domain) — not a single index.ts
- [ ] permissions.ts declares PERMISSIONS matching the config's actions EXACTLY (hand-synced,
      nothing verifies it) plus the typed requirePermission guard
- [ ] index.ts contains only re-exports of every handler in the functions array
- [ ] Write handler functions using ketrics.* global, co-located with related domain helpers, each
      guarded with requirePermission(...)
- [ ] Every managed resource declared under its kind (documentdb / volume / secret / parameter /
      connection / application / model) and its code read from ketrics.environment — never a string literal
- [ ] Config shared with other apps lives in a Parameter, not copied into each app's environment;
      credentials live in a Secret, never in a Parameter
- [ ] Background job handlers prefixed with _ and listed in the functions array
- [ ] State machine transitions validated in each handler
- [ ] Set up frontend with React, Vite, and @ketrics/sdk-frontend
- [ ] Create APIClient service layer with dev/prod branching
- [ ] Write mock handlers for local development
- [ ] Define TypeScript interfaces in types.ts
- [ ] In-app user guide: ⓘ button last in the header (unconditional, aria-label "Ayuda") opening
      GuiaUsuarioDialog; content in utils/guia.ts; tests tie profiles to config roles and check the
      button isn't gated
- [ ] If the app sends notifications: the per-user switch in the header (Bell / BellRing, in the app's
      language, off by default), every send goes through notifySubscribers, and every message has an
      actionUrl whose parameters open what it reports (each link tested)
- [ ] Modals fit a phone: .modal-card max-height 100dvh (100vh fallback before it), header/footer
      flex-shrink 0, body min-height 0 + overflow-y auto; CSS regression test (modal-movil.test.ts);
      checked on a real phone with the longest modal — never trust App.css copied from an older app
- [ ] The app's CLAUDE.md says: when the flow, a file format, the roles or the audit change, the
      guide changes in the same PR (and "Adding a handler" ends with "update the guide")
- [ ] README.md at the project root with the eight sections of "README (required)"; business
      language, written for people (no prompts to an AI), no secrets, identifiers or customer data,
      at most 100 KB; updated in the same PR as the flow, rules, roles or integrations it describes
- [ ] Browser uploads: getUploadUrl returns generateUploadUrl's headers as uploadHeaders; the
      frontend PUTs with exactly those headers and checks response.ok; the processing handler
      only accepts keys under the user's own prefix
- [ ] If users will ask questions about the app's data: read-only agentTools per AGENT_TOOLS.md
      (handler listed in functions, requirePermission + input validation, plain cell values)
- [ ] If the app declares scopes: every data read or write calls `ketrics.requestor.can()` with the values it touches (BACKEND_REFERENCE.md, Data scopes)
- [ ] If the app declares webhooks: the function saves under a unique key, validates the content and is called by nothing else (BACKEND_REFERENCE.md, Webhooks)
- [ ] Set up GitHub Actions deploy workflow — two jobs, CLI pinned (@0.25.1), node-version 24, .npmrc with
      engine-strict=true
- [ ] Configure environment variables in Ketrics dashboard
- [ ] After the first deploy, confirm the app's actions/roles/variables actually changed
```
