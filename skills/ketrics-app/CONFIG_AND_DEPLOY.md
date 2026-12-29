# Configuration and Deployment

## ketrics.config.json

The config file at the project root declares the application to the Ketrics platform.

### Full schema

```json
{
  "name": "my-ketrics-app",
  "version": "1.0.0",
  "description": "Description of the application",
  "runtime": "nodejs18",
  "actions": [
    { "code": "read", "description": "View items and reports" },
    { "code": "write", "description": "Create and modify items" },
    { "code": "export", "description": "Generate Excel and PDF exports" },
    { "code": "approve", "description": "Authorise items above the approval threshold" }
  ],
  "functions": [
    "getPermissions",
    "listItems",
    "createItem"
  ],
  "roles": [
    { "code": "viewer", "name": "Viewer", "description": "Read-only access", "actions": ["read"] },
    { "code": "clerk", "name": "Clerk", "description": "Day-to-day data entry", "actions": ["read", "write", "export"] },
    { "code": "approver", "name": "Approver", "description": "Authorises items", "actions": ["read", "approve"] }
  ],
  "environment": [
    { "name": "STRIPE_API_KEY", "description": "Secret resource code for the Stripe API key" },
    { "name": "INVOICE_DUE_DAYS", "description": "Days before an invoice is flagged overdue" }
  ],
  "entry": "dist/index.js",
  "include": ["dist/**/*"],
  "exclude": ["node_modules", "*.test.js", "*.spec.js"],
  "resources": {
    "documentdb": [
      {
        "code": "app-data",
        "description": "What this DocumentDB stores"
      }
    ],
    "volume": [
      {
        "code": "exports",
        "description": "What files this volume stores"
      }
    ],
    "secret": [
      {
        "code": "stripe-key",
        "description": "What this secret holds",
        "environmentVariable": "STRIPE_API_KEY"
      }
    ],
    "parameter": [
      {
        "code": "billing-config",
        "description": "Shared, non-secret JSON configuration this app reads"
      },
      {
        "code": "companies",
        "description": "Company codes and names a role may be limited to (data scope source)"
      }
    ],
    "connection": [
      {
        "code": "main-db",
        "description": "SQL data connection this app queries"
      }
    ]
  },
  "scopes": [
    { "code": "company", "name": "Company", "description": "Company whose data a role may read", "values": { "parameter": "companies" } }
  ]
}
```

The `documentdb`, `volume`, `parameter` and `connection` entries above declare no
`environmentVariable`: their names are **derived** (`APP_DATA_DOCDB`, `EXPORTS_VOLUME`,
`BILLING_CONFIG_PARAMETER`, `COMPANIES_PARAMETER`, `MAIN_DB_CONNECTION`). The `secret` entry names one explicitly, so
`STRIPE_API_KEY` must also appear in `environment`. Both forms are valid — see
[Resource declarations](#resource-declarations--never-hardcode-resource-codes).

> **`environmentVariables` was renamed to `environment`.** This is not a deprecation: a config
> that still uses the old key **fails the deploy** with
> `ketrics.config.json: "environmentVariables" was renamed to "environment" — rename the key`.
> It is never silently ignored.

### Field descriptions

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Application identifier (lowercase, hyphens) |
| `version` | Yes | Semver version string |
| `description` | No | Human-readable description |
| `runtime` | No | `nodejs18` (default), `nodejs20` or `static`; the platform ignores it, keep `nodejs18` |
| `actions` | Yes | The **capabilities** the app enforces (e.g. `read`, `write`, `export`, `approve`). Each entry is a bare string or `{ code, description }`. On deploy these **become the app's "Supported Actions"**. Max 50 |
| `functions` | No | Handler function names. SHOULD match the exports in `backend/src/index.ts`. Stored as metadata |
| `roles` | No | Application roles to create, as `{ code, name, description?, actions }`. Every action listed must be declared in `actions`. Max 20 |
| `environment` | No | Env vars the app needs, as `{ name, description }`. Missing ones are created (empty) on deploy. Max 50 |
| `agentTools` | No | Tools for Ketrics Agent ("Ask Ketrics"), at most 25: `{ name, handler, title, shortDescription, description, action, readOnly, inputSchema }`. Read tools (`readOnly: true`) or write tools (`readOnly: false`, confirmed by the user, stricter `inputSchema`). Validated by the CLI (>= 0.17.0; >= 0.18.0 with write tools) and on deploy. A tenant administrator installs them. See [AGENT_TOOLS.md](AGENT_TOOLS.md) |
| `menu`, `submenu` | No | Launcher placement, 1-50 characters each. **Seeded, not synced**: applied only while the application has no value, so a tenant admin's categorisation survives every redeploy |
| `entry` | Yes | Path to the built backend bundle (relative to `backend/`) |
| `include` | Yes | Glob patterns for files to include in deployment (at least one; the CLI rejects a config without it) |
| `exclude` | No | Glob patterns for files to exclude |
| `resources` | No | Declares the DocumentDB, Volume, Secret, Parameter and Connection resources the app uses, and the other applications it invokes. Each binds to an environment variable, declared or derived (see below) |
| `scopes` | No | Data scopes an administrator can give a role a subset of values for, as `{ code, name, description?, values: { parameter } }`. Max 5. The application must check them itself. See [Data scopes](#data-scopes) |
| `webhooks` | No | Messages other systems may send to the app, as `{ code, name, description?, function, signature }`. Max 10. CLI >= 0.25.0. See [Webhooks](#webhooks) |

### What deploy does with this file

On `ketrics deploy` the CLI bundles `ketrics.config.json` into the deployment ZIP and the platform syncs the application record from it:

- **`actions`** replaces the app's Supported Actions (skipped for marketplace-installed apps). Any descriptions you wrote are stored alongside them and surface in the portal's role builders.
- **`roles`** — one application role is created per declared role, granting `<appCode>:<action>` for every action it lists. Creation is idempotent: redeploying does not duplicate roles that already exist.
- **`environment`** — every declared variable that does not already exist on the app is created with an **empty value**; existing values are never overwritten. Fill the real values in the Ketrics dashboard.
- **`resources`** are persisted with every binding resolved — the platform fills in each entry's `environmentVariable`, deriving it when the config omitted one, so nothing downstream re-derives it.
- **`functions`** are stored as metadata.
- **`scopes`** replace the application's declared scopes on every deploy. A scope removed from the file is removed from the application on the next deploy.
- **`webhooks`** replace the declared webhooks on every deploy. A webhook created from an entry that is gone keeps its messages without running them, until a version declares the entry again.

The outcome is recorded on the deployment itself as `configSync` (`applied`, `skipped` or `failed`, with counts per kind and an `error` message when it failed), so a sync that fails is visible rather than silent; a failed sync does not fail the deployment. A deploy whose ZIP has no config is `skipped` (`no-config`) — the same silent failure as an old CLI.

### `actions` are capabilities, not roles and not handlers

`actions` is the list of **capabilities** the app enforces — the values that appear in `ketrics.requestor.applicationPermissions` and that `requirePermission` checks. Typical values: `read`, `write`, `export`, `approve`.

Two things `actions` is **not**:

- **Not handler names.** Handler names go in `functions`. One permission per handler means a tenant admin composing a role has to know the codebase, and every renamed handler breaks a role.
- **Not role names.** `["admin", "editor", "user"]` looks reasonable and is the older convention, but it collapses the `roles` block into a 1:1 restatement of `actions` and makes partial combinations impossible. The moment someone needs "can approve but not edit", a role-named action list forces you to invent a new action and change code. Capabilities are the atoms; roles are the combinations.

An entry may carry a description, and the two forms may be mixed in one array:

```jsonc
"actions": [
  { "code": "approve", "description": "Authorise stock adjustments over the threshold" },
  "read"
]
```

Write the description for the tenant admin who will compose roles from it — what the capability lets someone do, not what the code does. Descriptions live only in the config; never duplicate them into `permissions.ts`, because nothing keeps two copies honest.

### Functions sync rule

The `functions` array SHOULD list every exported handler name from `backend/src/index.ts`, including background handlers prefixed with `_`. It is metadata describing the app's callable surface.

```
backend/src/index.ts exports  <-->  ketrics.config.json functions
```

Keep these in sync when adding or removing handlers.

## Choosing what goes in the config

The tables above say what each field *is*. Deciding what to put in them is the harder part. Work
in this order: capabilities, then roles, then the code that enforces them, then storage.

### Choosing capabilities for `actions`

Pick a handful of verbs that describe **what the app enforces**, not what it contains. Three to
six is the normal range:

| App | `actions` |
|---|---|
| Invoicing | `read`, `write`, `export`, `approve` |
| Inventory | `read`, `write`, `adjust_stock` |
| Read-only dashboard | `read`, `export` |

A capability earns its place when both are true:

- **The code enforces it.** At least one handler calls `requirePermission` with it. A capability
  no handler checks grants nothing — it is decoration in the role picker.
- **It is stable.** Adding a feature should usually add handlers, not capabilities. If every new
  screen needs a new action, the list is modelling features rather than permissions.

### New capability, or new role?

Ask what the *code* has to check:

- **A handler must behave differently → new capability.** If you would write
  `requirePermission("…")` with a code that does not exist yet, that is a real new capability.
  Guarding "post to the ledger" with `approve` rather than `write` is the usual case: the app
  genuinely needs to let someone edit records without letting them post.
- **Only the audience changes → new role.** "Warehouse staff read and write but never export"
  needs no code change: `read`, `write` and `export` already exist, so add a role granting the
  first two. Reorganising who-can-do-what is a config edit, not a deploy of new logic.

Reach for a new capability only when a guard needs it. Everything else is a role.

### Designing `roles` over those capabilities

A role is a named bundle of capabilities matching a job someone does. Name it after the job
(`viewer`, `clerk`, `approver`), never after the capability.

```json
"actions": [
  { "code": "read", "description": "View invoices and customers" },
  { "code": "write", "description": "Create and modify invoices" },
  { "code": "export", "description": "Generate Excel and PDF exports" },
  { "code": "approve", "description": "Authorise invoices above the approval threshold" }
],
"roles": [
  { "code": "viewer", "name": "Viewer", "actions": ["read"] },
  { "code": "clerk", "name": "Clerk", "actions": ["read", "write", "export"] },
  { "code": "approver", "name": "Approver", "actions": ["read", "approve"] }
]
```

The overlaps are the point:

- **`read` is shared by all three roles.** Capabilities are meant to be reused across roles —
  that reuse is what makes them composable. A "read-only role" is not a platform concept; it is
  simply a role whose only capability is `read`.
- **`approver` holds `approve` without `write`.** Someone can authorise an invoice without being
  able to edit it — a separation of duties that role-shaped actions cannot express.
- **Nobody holds all four.** Full access comes from the `*` wildcard, not from a role listing
  everything.

Validation: `code` unique and matching `/^[a-zA-Z][a-zA-Z0-9_-]*$/`, non-empty `name`, and every
entry in `roles[].actions` declared in the top-level `actions` — a role naming an undeclared
capability fails the deploy. Max 20 roles.

**Declared roles fully replace the old behaviour** where the platform generated one role per
action. If you omit `roles`, no per-user application roles are created at all — only the
APPLICATION resource role — and the tenant admin is left with capabilities and nothing to assign.
Declare the roles you want.

### Keeping the config and the code in agreement

The capabilities in `actions` and the `PERMISSIONS` tuple in `backend/src/permissions.ts` are two
lists that must match, and **nothing verifies them**. The typed guard catches typos *inside* the
code; it cannot catch a capability added to one file and forgotten in the other:

- in the config but not in `PERMISSIONS` → no handler can use it;
- in `PERMISSIONS` but not in the config → no role can grant it, so every handler guarding it
  throws for everyone.

Edit both in the same commit, and read the two lists side by side before deploying. See
[BACKEND_REFERENCE.md](BACKEND_REFERENCE.md) for the guard itself.

### Resource declarations — never hardcode resource codes

Each `resources` entry declares a resource the app depends on. An entry has three fields:

- **`code`** — a **logical identifier** for the resource slot (e.g. `app-data`, `exports`, `stripe-key`). It is a stable label for the declaration — **not** the platform resource code, and not an environment variable name. It must be unique within its kind.
- **`description`** — optional; what the resource is for.
- **`environmentVariable`** — **optional**; the name of an environment variable that holds the real resource code at runtime. If you name one, it must be declared in `environment` (deploy validation rejects an unknown reference). If you omit it, the name is **derived** from the kind and code.

The real resource code is never written in the config or in handler source. It reaches the app through the environment variable: in the Ketrics dashboard, the application's Update form shows a **resource picker** for every declared resource, letting an admin select an existing resource of the matching type — the chosen code is saved into the bound environment variable.

Why: resource codes differ per tenant and per environment. A hardcoded code ties the bundle to one tenant's infrastructure and breaks on deploy to another.

#### Derived environment variable names

When `environmentVariable` is omitted, the platform derives it: uppercase the `code`, replace every
character outside `A-Z0-9` with `_`, collapse runs of `_` and trim the edges, prefix `X_` if the
result would start with a digit, then append the kind's suffix.

| Kind | `code` | Derived variable |
|------|--------|------------------|
| `documentdb` | `app-data` | `APP_DATA_DOCDB` |
| `volume` | `exports` | `EXPORTS_VOLUME` |
| `secret` | `stripe-key` | `STRIPE_KEY_SECRET` |
| `parameter` | `billing-config` | `BILLING_CONFIG_PARAMETER` |
| `connection` | `main-db` | `MAIN_DB_CONNECTION` |
| `application` | `accounting` | `ACCOUNTING_APPLICATION` |
| `model` | `summaries` | `SUMMARIES_MODEL` |

A derived name needs **no** entry in `environment` — it is implicit, and it is created and made
mandatory exactly like a declared one. Name a variable explicitly only when you want something the
derivation would not produce; if a `code` cannot be mapped to a valid variable name at all, the
deploy fails and asks for an explicit `environmentVariable`.

Whichever form you use, the pattern in handlers is the same:

1. Declare the resource under its kind, with or without an explicit `environmentVariable`.
2. In handlers, read the code via `ketrics.environment["VAR_NAME"]` — never a string literal.

Resource kinds: `documentdb`, `volume`, `secret`, `parameter`, `connection`, `application`, and `model`. An unknown
kind is rejected by name on deploy, not ignored.

**DocumentDB**: NoSQL document stores.

```json
"resources": {
  "documentdb": [
    { "code": "app-data", "description": "Main application data" },
    { "code": "audit-log", "description": "Audit trail entries" }
  ]
}
```

Bound to the derived `APP_DATA_DOCDB` and `AUDIT_LOG_DOCDB` — no `environment` entries needed.

```typescript
// ✅ read the code from the environment
const docdb = await ketrics.DocumentDb.connect(ketrics.environment["APP_DATA_DOCDB"]);

// ❌ never hardcode the resource code
const docdb = await ketrics.DocumentDb.connect("app-data");
```

**Volume**: File storage buckets — same rule.

```json
"resources": {
  "volume": [
    { "code": "exports", "description": "Excel and PDF exports" }
  ]
}
```

```typescript
const volume = await ketrics.Volume.connect(ketrics.environment["EXPORTS_VOLUME"]);
```

**Secret**: Encrypted secrets (API keys, tokens) — same rule. Here the binding is named
explicitly, so it must also be declared in `environment`:

```json
"environment": [
  { "name": "STRIPE_API_KEY", "description": "Secret code for the Stripe API key" }
],
"resources": {
  "secret": [
    { "code": "stripe-key", "description": "Stripe API key", "environmentVariable": "STRIPE_API_KEY" }
  ]
}
```

**Parameter**: shared, **unencrypted** JSON configuration — the non-secret twin of Secret, meant
for settings several applications read from one place.

```json
"resources": {
  "parameter": [
    { "code": "billing-config", "description": "Currency, tax rate and invoice terms" }
  ]
}
```

```typescript
const config = await ketrics.Parameter.get(ketrics.environment["BILLING_CONFIG_PARAMETER"]);
```

Declaring the resource is what grants the app access: deploy seeds the application role's
`parameter:GetParameterValue` grant, scoped to `parameter:{code}`, and `Parameter.get` throws
`AccessDeniedError` for a parameter the app never declared. **Parameter values are stored in plaintext and are readable by anyone holding
`parameter:DescribeParameter` for a matching pattern — credentials belong in `secret`.** See
[ketrics.Parameter](BACKEND_REFERENCE.md#ketricsparameter) for the read API and its per-invocation
memo.

**Connection**: SQL data connections — same rule.

```json
"resources": {
  "connection": [
    { "code": "main-db", "description": "ERP database this app queries" }
  ]
}
```

```typescript
const db = await ketrics.Database.connect(ketrics.environment["MAIN_DB_CONNECTION"]);
```

Ketrics-managed databases need no separate kind: they are reached through a connection record like
any other.

**Application**: another Ketrics application this one invokes. Needs CLI >= 0.22.0.

```json
"resources": {
  "application": [
    { "code": "accounting", "description": "Creates the accounting entries" }
  ]
}
```

```typescript
const accounting = await ketrics.Applications.connect(ketrics.environment["ACCOUNTING_APPLICATION"]);
```

The picker lists the tenant's other applications, and the generated application role gets
`application:InvokeFunction` on every function of the picked one. To move an app that already keeps
the code in its own variable, leave that variable in `environment` and name it in
`environmentVariable`: the stored value is kept.

**Model**: an AI model this app calls through `ketrics.AI`. Needs CLI >= 0.24.0.

```json
"resources": {
  "model": [
    { "code": "summaries", "description": "Writes the ticket summaries" }
  ]
}
```

```typescript
const model = ketrics.environment["SUMMARIES_MODEL"];
if (!model) throw new Error("SUMMARIES_MODEL is not configured");
const res = await ketrics.AI.chat({ model, messages });
```

The picker lists the models the organization allows (Settings, AI models for applications; every
model until it sets a list), and the generated application role gets `ai:InvokeModel` on the picked
model only. Declare one entry per use when different tasks need different models. An app that already
keeps the alias in its own variable names it in `environmentVariable`, as for applications.

#### `resources` entry, or plain `environment` entry?

Both end up as environment variables the handler reads. The only question is whether the platform
has a resource to pick.

**Use a `resources` entry when the value is the code of a Ketrics-managed resource** — there are
seven kinds: `documentdb`, `volume`, `secret`, `parameter`, `connection`, `application`, `model`. Declaring it makes the
Application form render a resource picker, so an admin chooses from the resources that exist
instead of typing a code from memory, and deploy seeds the matching grant on the application role.

**Use a plain `environment` entry for everything else** — API base URLs, thresholds, feature
flags and recipient lists.

```json
"environment": [
  { "name": "INVOICE_DUE_DAYS", "description": "Days before an invoice is flagged overdue" }
]
```

**The rule: if the value names a platform object of one of the seven kinds, it is a `resources`
entry; if it is a plain value the app just needs, it is an `environment` entry.**

> **SQL data connections changed sides.** They used to be the standard example of a platform
> object with no resource kind, declared as a plain `environment` entry. Since `connection` became
> a declarable kind they belong under `resources` — a config that still declares them as a bare
> environment variable keeps working, but gets no picker and no auto-granted
> `connection:{code}`.

### Data scopes

A data scope lets an administrator give a role a subset of the values of a shared parameter, for example some companies out of several. The platform stores that choice and delivers it to the application, but it is advisory: the platform does not enforce it, so the application must check every data access with `ketrics.requestor.can()`. Declare the parameter under `resources`, then point each scope at it through `values.parameter`:

```json
"resources": { "parameter": [{ "code": "companies" }] },
"scopes": [
  {
    "code": "database",
    "name": "Database",
    "description": "Company database the user may open",
    "values": { "parameter": "companies" }
  }
]
```

The source parameter's value must be a flat JSON object that maps each key to a label:

```json
{ "ACME": "Acme Ltd", "BETA": "Beta SA" }
```

Every value is a string label. The object holds at most 500 keys. Each key is 1 to 128 characters, is never `"*"`, and has no control characters. Anything else, for example a nested object or an array, is **malformed**: the administrator gets no options to pick from, and an assignment with chosen keys gets no values for that scope (it fails closed). Assignments with no stored `scopes` (legacy) and assignments set to all values (`"*"`) are unaffected, because `"*"` is never checked against the parameter. Keys are case-sensitive and matched exactly.

- `code` is lowercase, starts with a letter or digit, and uses letters, digits and hyphens, at most 50 characters. `constructor` and `prototype` are reserved.
- `name` is required, 1 to 100 characters. `description` is optional, at most 500 characters.
- `values` takes exactly one of two keys: `parameter`, which must name a `resources.parameter` entry, or `function`, which must name an entry of `functions` (see [Lists from a function](#lists-from-a-function) below). Both, or neither, is an error.
- `dependsOn` (optional) makes the scope a child of an earlier scope (see [Dependent scopes](#dependent-scopes) below).
- Any other key in a scope or in `values` is an error, so a typo never passes silently.
- At most 5 scopes per application.
- Removing a scope from the config removes it from the application on the next deploy, but the values stored on assignments are kept. If the same code is declared again, those values apply again.

`ketrics validate` and `ketrics deploy` apply the same rules and messages as the platform, so a bad scope fails locally. Pin the CLI to `@^0.19` when the app declares plain scopes, and to `@^0.21` when it uses `dependsOn` or `values.function` (0.19 and 0.20 refuse `values.function`; 0.19 refuses `dependsOn`). An application without `scopes` is unaffected. A list key that ends in `/*` makes the list malformed, because it would read as a wildcard.

#### Dependent scopes

A scope with `dependsOn` is a **child** of another scope, for example a cost center under a company. One level only: the parent must be declared earlier and have no `dependsOn` of its own, and a parent has at most one child.

```json
"scopes": [
  { "code": "database", "name": "Company", "values": { "parameter": "companies" } },
  { "code": "cost-center", "name": "Cost center", "dependsOn": "database",
    "values": { "parameter": "cost-centers" } }
]
```

The child's parameter is keyed by **parent key**, each value an object of child keys and labels:

```json
{ "ACME": { "100": "Administration", "200": "Sales" },
  "BETA": { "100": "Administration", "300": "Warehouse" } }
```

The platform flattens it to **composite keys** `PARENT/CHILD` (`ACME/100`, `BETA/300`); only the first `/` splits, so a parent key must not contain `/`. Children of a parent that is not in the parent's current list are dropped. On the assignment screen the administrator ticks companies first, and a group of cost centers appears under each, with an "All of <company>" option that is stored as `ACME/*` (it includes cost centers added later). A child value whose parent the same assignment does not grant is refused (`400 DATA_SCOPE_ORPHAN_CHILD`). In code, build the value with `ketrics.requestor.scopeKey(parent, child)` and check it together with its parent (see [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md#dependent-scopes-composite-keys)).

#### Lists from a function

`"values": { "function": "listCostCenters" }` fills a scope from one of the application's own functions instead of a parameter, for lists that are too large or change too often for a parameter. The name must be in `functions`.

- The assignment screen runs the function **live** each time it asks for the options. The function takes no input, must return within **10 seconds**, and returns at most **5,000** entries: `[{ key, label }]`, or `[{ parent, key, label }]` for a dependent scope (the platform builds `parent/key`).
- It runs with **no user and no permissions** (`ketrics.requestor.type === "PLATFORM_LIST"`, `grants: []`, `can()` always `false`), with the application's own resource access, read-only. It must not depend on who is asking.
- **A list function is private.** The platform refuses every direct call to it (HTTP, agent tools, the Claude connection, other applications, background and scheduled jobs) with `403 FUNCTION_INTERNAL_ONLY`, and the CLI and the deployment refuse an `agentTools` entry whose `handler` is one. Do not reuse a list function for anything else.
- If the function fails or times out, the screen shows the saved values read-only and allows only "All", "None" or keeping the saved values.
- Grants deliver the values the administrator saved; the platform does not call the function when it builds grants. A value the function stops returning keeps granting until an administrator saves that assignment (the screen flags it).

The platform only stores the declaration and delivers the grants. **Your application must enforce them.** Before it reads or changes data, call `ketrics.requestor.can(action, { <code>: value })` with the values the request actually touches, for example `{ database: "ACME" }`. Checking only `applicationPermissions` over-grants: a user with the `read` capability would see every company. See [`ketrics.requestor`: Data scopes](BACKEND_REFERENCE.md#data-scopes) for the full check.

A data scope is **not a database boundary**. It narrows what the application chooses to do. The database login still reaches all the data it is allowed to reach. For a hard separation, use separate connections with separate logins, or database roles on managed databases.

**Rollout and behaviour of scope values:**

- Existing assignments with no stored `scopes` count as all values until an administrator edits them, so deploying scopes restricts nobody at first. Narrow them before the application starts calling `can()`.
- A scope added later gives assignments that were already edited no values for that code: an administrator must pick them.
- A personal access token (PAT) acts with its owner's grants.

**A scope source is not secret.** Anyone who may assign roles can read the keys and labels of the parameter a scope uses. Never use a parameter with sensitive keys or labels as a scope source; use a parameter that holds only identifiers and names that the people assigning the role may see.

### Webhooks

A webhook lets another system run one function of the app by sending it a message. Needs CLI >= 0.25.0. Webhooks are not on for every organization yet: ask Ketrics support before building on them.

```json
"functions": ["listMessages", "receiveWhatsappMessage"],
"webhooks": [
  {
    "code": "whatsapp-messages",
    "name": "WhatsApp messages",
    "description": "Saves each customer message.",
    "function": "receiveWhatsappMessage",
    "signature": "meta"
  }
]
```

| Key | Rule |
|-----|------|
| `code` | 1-50 lowercase letters, numbers and hyphens, starting with a letter or number; unique. Keep it stable: created webhooks refer to it |
| `name` | 1-100 characters, shown to the administrator |
| `description` | Optional, at most 500 characters |
| `function` | An entry of `functions`. It cannot fill a data scope or be an agent tool's `handler` |
| `signature` | `meta` (WhatsApp, Instagram, Messenger) or `standard` ([Standard Webhooks](https://www.standardwebhooks.com/)). Any other sender is not supported |

Any other key is an error.

- **The declaration opens no URL.** After the deploy, a full administrator creates the webhook in the application's **Webhooks** tab: picks the entry, names it, chooses the service account it runs as, saves the sender's secret and copies the URL to the other system. One entry can have several webhooks, for example one per shop.
- **The service account needs a role in this app** with the capability the function checks. Declare a small role for it.
- **Never put the URL or the secret in the code, a parameter or an environment variable.** Ketrics keeps the secret and checks the signature.
- **The function is private**: a direct call gets `403 FUNCTION_INTERNAL_ONLY`. Do not reuse a function the frontend calls.

How to write the function: [BACKEND_REFERENCE.md](BACKEND_REFERENCE.md#webhooks).

## Backend build

Uses esbuild to bundle the single `backend/src/index.ts` into `backend/dist/index.js`.

### `backend/package.json`

```json
{
  "name": "my-ketrics-app-backend",
  "version": "1.0.0",
  "main": "dist/index.js",
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --target=es2020 --outfile=dist/index.js",
    "clean": "rm -rf dist"
  },
  "devDependencies": {
    "@ketrics/sdk-backend": "0.33.0",
    "@types/node": ">=24.0.0",
    "esbuild": "^0.27.2",
    "typescript": "^5.3.3"
  }
}
```

### `backend/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "outDir": "dist",
    "rootDir": "src",
    "types": ["node", "@ketrics/sdk-backend"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Build command

```bash
cd backend && npm run build
# Outputs: backend/dist/index.js
```

## Frontend build

Uses tsc for type-checking and Vite for bundling.

### Build command

```bash
cd frontend && npm run build
# Outputs: frontend/dist/ (static files)
```

### Development

```bash
cd frontend && npm run dev
# Starts Vite dev server with mock handlers (no backend needed)
```

## Environment variables

Declare every environment variable the app needs in `ketrics.config.json` under `environment`. On deploy, any declared variable that does not yet exist on the app is created with an **empty value** — an admin then fills the real value in the Ketrics dashboard. Existing values are never overwritten by a deploy.

Access them at runtime via `ketrics.environment["VAR_NAME"]` in backend handlers.

Names must match `/^[A-Z][A-Z0-9_]*$/` (uppercase, digits and underscores, starting with a letter), be unique, and be at most 128 characters. Max 50 entries.

### Declared variables are mandatory

The app's declared variables are every entry in `environment` **plus** every variable bound to a
`resources` entry, whether that binding was named explicitly or derived. All of them are mandatory:

- They **cannot be deleted or renamed** in the portal while the config declares them.
- Their **values stay editable** — that is the whole point; the admin fills them in, and for a
  resource-bound variable the resource picker writes the chosen code through the same path.
- If a later deploy drops one from the config, the existing value is left untouched; it simply
  stops being mandatory and can be deleted again.

So declare only what the app actually reads. An unused declaration is a permanent empty row in
someone else's portal.

**All resource codes belong in environment variables.** DocumentDB, Volume, Secret, Parameter, Connection and application codes, and AI model aliases, must never be hardcoded in source — declare each resource (or an `environment` entry, for anything that is not one of the seven kinds) and read the value from `ketrics.environment` in handler code (see "Resource declarations" above).

Common variables to declare for your app:

| Variable | Type | Description |
|----------|------|-------------|
| `*_DOCDB` | String | DocumentDB resource code (one env var per DocumentDB resource) |
| `*_VOLUME` | String | Volume resource code (one env var per Volume) |
| `*_SECRET` / `*_KEY` | String | Secret resource code (one env var per Secret) |
| `*_PARAMETER` | String | Parameter resource code (one env var per Parameter) |
| `*_CONNECTION` | String | SQL data connection code (one env var per Connection) |
| `*_APPLICATION` | String | Code of another application, for cross-app invocation (one env var per application) |
| `*_MODEL` | String | Alias of an AI model, for `ketrics.AI` (one env var per use) |
| Custom variables | String | App-specific configuration (API keys, feature flags, ...) |

## GitHub Actions deployment

> **Never install the CLI unpinned.** `npm install -g @ketrics/ketrics-cli` on any Node older
> than 24 does **not** fail — npm walks back through the version history to `0.1.0`, whose
> `engines` field still allows old Node, and installs that. The ancient CLI then builds a ZIP with
> no `ketrics.config.json` in it and **reports a successful deploy**, so the app silently keeps its
> previous actions, roles and declared variables while CI stays green. Three things together
> prevent it: `node-version: 24`, a pinned version (`@0.25.1` in CI), and an `.npmrc` with
> `engine-strict=true` so an engine mismatch becomes an error instead of a silent downgrade.
>
> **The range must reach 0.15.** Deploy uploads are encrypted with the organization's own KMS key,
> and a CLI older than 0.15.0 doesn't send the signed encryption headers, so its deploy fails. For a
> 0.x version `^0.14` means `>=0.14.0 <0.15.0`, so it never picks 0.15 up: bump the pin.

### `.npmrc` (repository root)

```
engine-strict=true
```

### Connect the repository

The workflow has no `KETRICS_TOKEN`. GitHub signs an identity for each run (OIDC), and Ketrics accepts it only from the repository, branch and workflow file connected to the application.

1. In the portal, open the application > **Deployment** > **GitHub deploys** > **Connect repository**.
2. Enter the repository (`owner/name`), the branch that deploys and the workflow file name (`deploy.yml`). If you also enter a GitHub environment, the deploy job must use it.
3. Add the two repository variables below.

An application can have up to 10 connections, for example one per branch. A connection keeps working while the person who created it is active in the organization; otherwise reconnect the repository in the portal. Renaming the workflow file or changing the branch needs a new connection.

The one-click setup in the portal does all of this.

| Name | Type | Where to set | Description |
|------|------|-------------|-------------|
| `KETRICS_TENANT_ID` | Variable | GitHub repo > Settings > Variables | Your tenant UUID |
| `KETRICS_APPLICATION_ID` | Variable | GitHub repo > Settings > Variables | Your application UUID |

### `.github/workflows/deploy.yml`

```yaml
# Deploys this application to Ketrics without a stored token: GitHub signs an
# identity for the run, and Ketrics accepts it when this repository, branch and
# workflow file are connected to the application (portal: the application >
# Deployment > GitHub deploys).
#
# The two jobs are the protection, keep them apart:
#   build   runs npm packages, and cannot deploy
#   deploy  can deploy, and runs nothing from this application's packages
name: Deploy to Ketrics

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - "backend/**"
      - "frontend/**"
      - "ketrics.config.json"
      - ".github/workflows/deploy.yml"

env:
  KETRICS_API_URL: https://api.ketrics.ai/api/v1
  KETRICS_RUNTIME_URL: https://runtime.ketrics.ai
  # Not secrets. Settings > Secrets and variables > Actions > Variables
  KETRICS_TENANT_ID: ${{ vars.KETRICS_TENANT_ID }}
  KETRICS_APPLICATION_ID: ${{ vars.KETRICS_APPLICATION_ID }}

# Nothing by default; each job asks for what it needs
permissions: {}

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: 24

      - run: npm ci
        working-directory: backend
      - run: npm run build
        working-directory: backend

      - run: npm ci
        working-directory: frontend
      - run: npm run build
        working-directory: frontend

      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: dist
          path: |
            backend/dist
            frontend/dist
          if-no-files-found: error
          retention-days: 1

  deploy:
    needs: build
    # A manual run from another branch only builds
    if: github.ref_name == github.event.repository.default_branch
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment: prod
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: 24

      # An exact version, with install scripts off: this job can deploy.
      # 0.23.0 is the first CLI that signs in with GitHub's identity.
      - run: npm install -g --ignore-scripts @ketrics/ketrics-cli@0.25.1

      # Unpacked outside the repository, so the build job can only hand over
      # the two dist folders and not replace other files here.
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: dist
          path: ${{ runner.temp }}/dist
      - run: |
          mv "$RUNNER_TEMP/dist/backend/dist" backend/dist
          mv "$RUNNER_TEMP/dist/frontend/dist" frontend/dist

      - run: ketrics deploy --prebuilt
```

- **`build` runs npm packages and cannot deploy.** Packages run code during `npm ci` and the build, so this job has no `id-token: write` and no secret.
- **`deploy` can deploy and never runs the application's packages.** It installs only the CLI, at an exact version with `--ignore-scripts`, and `ketrics deploy --prebuilt` uploads the `dist` folders without building.
- **Commit `package-lock.json`** in `backend/` and `frontend/`; `npm ci` fails without it.
- **Pin actions to a commit SHA**, not to a tag that can move.

### Moving from a token

A repository that still uses the `KETRICS_TOKEN` secret keeps working. To move it: connect the repository in the portal, replace the workflow with the one above, run it once, and then delete the secret and revoke the token.

### Other CI systems

GitLab, Bitbucket, Jenkins and others deploy with a deployment token (portal: the application > **Deployment**). Keep the same two jobs, and make `KETRICS_TOKEN` readable **only by the deploy job**. In GitLab, mask and protect the variable and limit it to the `production` environment:

```yaml
stages: [build, deploy]

build:
  stage: build
  image: node:24
  script:
    - (cd backend && npm ci && npm run build)
    - (cd frontend && npm ci && npm run build)
  artifacts:
    paths: [backend/dist, frontend/dist]
    expire_in: 1 day

deploy:
  stage: deploy
  image: node:24
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  variables:
    KETRICS_API_URL: https://api.ketrics.ai/api/v1
    KETRICS_TENANT_ID: <tenant id>
    KETRICS_APPLICATION_ID: <application id>
  script:
    - npm install -g --ignore-scripts @ketrics/ketrics-cli@0.25.1
    - ketrics deploy --prebuilt
```

## Manual deployment

For local deployment without CI/CD:

1. Install the CLI — **with an explicit tag**, on Node 24 or newer:

```bash
node --version              # must be >= 24
npm install -g @ketrics/ketrics-cli@latest
ketrics --version           # confirm you did not get 0.1.0
```

Plain `npm install -g @ketrics/ketrics-cli` can silently resolve to 0.1.0 on an older Node — see
the warning under GitHub Actions deployment. If `ketrics --version` prints `0.1.0`, upgrade Node
and reinstall before deploying anything.

2. Create a `.env` file at the project root:

```
KETRICS_API_URL=https://api.ketrics.ai/api/v1
KETRICS_RUNTIME_URL=https://runtime.ketrics.ai
KETRICS_TENANT_ID=<your-tenant-id>
KETRICS_APPLICATION_ID=<your-application-id>
KETRICS_TOKEN=<your-token>
```

3. Build and deploy:

```bash
cd backend && npm run build && cd ..
cd frontend && npm run build && cd ..
ketrics deploy --env .env
```

**The README ships with the deploy.** `ketrics deploy` bundles `README.md` from the project root into the
deployment ZIP and records the git commit the deploy was built from. The platform stores the README with
that deployment, so the requirements agent reads the README of the version that is actually running. Before
uploading, the CLI compares that commit with the application's last deployed commit: if files under
`backend/` or `frontend/src/` changed and neither `README.md` nor `frontend/src/utils/guia.ts` did, it prints
a warning. The warning never fails the deploy; no git repository, an unknown commit or a dirty tree only
prints a note. Rules for the README's content: [SKILL.md → README (required)](SKILL.md#readme-required).

### CLI commands

| Command | Does |
|---|---|
| `ketrics create <app-name> [-t template]` | New app from a template (Blank, HelloWorld...), including `CLAUDE.md`, `.claude/` and `tests/` |
| `ketrics validate [-c config] [-e .env]` | Checks `ketrics.config.json` and the `.env` without building; run it before every deploy |
| `ketrics build` | Builds frontend and backend only |
| `ketrics deploy [-e .env] [--prebuilt] [--dry-run]` | Build and deploy; `--prebuilt` uploads the existing `dist` folders without building (CI); `--dry-run` shows what would upload |
| `ketrics run tests/test.<fn>.json [-e .env] [-v]` | Sends the request in a JSON file (`endpoint`, `method`, `headers`, `body.payload`, with `{{tenantId}}`, `{{applicationId}}`, `{{token}}` filled from the `.env`) to call one deployed function; needs `KETRICS_AUTH_TOKEN` (a user access token) and `KETRICS_RUNTIME_URL` in the `.env`; the templates ship one `tests/test.*.json` per handler |
| `ketrics skills [--project]` | Installs this skill into `~/.claude/skills` (or `./.claude/skills`) |
| `ketrics update [--check]` | Updates the CLI |

Templates also ship `.claude/agents/ketrics-implementer.md` (a sub-agent that implements one lane of a spec issue in its own worktree and never edits `ketrics.config.json`) and `.claude/settings.json` (an allowlist for build/typecheck/git read commands; `ketrics deploy`, `git push` and `gh pr merge` ask first; `.env` files are denied). Keep both when adapting a template.

## SDK versions

| Package | Version | Purpose |
|---------|---------|---------|
| `@ketrics/sdk-backend` | 0.33.0 | Backend global types (devDependency). `ketrics.Parameter` needs >= 0.17.0; `PresignedUrl.headers` (upload URLs) needs >= 0.18.0; the `*-5.5` AI aliases need >= 0.19.0; file blocks in `AI.chat` need >= 0.20.0; agent tool types (`AgentToolResult`, `AgentToolHandler`, `requestor.viaAgent`) need >= 0.25.0; agent tool `sources` need >= 0.26.0; apps that use `requestor.grants`, `can()` or `hasAction()` need >= 0.28.0; `requestor.scopeKey` (dependent scopes) needs >= 0.29.0; the `PLATFORM_LIST` requestor type (lists from a function) needs >= 0.30.0; `WebhookEvent` and `requestor.viaWebhook` need >= 0.32.0; `ketrics.Word` needs >= 0.21.0; `requestor.agentChannel` needs >= 0.31.0; the `sonnet-5.6` alias needs >= 0.33.0 |
| `@ketrics/sdk-frontend` | ^0.7.0 | Frontend auth manager (dependency) |
| `@ketrics/ketrics-cli` | `0.25.1` in CI, `@latest` by hand | CLI for deployment. **Never install unpinned** — see the warning above. Requires Node >= 24. Deploys need >= 0.15.0 (uploads encrypted with the tenant's key); `parameter` and `connection` resources need >= 0.14.0; `agentTools` are validated from 0.17.0 (pin `@^0.17` when the app declares them); `scopes` are validated from 0.19.0 (pin `@^0.19` when the app declares them); `dependsOn` from 0.20.0 and `values.function` from 0.21.0 (pin `@^0.21`); `application` resources need >= 0.22.0 (pin `@^0.22`); deploys from GitHub without a token and `--prebuilt` need >= 0.23.0; `webhooks` need >= 0.25.0 (pin `@^0.25`) |

## Deployment checklist

> **The one nothing checks for you:** `PERMISSIONS` in `backend/src/permissions.ts` and `actions`
> in `ketrics.config.json` are hand-synced. No tool compares them. Read the two lists side by side
> before every deploy.

```
- [ ] ketrics.config.json actions list the app's CAPABILITIES (read/write/export/approve, ...) —
      not role names, not handler names — each with a description for the role builder
- [ ] PERMISSIONS in backend/src/permissions.ts matches those codes exactly, no extras either way
- [ ] Every guarded handler calls requirePermission(...) with a capability from PERMISSIONS
- [ ] ketrics.config.json roles are named after jobs, and every role action is a declared action
- [ ] ketrics.config.json functions list every backend handler export
- [ ] If the app declares scopes: each scope's values.parameter names a resources.parameter entry, and every data read or write calls can() with the values it touches (see Data scopes)
- [ ] If the app declares webhooks: each function is in functions, saves under a unique key and is called by nothing else (see Webhooks)
- [ ] ketrics.config.json uses "environment" — the legacy "environmentVariables" key now FAILS the deploy
- [ ] resources entries either omit environmentVariable (name is derived) or name one declared in environment
- [ ] Every Ketrics-managed resource the app uses is declared under its kind — documentdb, volume,
      secret, parameter, connection (SQL data connections included), application or model; only plain values are
      environment entries
- [ ] Secrets hold credentials; parameters hold shared, unencrypted JSON config — never the reverse
- [ ] No DocumentDB / Volume / Secret / Parameter / Connection codes hardcoded in source
- [ ] Backend builds successfully: cd backend && npm run build
- [ ] Backend type-checks: cd backend && npx tsc --noEmit (catches typo'd permissions)
- [ ] Frontend builds successfully: cd frontend && npm run build
- [ ] Local deploy: .env file has all required variables
- [ ] Environment variable values filled in the Ketrics dashboard after first deploy
- [ ] GitHub: repository connected in the portal (application > Deployment > GitHub deploys), no KETRICS_TOKEN secret
- [ ] backend/package-lock.json and frontend/package-lock.json committed
- [ ] .github/workflows/deploy.yml builds in one job and deploys from another; only the deploy job has id-token: write
- [ ] Workflow pins the CLI (@0.25.1 — deploys without a token need 0.23.0, uploads need 0.15.0, scopes need 0.19.0, dependent scopes 0.20.0, lists from a function 0.21.0, application resources 0.22.0, model resources 0.24.0, webhooks 0.25.0), uses node-version 24, and the repo has .npmrc with engine-strict=true
- [ ] Every browser upload PUTs with the uploadHeaders its getUploadUrl handler returned (Content-Type + encryption headers), unchanged
- [ ] After deploying, confirm the app's actions/roles/variables actually changed — a 0.1.0 CLI
      reports success while shipping a ZIP with no config in it
```
