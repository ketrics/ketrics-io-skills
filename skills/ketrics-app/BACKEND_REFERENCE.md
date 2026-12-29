# Backend SDK Reference

Complete reference for the `ketrics` global object and backend handler patterns. The `ketrics` object is automatically available in all backend handlers — no imports needed. Types come from `@ketrics/sdk-backend` (devDependency).

## Handler function pattern

Every handler is an async function that takes a typed payload and returns a result. Handlers are exported by name from `backend/src/index.ts` and listed in the `functions` array in `ketrics.config.json`. (The `actions` array is something different — it holds the capabilities the app enforces, not handler names. See `CONFIG_AND_DEPLOY.md`.)

```typescript
interface MyPayload {
  id: string;
  name: string;
}

const myHandler = async (payload: MyPayload) => {
  requirePermission("write"); // capability check
  const { id, name } = payload;

  // Validate input
  if (!id) throw new Error("id is required");
  if (!name?.trim()) throw new Error("name is required");

  // Get requestor context
  const userId = ketrics.requestor.userId;
  if (!userId) throw new Error("User context is required");

  // ... handler logic ...

  return { item: { id, name } };
};

export { myHandler };
```

## ketrics.environment

Read application environment variables. Declare each one in `ketrics.config.json` under `environment` — on deploy, any declared variable that does not yet exist is created with an empty value for an admin to fill in the Ketrics dashboard. (The key is `environment`; the old `environmentVariables` name now fails the deploy outright.) Variables bound to a `resources` entry are declared implicitly and need no `environment` entry of their own.

```typescript
// Simple string value
const apiKey = ketrics.environment["API_KEY"];

// JSON-encoded config
const raw = ketrics.environment["DB_CONNECTIONS"];
const connections: { code: string; name: string }[] = JSON.parse(raw);
```

### Never hardcode resource codes

DocumentDB, Volume, Secret, Parameter and Connection codes differ per tenant and per environment. They must **never** appear as string literals in handler code — read them from `ketrics.environment`, and **never fall back to a hardcoded default**.

```typescript
// ❌ never — hardcoded code, and a literal fallback is just as bad
const docdb = await ketrics.DocumentDb.connect("app-data");
const code = ketrics.environment["APP_DATA_DOCDB"] || "default-store";

// ✅ always — read the code from the environment, fail loudly if missing
const docdb = await ketrics.DocumentDb.connect(ketrics.environment["APP_DATA_DOCDB"]);
```

Define a small accessor in `helpers.ts` for each resource so the env-var name lives in exactly one place and a missing value fails with a clear message:

```typescript
// helpers.ts
function requireEnv(name: string): string {
  const value = ketrics.environment[name];
  if (!value) throw new Error(`Environment variable ${name} is not configured`);
  return value;
}

// One accessor per resource — the name matches the resource `code` in ketrics.config.json
export const getDocDbCode = (): string => requireEnv("APP_DATA_DOCDB");
export const getExportsVolumeCode = (): string => requireEnv("EXPORTS_VOLUME");
export const getMainDbConnectionCode = (): string => requireEnv("MAIN_DB_CONNECTION");
export const getBillingConfigCode = (): string => requireEnv("BILLING_CONFIG_PARAMETER");
```

Common environment variables:

- `*_DOCDB` — DocumentDB resource code (one env var per DocumentDB resource)
- `*_VOLUME` — Volume resource code (one env var per Volume)
- `*_SECRET` — Secret resource code (one env var per Secret)
- `*_PARAMETER` — Parameter resource code (one env var per Parameter)
- `*_CONNECTION` — SQL data connection code (one env var per Connection)
- `DB_CONNECTIONS` — JSON array of `{code, name}` when the app offers a connection dropdown
- `*_APPLICATION` — code of another application, for cross-app invocation (one env var per application)
- `*_MODEL` — alias of an AI model, for `ketrics.AI` (one env var per use)

### Environment variable, or Parameter?

Both carry configuration, and the split is about **scope and shape**:

- **`environment`** — a single string, private to this application, edited per application in the
  portal. Right for a threshold, a base URL, a feature flag, and for the resource codes above.
- **`ketrics.Parameter`** — a JSON **object**, owned by the tenant and read by **several
  applications**. Right for a shared chart of accounts, tax tables, a company registry: edit once,
  every app that declares the parameter sees the change on its next invocation.

Neither is for credentials. Those go in `ketrics.Secret`, which is encrypted.

## ketrics.Parameter

Shared, **unencrypted** JSON configuration — the non-secret twin of `ketrics.Secret`. A parameter
is a tenant-level JSON object that several applications can read, so config that would otherwise
be copied into each app's environment lives in one place.

Requires `@ketrics/sdk-backend` >= 0.17.0 — that release added the typings. If `tsc` reports that
`Parameter` does not exist on the `ketrics` object, the devDependency is older.

```typescript
const config = await ketrics.Parameter.get(ketrics.environment["BILLING_CONFIG_PARAMETER"]);
console.log(config.currency);
```

`get()` returns the value **already parsed** — not a string, so no `JSON.parse` at the call site.
Type it with the generic:

```typescript
interface BillingConfig {
  currency: string;
  taxRate: number;
  paymentTerms: { code: string; days: number }[];
}

const config = await ketrics.Parameter.get<BillingConfig>(getBillingConfigCode());
```

`exists()` answers without throwing, for genuinely optional config:

```typescript
const code = ketrics.environment["FEATURE_FLAGS_PARAMETER"];
const flags = (await ketrics.Parameter.exists(code))
  ? await ketrics.Parameter.get<FeatureFlags>(code)
  : DEFAULTS;
```

It returns `false` both when the parameter does not exist and when the app has no grant for it —
the two are deliberately indistinguishable, so an app cannot probe for codes outside its scope.

### Declare the parameter in ketrics.config.json

Access is granted by declaration, not by knowing the code:

```json
"resources": {
  "parameter": [
    { "code": "billing-config", "description": "Currency, tax rate and invoice terms" }
  ]
}
```

Deploy binds it to `BILLING_CONFIG_PARAMETER` (derived, so it needs no `environment` entry) and
seeds `parameter:billing-config` on the application role. Reading a parameter the app never
declared throws `AccessDeniedError`. As with every resource, read the code from the environment —
never a string literal.

### The returned object is frozen, and memoized per invocation

- **Deep-frozen.** Mutating any level of the returned object fails (silently in sloppy mode,
  with a `TypeError` under `"use strict"`). Copy before changing anything locally:
  `const local = { ...config, currency: "USD" };`
- **Memoized for the invocation.** A successful `get()` is cached, so reading the same parameter
  in five helpers costs one lookup and returns the same object. The flip side: a parameter edited
  while an invocation is running is not observed until the next invocation. Failed lookups are
  never cached, so a denial cannot outlive the grant that fixed it.

Cache it in a module-level variable only if you understand the consequence — the sandbox may reuse
a warm process across invocations, so a hand-rolled cache can outlive the memo and go stale.

### Error handling

```typescript
try {
  const config = await ketrics.Parameter.get<BillingConfig>(getBillingConfigCode());
  return { taxRate: config.taxRate };
} catch (error) {
  if (error instanceof ketrics.Parameter.NotFoundError) {
    throw new Error("Billing configuration has not been created for this tenant");
  }
  if (error instanceof ketrics.Parameter.AccessDeniedError) {
    throw new Error("This application is not granted access to the billing configuration");
  }
  throw error;
}
```

| Error | Thrown when |
|-------|-------------|
| `ketrics.Parameter.NotFoundError` | No parameter with that code exists in the tenant |
| `ketrics.Parameter.AccessDeniedError` | The app has no grant for it — usually a missing `resources.parameter` declaration |
| `ketrics.Parameter.InvalidJsonError` | The stored value is not a JSON object (only possible for a record written outside the API) |

Every error carries `parameterCode`, `operation` and `timestamp`, and `ketrics.Parameter.isError`
/ `isErrorType` are available as type guards.

### Limits and the security rule

- The value must be a JSON **object** — arrays, scalars and `null` are rejected at write time.
- Serialized value: max **64 KiB**. Parameters per tenant: **100** (1000 on Enterprise).
- **Values are stored in plaintext and are returned by the API.** Anyone holding
  `parameter:DescribeParameter` for a matching pattern can read one. **Credentials, API keys and
  tokens belong in `ketrics.Secret`, never in a Parameter.**

## ketrics.requestor

Context about the authenticated user making the request.

```typescript
ketrics.requestor.userId; // string — User ID
ketrics.requestor.name; // string — Display name
ketrics.requestor.email; // string — Email address
ketrics.requestor.applicationPermissions; // string[] — granted capabilities, e.g. ["read", "write"] (or ["*"])
ketrics.requestor.type; // "USER" | "SERVICE_ACCOUNT"
ketrics.requestor.isCrossApp; // true when reached through ketrics.Applications...invoke()
ketrics.requestor.sourceApplicationCode; // calling app's code, only when isCrossApp
ketrics.requestor.viaAgent; // true when Ketrics Agent or Claude called it as a tool, with agentTool and agentChannel ("ask_ketrics" | "mcp"); see AGENT_TOOLS.md
ketrics.requestor.viaWebhook; // true when a webhook message started the run (sdk-backend >= 0.32.0)
```

`userId` and `email` exist **only when `type` is `"USER"`**, so both are optional in the types (use `ketrics.requestor.userId!` only in handlers a user always calls). A service account carries `serviceAccountId` and `serviceAccountCode` instead. A handler that stores or compares an owner must decide what a service account (or a cross-app call) means: reject it, or key it by `serviceAccountId`.

`applicationPermissions` holds the **capabilities** the requestor was granted through their roles — the same codes declared in `actions` in `ketrics.config.json` — or `["*"]` for full access. Check against a capability, never against a role code.

### Permission checking pattern

`permissions.ts` owns the app's capability list and a single typed guard:

```typescript
// permissions.ts

/** The permissions this application enforces. Keep in sync with `actions` in ketrics.config.json. */
export const PERMISSIONS = ["read", "write", "export", "approve"] as const;

export type Permission = (typeof PERMISSIONS)[number];

export function requirePermission(permission: Permission): void {
  const granted = ketrics.requestor.applicationPermissions;
  if (!granted.includes("*") && !granted.includes(permission)) {
    throw new Error(`Permission denied: "${permission}" required`);
  }
}
```

```typescript
// Usage: call at the start of handlers — different handlers require different capabilities
const createItem = async (payload: CreatePayload) => {
  requirePermission("write"); /* ... */
};
const approveItem = async (payload: ApprovePayload) => {
  requirePermission("approve"); /* ... */
};
const exportItems = async (payload: ExportPayload) => {
  requirePermission("export"); /* ... */
};
```

Named sugar is fine where it reads better, as long as it goes through the guard:

```typescript
export const requireApprove = () => requirePermission("approve");
```

`PERMISSIONS` is per-application: declare the capabilities *your* handlers enforce. The four above are a common starting set, not a fixed vocabulary — an app whose handlers must distinguish reverting a posted document from approving one declares a `revert` capability too. Whatever you choose, the same codes must appear in `actions` in `ketrics.config.json`; the two lists are hand-synced and nothing verifies them.

#### Why the parameter is typed

`requirePermission` takes a `Permission`, not a `string`, so a typo is a **compile error**:

```
error TS2345: Argument of type '"wirte"' is not assignable to parameter of type
'"read" | "write" | "export" | "approve"'.
```

With an untyped `requireAction(action: string)`, `requireAction("wirte")` compiles happily and produces a handler **no role can ever reach**: nobody is granted `wirte`, so every call throws, and nothing anywhere reports a problem. It surfaces months later as "that button doesn't work".

#### Never check a role code

The older convention defined one helper per role — `requireEditor()` testing `applicationPermissions.includes("editor")`. That compares an **action list against a role name** and can never match, so the handler is dead for every user. `applicationPermissions` contains capabilities; roles are how capabilities get granted, and their codes never appear in it.

Capabilities are also what make partial combinations possible: with `read`/`write`/`export`/`approve` as the atoms, a role can grant `approve` without `write`. Role-named actions collapse `roles` into a 1:1 restatement of `actions` and force a code change every time someone needs a new combination.

### Data scopes

An application can declare **data scopes** in `ketrics.config.json` (see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md#data-scopes)): a scope narrows the data a role reaches, for example to the companies a user may see. The requestor then carries what the platform granted, and the application checks it with `can()` and `hasAction()`. These helpers are advisory: the platform does not enforce them, so every data path must call `can()` itself. Requires `@ketrics/sdk-backend` >= 0.28.0 (`scopeKey` >= 0.29.0, `PLATFORM_LIST` >= 0.30.0). Grants are built one per (assignment, role) pair, roles held through groups included, and never merged. For rollout, the PAT rule and the source format, see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md#data-scopes).

```typescript
ketrics.requestor.grants;                                 // DataScopeGrant[] | undefined: one per (assignment, role) pair
ketrics.requestor.hasAction?.("read");                    // boolean | undefined: holds "read" in some grant, for any values
ketrics.requestor.can?.("read", { company: ["acme"] });   // boolean | undefined: may read these values
```

```typescript
interface DataScopeGrant {
  actions: string[];                                        // bare action names, or ["*"]
  scopes: { [scopeCode: string]: string[] | "*" };          // every declared scope -> allowed keys, or "*"
}
```

**A data scope is not a database boundary.** It narrows what the application chooses to do with a user's request. The connection's login still reaches all of the data it is allowed to reach, whatever the application checks, and any code path that does not call `can()` can read all of it. The only hard separation at the database is **separate connections with separate logins**, each bound to the data it may see. On managed Aurora databases, use database roles instead.

#### Dependent scopes: composite keys

A scope declared with `dependsOn` is a child of another scope (for example a cost center under a company). Its keys are **composite**: `PARENT/CHILD`, for example `ACME/300`. Build one with `ketrics.requestor.scopeKey(parent, child)`, which joins the two with `/` and throws when the parent contains `/`. Only the first `/` splits, so a child key may contain `/`.

A grant element `PARENT/*` allows every child of `PARENT`, including children added later. `can()` matches it by prefix: a requested value that starts with `PARENT/` and is longer than it. Always check the child **together with its parent**, so a child cannot be read under a parent the user does not hold:

```typescript
const cost = ketrics.requestor.scopeKey?.(company, costCenter);
if (cost === undefined) throw new Error("This runtime does not support dependent scopes");
const allowed = ketrics.requestor.can?.("read", { company, "cost-center": cost }) === true;
```

`scopeKey` is `undefined` on a runtime that predates it: refuse the request rather than building the key by hand.

#### Lists from a function: `PLATFORM_LIST`

A scope declared with `"values": { "function": "listCostCenters" }` takes its selectable values from that function (see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md#lists-from-a-function)). The assignment screen calls it live; the platform never calls it to build grants. It takes no input and returns at most 5,000 entries within 10 seconds:

```typescript
export async function listCostCenters() {
  // No input. Must not depend on who calls it: the caller is the platform.
  const rows = await db.query("SELECT company, code, name FROM cost_centers");
  return rows.map((r) => ({ parent: r.company, key: r.code, label: r.name }));
}
```

During that call `ketrics.requestor.type` is `"PLATFORM_LIST"`: no user, no service account, `grants` and `applicationPermissions` are `[]`, and `can()` and `hasAction()` return `false`. The run is read-only and uses the application's own resource access. **The function is private**: any direct call (HTTP, agent tool, Claude connection, another application, a job) is refused with `403 FUNCTION_INTERNAL_ONLY`, so keep it out of every other route and never use it as an agent tool handler.

**Older runtimes.** On a runtime without these members, `grants`, `can?.()` and `hasAction?.()` are `undefined`. Allow an access only when the result is `=== true`. Never test `=== false` or `!== false`, and never use `?? true`, because `undefined` would then allow. An application that declares scopes should refuse the request when `grants` is `undefined`:

```typescript
const requestor = ketrics.requestor;
if (requestor.grants === undefined) {
  throw new Error("Data scopes are not supported by this runtime");
}
const canRead = (company: string): boolean =>
  requestor.can?.("read", { company }) === true;
```

#### `can(action, values)`: the check for data

`can()` is the check for data. Call it with the values a request touches, before any read or write. It returns `true` only when all of these hold:

- `values` names **at least one** declared scope code. `can("read")`, `can("read", undefined)` and `can("read", {})` are all `false`.
- Every value is allowed by the **same** grant as the action. Values from one grant and the action from another never combine.
- A scope code that the grant does not have (misspelled or undeclared) returns `false`.
- A value is a non-empty string, or a non-empty array of strings. Anything else returns `false`.
- It never throws.

Naming only some codes checks only those codes. A scope that the query depends on but `can()` does not name is **not checked**, so name every declared scope the query depends on.

**The invariant.** The values passed to `can()` must be exactly the values the read or write is limited to. Use one of two shapes:

1. The query's `WHERE` clause uses only the checked values.
2. The application reads first, then checks each row's own scope value before it returns or changes the row.

Two dangers break this invariant:

- **Checking one field and querying by another.** Checking `company`, then reading by `invoiceId`, returns an invoice that belongs to another company.
- **A filter that names only some declared scopes.** If the query depends on a second scope that `can()` does not name, that scope is never checked.

Shape 1, where `payload.companies` lists the companies to read and the query uses only the companies that passed the check:

```typescript
const allowed = payload.companies.filter(
  (company) => ketrics.requestor.can?.("read", { company }) === true,
);
const result = await db.query<Record<string, unknown>>(
  "SELECT id, company, amount FROM invoices WHERE company = ANY($1)",
  [allowed],
);
```

Shape 2, where the application reads the rows first and checks each row's own company before returning it:

```typescript
const stored = await db.query<{ id: string; company: string; amount: number }>(
  "SELECT id, company, amount FROM invoices WHERE id = ANY($1)",
  [ids],
);
const rows = stored.rows.filter(
  (row) => ketrics.requestor.can?.("read", { company: row.company }) === true,
);
```

For a **write**, do not read, check and update in separate steps. Put the check in the `WHERE` clause, with the keys `can()` allowed, and check the affected row count:

```typescript
const allowed = companies.filter(
  (company) => ketrics.requestor.can?.("write", { company }) === true,
);
const result = await db.execute(
  "UPDATE invoices SET amount = $2 WHERE id = $1 AND company = ANY($3)",
  [invoiceId, amount, allowed],
);
if (result.affectedRows !== 1) {
  throw new Error("Invoice not found or not allowed");
}
```

#### `hasAction(action)`: for menus, never for data

`hasAction()` is `true` when the requestor holds the action in some grant, for any values. It filters nothing:

```typescript
// WRONG: can() without values is false, so this returns nothing useful.
const none = rows.filter(() => ketrics.requestor.can?.("read") === true);

// WRONG: hasAction() is true for every row, which grants access to all companies.
const all = rows.filter(() => ketrics.requestor.hasAction?.("read") === true);

// RIGHT: keep only the rows whose own company passed the check.
const visible = rows.filter(
  (row) => ketrics.requestor.can?.("read", { company: row.company }) === true,
);
```

Use `hasAction` to show or hide a button. Use `can(action, { scope: value })` before you read or change data.

#### The helpers are advisory

The platform enforces nothing for `grants`, `can()` or `hasAction()`. Code that does not call them is not stopped, and code can read `grants` directly. Check every data path yourself.

**Limits.** `can()` returns `false` for an array of more than 200 values, for an empty array, and for a non-string slot. At most 100 grants are delivered per principal per application per run; the first 100 in stable order are kept, so truncation only means less access. Keys are compared exactly and case-sensitively. A case-insensitive database collation may treat `acme` and `ACME` as equal in SQL, but `can()` does not, so pass the exact key the parameter holds.

An application that checks only `applicationPermissions` **over-grants** once it declares scopes, because that flat list does not know about scopes. Check `can()` on every data path.

## ketrics.Database

Connect to SQL databases configured for the tenant. Supports parameterized queries.

### Connect and query/execute

The `db` object provides two methods for running SQL:

- **`db.query(sql, params)`** — Use for **SELECT** statements. Returns `{ rows, rowCount }`.
- **`db.execute(sql, params)`** — Use for **INSERT**, **UPDATE**, and **DELETE** statements.

```typescript
// Connection code comes from an environment variable — never a literal
const db = await ketrics.Database.connect(getMainDbConnectionCode());
try {
  // SELECT → use query()
  const result = await db.query<Record<string, unknown>>(sql, params);
  // result.rows: Record<string, unknown>[]
  // result.rowCount: number

  // INSERT/UPDATE/DELETE → use execute()
  await db.execute(insertSql, params);
} finally {
  await db.close(); // ALWAYS close in finally block
}
```

### Read-only enforcement

Block DML/DDL keywords to ensure read-only access:

```typescript
const FORBIDDEN_KEYWORDS = /\b(INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|TRUNCATE)\b/i;

if (FORBIDDEN_KEYWORDS.test(sql)) {
  throw new Error("Only SELECT queries are allowed.");
}
```

### Row limiting

Wrap queries to enforce server-side row limits:

```typescript
const MAX_ROWS = 500;
const limitedSql = `SELECT * FROM (${sql}) AS __limited_result LIMIT ${MAX_ROWS}`;
const result = await db.query<Record<string, unknown>>(limitedSql, params);
```

### Parameterized queries — Placeholder syntax by database type

**IMPORTANT:** The placeholder syntax depends on the database engine:

| Database               | Placeholder         | Example                           |
| ---------------------- | ------------------- | --------------------------------- |
| **PostgreSQL**         | `$1`, `$2`, `$3`... | `WHERE status = $1 AND role = $2` |
| **MSSQL (SQL Server)** | `?`                 | `WHERE status = ? AND role = ?`   |
| **MySQL**              | `?`                 | `WHERE status = ? AND role = ?`   |
| **Oracle**             | `?`                 | `WHERE status = ? AND role = ?`   |

Oracle takes `?` too: the driver rewrites each one to a named bind (`:p0`, `:p1`...), so never write `:name` yourself.

For **PostgreSQL** connections:

```typescript
const sql = "SELECT * FROM users WHERE status = $1 AND role = $2";
const params = ["active", "admin"];
const result = await db.query<Record<string, unknown>>(sql, params);
```

For **MSSQL** connections (e.g., Softland):

```typescript
const sql = "SELECT * FROM users WHERE status = ? AND role = ?";
const params = ["active", "admin"];
const result = await db.query<Record<string, unknown>>(sql, params);
```

When building dynamic IN clauses with MSSQL:

```typescript
const placeholders = cuentas.map(() => "?").join(", ");
const sql = `SELECT * FROM tabla WHERE ano = ? AND codigo IN (${placeholders})`;
const result = await db.query(sql, [ano, ...cuentas]);
```

### Table naming syntax by database type

| Database               | Syntax          | Example                   |
| ---------------------- | --------------- | ------------------------- |
| **PostgreSQL**         | Double quotes   | `"schema"."table"`        |
| **MSSQL (SQL Server)** | Square brackets | `[database].schema.table` |

MSSQL example with dynamic company name:

```typescript
const sql = `SELECT * FROM [${empresa}].softland.cwmovim WHERE CpbAno = ?`;
```

### Template parameter replacement (PostgreSQL)

Convert `{{paramName}}` placeholders to positional parameters. This pattern uses `$N` syntax and is for **PostgreSQL** connections. For MSSQL, replace `$${paramIndex}` with `"?"`:

```typescript
// Input: "SELECT * FROM users WHERE status = {{status}}"
// Output (PostgreSQL): "SELECT * FROM users WHERE status = $1"  with values = ["active"]
// Output (MSSQL):      "SELECT * FROM users WHERE status = ?"   with values = ["active"]

let parameterizedSql = rawSql;
const values: unknown[] = [];
let paramIndex = 0;

// Detect all {{paramName}} placeholders
const paramNames: string[] = [];
const regex = /\{\{(\w+)\}\}/g;
let match;
while ((match = regex.exec(parameterizedSql)) !== null) {
  if (!paramNames.includes(match[1])) paramNames.push(match[1]);
}

// Replace each with positional $N
for (const pName of paramNames) {
  paramIndex++;
  parameterizedSql = parameterizedSql.replace(new RegExp(`\\{\\{${pName}\\}\\}`, "g"), () => `$${paramIndex}`);
  values.push(paramValues[pName] ?? "");
}
```

### Identifier parameters (table/column names)

For dynamic table or column names, validate and interpolate directly (cannot use positional params):

```typescript
const VALID_IDENTIFIER = /^[a-zA-Z0-9_.\-]+$/;

if (param.isIdentifier) {
  if (!val || !VALID_IDENTIFIER.test(val)) {
    throw new Error(`Invalid identifier: "${val}"`);
  }
  // Direct string interpolation (safe after validation)
  sql = sql.replace(`{{${paramName}}}`, val);
}
```

### Conditional SQL blocks

Support optional sections in SQL using `{{#if param}}...{{/if}}`:

```typescript
parameterizedSql = parameterizedSql.replace(/\{\{#if\s+(\w+)\}\}([\s\S]*?)\{\{\/if\}\}/g, (_, condParam: string, content: string) => {
  const val = paramValues[condParam];
  return val != null && val.trim() !== "" ? content : "";
});
```

Example SQL:

```sql
SELECT * FROM orders
WHERE status = {{status}}
{{#if date_from}} AND created_at >= {{date_from}} {{/if}}
{{#if date_to}} AND created_at <= {{date_to}} {{/if}}
```

## ketrics.DocumentDb

NoSQL document store with DynamoDB-style partition key (pk) and sort key (sk).

### Connect

```typescript
// The resource code is read from an environment variable, never hardcoded.
// getDocDbCode() is the helpers.ts accessor defined in the ketrics.environment section.
const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
```

The env-var name (`APP_DATA_DOCDB` in the example helper) is the variable bound to an entry under `resources.documentdb` in `ketrics.config.json` — either the entry's explicit `environmentVariable`, or the name derived from its kind and `code` (`app-data` + `documentdb` → `APP_DATA_DOCDB`). A derived name needs no `environment` entry; an explicit one does.

### Put (create or overwrite)

```typescript
const item: Record<string, unknown> = {
  id: crypto.randomUUID(),
  name: "My Item",
  createdBy: userId,
  createdAt: new Date().toISOString(),
  updatedAt: new Date().toISOString(),
};

await docdb.put(`USER#${userId}`, `ITEM#${item.id}`, item);
```

### Get (single item)

```typescript
const item = await docdb.get(`USER#${userId}`, `ITEM#${itemId}`);
if (!item) throw new Error("Not found");
```

### List (query by pk with optional sk prefix)

```typescript
const result = await docdb.list(`USER#${userId}`, {
  skPrefix: "ITEM#", // Filter by sort key prefix
  scanForward: false, // Reverse chronological order
  limit: 100, // Max items to return
});
// result.items: Record<string, unknown>[]
// result.cursor: string | undefined — present when more results exist
```

### Pagination with cursor

When a `list()` call returns more items than the `limit`, the response includes a `cursor` string. Pass it back to fetch the next page:

```typescript
const docdb = await ketrics.DocumentDb.connect(getDocDbCode());

// First page
const page1 = await docdb.list("users", { limit: 50 });

// Next page (if cursor exists)
if (page1.cursor) {
  const page2 = await docdb.list("users", { limit: 50, cursor: page1.cursor });
}
```

### Fetching all pages

Loop until there is no cursor to collect every item:

```typescript
const fetchAll = async (pk: string, options: { skPrefix?: string; limit?: number } = {}) => {
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const allItems: Record<string, unknown>[] = [];
  let cursor: string | undefined;

  do {
    const result = await docdb.list(pk, { ...options, cursor });
    allItems.push(...result.items);
    cursor = result.cursor;
  } while (cursor);

  return allItems;
};
```

### Query on secondary index with pagination

```typescript
const result = await docdb.query("status#active", {
  limit: 100,
  cursor: someCursor, // from a previous query result
});
// result.items, result.cursor
```

### Delete

```typescript
await docdb.delete(`USER#${userId}`, `ITEM#${itemId}`);
```

### Write or delete many items

```typescript
const result = await docdb.putMany(
  orders.map((order) => ({
    pk: "ORDERS",
    sk: `ORDER#${order.id}`,
    item: order as unknown as Record<string, unknown>, // options: { indexKey, ttl } as in put()
  })),
);
// { total, succeededCount, failedCount, succeeded: { pk, sk }[], failed: { pk, sk, code, message }[] }
if (result.failedCount > 0) throw new Error(`${result.failedCount} orders were not saved`);

await docdb.deleteMany([{ pk: "ORDERS", sk: "ORDER#1" }]); // same result
```

- 1 to 100 entries and at most 4 MB per call; send more in batches of 100.
- **Not a transaction**: some items can be saved while others fail. Always check `failedCount`, and send only `failed` again.
- An invalid entry or a repeated `pk` and `sk` throws `ValidationError`, and nothing is written.

### Key design patterns

Design composite keys with prefixes for multi-entity storage in a single DocumentDB:

**User-scoped items (each user owns their items):**

```typescript
pk = `USER#${userId}`;
sk = `ITEM#${itemId}`;
```

**Tenant-wide items (shared across all users):**

```typescript
pk = `TENANT_ITEMS`;
sk = `ITEM#${itemId}`;
```

**Comments on a target entity:**

```typescript
pk = `COMMENTS#${connectionCode}#${targetKey}`;
sk = `COMMENT#${createdAt}#${commentId}`;
// Using createdAt in sk gives chronological ordering
```

**Count index for fast lookups:**

```typescript
pk = `INDEX#${scope}`;
sk = `KEY#${lookupKey}`;
// Store: { lookupKey, count: N, lastUpdatedAt }
```

### CRUD handler template

```typescript
// CREATE
const createItem = async (payload: CreatePayload) => {
  requirePermission("write");
  const { name } = payload;
  if (!name?.trim()) throw new Error("name is required");

  const userId = ketrics.requestor.userId;
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const itemId = crypto.randomUUID();
  const now = new Date().toISOString();

  const item = { id: itemId, name: name.trim(), createdBy: userId, createdAt: now, updatedAt: now };
  await docdb.put(`USER#${userId}`, `ITEM#${itemId}`, item);
  return { item };
};

// READ (single)
const getItem = async (payload: { id: string }) => {
  const { id } = payload;
  if (!id) throw new Error("id is required");

  const userId = ketrics.requestor.userId;
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const item = await docdb.get(`USER#${userId}`, `ITEM#${id}`);
  if (!item) throw new Error("Not found");
  if (item.createdBy !== userId) throw new Error("Access denied");
  return { item };
};

// READ (list)
const listItems = async () => {
  const userId = ketrics.requestor.userId;
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const result = await docdb.list(`USER#${userId}`, { skPrefix: "ITEM#", scanForward: false });
  return { items: result.items };
};

// UPDATE
const updateItem = async (payload: UpdatePayload) => {
  requirePermission("write");
  const { id, name } = payload;
  if (!id) throw new Error("id is required");

  const userId = ketrics.requestor.userId;
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const pk = `USER#${userId}`;
  const sk = `ITEM#${id}`;

  const existing = await docdb.get(pk, sk);
  if (!existing) throw new Error("Not found");
  if (existing.createdBy !== userId) throw new Error("You can only update your own items");

  const item = { ...existing, name: name.trim(), updatedAt: new Date().toISOString() };
  await docdb.put(pk, sk, item);
  return { item };
};

// DELETE
const deleteItem = async (payload: { id: string }) => {
  requirePermission("write");
  const { id } = payload;
  if (!id) throw new Error("id is required");

  const userId = ketrics.requestor.userId;
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const pk = `USER#${userId}`;
  const sk = `ITEM#${id}`;

  const existing = await docdb.get(pk, sk);
  if (!existing) throw new Error("Not found");
  if (existing.createdBy !== userId) throw new Error("You can only delete your own items");

  await docdb.delete(pk, sk);
  return { success: true };
};
```

## ketrics.Excel

Create Excel workbooks in memory.

```typescript
const excel = ketrics.Excel.create();
const sheet = excel.addWorksheet("Sheet Name");

// Set columns with headers and widths
sheet.columns = [
  { header: "Name", key: "name", width: 20 },
  { header: "Email", key: "email", width: 30 },
  { header: "Status", key: "status", width: 15 },
];

// Add rows (array of arrays, matching column order)
sheet.addRows(data.map((row) => [row.name, row.email, row.status]));

// Get buffer for saving to Volume
const buffer = await excel.toBuffer();
```

### Read and convert an existing workbook

```typescript
const wb = await ketrics.Excel.read(buffer); // a Buffer, e.g. read from a Volume
const ws = wb.getWorksheet("Sheet1") ?? wb.worksheets[0]; // by name or index; undefined if missing
const rows = ws.getSheetValues(); // ExcelCellValue[][]
ws.eachRow((row, n) => console.log(n, row.values));
ws.getCell("B2").value; // also getCell(row, col)
ws.mergeCells("A1", "C1"); // or (startRow, startCol, endRow, endCol); unMergeCells to undo
const csv = await wb.toCsv("Sheet1"); // worksheet name optional
```

Also `addRow`, `insertRow(s)`, `spliceRows`, `getRow(s)`, `wb.removeWorksheet`, and `addWorksheet(name, { tabColor, defaultRowHeight, defaultColWidth })`. A file that can't be parsed throws `ketrics.Excel.ParseError`; one that can't be written throws `ketrics.Excel.WriteError`. Excel runs inside the sandbox worker, not over RPC.

### Dynamic column widths

```typescript
sheet.columns = columns.map((col) => ({
  header: col,
  key: col,
  width: Math.max(12, col.length + 4),
}));
```

## ketrics.Volume

File storage with presigned download and upload URLs. Every file is encrypted with the
organization's own KMS key: `put`, `copy` and `move` set it for you, and upload URLs carry it in
signed headers (see [Browser uploads](#browser-uploads-generateuploadurl) below).

```typescript
// Volume code comes from an environment variable — never a literal.
// getExportsVolumeCode() is the helpers.ts accessor from the ketrics.environment section.
const volume = await ketrics.Volume.connect(getExportsVolumeCode());

// Upload a file
const fileKey = `${ketrics.application.id}/${filename}`;
await volume.put(fileKey, buffer);

// Generate download URL — ALWAYS pass responseContentDisposition for browser downloads
const presigned = await volume.generateDownloadUrl(fileKey, {
  responseContentDisposition: attachmentDisposition(filename),
});
// presigned.url — time-limited download URL with Content-Disposition: attachment
```

### Why `responseContentDisposition` is required

The app frontend runs in an iframe under a strict `frame-src https://cdn.ketrics.ai` CSP. Presigned Volume URLs point at the S3 bucket host, which is *not* in that allowlist. When the browser follows the URL without `Content-Disposition: attachment` set, it tries to render the file by navigating the iframe to S3 — CSP blocks the navigation and the download silently fails (the user sees an error like `Framing 'https://ketrics-volumes-...amazonaws.com/' violates the following Content Security Policy directive: "frame-src https://cdn.ketrics.ai"`). Forcing `Content-Disposition: attachment` short-circuits the rendering path — the browser starts a download instead of navigating, so the CSP never applies. This applies to every Volume URL the frontend hits, not just "export" buttons (PDF preview, comprobante download, etc. all need it).

### `attachmentDisposition` helper

Filenames often contain accents, spaces, or other non-ASCII characters. Use RFC 5987 encoding so both legacy and modern browsers get a usable filename:

```typescript
function attachmentDisposition(filename: string): string {
  const ascii = filename.replace(/[^\x20-\x7E]/g, "_").replace(/"/g, "");
  return `attachment; filename="${ascii}"; filename*=UTF-8''${encodeURIComponent(filename)}`;
}
```

### Browser uploads: `generateUploadUrl`

When the user picks a file in the browser, don't send it through `apiClient.run` (payloads are
JSON, and large ones fail). Have the backend sign an upload URL, let the browser PUT the file
straight into the Volume, then call a second handler that reads it.

**The URL is signed with headers, and the PUT must send exactly those headers.** Every Volume
file is encrypted with the organization's own KMS key, so `generateUploadUrl` signs the
`Content-Type` and three `x-amz-server-side-encryption*` headers into the URL and returns them as
`headers`. A PUT that leaves any of them out, or changes one, is rejected by S3 with
`SignatureDoesNotMatch`, and the bucket refuses uploads that aren't encrypted with the tenant key.
Return `headers` to the frontend unchanged. Never rebuild them there, not even the Content-Type.

```typescript
// Step 1 — sign the upload. The key is decided here, never by the browser.
export const getUploadUrl = async (payload: unknown) => {
  requirePermission("write");
  const { filename } = payload as { filename: string };
  if (!/\.xlsx$/i.test(filename)) throw new Error("Only .xlsx files can be uploaded");

  const contentType = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";
  const fileKey = `imports/${ketrics.requestor.userId}/${Date.now()}-${filename}`;
  // getImportsVolumeCode(): an IMPORTS_VOLUME accessor in helpers.ts, like getExportsVolumeCode()
  const volume = await ketrics.Volume.connect(getImportsVolumeCode());
  const { url, headers } = await volume.generateUploadUrl(fileKey, {
    contentType,
    maxSize: 5 * 1024 * 1024, // bytes
    expiresIn: 600,           // seconds
  });

  // `headers` = Content-Type + the signed encryption headers. The fallback only covers a
  // platform without encryption; with it, headers is always present.
  return { uploadUrl: url, uploadHeaders: headers ?? { "Content-Type": contentType }, fileKey };
};

// Step 2 — after the browser's PUT succeeded, read and process the file.
export const processUpload = async (payload: unknown) => {
  requirePermission("write");
  const { fileKey } = payload as { fileKey: string };
  // Only accept keys this user could have been given: never trust a key from the browser.
  if (!fileKey.startsWith(`imports/${ketrics.requestor.userId}/`) || fileKey.includes("..")) {
    throw new Error("Invalid file key");
  }
  const volume = await ketrics.Volume.connect(getImportsVolumeCode());
  const { content } = await volume.get(fileKey);
  // ... parse and store
};
```

The frontend half (PUT with `uploadHeaders`, check `response.ok`) is in
[FRONTEND_REFERENCE.md → File upload to a presigned URL](FRONTEND_REFERENCE.md#file-upload-to-a-presigned-url).
Mock handlers return `uploadHeaders: { "Content-Type": ... }` with a `mock://` URL. In tests,
make the fake `generateUploadUrl` return encryption headers too, and assert that every one of
them reaches `uploadHeaders`.

Requires `@ketrics/sdk-backend` >= 0.18.0 for `PresignedUrl.headers` in the types.

**Upload limits.** `generateUploadUrl` throws `ContentTypeNotAllowedError` when the volume does not allow the key's extension. Size is enforced after the upload: the PUT still answers 200, but a file larger than `maxSize` or the volume's `maxFileSize` is deleted within seconds. Check `file.size` in the browser before uploading, and confirm from the backend with `getMetadata` or `exists`.

### Complete export pattern (Excel + Volume)

```typescript
const exportData = async (payload: { data: Record<string, unknown>[] }) => {
  requirePermission("export");
  const { data } = payload;
  if (!data?.length) throw new Error("No data to export");

  const volumeCode = ketrics.environment["EXPORTS_VOLUME"];
  if (!volumeCode) throw new Error("EXPORTS_VOLUME not configured");

  const columns = Object.keys(data[0]);

  // Build Excel
  const excel = ketrics.Excel.create();
  const sheet = excel.addWorksheet("Export");
  sheet.columns = columns.map((col) => ({
    header: col,
    key: col,
    width: Math.max(12, col.length + 4),
  }));
  sheet.addRows(data.map((row) => columns.map((col) => row[col] ?? "")));
  const buffer = await excel.toBuffer();

  // Save to Volume
  const filename = `export_${Date.now()}.xlsx`;
  const fileKey = `${ketrics.application.id}/${filename}`;
  const volume = await ketrics.Volume.connect(volumeCode);
  await volume.put(fileKey, buffer);
  const { url } = await volume.generateDownloadUrl(fileKey, {
    responseContentDisposition: attachmentDisposition(filename),
  });

  return { url, filename };
};
```

## ketrics.Messages

Send notifications to users in the tenant.

### Every app that notifies: a switch and a link — required

An app that sends any notification ships both of these with the first one it sends:

1. **A switch in the app's header** with which each user turns the app's notifications on or off
   for themselves. Off until the user turns it on. The button is in
   [FRONTEND_REFERENCE.md → Notifications switch](FRONTEND_REFERENCE.md#notifications-switch--required-when-the-app-notifies).
2. **An `actionUrl` on every message.** The portal shows it as the message's "View details" button.
   It opens the app on the exact record or filtered list the message talks about, not on its home
   page.

Keep the preference and the sending in one file, and send only through `notifySubscribers`. A direct
`ketrics.Messages.*` call elsewhere skips the user's choice.

```typescript
// backend/src/notifications.ts
import { getDocDbCode } from "./helpers";
import { requirePermission } from "./permissions";

const SUBSCRIBERS = "NOTIFICATION_SUBSCRIBERS"; // pk; sk = userId. The item exists = switched on
const MAX_RECIPIENTS = 500; // sendBulk limit

function currentUserId(): string {
  const { userId } = ketrics.requestor;
  if (!userId) throw new Error("Notifications are only for users");
  return userId;
}

export const getNotificationPreference = async (): Promise<{ enabled: boolean }> => {
  requirePermission("read");
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  return { enabled: Boolean(await docdb.get(SUBSCRIBERS, currentUserId())) };
};

export const setNotificationPreference = async (payload: { enabled: boolean }): Promise<{ enabled: boolean }> => {
  requirePermission("read");
  const userId = currentUserId(); // always the caller, never an id from the payload
  if (typeof payload?.enabled !== "boolean") throw new Error("enabled must be true or false");
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  if (payload.enabled) await docdb.put(SUBSCRIBERS, userId, { userId, since: new Date().toISOString() });
  else await docdb.delete(SUBSCRIBERS, userId);
  return { enabled: payload.enabled };
};

interface AppNotification {
  type: string;
  subject: string;
  body: string;
  /** Launch parameters that open what the message talks about, e.g. { view: "orders", id: orderId } */
  params: Record<string, string>;
  priority?: "LOW" | "MEDIUM" | "HIGH";
  /** Only these users, when they have notifications on. Omit it for everyone who does. */
  userIds?: string[];
}

/** Never throws: the work it reports is already saved. Always await it. */
export async function notifySubscribers({ params, userIds, ...message }: AppNotification): Promise<void> {
  try {
    const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
    const recipients: string[] = [];
    let cursor: string | undefined;
    do {
      const page = await docdb.list(SUBSCRIBERS, { limit: 1000, cursor });
      recipients.push(...page.items.map((item) => item.userId as string));
      cursor = page.cursor;
    } while (cursor);

    const chosen = userIds ? recipients.filter((id) => userIds.includes(id)) : recipients;
    const actionUrl = `/app/launch/${ketrics.application.id}?${new URLSearchParams(params)}`;
    for (let i = 0; i < chosen.length; i += MAX_RECIPIENTS) {
      const { failed } = await ketrics.Messages.sendBulk({
        ...message,
        userIds: chosen.slice(i, i + MAX_RECIPIENTS),
        actionUrl,
      });
      if (failed) ketrics.console.error(`${failed} notifications were not sent`);
    }
  } catch (err) {
    ketrics.console.error(`Could not send notifications: ${(err as Error)?.name}`);
  }
}
```

```typescript
await notifySubscribers({
  type: "ORDER_RECEIVED",
  subject: "New order received",
  body: "It adds up to 100 kg. Open it to see the detail.",
  params: { view: "orders", id: order.id },
});
```

Export both handlers from `index.ts` and list them in `functions`; `notifySubscribers` is internal, so
do neither with it.

Rules for `actionUrl`:

- **A path that starts with `/app/launch/${ketrics.application.id}`**, never a full `https://` address:
  the organization's host is not known to the app, and a click on a desktop or phone notification only
  follows a path (with a full address it opens the inbox).
- **The portal opens it, in another browser tab**, so the user keeps the page where the message
  arrived. The app sets nothing for that, and must not add its own link or button to `body`.
- **One record: its id. Several: the filter that shows them** (`{ view: "orders", status: "new" }`).
  The frontend must read those parameters when it opens; see
  [FRONTEND_REFERENCE.md → Opening the app from a notification](FRONTEND_REFERENCE.md#opening-the-app-from-a-notification).
- **Ids and filters only**, never names, amounts, tokens or other personal data: addresses stay in
  browser history. Keys use letters, digits, `_`, `.` and `-`, do not start with `ketrics`, and the
  whole query is at most 2,000 characters.

Write `subject` and `body` in the app's language. They can show on a locked phone, so leave personal
data out; the link leads to it. The link grants nothing: the handlers check permissions as always.

### Send methods

`notifySubscribers` uses `sendBulk`. These are the three methods the SDK has:

```typescript
// Bulk send to specific users (at most 500)
await ketrics.Messages.sendBulk({
  userIds: ["user-id-1", "user-id-2"],
  type: "CUSTOM_EVENT_TYPE",
  subject: "Notification subject",
  body: "**Markdown** content is supported in the body.",
  priority: "MEDIUM", // "LOW" | "MEDIUM" | "HIGH"
  actionUrl: `/app/launch/${ketrics.application.id}?view=items&status=new`,
});

// A single user
await ketrics.Messages.send({
  userId: ketrics.requestor.userId!,
  type: "TASK_COMPLETED",
  subject: "Task completed",
  body: `Your task **${taskName}** has finished successfully.`,
  actionUrl: `/app/launch/${ketrics.application.id}?view=tasks&id=${taskId}`,
});
```

### Send to a group

A group send reaches every member, whatever they chose in the switch, so an app does not use it for
its own notifications.

```typescript
const out = await ketrics.Messages.sendToGroup({
  groupCode: "finance-team",
  type: "TEAM_UPDATE",
  subject: "Close starts tomorrow",
  body: "Details...",
  actionUrl: `/app/launch/${ketrics.application.id}?view=close`,
});
// out: { total, sent, failed, results: [{ messageId, userId, status: "sent" | "failed", error? }] }
```

`sendToGroup` needs the **application role to hold `iam:GetGroupData` and `iam:GetMembershipData`**; without them it throws `ketrics.Messages.PermissionDeniedError`, and an unknown group throws `GroupNotFoundError`. `send`/`sendBulk` need no grant (the user ids are explicit).

### Options (all three methods)

`subject` max 200 characters, `body` max 10,000 (markdown). Optional: `priority` (`"LOW" | "MEDIUM" | "HIGH"`, default MEDIUM), `channels: { inbox?, push? }` (inbox is always on; `push: true` also alerts), `actionUrl` (the "View details" button; optional for the SDK, required by the rules above), `data` (custom `Record<string, unknown>` for the app), `expiresAt` (ISO timestamp). Bad input throws `ketrics.Messages.ValidationError`. `sendBulk` and `sendToGroup` do not throw for individual recipients: check `failed` and each `results[i].error`.

### Notification on share pattern

```typescript
if (visibility === "shared" && Array.isArray(sharedWith) && sharedWith.length > 0) {
  const senderName = ketrics.requestor.name || ketrics.requestor.email;
  // Never throws, so it can't fail the main operation
  await notifySubscribers({
    userIds: sharedWith,
    type: "RESOURCE_SHARED",
    subject: `${senderName} shared a resource with you`,
    body: `**${senderName}** shared **${resourceName}** with you.`,
    params: { view: "resources", id: resourceId },
  });
}
```

## ketrics.Users

List users in the current tenant.

```typescript
const tenantUsers = await ketrics.Users.list();
// Returns: { id: string, firstName: string, lastName: string, email: string }[]

const users = tenantUsers.map((user) => ({
  userId: user.id,
  name: `${user.firstName} ${user.lastName}`.trim(),
  email: user.email,
}));
```

## ketrics.application

```typescript
ketrics.application.id; // Application UUID, useful for namespacing Volume file keys
ketrics.application.code; // string
ketrics.application.name; // string
ketrics.application.version; // string | undefined
ketrics.application.deploymentId; // current deployment
ketrics.tenant; // { id, code, name }
ketrics.runtime; // { nodeVersion, runtime, executor, region, requestId, memoryMb, coldStart, environmentId }
```

`ketrics.runtime.requestId` is the id of the call: the `requestId` of the response body and the `X-Request-Id` header, or the job's id in a background job. Store or log it to match the app's records with the platform's logs. The rest is for diagnostics only; never branch business logic on it.

## ketrics.console

```typescript
ketrics.console.error("Error message for logs");
```

The SDK exposes `log`, `error`, `warn`, `info`, and `debug` — each forwards to CloudWatch tagged with the matching severity, so you can filter by level there. Use it for non-critical errors where you don't want to throw and fail the handler. But don't sprinkle raw `ketrics.console.*` calls through a real app — wrap them in the leveled logger below.

## Logging: DEBUG_LEVEL-gated logger

### Why this exists

Once an app is deployed, CloudWatch is your only window into what it's doing — and the things that break in production (a sync that silently stores nothing, an external API quietly returning 401, a filter dropping every row) are exactly the things you can't reproduce locally. You want rich, stage-by-stage logging available on demand, but you don't want that verbosity (or its cost and noise) running all the time, and you don't want to redeploy code just to turn diagnostics on.

The fix is a tiny logger gated by a `DEBUG_LEVEL` environment variable. An administrator sets `DEBUG_LEVEL=debug` in the dashboard to capture a full trace of a misbehaving flow, reads the CloudWatch lines, then sets it back to `error` — all without a code change. This pattern was the difference between "no new videos appear, no idea why" and pinpointing a revoked OAuth token in one sync cycle: the silent failure became a labeled `[syncChannels] failed … invalid_grant` line.

### The logger

Create `src/logger.ts` verbatim — it reads `DEBUG_LEVEL` **once at module load** (env vars are static per deployment, so re-reading per call is wasted work):

```typescript
// src/logger.ts
type LevelName = "none" | "error" | "warn" | "info" | "debug";

const LEVELS: Record<LevelName, number> = { none: 0, error: 1, warn: 2, info: 3, debug: 4 };

const resolveLevel = (): number => {
  const raw = (ketrics.environment["DEBUG_LEVEL"] ?? "").toString().trim().toLowerCase();
  if (raw in LEVELS) return LEVELS[raw as LevelName];
  return LEVELS.error; // unset / unrecognized → errors only (preserves default behavior)
};

const active = resolveLevel();

const fmt = (scope: string, msg: string) => `[${scope}] ${msg}`;

export const log = {
  error: (scope: string, msg: string, data?: unknown) =>
    active >= LEVELS.error && ketrics.console.error(fmt(scope, msg), data ?? ""),
  warn: (scope: string, msg: string, data?: unknown) =>
    active >= LEVELS.warn && ketrics.console.warn(fmt(scope, msg), data ?? ""),
  info: (scope: string, msg: string, data?: unknown) =>
    active >= LEVELS.info && ketrics.console.info(fmt(scope, msg), data ?? ""),
  debug: (scope: string, msg: string, data?: unknown) =>
    active >= LEVELS.debug && ketrics.console.debug(fmt(scope, msg), data ?? ""),
};
```

Levels are ordered `none < error < warn < info < debug`, and each level **includes the ones above it** — `info` emits error + warn + info, `debug` emits everything, `none` silences all of it. Unset defaults to `error`, which matches the behavior of an app that only ever called `ketrics.console.error`, so adopting the logger never quietly drops your existing error logs.

Declare the variable in `ketrics.config.json`:

```json
{ "name": "DEBUG_LEVEL", "description": "Backend log verbosity: none | error | warn | info | debug (each level includes the levels above it). Unset defaults to error." }
```

### How to use it

The first argument is a **scope** — usually the function or subsystem name. It prefixes every line as `[scope]` so the logs are greppable in CloudWatch (`filter [syncChannels]`). Pick the level by audience:

| Level   | Use for                                                                                          |
| ------- | ------------------------------------------------------------------------------------------------ |
| `error` | A real failure: a thrown exception you caught, an external call that won't recover.              |
| `warn`  | Something suspicious but survivable: an empty result where you expected rows, a fallback taken.  |
| `info`  | One line per significant operation — start/end of a sync, counts in and counts out.              |
| `debug` | Per-item detail: each record written, request params, raw vs. filtered counts, the exact key.    |

```typescript
import { log } from "./logger";

const syncChannels = async (userId: string, channelIds: string[]) => {
  log.info("syncChannels", `syncing ${channelIds.length} channel(s)`);
  for (const channelId of channelIds) {
    try {
      const videos = await fetchChannelRecentVideos(userId, channelId);
      log.debug("syncChannels", `${channelId}: fetched ${videos.length}`);
    } catch (err) {
      log.error("syncChannels", `failed for ${channelId}: ${err instanceof Error ? err.message : err}`);
    }
  }
  log.info("syncChannels", `done: total=${total} errors=${errors.length}`);
};
```

### Where to put log statements

Log at the **boundaries where data can silently disappear** — that's where a count that drops to zero tells you exactly which stage failed:

- **Entry/exit of each sync or batch job**: count in, count out (`info`). When the input count is non-zero but the output is zero, you know the loss is inside.
- **Around every external call** (`ketrics.http`, cross-app `invoke`, token refresh): the request params (`debug`) and the response status (`debug`/`warn`). Remember `ketrics.http` does **not** throw on non-2xx — it returns the response with the error status — so a quiet 401/403 looks identical to an empty result unless you log `response.status`.
- **Read/filter paths**: raw count fetched vs. count after each filter (`info`). This distinguishes "the data was never stored" from "the data is stored but a filter hides it."
- **Each write**: the storage key being written (`debug`). Upserts that collide on a key overwrite instead of adding, which looks like "nothing new appeared."

### Guardrails

- **Never log secrets, tokens, refresh tokens, the client secret, or PII.** Log counts, IDs, storage keys, statuses, and timestamps — the shape of the data, not the data itself. When logging an HTTP error body, you're logging the provider's error JSON, not credentials; still scan it before adding the line.
- Keep message construction cheap. Heavy object dumps belong only at `debug`, behind the level gate.
- One scope per file/subsystem keeps CloudWatch filtering clean — reuse the same scope string for all lines in a given function.

## ketrics.Job

Run long-running operations asynchronously in the background.

### runInBackground

```typescript
const jobId = await ketrics.Job.runInBackground({
  function: "_syncMyBackgroundTask", // Handler name — must be exported and listed in functions
  payload: { entityId, data }, // Passed as the handler's payload argument
});
```

Optional `options`: `timeout` in ms (default 300000 = 5 min, max 1800000 = 30 min, or up to 60 min where Ketrics turned on long jobs for the organization) and `idempotencyKey` (a repeat call with the same key returns the existing job id instead of queuing a second job):

```typescript
const jobId = await ketrics.Job.runInBackground({
  function: "_buildReport",
  payload: { year },
  options: { timeout: 600000, idempotencyKey: `report-${year}` },
});

const st = await ketrics.Job.getStatus(jobId); // throws ketrics.Job.NotFoundError for an unknown id
// st.status: "pending" | "running" | "completed" | "failed"; also createdAt, startedAt?, completedAt?
// st.error?: { code: "TIMEOUT" | "RUNTIME_ERROR" | "FUNCTION_NOT_FOUND", message }

const page = await ketrics.Job.list({ status: "failed", limit: 20 }); // limit default 20, max 100
// page.jobs: JobStatus[]; pass page.cursor back as { cursor } for the next page
```

A function name that isn't exported throws `ketrics.Job.InvalidFunctionError`.

### Background handler naming convention

Prefix background handler names with `_` (e.g., `_syncCreateRecord`). These handlers are invoked by the platform, not the frontend. They **must** be exported from `backend/src/index.ts` and listed in `ketrics.config.json` `functions`.

### Double try-catch error handling

Background handlers should use a double try-catch to prevent entities from getting stuck in intermediate states:

```typescript
const _syncMyBackgroundTask = async (payload: { entity: MyEntity; data: unknown }) => {
  const { entity, data } = payload;
  try {
    // Main operation
    const result = await performOperation(data);

    // Success: update entity to final state
    const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
    const updated = { ...entity, estado: "COMPLETED", updatedAt: new Date().toISOString() };
    await docdb.put(pk, sk, updated as unknown as Record<string, unknown>);

    // Notify the user who triggered the job, if they have notifications on
    await notifySubscribers({
      userIds: [ketrics.requestor.userId!],
      type: "TASK_COMPLETED",
      subject: "Task completed",
      body: "The operation finished successfully.",
      params: { view: "detail", id: entity.id },
    });
  } catch (err) {
    // Outer catch: set ERROR state so the entity doesn't stay in intermediate state
    try {
      const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
      const errorEntity = {
        ...entity,
        estado: "ERROR",
        errorMessage: err instanceof Error ? err.message : "Unexpected error",
        updatedAt: new Date().toISOString(),
      };
      await docdb.put(pk, sk, errorEntity as unknown as Record<string, unknown>);
    } catch {
      // If even error-write fails, notify the user as last resort
      await notifySubscribers({
        userIds: [ketrics.requestor.userId!],
        type: "TASK_FAILED",
        subject: "Operation failed",
        body: "The operation could not be completed.",
        params: { view: "detail", id: entity.id },
      });
    }
  }
};
```

### Launching a background job from a handler

The calling handler should:

1. Validate state (e.g., entity must be `APROBADA`)
2. Transition to intermediate state (`EN_PROCESO`) **before** launching the job
3. Launch `runInBackground`, store the returned `jobId` on the entity

```typescript
const processEntity = async (payload: { id: string }) => {
  requirePermission("write");
  const docdb = await ketrics.DocumentDb.connect(getDocDbCode());
  const entity = (await docdb.get(pk, sk)) as unknown as MyEntity;
  if (entity.estado !== "APROBADA") throw new Error("Must be APROBADA");

  // Transition to intermediate state first
  const updated = { ...entity, estado: "EN_PROCESO" as const, updatedAt: new Date().toISOString() };
  await docdb.put(pk, sk, updated as unknown as Record<string, unknown>);

  // Launch background job
  const jobId = await ketrics.Job.runInBackground({
    function: "_syncMyBackgroundTask",
    payload: {
      entity: updated,
      data: {
        /* ... */
      },
    },
  });

  // Store jobId for tracking
  updated.jobId = jobId;
  await docdb.put(pk, sk, updated as unknown as Record<string, unknown>);

  return { jobId, entity: updated };
};
```

## ketrics.Applications

Invoke handlers in other Ketrics applications (cross-app communication).

### Connect and invoke

```typescript
import { ApplicationInvokeResult } from "@ketrics/sdk-backend";

const appCode = ketrics.environment["ACCOUNTING_APPLICATION"];
const app = await ketrics.Applications.connect(appCode);

try {
  const result: ApplicationInvokeResult<ResponseType> = await app.invoke<PayloadType, ResponseType>("handlerName", payload);
  const data = result.result; // success is always true here; result.executionTime is in ms
} catch (err) {
  // Failures throw; invoke never returns success: false
  if (err instanceof ketrics.Applications.TimeoutError) {
    // exceeded the invoke timeout (30 s, or less if the caller's own deadline is nearer)
  } else if (err instanceof ketrics.Applications.PermissionDeniedError) {
    // this app's role lacks application:InvokeFunction on that function
  } else if (err instanceof ketrics.Applications.InvocationError) {
    // the target function threw
  }
}
```

`connect` throws `ketrics.Applications.NotFoundError` or `NotDeployedError`, and exposes `app.code`, `app.name` and `app.applicationId`. Permission is checked per function, through the calling app's application role; what the user may do inside the target is decided by the user's own roles there. In the target the call arrives with `ketrics.requestor.isCrossApp === true` and `sourceApplicationCode` set.

Declare each application you call under `resources.application` in `ketrics.config.json` (see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md)): the admin picks the real one from a list, and the generated application role gets `application:InvokeFunction` on it.

## Calls from other systems (service account tokens)

Another system that can set an `Authorization` header calls a function with a service account token. The app declares nothing: a full administrator creates a service account, gives it a role on the app, and creates the token in **Service accounts → Manage Tokens** (1 to 365 days, shown once), choosing the functions it may call.

```bash
curl -X POST \
  "https://runtime.ketrics.ai/tenants/$TENANT_ID/applications/$APPLICATION_ID/functions/createOrder" \
  -H "Authorization: Bearer $KETRICS_SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"payload": {"externalId": "PO-77", "quantity": 3}}'
# { "success": true, "requestId": "…", "result": { … }, "executionTime": 84 }
# or { "success": false, "requestId": "…", "error": { "code": "…", "message": "…" } }
```

- A call needs both the account's **role** (what `requirePermission` checks) and the function in the **token's list**. Otherwise 403: `PERMISSION_DENIED`, `TOKEN_APP_NOT_AUTHORIZED` or `TOKEN_FUNCTION_NOT_AUTHORIZED`. 401 means a wrong, expired or revoked token, or an inactive account. On 429 and 503, wait the seconds in `Retry-After`.
- In the function `ketrics.requestor.type` is `"SERVICE_ACCOUNT"`, with `serviceAccountId` and `serviceAccountCode` and no `userId`. Record that account as the author.
- **Validate the payload** like any outside input. A caller repeats a request after a lost answer: take an id from the caller and save under a unique key.
- **The token lives on a server only**, in a secret store: never in the frontend, a mobile app or a repository.
- For a sender that signs its messages and cannot set a header, such as WhatsApp, use a webhook, below. Between Ketrics apps, use `ketrics.Applications`.

## Webhooks

A function declared in `webhooks` of `ketrics.config.json` (see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md#webhooks)) runs when another system sends a message. Needs `@ketrics/sdk-backend` >= 0.32.0. The platform has already checked the signature, saved the message and answered the sender, so the function never answers the sender: what it returns is ignored.

```typescript
import type { WebhookEvent } from "@ketrics/sdk-backend";
import { getMainDbConnectionCode } from "./helpers";
import { requirePermission } from "./permissions";

// Only the fields this app reads. All optional: the content comes from outside.
interface WhatsappNotification {
  entry?: {
    changes?: {
      value?: { messages?: { id?: string; from?: string; text?: { body?: string } }[] };
    }[];
  }[];
}

export const receiveWhatsappMessage = async (event: WebhookEvent<WhatsappNotification>) => {
  requirePermission("write"); // the capability of the webhook's service account

  const messages = (event.body?.entry ?? [])
    .flatMap((entry) => entry.changes ?? [])
    .flatMap((change) => change.value?.messages ?? []);
  if (messages.length === 0) return; // delivery receipts and other notices

  const db = await ketrics.Database.connect(getMainDbConnectionCode());
  try {
    for (const message of messages) {
      if (!message.id || !message.from) continue;
      // PostgreSQL. The primary key makes a second run harmless.
      await db.execute(
        "INSERT INTO messages (id, sender, body) VALUES ($1, $2, $3) ON CONFLICT (id) DO NOTHING",
        [message.id, message.from, message.text?.body?.slice(0, 4096) ?? null],
      );
    }
  } finally {
    await db.close();
  }
};
```

| `WebhookEvent` field | Content |
|---|---|
| `webhook` | `{ id, code, name }`: which webhook received it. Use `id` to tell two shops apart |
| `messageId` | Identifies the message, the same on every attempt |
| `attempt` | 1 on the first attempt |
| `receivedAt` | ISO 8601 |
| `headers` | A short safe list, lowercase names; never the signature |
| `body` | The parsed JSON, or `null` when it is not JSON |
| `rawBody` | The text as received |

Rules:

- **Returning means done, throwing means try again**: up to 6 attempts over about 11 hours. Do not catch an error only to log it, or the message is lost. For content that will never be valid, log it (without the content) and return.
- **A message can run more than once.** Save with a unique key in a SQL database, in one statement (`ON CONFLICT DO NOTHING`). Reading first and then writing is not enough, because two runs can both read "not there". Key by the sender's own id when one notification holds several items, as WhatsApp does; otherwise by `event.messageId`.
- **Make other effects safe to repeat too.** Send a reply or an email only when the insert really added the row.
- **Messages can arrive out of order.** Compare the sender's own timestamps before overwriting a newer state.
- **A valid signature proves who sent the message, not that its content is safe.** Validate it, use query parameters, and never let an AI model take it as instructions: pass it as data, and never let it choose a tool, a recipient or a permission.
- `ketrics.requestor` is the service account (`type: "SERVICE_ACCOUNT"`, `viaWebhook: true`). There is no `userId` or `email`.
- The normal time limit of a function applies. For longer work, save first and then start a background job.
- A message holds at most 256 KB. Media usually arrives as an id or a link to fetch.
- Never log `body` or `rawBody`: they hold personal data.

## ketrics.http

HTTP client for making external API requests. Supports `get`, `post`, `put`, `patch`, and `delete` methods.

### GET — Fetch a resource

```typescript
const getUser = async (payload: { userId: string }) => {
  const { userId } = payload;

  const response = await ketrics.http.get(`https://api.example.com/users/${userId}`);

  if (response.status !== 200) {
    return { success: false, status: response.status, error: response.statusText };
  }

  return { success: true, user: response.data };
};
```

### GET — With query params and custom headers

```typescript
const searchUsers = async (payload: { query: string; page?: number; apiKey: string }) => {
  const { query, page = 1, apiKey } = payload;

  const response = await ketrics.http.get("https://api.example.com/users", {
    params: { q: query, page, limit: 20 },
    headers: { Authorization: `Bearer ${apiKey}` },
    timeout: 10000, // 10s instead of the default 30s
  });

  return {
    results: response.data,
    status: response.status,
    headers: response.headers,
  };
};
```

### POST — Create a resource with a JSON body

```typescript
const createOrder = async (payload: { customerId: string; items: unknown[]; apiKey: string }) => {
  const { customerId, items, apiKey } = payload;

  const response = await ketrics.http.post(
    "https://api.example.com/orders",
    {
      customerId,
      items,
      createdAt: new Date().toISOString(),
    },
    {
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
      },
    },
  );

  if (response.status === 201) {
    return { success: true, orderId: response.data.id };
  }

  return { success: false, status: response.status, error: response.data };
};
```

### PUT — Update a resource

```typescript
const updateUser = async (payload: { userId: string; name: string; email: string; apiKey: string }) => {
  const { userId, name, email, apiKey } = payload;

  const response = await ketrics.http.put(
    `https://api.example.com/users/${userId}`,
    {
      name,
      email,
    },
    {
      headers: { Authorization: `Bearer ${apiKey}` },
    },
  );

  return { success: response.status === 200, data: response.data };
};
```

### DELETE — Remove a resource

```typescript
const deleteUser = async (payload: { userId: string; apiKey: string }) => {
  const { userId, apiKey } = payload;

  const response = await ketrics.http.delete(`https://api.example.com/users/${userId}`, {
    headers: { Authorization: `Bearer ${apiKey}` },
  });

  return { success: response.status === 204 };
};
```

### Full workflow — Chaining multiple requests

```typescript
const syncCustomerData = async (payload: { externalApiUrl: string; apiKey: string }) => {
  const { externalApiUrl, apiKey } = payload;

  // 1. Fetch customers from external system
  const listResponse = await ketrics.http.get(`${externalApiUrl}/customers`, {
    headers: { Authorization: `Bearer ${apiKey}` },
    params: { status: "active", limit: 100 },
  });

  if (listResponse.status !== 200) {
    return { success: false, error: `Failed to fetch customers: ${listResponse.statusText}` };
  }

  const customers = listResponse.data;

  // 2. Post each customer to our internal API
  const results = [];
  for (const customer of customers) {
    const saveResponse = await ketrics.http.post("https://internal-api.example.com/customers", {
      externalId: customer.id,
      name: customer.name,
      email: customer.email,
    });

    results.push({
      externalId: customer.id,
      status: saveResponse.status,
      saved: saveResponse.status === 201,
    });
  }

  return {
    success: true,
    total: customers.length,
    saved: results.filter((r) => r.saved).length,
    failed: results.filter((r) => !r.saved).length,
  };
};
```

### Response object

All methods return a response object with:

```typescript
response.status; // number — HTTP status code (200, 201, 404, etc.)
response.statusText; // string — HTTP status text ("OK", "Created", etc.)
response.data; // unknown — Parsed response body (JSON by default)
response.headers; // Record<string, string> — Response headers
```

### Options

```typescript
{
  params?: Record<string, string | number | boolean>;   // Query string parameters
  headers?: Record<string, string>;   // Request headers
  timeout?: number;                   // Timeout in ms (default: 30000)
  maxRedirects?: number;              // Redirects to follow (default: 5)
}
```

Non-2xx statuses do **not** throw: check `response.status`. The client sends `User-Agent: Ketrics-RuntimeApi/1.0`, and `await ketrics.http.patch(url, body, { headers })` works like `put`.

**SSRF guard:** requests to private, loopback, link-local or otherwise reserved addresses (including the cloud metadata endpoint) are refused, by IP literal or by DNS answer, and so is a redirect that lands on one; the error's `name` is `SsrfBlockedError`. An app can only call public hosts: reaching an internal system takes a `connection` resource, not `ketrics.http`.

## ketrics.AI

Chat completions with Anthropic models (AWS Bedrock). Requires `@ketrics/sdk-backend` >= 0.19.0 for the `*-5.5` aliases in the types, and >= 0.20.0 for [file blocks](#files-as-context).

```typescript
const res = await ketrics.AI.chat({
  model: ketrics.environment["ANSWERS_MODEL"], // declared under resources.model; without it "haiku" is used
  systemPrompt: "Answer in one sentence.",
  messages: [{ role: "user", content: question }],
  maxTokens: 512, // default 1024, max 4096
});
res.content; // the reply text
res.usage; // { inputTokens, outputTokens }
res.model; // alias used
res.stopReason; // string
```

**Never hardcode the model.** Declare each use under `resources.model` in `ketrics.config.json` (CLI >= 0.24.0, see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md)): the admin picks the model from a list, and the generated application role grants `ai:InvokeModel` on that model only. Check that the variable is set before calling: an unset one falls back to `haiku`, which the role may not grant.

Aliases (`ketrics.AI.Models`): `haiku` (`HAIKU`), `sonnet` (`SONNET`), `opus` (`OPUS`), `haiku-5.5` (`HAIKU_5_5`), `sonnet-5.5` (`SONNET_5_5`), `opus-5.5` (`OPUS_5_5`), `sonnet-5.6` (`SONNET_5_6`); any other value throws `InvalidRequestError` (`sonnet-4.5` was removed in 0.20.0). `chat` is stateless: send the whole conversation each call, alternating `user`/`assistant`.

- **Limits:** at most 20 messages; text `content` non-empty and at most 50,000 characters; `systemPrompt` up to 10,000 characters. `temperature` (0-1, default 0.7) is **ignored by the `*-5.5` and `*-5.6` aliases**, which reject sampling parameters. On the `*-5.5` aliases thinking counts toward `maxTokens`: leave headroom, a reply cut short ends with `stopReason: "max_tokens"`.
- **Access:** the tenant plan must include AI, the app's role must grant `ai:InvokeModel` for the alias (resource `ai:<alias>`), the organization may limit which aliases its applications use (Settings, AI models for applications; all until it does), calls are rate limited per plan, and tokens count against a monthly tenant quota. The call counts toward the handler's execution timeout.
- **Errors** (`ketrics.AI.*`): `FeatureDisabledError`, `AccessDeniedError` (`.model`), `RateLimitError` (`.retryAfter`), `QuotaExceededError` (`.limit`, `.remaining`), `InvalidRequestError` (`.reason`, `.code`), `ModelError`. Show the user a plain message for the first four; never retry `QuotaExceededError`.

### Files as context

A `user` message can carry PDFs and images next to text: give `content` an array of blocks instead of a string. The model reads the file itself; there is no text extraction step.

| Block | Shape | Use for |
| --- | --- | --- |
| Text | `{ type: "text", text }` | The question or instructions |
| Volume file | `{ type: "file", volume, key, name? }` | A file already in a Volume. **Prefer this:** the platform reads it, so the bytes never cross the sandbox |
| Bytes | `{ type: "file", data, name? }` | A file the app holds in memory (a generated PDF, an `http` download); `data` is a `Buffer` or `Uint8Array` |

```typescript
export const draftReply = async (payload: { fileKey?: string; instructions?: string }) => {
  const fileKey = String(payload?.fileKey ?? "");
  // The platform checks the APP's Volume access, not the end user's: check the user may use this file.
  if (!fileKey.startsWith(`oficios/${ketrics.requestor.userId}/`)) {
    throw new Error("Invalid file.");
  }
  const res = await ketrics.AI.chat({
    model: ketrics.AI.Models.SONNET_5_5,
    systemPrompt: SYSTEM_PROMPT,
    maxTokens: 4096,
    messages: [
      {
        role: "user",
        content: [
          { type: "file", volume: "files", key: fileKey, name: "Oficio" },
          { type: "text", text: payload?.instructions || "Draft a reply to this document." },
        ],
      },
    ],
  });
  return { draft: res.content };
};
```

- **Formats:** PDF (digital and scanned), PNG, JPEG, GIF, WebP, detected from the bytes (never from the name). File blocks only in `user` messages; plain-string `content` works as before.
- **Limits:** 10 MiB per file; 5 files and 12 MiB per call; 50 PDF pages per call; images up to 3,932,160 bytes (sent unchanged, never re-encoded); encrypted PDFs refused; the whole request at most 19.5 MB.
- **Cost:** files use input tokens from the monthly quota: about 2,700-3,050 tokens per dense text page, about 1,600 per scanned page, `ceil(w/28) * ceil(h/28)` per image. A call whose estimate exceeds the remaining monthly tokens throws `QuotaExceededError` before the model is called.
- **Permissions:** a Volume file also needs `volume:GetObject` on that volume in the app's role, on top of `ai:InvokeModel`. Missing objects or grants throw the usual `ketrics.Volume.*` errors.
- **Reading quality:** small or stylised text is more reliable on `sonnet-5.5` or `opus-5.5` than on `haiku`.
- **File errors** throw `InvalidRequestError`; branch on `error.code`: `AI_FILE_INVALID` (malformed block), `AI_TOO_MANY_FILES`, `AI_FILE_TOO_LARGE`, `AI_FILE_EMPTY`, `AI_FILE_UNSUPPORTED_TYPE`, `AI_FILE_ENCRYPTED`, `AI_FILE_UNREADABLE` (corrupt), `AI_FILE_TOO_MANY_PAGES`, `AI_FILE_CHANGED` (the Volume object changed while being read; retry), `AI_REQUEST_TOO_LARGE`. When the platform is busy holding other files, the call throws `RateLimitError` with `code` `AI_FILES_BUSY` and `retryAfter` 5. The SDK types (0.20.0) do not declare these fields on the AI error classes, so read them through a cast:

```typescript
} catch (error) {
  if (error instanceof ketrics.AI.InvalidRequestError) {
    const { code } = error as { code?: string };
    if (code === "AI_FILE_ENCRYPTED") throw new Error("The PDF is password protected. Upload an unprotected copy.");
    if (code === "AI_FILE_TOO_MANY_PAGES") throw new Error("The documents have more than 50 pages in total.");
  }
  throw error;
}
```

## ketrics.Pdf

Read, create and edit PDFs in memory (runs inside the sandbox worker, like Excel).

```typescript
const pdf = await ketrics.Pdf.create(); // or await ketrics.Pdf.read(buffer)
pdf.setTitle("Invoice 42");
const page = pdf.addPage("A4"); // "A4" | "Letter" | "Legal" | "Tabloid" | "A3" | "A5" | [w, h]
const bold = await pdf.embedStandardFont("HelveticaBold");
await page.drawText("Invoice 42", { x: 50, y: page.height - 60, size: 20, font: bold, color: ketrics.Pdf.rgb(0, 0, 0) });
page.drawRectangle({ x: 50, y: 600, width: 200, height: 1, color: ketrics.Pdf.rgb(0.5, 0.5, 0.5) });
const logo = await pdf.embedPng(pngBuffer); // embedJpg, embedFont (custom) too
page.drawImage(logo, { x: 50, y: 700, ...logo.scaleToFit(120, 60) });
const buffer = await pdf.toBuffer(); // then volume.put(key, buffer)
```

Coordinates are points from the bottom-left; colors are `rgb` values 0-1. `drawText` is async (`await` it); `drawRectangle`, `drawLine`, `drawCircle`, `drawImage` are sync. Pages: `getPage(i)`, `getPages()`, `getPageCount()`, `insertPage`, `removePage`, `copyPages(otherDoc, [indices])` (returns pages to insert). Metadata: `set/getTitle|Author|Subject|Keywords|Creator|Producer`. Input over 50 MB is refused. Errors: `ketrics.Pdf.ParseError`, `ketrics.Pdf.WriteError`.

## ketrics.Word

Create Word (.docx) documents and read the text and tables of existing ones (sdk-backend >= 0.21.0). It runs in the sandbox, like Excel and Pdf.

```typescript
const doc = ketrics.Word.create({
  pageSize: "A4",
  title: "Invoice 1042",
  author: "Acme Billing",
  font: "Calibri",
  fontSize: 11,
});

doc
  .setHeader("Acme Billing")
  .setFooter("Page {page} of {pages}")
  .addHeading("Invoice 1042", 1)
  .addParagraph(
    [
      "Total due: ",
      { text: "USD 1,250.00", bold: true, color: "B00020" },
      " by 30 November.",
    ],
    { align: "left", spacingAfter: 12 },
  )
  .addList(["Design review", "Implementation", { text: "Support", italic: true }])
  .addTable(
    [
      ["Item", "Hours", "Amount"],
      ["Design", 4, 400],
      ["Build", 12, 850],
    ],
    { headerRow: true, columnWidths: [3, 1, 1] },
  )
  .addImage(logoPng, { width: 160, height: 48, align: "right" })
  .addPageBreak()
  .addHeading("Terms", 2)
  .addParagraph("Payment is due within 30 days.");

const buffer = await doc.toBuffer();

const volume = await ketrics.Volume.connect(ketrics.environment["EXPORTS_VOLUME"]);
const key = `${ketrics.application.id}/invoice-1042.docx`;
await volume.put(key, buffer, {
  contentType: "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
});
const link = await volume.generateDownloadUrl(key);
```

- Every `add...` and `set...` method returns the document, so calls chain; only `toBuffer()` is async. Content is a string, a run `{ text, bold?, italic?, underline?, strike?, size?, color?, font? }`, or an array mixing both.
- `create` options: `pageSize` (`A4`, `Letter`, `Legal`, `A3`, `A5`), `orientation`, `margins` (points), `title`, `author`, `subject`, `font`, `fontSize`. `addList(items, { ordered: true })` numbers the list. Images are PNG or JPEG, and `width` and `height` are required.
- `const { text, blocks, properties } = await ketrics.Word.read(file.content)`: `blocks` holds paragraphs (`{ type: "paragraph", text, style?, headingLevel?, listLevel? }`) and tables (`{ type: "table", rows }`) in order. Formatting, images, headers, footers and comments are not returned.
- **Not supported:** editing or filling an existing .docx (read it, then build a new one), hyperlinks, a table of contents, merged cells, legacy `.doc`, and Word to PDF.
- Input over 50 MB is refused. Errors: `ketrics.Word.ParseError`, `ketrics.Word.WriteError`.

## Error classes

Every module groups its errors under its namespace, and each has `isError(err)` and `isErrorType(err, Class)` guards. Failures **throw**; branch on the class, not on message text.

| Module | Classes (all under `ketrics.<Module>.`) |
| --- | --- |
| `Volume` | `NotFoundError`, `AccessDeniedError`, `PermissionDeniedError`, `FileNotFoundError`, `FileAlreadyExistsError`, `InvalidPathError`, `FileSizeLimitError`, `ContentTypeNotAllowedError` |
| `Database` | `NotFoundError`, `AccessDeniedError`, `ConnectionError`, `QueryError`, `TransactionError` |
| `DocumentDb` | `NotFoundError`, `AccessDeniedError`, `PermissionDeniedError`, `ValidationError`, `OperationError` |
| `Secret` / `Parameter` | `NotFoundError`, `AccessDeniedError`, plus `DecryptionError`, `PayloadTooLargeError`, `ReservedContextKeyError` (Secret) and `InvalidJsonError` (Parameter) |
| `Messages` | `ValidationError`, `GroupNotFoundError`, `PermissionDeniedError` |
| `Job` | `NotFoundError`, `InvalidFunctionError`, `ExecutionError` |
| `Excel` / `Pdf` / `Word` | `ParseError`, `WriteError` |
| `Users` | `PermissionDeniedError` |
| `Applications` | `NotFoundError`, `NotDeployedError`, `PermissionDeniedError`, `InvocationError`, `TimeoutError` |
| `AI` | `FeatureDisabledError`, `AccessDeniedError`, `RateLimitError`, `QuotaExceededError`, `InvalidRequestError`, `ModelError` |

```typescript
try {
  await ketrics.Job.getStatus(jobId);
} catch (err) {
  if (ketrics.Job.isErrorType(err, ketrics.Job.NotFoundError)) return { status: "unknown" };
  throw err;
}
```

`PermissionDeniedError` means the application role lacks a grant for that resource: fix the role, not the code.

## Sandbox and limits

Handlers run in an isolated VM context. Available globals: `ketrics`, `console`, `module`, `exports`, `Buffer`, `URL`, `URLSearchParams`, `TextEncoder`, `TextDecoder`, `crypto` (`randomUUID`, `subtle`, `getRandomValues`), `setTimeout`/`setInterval`/`setImmediate` (and their `clear*`), `queueMicrotask`.

- **Not available:** `require`, `process`, `fetch`, `eval`, `new Function`, any Node API. Bundle pure-JS libraries with esbuild; use `ketrics.http` for network calls.
- **30 s per call** by default (a cross-app `invoke` shares the caller's deadline). Longer work belongs in `ketrics.Job.runInBackground` (up to 30 min).
- `ketrics.console` is the logger (CloudWatch, with tenant and app context); the global `console` is also wired to it.

## DocumentDB type casting pattern

The SDK requires `Record<string, unknown>` for writes but returns it for reads. Use double casts:

```typescript
// Writing typed objects → double cast to satisfy SDK
const item: MyInterface = { id: "123", name: "test", status: "active" };
await docdb.put(pk, sk, item as unknown as Record<string, unknown>);

// Reading → cast SDK response to your interface
const raw = await docdb.get(pk, sk);
const typed = raw as unknown as MyInterface;

// List results
const result = await docdb.list(pk, { skPrefix: "ITEM#" });
const items = result.items as unknown as MyInterface[];
```

This pattern is used throughout production code and is required whenever storing typed objects in DocumentDB.

## Duplicate prevention index pattern

Prevent the same item from being used in multiple active entities (e.g., a document can only be in one active nomina):

```typescript
// Key design: pk=ACTIVE_ITEMS#{scope}  sk=ITEM#{itemKey}

// Check before adding
const existing = await docdb.get(`ACTIVE_ITEMS#${scope}`, `ITEM#${itemKey}`);
if (existing) throw new Error("Item is already in use in another active entity");

// Add to index when item is added to an entity
await docdb.put(`ACTIVE_ITEMS#${scope}`, `ITEM#${itemKey}`, {
  itemKey,
  entityId,
  addedAt: new Date().toISOString(),
});

// Remove from index when item is removed or entity is completed/deleted
await docdb.delete(`ACTIVE_ITEMS#${scope}`, `ITEM#${itemKey}`);

// Bulk load for UI display (mark items as "in use")
const activeResult = await docdb.list(`ACTIVE_ITEMS#${scope}`, { skPrefix: "ITEM#", limit: 5000 });
const activeMap = new Map<string, string>();
for (const item of activeResult.items) {
  activeMap.set(item.itemKey as string, item.entityId as string);
}
// When listing available items, check: activeMap.has(itemKey)
```

## State machine pattern

Define entity states as a union type and validate transitions in each handler:

```typescript
type EntityState = "PENDIENTE" | "APROBADA" | "EN_PROCESO" | "CONTABILIZADA" | "ERROR";

interface MyEntity {
  id: string;
  estado: EntityState;
  // ...
}
```

### Transition rules

- **PENDIENTE**: Items can be added/removed/modified. Can transition to `APROBADA` or be deleted.
- **APROBADA**: Locked for modifications. Can transition to `EN_PROCESO` (background job) or back to `PENDIENTE`.
- **EN_PROCESO**: Intermediate state during async operations. Background job transitions to `CONTABILIZADA` or `ERROR`.
- **CONTABILIZADA**: Final success state. A user granted `revert` can return it to `APROBADA`.
- **ERROR**: Background job failed. A user granted `revert` can return it to `APROBADA` to retry.

Note the capabilities this workflow needs: `approve` for the forward transition and `revert` for the backward one. They are separate because the handlers must distinguish them — a worked example of "a handler must behave differently → new capability" (see [CONFIG_AND_DEPLOY.md](CONFIG_AND_DEPLOY.md)). Both belong in `PERMISSIONS` and in `actions`; which roles get them is then a config decision.

### Validating transitions in handlers

```typescript
const approveEntity = async (payload: { id: string }) => {
  requirePermission("approve");
  const entity = (await docdb.get(pk, sk)) as unknown as MyEntity;
  if (entity.estado !== "PENDIENTE") {
    throw new Error("Can only approve entities in PENDIENTE state");
  }
  // Additional business rules (e.g., must have items)
  if (entity.totalItems === 0) {
    throw new Error("Cannot approve an empty entity");
  }
  // ...
};

const revertEntity = async (payload: { id: string }) => {
  requirePermission("revert");
  const entity = (await docdb.get(pk, sk)) as unknown as MyEntity;
  if (entity.estado !== "CONTABILIZADA" && entity.estado !== "ERROR") {
    throw new Error("Can only revert CONTABILIZADA or ERROR entities");
  }
  // ...
};
```

## Dynamic SQL table naming

When building SQL with dynamic table names (e.g., per-company tables), validate identifiers before interpolation:

```typescript
const VALID_IDENTIFIER = /^[a-zA-Z0-9_]+$/;

if (!VALID_IDENTIFIER.test(empresa)) {
  throw new Error("Invalid table name identifier");
}
```

Use the appropriate quoting syntax for the database type:

```typescript
// PostgreSQL — double quotes
const tableName = `"prod"."${empresa}_softland_saldos_docs"`;

// MSSQL (SQL Server) — square brackets
const tableName = `[${empresa}].softland.cwmovim`;
```

Never interpolate user input into SQL without validation. Use parameterized queries (`$1`/`$2` for PostgreSQL, `?` for MSSQL) for values, and regex validation for identifiers.

## Comment system pattern

Comments use the CRUD handler template with chronological sort keys and a count index. Key design:

```typescript
// Store: pk=COMMENTS#{targetId}  sk=COMMENT#{createdAt}#{commentId}
// Index: pk=COMMENTINDEX#main     sk=TARGET#{targetId}  → { count, lastCommentAt }
// On add: increment count index. On delete: decrement (or remove if count <= 1).
// List: docdb.list(`COMMENTS#${targetId}`, { skPrefix: "COMMENT#", scanForward: false })
```

## Sharing and access control pattern

For resources with `owner`, `visibility` ("private"|"shared"), and `sharedWith` (string[]|"all") fields:

```typescript
// Access check helper — reuse in get/list/update handlers
function checkAccess(item: Record<string, unknown>, userId: string): void {
  if (item.owner === userId) return;
  if (item.visibility !== "shared") throw new Error("Access denied");
  const sw = item.sharedWith;
  if (sw === "all") return;
  if (Array.isArray(sw) && sw.includes(userId)) return;
  throw new Error("Access denied");
}

// List filter: items.filter(item => { checkAccess returns or throws })
```
