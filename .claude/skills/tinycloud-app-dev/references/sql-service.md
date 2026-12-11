# SQL Service Reference

> **Platform: Node.js only.** SQLService is available in `@tinycloud/node-sdk` (`TinyCloudNode`). It is **NOT** available in `@tinycloud/web-sdk` (`TinyCloudWeb`). Do not attempt to use `tc.sql` in browser apps.

TinyCloud provides per-space SQLite databases. Each space can have multiple named databases. The default database is called `"default"`.

## ISQLService Interface

```typescript
interface ISQLService extends IService {
  db(name?: string): IDatabaseHandle;
  query<T = Record<string, unknown>>(
    sql: string, params?: SqlValue[], options?: QueryOptions
  ): Promise<Result<QueryResponse<T>>>;
  execute(
    sql: string, params?: SqlValue[], options?: ExecuteOptions
  ): Promise<Result<ExecuteResponse>>;
  batch(
    statements: SqlStatement[], options?: BatchOptions
  ): Promise<Result<BatchResponse>>;
  readonly config: SQLServiceConfig;
}
```

Shortcut methods (`query`, `execute`, `batch`) operate on the default database. Use `db(name)` for named databases.

## When to Choose SQLite vs. KV

| Pattern | Recommended store | Rationale |
| --- | --- | --- |
| Collections >10–20 structured items, filtering, sorting, joins, pagination | **SQLite (`tc.sql`)** | Runs in 1 query with indexes and transactions instead of `kv.list()` + *N* `kv.get()` |
| Documents, binary blobs, media, per-key settings, sync checkpoints | **KV (`tc.kv`)** | Direct key lookup, conditional CAS writes (`ifMatch`), and `kv.changes()` sync |
| Searchable/sortable blobs | **Hybrid** | Store blobs in KV and keep key path, ETag, and queryable metadata in SQLite |

See [Data Access Best Practices](https://docs.tinycloud.xyz/guides/data-access-best-practices).

## IDatabaseHandle Interface

```typescript
interface IDatabaseHandle {
  readonly name: string;
  query<T = Record<string, unknown>>(
    sql: string, params?: SqlValue[], options?: QueryOptions
  ): Promise<Result<QueryResponse<T>>>;
  execute(
    sql: string, params?: SqlValue[], options?: ExecuteOptions
  ): Promise<Result<ExecuteResponse>>;
  batch(
    statements: SqlStatement[], options?: BatchOptions
  ): Promise<Result<BatchResponse>>;
  executeStatement(
    name: string, params?: SqlValue[], options?: QueryOptions
  ): Promise<Result<QueryResponse | ExecuteResponse>>;
  export(options?: QueryOptions): Promise<Result<Blob>>;
}
```

## Types

```typescript
type SqlValue = null | number | string | Uint8Array;

interface SqlStatement {
  sql: string;
  params?: SqlValue[];
}

interface QueryResponse<T = Record<string, unknown>> {
  columns: string[];    // Column names in order
  rows: T[][];          // IMPORTANT: Arrays of arrays, NOT objects
  rowCount: number;
}

interface ExecuteResponse {
  changes: number;          // Rows affected
  lastInsertRowId: number;  // Last inserted row ID
}

interface BatchResponse {
  results: ExecuteResponse[];
}

interface ExecuteOptions {
  schema?: string[];     // Auto-DDL: CREATE TABLE IF NOT EXISTS run before main statement
  signal?: AbortSignal;
}

interface QueryOptions {
  signal?: AbortSignal;
}

interface BatchOptions {
  signal?: AbortSignal;
}

interface SQLServiceConfig {
  defaultDatabase?: string;  // Default: "default"
  timeout?: number;
}
```

## CRITICAL: Rows Are Arrays, Not Objects

`QueryResponse.rows` is `T[][]` — each row is an array of values matching the `columns` order.

```typescript
const result = await tc.sql.query('SELECT id, name, email FROM users');
if (result.ok) {
  // columns: ['id', 'name', 'email']
  // rows: [[1, 'Alice', 'alice@example.com'], [2, 'Bob', 'bob@example.com']]
  for (const row of result.data.rows) {
    const id = row[0];      // number
    const name = row[1];    // string
    const email = row[2];   // string
  }
}
```

**WRONG:** `row.name` — rows are arrays, not objects.
**CORRECT:** `row[1]` — use positional indexing matching `columns` order.

### Row Mapping Helper

Convert row arrays to typed objects:

```typescript
function mapRows<T extends Record<string, unknown>>(response: QueryResponse): T[] {
  return response.rows.map(row => {
    const obj: Record<string, unknown> = {};
    response.columns.forEach((col, i) => obj[col] = row[i]);
    return obj as T;
  });
}

// Usage
interface User { id: number; name: string; email: string }
const result = await tc.sql.query('SELECT id, name, email FROM users');
if (result.ok) {
  const users = mapRows<User>(result.data);
  console.log(users[0].name); // 'Alice'
}
```

## SQLAction Constants

For delegation ability strings:

| Constant | Value | Description |
|----------|-------|-------------|
| READ | `tinycloud.sql/read` | SELECT queries |
| WRITE | `tinycloud.sql/write` | INSERT, UPDATE, DELETE |
| ADMIN | `tinycloud.sql/admin` | CREATE TABLE, DROP, ALTER |
| SELECT | `tinycloud.sql/select` | Fine-grained: SELECT only |
| INSERT | `tinycloud.sql/insert` | Fine-grained: INSERT only |
| UPDATE | `tinycloud.sql/update` | Fine-grained: UPDATE only |
| DELETE | `tinycloud.sql/delete` | Fine-grained: DELETE only |
| EXECUTE | `tinycloud.sql/execute` | Prepared statements |
| EXPORT | `tinycloud.sql/export` | Database export |
| ALL | `tinycloud.sql/*` | All SQL operations |

## Common Patterns

### Basic CRUD

```typescript
// Create table
await tc.sql.execute(`
  CREATE TABLE IF NOT EXISTS tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    done BOOLEAN DEFAULT 0,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
  )
`);

// Insert
const insertResult = await tc.sql.execute(
  'INSERT INTO tasks (title) VALUES (?)',
  ['Buy groceries']
);
if (insertResult.ok) {
  console.log('Inserted row:', insertResult.data.lastInsertRowId);
}

// Select
const selectResult = await tc.sql.query(
  'SELECT id, title, done FROM tasks WHERE done = ?',
  [0]
);
if (selectResult.ok) {
  for (const row of selectResult.data.rows) {
    console.log(`Task ${row[0]}: ${row[1]}`);
  }
}

// Update
await tc.sql.execute(
  'UPDATE tasks SET done = 1 WHERE id = ?',
  [1]
);

// Delete
await tc.sql.execute('DELETE FROM tasks WHERE done = 1');
```

### Auto-DDL with schema[]

The `schema` option in `ExecuteOptions` runs CREATE TABLE statements before the main statement. Useful for ensuring tables exist on first write:

```typescript
await tc.sql.execute(
  'INSERT INTO notes (text) VALUES (?)',
  ['My first note'],
  {
    schema: [
      'CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY AUTOINCREMENT, text TEXT NOT NULL, created_at TEXT DEFAULT CURRENT_TIMESTAMP)'
    ]
  }
);
```

Schema statements run once per session — safe to include on every call.

### Parameterized Queries

Always use `?` placeholders to prevent SQL injection:

```typescript
// CORRECT: Parameterized
await tc.sql.query('SELECT * FROM users WHERE name = ?', [userName]);

// WRONG: String interpolation (SQL injection risk)
await tc.sql.query(`SELECT * FROM users WHERE name = '${userName}'`);
```

### Batch Operations (Transactions)

Multiple statements execute atomically:

```typescript
const batchResult = await tc.sql.batch([
  { sql: 'INSERT INTO orders (product, qty) VALUES (?, ?)', params: ['Widget', 5] },
  { sql: 'INSERT INTO orders (product, qty) VALUES (?, ?)', params: ['Gadget', 3] },
  { sql: 'UPDATE inventory SET stock = stock - 8 WHERE product IN (?, ?)', params: ['Widget', 'Gadget'] },
]);
if (batchResult.ok) {
  console.log('All statements succeeded');
}
```

### Named Databases

Each space can have multiple databases:

```typescript
const analytics = tc.sql.db('analytics');
await analytics.execute(
  'CREATE TABLE IF NOT EXISTS events (id INTEGER PRIMARY KEY, type TEXT, ts TEXT)'
);
await analytics.execute(
  'INSERT INTO events (type, ts) VALUES (?, ?)',
  ['page_view', new Date().toISOString()]
);

const events = await analytics.query('SELECT * FROM events ORDER BY ts DESC LIMIT 10');
```

### Database Export

Export a raw SQLite database file:

```typescript
const exportResult = await tc.sql.db('default').export();
if (exportResult.ok) {
  // exportResult.data is a Blob containing the SQLite file
  const arrayBuffer = await exportResult.data.arrayBuffer();
}
```

### Pagination

```typescript
const page = 1;
const pageSize = 20;
const result = await tc.sql.query(
  'SELECT id, title FROM tasks ORDER BY created_at DESC LIMIT ? OFFSET ?',
  [pageSize, (page - 1) * pageSize]
);
```

## Delegated SQL Access

Grant SQL permissions to another user:

```typescript
const alice = new TinyCloudNode({ privateKey: ALICE_KEY, prefix: 'myapp', autoCreateSpace: true });
const bob = new TinyCloudNode({ privateKey: BOB_KEY, prefix: 'myapp' });
await alice.signIn();
await bob.signIn();

// Full SQL access
const delegation = await alice.createDelegation({
  delegateDID: bob.did,    // Primary DID, NOT session key
  actions: ['tinycloud.sql/*'],
  expiryMs: 24 * 60 * 60 * 1000,  // 24 hours (milliseconds, NOT Date)
});

// Read-only access
const readOnly = await alice.createDelegation({
  delegateDID: bob.did,
  actions: ['tinycloud.sql/read'],
  expiryMs: 60 * 60 * 1000,  // 1 hour
});

// Bob uses delegation
const access = await bob.useDelegation(delegation);
const result = await access.sql.query('SELECT * FROM tasks');
```
