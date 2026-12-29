# Agent Tools (Ketrics Agent)

An application can publish **agent tools**: backend functions that **Ketrics Agent** (the "Ask
Ketrics" chat drawer of the tenant portal) calls to answer a user's questions. You declare each
tool in `agentTools` of `ketrics.config.json` and export a handler that returns rows. The
platform runs the handler **as the chatting user**, stores the rows as a result set, and shows
the model only the columns, the row count and a sample of at most 10 rows. Totals, filters and
groupings are worked out by the platform over the stored rows, and the user can download them
to Excel.

A tool is either a **read tool** (`"readOnly": true`), which only reads, or a **write tool**
(`"readOnly": false`), which changes data. A write tool never runs on the agent's own say-so: the
agent proposes the call, the user confirms the exact values on a card, and only then does the
platform run the handler, at most once. From the Claude app a write tool runs without that card; see
[Write tools from Claude](#write-tools-from-claude). Most of this guide is about read tools; see
[Write tools](#write-tools) for the differences.

Requirements:

- `@ketrics/sdk-backend` **>= 0.25.0** for the `AgentToolResult`, `AgentToolHandler` and
  `AgentToolColumn` types and `ketrics.requestor.viaAgent` / `agentTool`, **>= 0.26.0** for
  `sources` (the links shown under the answer, see [Sources](#sources-where-the-answer-came-from)),
  and **>= 0.27.0** for `ketrics.requestor.agentCallId` (write tools).
- `@ketrics/ketrics-cli` **>= 0.17.0**, or **>= 0.18.0** for an app with write
  tools (their stricter `inputSchema` bounds). It validates `agentTools` with the same rules as
  the platform before it uploads anything. The deployment repeats the check.
- Tenant-owned and marketplace applications declare tools the same way; see
  [Marketplace applications](#marketplace-applications) for what differs for subscribers.

## When to add one

Add a read tool when users would ask a question the app's data answers, such as "which invoices
fall due this week?", "top 10 customers by sales this quarter" or "orders still open for Acme".
Add a write tool only for a change a user would ask for in the chat, such as "create a ticket for
this" or "mark order 1042 as shipped".

- **Read tools only read.** A read tool never creates, changes, deletes, sends or exports
  anything. The platform can't check what the code does, so `readOnly: true` is your promise:
  keep the handler free of writes. Anything that changes data must be a write tool.
- **One question per tool, with parameters.** Design `invoices_due(from, to, status?)`, not
  `get_all_invoices()`. The model picks a tool by its description and fills in the input.
- **Return the raw rows, not a summary.** Return one row per invoice or order, with the columns
  a user would filter on. The platform sums, groups and sorts them; don't pre-aggregate unless
  the question itself is an aggregate.
- **Reuse your existing queries.** A tool handler is usually a thin wrapper around the query an
  existing list handler already runs.

## 1. Declare it in `ketrics.config.json`

```json
{
  "actions": [
    { "code": "read", "description": "View invoices and reports" },
    { "code": "write", "description": "Create and modify invoices" },
    { "code": "export", "description": "Export to Excel" }
  ],
  "functions": ["getPermissions", "listInvoices", "agentInvoicesDue"],
  "agentTools": [
    {
      "name": "invoices_due",
      "handler": "agentInvoicesDue",
      "title": "Invoices due",
      "shortDescription": "Supplier invoices that fall due in a date range, optionally by status.",
      "description": "Returns one row per supplier invoice whose due date is between `from` and `to` (both inclusive). Columns: supplier, invoice number, due date, amount (EUR) and status. Use it for questions about payments that are due, overdue or coming up. For 'this week', pass Monday to Sunday of the current week.",
      "action": "read",
      "readOnly": true,
      "inputSchema": {
        "type": "object",
        "properties": {
          "from": { "type": "string", "format": "date", "description": "First due date, YYYY-MM-DD" },
          "to": { "type": "string", "format": "date", "description": "Last due date, YYYY-MM-DD" },
          "status": {
            "type": "string",
            "enum": ["open", "paid", "overdue"],
            "description": "Only invoices in this status. Omit for every status."
          }
        },
        "required": ["from", "to"],
        "additionalProperties": false
      }
    }
  ]
}
```

### Field rules

Unknown fields are refused, and so are hidden characters in any text.

| Field | Rule |
|---|---|
| `name` | `^[a-z][a-z0-9_]{2,63}$`, unique in the app. Users see it, so make it describe the data (`invoices_due`, not `tool1`) |
| `handler` | The exported backend function to run, as a JavaScript identifier of at most 128 characters. It can't start with `_`, so background handlers can't be tools. List it in `functions` and re-export it from `src/index.ts` |
| `title` | 1-80 characters, shown to the tenant administrator and in the chat |
| `shortDescription` | 1-200 characters. The model sees this line in its tool catalogue and chooses tools by it, so say **what data** it returns and **for which questions** |
| `description` | 1-2,000 characters, read by the model when it decides how to call the tool. Name the columns, units and currency, what each input means, inclusive or exclusive bounds, and how to turn phrases like "this week" into inputs |
| `action` | One of the app's `actions`. A user sees and can use the tool only if one of their application roles grants this action. Use `read` for normal queries, or a narrower capability for sensitive data |
| `readOnly` | Required boolean. `true` for a read tool; `false` for a write tool, which has stricter `inputSchema` bounds and always needs the user's confirmation (see [Write tools](#write-tools)) |
| `inputSchema` | JSON Schema; see below |

At most **25** tools per app.

### `inputSchema` rules

- The root is `{ "type": "object", "properties": {...}, "additionalProperties": false }`. Use
  `{ "type": "object", "properties": {}, "additionalProperties": false }` for a tool with no input.
- Allowed keywords: `type`, `properties`, `required`, `additionalProperties`, `description`,
  `enum`, `minimum`, `maximum`, `minLength`, `maxLength`, `pattern`, `format`, `items`,
  `minItems`, `maxItems`, `default`. Others (`oneOf`, `$ref`, `const`, ...) fail validation.
- `format` is only `date` or `date-time`.
- Limits: 8,192 bytes serialised, depth 4, 30 properties in total. Property names match
  `^[A-Za-z_][A-Za-z0-9_]{0,63}$`.
- `pattern`: at most 256 characters, with no backreferences, lookarounds, or quantified groups
  that contain a quantifier. The platform does **not** enforce it before calling you, so check
  the value yourself.
- Give every property a `description`, and prefer `enum` for fixed choices: the model fills the
  input from these.
- A write tool's schema has tighter bounds on top of these; see
  [Write tools](#stricter-inputschema).

## 2. Write the handler

The handler is called as `handler(input)` and returns `{ rows, columns? }`.

```typescript
// src/agent-tools.ts
import type { AgentToolHandler, AgentToolResult } from "@ketrics/sdk-backend";
import { requirePermission } from "./permissions";

interface InvoicesDueInput {
  from: string;
  to: string;
  status?: "open" | "paid" | "overdue";
}

const ISO_DATE = /^\d{4}-\d{2}-\d{2}$/;
const STATUSES = new Set(["open", "paid", "overdue"]);

export const agentInvoicesDue: AgentToolHandler<InvoicesDueInput> = async (input): Promise<AgentToolResult> => {
  // Same guard as any handler: anyone with the app can call this export directly.
  requirePermission("read");
  // If the app declares scopes, also check ketrics.requestor.can("read", { ... }) for the values this query reads.

  // Validate input yourself (direct calls skip the platform's schema check).
  const from = String(input?.from ?? "");
  const to = String(input?.to ?? "");
  if (!ISO_DATE.test(from) || !ISO_DATE.test(to) || from > to) {
    throw new Error("from and to must be dates (YYYY-MM-DD) with from <= to");
  }
  const status = input?.status;
  if (status !== undefined && !STATUSES.has(status)) {
    throw new Error("status must be open, paid or overdue");
  }

  const db = await ketrics.Database.connect(ketrics.environment["MAIN_DB_CONNECTION"]);
  try {
    const result = await db.query<{
      supplier: string;
      number: string;
      due_date: string | Date;
      amount: string | number;
      status: string;
    }>(
      `SELECT supplier, number, due_date, amount, status
         FROM invoices
        WHERE due_date BETWEEN $1 AND $2
          AND ($3::text IS NULL OR status = $3)
        ORDER BY due_date, supplier
        LIMIT 20000`,
      [from, to, status ?? null],
    );

    return {
      columns: [
        { key: "supplier", label: "Supplier", type: "string" },
        { key: "number", label: "Invoice", type: "string" },
        { key: "due", label: "Due date", type: "date" },
        { key: "amount", label: "Amount (EUR)", type: "number" },
        { key: "status", label: "Status", type: "string" },
      ],
      rows: result.rows.map((r) => ({
        supplier: r.supplier,
        number: r.number,
        due: toIsoDate(r.due_date),
        amount: Number(r.amount),
        status: r.status,
      })),
    };
  } finally {
    await db.close();
  }
};

function toIsoDate(value: string | Date): string {
  return value instanceof Date ? value.toISOString().slice(0, 10) : String(value).slice(0, 10);
}
```

```typescript
// src/index.ts
export { agentInvoicesDue } from "./agent-tools";
```

### What the result must look like

| Rule | Detail |
|---|---|
| Shape | `{ rows: [...] }`, with optional `columns: [{ key, label?, type? }]` |
| Cell values | `string`, `number` (finite), `boolean` or `null` only. **Convert `Date` objects to ISO strings, and SQL `numeric`/`bigint` strings to `Number`**, or the call fails or the column becomes text |
| Column types | `string`, `number`, `boolean`, `date` (`YYYY-MM-DD`), `datetime` (ISO 8601). When you leave `type` out, it's inferred from the first 100 rows. Declare it when it matters for sums and date filters |
| Declared columns | When you pass `columns`, each row may use only those keys (missing keys become `null`). Keys are unique |
| Limits | 20,000 rows (extra rows are cut and the result is marked truncated), 50 columns, 2,000 characters per cell, 5 MB in total |

If the result breaks any rule other than the row limit, the call fails with
`AGENT_TOOL_RESULT_INVALID`, and the model is told the tool failed.

Return an empty `rows: []` for "nothing found", not an error. Throw only for bad input or a real
failure. **The model never sees your error message**: it's told only that the tool failed and not
to repeat the call, and the user gets an apology. So fix the model's input through
`inputSchema` (`enum`, `minimum`, `format`, `required`), which the platform checks before
calling you and explains to the model when the input doesn't match. Keep queries fast: a tool
that takes too long is stopped, and the model is asked to try a narrower input.

### Sources: where the answer came from

Under every answer, Ketrics Agent lists numbered **sources**, and the model may cite them as `[1]`,
`[2]` in its text. The platform builds this list itself, so the model can't invent a source:

- **Always shown:** your application's name, the tool's `title`, the inputs it was called with,
  and the number of rows.
- **Sites contacted (automatic):** the websites your handler reached through `ketrics.http`
  during the call, including through apps it invokes with `ketrics.Applications`. Only the
  origin is shown (`https://www.sii.cl`), never the path or query string.
- **Links you declare (optional):** return `sources` next to `rows` to give users titled links to
  the pages the data came from. They also appear on a "Sources" sheet of the Excel export.

```typescript
const page = "https://www.sii.cl/valores_y_fechas/uf/uf2026.htm";
return {
  columns: [/* ... */],
  rows: [/* ... */],
  sources: [{ title: "SII – Valores UF 2026", url: page }],
};
```

| Rule | Detail |
|---|---|
| Count | At most 10 per result |
| `url` | An absolute `https:` or `http:` URL, at most 2,048 characters. **No user name or password** in it, no spaces, no control or hidden characters. It's stored in its normalised form |
| `title` | Optional, at most 200 characters, no control or hidden characters. Without it the portal shows the host name |
| Breaking a rule | The call fails with `AGENT_TOOL_RESULT_INVALID`, like any other bad result |

Point `url` at a page a person can open (the table on the SII site, a report page in your app),
not at the API endpoint you called. **Never put a token, API key or signature in a source URL or
its query string**: users see and click these links. If the data came from an API with no page,
leave `sources` out; the site still shows under "Sites contacted".

### Security: the handler is still a normal function

- When Ketrics Agent calls the tool, it has already checked the user holds the tool's `action` and
  validated the input against `inputSchema` (except `pattern`). It runs as the chatting user, so
  `ketrics.requestor` is that user, with their own application permissions.
- **But the export is also callable directly** by any user of the app with any payload. Always
  call `requirePermission(...)` and validate input inside the handler, as for every other handler.
- `ketrics.requestor.viaAgent` (true) and `ketrics.requestor.agentTool` (the tool's `name`) tell
  you the call came from the agent. Use them for logging only, never for access decisions: a
  direct call simply doesn't set them.
- Apply the same row-level rules as the app's UI (ownership, department, ...). The agent should
  never show a user rows the app itself would hide from them.
- Return only the columns the question needs, and no secrets or internal ids the user wouldn't
  see in the app.

## Write tools

A write tool declares `"readOnly": false`. Use it for a change the user asks for in the chat:
create a record, update a status. The flow is always the same:

1. The agent **proposes** the call. Nothing runs and nothing is written.
2. The user sees a card with the exact input values and confirms or declines. A proposal can be
   confirmed for 15 minutes; a user can have at most 5 pending proposals per conversation, and
   the agent makes at most 3 proposals in one turn.
3. On confirmation the platform calls your handler **at most once** for that proposal, as the
   signed-in user, who must still hold the tool's `action`. The input is exactly the one shown.
4. The outcome is `done`, `failed` (it did not run) or `unknown` (it may have run: a timeout, a
   crash, an invalid result after your handler ran). The platform **never retries** a write. If
   the user asks again, that is a **new proposal with a new `agentCallId`**.

In Ask Ketrics every write needs a confirmation; no setting skips it. Write tools are off until Ketrics has
turned them on for the organization and the organization's administrator has switched them on
and accepted the notice; then an administrator installs each write tool. A changed write tool
always needs the administrator's approval again, whatever the app's auto-approve setting. A user
can confirm at most 20 changes per hour, one at a time. Claude
follows other rules: see [Write tools from Claude](#write-tools-from-claude). While the gate is closed for an organization, installing a
write tool is refused with `AGENT_TOOL_WRITE_PHASE_2`; the tool still deploys.

### Write tools from Claude

An organization can also let people use its tools from the Claude app (the Claude connection). A
call to a **read tool** from there is a read-only run: SDK methods that write, send or start jobs are
refused, and so is any SQL that is not a plain read. **Write tools** are offered there only when the
organization turned that on separately, and then:

- **Nobody confirms the change in Ketrics.** It is saved at once. Text that Claude read, such as an
  email, can lead it to a wrong change, so validate as strictly as a form, and prefer tools that add
  over tools that overwrite or delete.
- `ketrics.requestor.agentChannel` is `"mcp"` (`"ask_ketrics"` in the portal's chat; if it is missing
  while `viaAgent` is true, treat it as Ask Ketrics). **Store it with the record**, so people can
  review what came from Claude. Never use it to decide what a user may do.
- `agentCallId` is new for each call. The platform never retries one, and refuses the same user, tool
  and input for 10 minutes.
- If the handler throws, Claude is told that the change may or may not have been saved. For an
  expected problem ("no company with that name"), roll back and return one row with `saved: false` and
  the reason instead.
- A person can make at most 60 changes per hour from Claude.

### Stricter `inputSchema`

The card shows the user every value, so a write tool's `inputSchema` has tighter bounds, checked
by `ketrics validate` and `ketrics deploy` (CLI >= 0.18.0) and again on deploy:

- every node declares a `type`; every `object` (not only the root) sets
  `"additionalProperties": false` and declares `properties`;
- every `string` declares `maxLength`, at most 4,000;
- every `array` declares `maxItems`, at most 50, and `items`;
- every named property has a non-empty `description` (it labels the field on the card);
- `default` is not allowed;
- the worst-case input (each string's `maxLength` times the `maxItems` of the arrays around it,
  added up) is at most 16,384 characters. The input is also capped at 16 KB serialised.

### Idempotency with `agentCallId`

A confirmed write carries `ketrics.requestor.agentCallId` (sdk-backend >= 0.27.0), the proposal
id. **Write the change keyed by it under a create-if-absent condition**, for example an `INSERT`
into a table whose primary key (or a unique column) is that id, so a second run fails instead of
writing again. Never check whether the record exists and then write: two runs can both pass the
check. Never use `agentCallId` for access decisions; a direct call to the same function has none,
so a handler that is also callable directly **generates its own id** when it's missing.

Because a write can end `unknown` and the user's retry is a new proposal with a new id, also give
the change a natural key where one exists (an invoice number, an external reference) and enforce
it with a unique constraint, so a duplicate fails. Only when the create fails because the key
exists, look the record up and answer "already done".

```typescript
// src/agent-tools.ts
import type { AgentToolHandler, AgentToolResult } from "@ketrics/sdk-backend";
import { requirePermission } from "./permissions";

interface CreateTicketInput {
  title: string;
  priority: "low" | "normal" | "high";
}

const PRIORITIES = new Set(["low", "normal", "high"]);

export const agentCreateTicket: AgentToolHandler<CreateTicketInput> = async (input): Promise<AgentToolResult> => {
  requirePermission("write");
  const title = typeof input?.title === "string" ? input.title.trim() : "";
  if (!title || title.length > 200 || !PRIORITIES.has(String(input?.priority))) {
    throw new Error("title (1-200 characters) and priority (low, normal, high) are required");
  }

  // Confirmed through the agent: the proposal id. A direct call: our own id.
  const id = ketrics.requestor.agentCallId ?? crypto.randomUUID();

  const db = await ketrics.Database.connect(ketrics.environment["MAIN_DB_CONNECTION"]);
  try {
    // One statement: inserts once, a second run with the same id inserts nothing.
    const result = await db.query<{ id: string }>(
      `INSERT INTO tickets (id, title, priority, created_by)
       VALUES ($1, $2, $3, $4)
       ON CONFLICT (id) DO NOTHING
       RETURNING id`,
      [id, title, input.priority, ketrics.requestor.userId],
    );
    return {
      rows: [{ ticket: id, title, priority: input.priority, created: result.rows.length === 1 }],
    };
  } finally {
    await db.close();
  }
};
```

```json
{
  "name": "create_ticket",
  "handler": "agentCreateTicket",
  "title": "Create ticket",
  "shortDescription": "Creates one support ticket with a title and a priority.",
  "description": "Creates a support ticket. The user confirms the values before it is created. Use it only when the user asks to open or create a ticket.",
  "action": "write",
  "readOnly": false,
  "inputSchema": {
    "type": "object",
    "properties": {
      "title": { "type": "string", "maxLength": 200, "description": "Ticket title" },
      "priority": { "type": "string", "enum": ["low", "normal", "high"], "maxLength": 6, "description": "Priority" }
    },
    "required": ["title", "priority"],
    "additionalProperties": false
  }
}
```

- **The result:** return the record that was written (its id and the values that matter), with
  the same `{ rows, columns?, sources? }` rules as a read tool. A result that breaks them fails
  with `AGENT_TOOL_RESULT_INVALID` after your handler ran, so the outcome is `unknown`.
- **Don't declare an existing handler as a write tool as it is.** Write a small agent handler
  that checks the permission, validates the input, takes the key from `agentCallId` and then
  calls your existing logic.
- **Test it:** run the handler twice with the same `agentCallId` (the second run must not write
  again), once through the chat on a test organization confirming the card, and once as a
  direct call to see the id you generate.

## Marketplace applications

A marketplace application declares tools, read and write, exactly as a tenant-owned one: the same
`agentTools`, validation and `action` rules. What differs is on the subscriber's side:

- The subscriber's administrator installs and approves each tool after installing or upgrading
  the application. **Auto-approval never applies to a marketplace app**, so a tool whose
  declaration changes in an upgrade waits for the subscriber's approval again.
- A write tool can be installed only when write tools are on for the subscriber's organization.
  It runs your code as the confirming user in the subscriber's organization.
- When the subscriber's agreement ends, the app's tools are no longer offered.
- Each published version shows a display-only list of its tools (name, title, short description,
  read-only or not, action), and the upgrade check shows tools added, changed or removed.

## 3. Deploy and activate

1. Deploy as usual (`ketrics deploy`). The CLI validates `agentTools` first. After the deploy,
   the deployment's `configSync.counts.agentTools` holds the number of tools stored.
2. A **tenant administrator** installs each tool under **Settings → Ketrics Agent** in the tenant
   portal. A new tool is never installed automatically.
3. **When you change a tool:** any change to a tool's declaration (description, schema, action,
   handler, `readOnly`, ...) changes its hash. For a **read** tool of a tenant-owned app the change
   is approved automatically by default (the per-app "auto-approve changes" switch). With that
   switch off, and always for a write tool or a marketplace app, the tool stops until an
   administrator approves it again. Changing only the handler's code doesn't change the hash.
4. Users need `ketricsAgent:UseAgent` (administrators have it; existing tenants add it to the
   member role) **and** the tool's `action` on the app through an application role.
5. Ketrics Agent must be enabled for the tenant, which Ketrics does per tenant during the test
   phase, and the administrator must have accepted the notice and set a budget. Write tools need
   their own switch on top (see [Write tools](#write-tools)).

## 4. Test it

- Call the handler like any other function from the app's frontend or a test, with a valid input,
  an invalid input and a user without the action. Check the rows follow the rules above.
- Then ask Ketrics Agent a question in the tenant portal. Check that it picks your tool, passes
  sensible input, and that the table and the Excel download match what the app shows.
- Under the answer, check the sources: your app and tool with the right inputs and row count,
  your declared links (if any) and the sites the handler contacted.
- If the agent doesn't pick the tool, improve `shortDescription` (what data, which questions).
  If it passes the wrong input, improve `description` and the property `description`s.
- Tenants can let users pick other models (Claude Haiku, MiniMax, Qwen, ...). Smaller models lean
  harder on clear descriptions and `enum`/`format` in the schema, so test with the cheapest
  model your tenant allows, not only the default.

## Checklist

```
- [ ] A read tool only reads (no writes, sends, exports) and declares "readOnly": true;
      anything that changes data is a write tool ("readOnly": false)
- [ ] Write tool: stricter inputSchema (types, maxLength, maxItems, descriptions, no default),
      change keyed by ketrics.requestor.agentCallId with create-if-absent, own id on direct calls,
      sdk-backend >= 0.27.0, CLI >= 0.18.0; stores requestor.agentChannel; expected problems return
      saved: false
- [ ] name is lowercase_with_underscores and describes the data
- [ ] handler is exported from src/index.ts, listed in functions, and does not start with _
- [ ] action is a declared capability; users who may see this data hold it through a role
- [ ] shortDescription says what data and for which questions; description names columns, units, input meaning
- [ ] inputSchema: root object, additionalProperties false, every property described, only allowed keywords
- [ ] Handler calls requirePermission(...) and validates its input itself
- [ ] A tool that reads scoped data (the app declares `scopes`) calls `ketrics.requestor.can(action, values)` with the values it reads, before reading; agent and MCP calls receive grants like any other call (BACKEND_REFERENCE.md, Data scopes)
- [ ] Rows hold only string / finite number / boolean / null; Dates -> ISO strings, numeric strings -> Number
- [ ] Same row-level filtering as the app's UI; no secrets or internal ids
- [ ] Data read from a public page or report: `sources` returns a titled link to it (sdk-backend >= 0.26.0),
      with no token, key or credentials in the URL
- [ ] @ketrics/sdk-backend >= 0.25.0 (>= 0.26.0 with sources); CLI >= 0.17.0
- [ ] After deploy: configSync.counts.agentTools is right; an administrator installed the tools
```
