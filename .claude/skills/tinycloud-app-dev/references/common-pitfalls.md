# Common Pitfalls Reference

Known issues, gotchas, and platform gaps. Consult this before generating any TinyCloud application code.

## Platform Feature Matrix

| Feature | web-sdk (TinyCloudWeb) | node-sdk (TinyCloudNode) |
|---------|:---:|:---:|
| KVService | Yes | Yes |
| SQLService | **No** | Yes |
| DataVaultService | Yes | Yes |
| OpenKey auth | Yes (browser) | No (uses private key) |
| Delegations | Yes | Yes |
| Session persistence | localStorage / custom | Memory / File / custom |

Never generate SQLService code for web-sdk apps.

## Result Pattern

All service methods return `Result<T>`. Always check `.ok` before accessing `.data`.

```typescript
// WRONG: Accessing .data without checking .ok
const result = await tc.kv.get('key');
console.log(result.data.data); // TypeError if result.ok === false

// CORRECT
const result = await tc.kv.get('key');
if (result.ok) {
  console.log(result.data.data);
} else {
  console.error(result.error.code, result.error.message);
}
```

## ServiceError Type

```typescript
interface ServiceError {
  code: string;     // 'KV_NOT_FOUND', 'AUTH_EXPIRED', 'NETWORK_ERROR', etc.
  message: string;
  service: string;  // 'kv', 'sql', 'vault', 'delegation'
  cause?: Error;
  meta?: Record<string, unknown>;
}
```

### Common Error Codes

| Code | Meaning | Resolution |
|------|---------|------------|
| `NOT_FOUND` / `KV_NOT_FOUND` | Key does not exist | Check key spelling, verify put succeeded |
| `AUTH_EXPIRED` | Session expired | Call `tc.signIn()` again |
| `AUTH_REQUIRED` | Not signed in | Call `tc.signIn()` before service calls |
| `NETWORK_ERROR` | Server unreachable | Check connectivity, retry |
| `TIMEOUT` | Request timed out | Increase timeout option, check payload size |
| `PERMISSION_DENIED` | Delegation doesn't authorize action | Verify delegation grants the required `KVAction`/`SQLAction` |

## Terminology

**ALWAYS use "space"**. Never "namespace" or "orbit".

The codebase migrated: `OrbitId` -> `NamespaceId` -> `SpaceId`. Code and docs must use the current term.

Old persisted sessions containing `orbitId` or `namespaceId` fields are invalid and must be cleared:

```typescript
if (!persistedSession.tinycloudSession.spaceId) {
  await this.sessionPersistence.clearSession(address);
  return null;
}
```

## Delegation Pitfalls

### Use Primary DID, Not Session Key DID

After `signIn()`, `tc.did` returns the primary DID (`did:pkh:eip155:{chainId}:{address}`). Before `signIn()`, it returns the session key DID (`did:key:z6Mk...`). Delegations must target the primary DID.

```typescript
// WRONG: session key DID (or accessing .sessionDid)
await alice.createDelegation({ delegateDID: bob.sessionDid, ... });

// CORRECT: primary DID after signIn
await alice.createDelegation({ delegateDID: bob.did, ... });
```

### expiryMs, Not expiry

`createDelegation` uses `expiryMs: number` (milliseconds from epoch), not `expiry: Date`.

```typescript
// WRONG
await tc.createDelegation({
  delegateDID: recipient.did,
  actions: [KVAction.GET],
  expiry: new Date('2026-12-31'),
});

// CORRECT
await tc.createDelegation({
  delegateDID: recipient.did,
  actions: [KVAction.GET],
  expiryMs: Date.parse('2026-12-31'),
});
```

### Delegation Chain Constraints

- Child `expiryMs` must be <= parent `expiryMs`
- Child `not_before` must be >= parent `not_before`
- Server validates `delegatee == delegator` format exactly (PKH format)

## signStrategy Is an Object

```typescript
// WRONG
{ signStrategy: 'wallet-popup' }

// CORRECT
{ signStrategy: { type: 'wallet-popup' } }
```

## ethers Is Not Required

TinyCloudWeb accepts an EIP-1193 provider directly. `@openkey/sdk` exports `OpenKeyEIP1193Provider` which satisfies this requirement. ethers is only needed if the developer wants it for their own application logic.

```typescript
import { OpenKeyEIP1193Provider } from '@openkey/sdk';

// OpenKeyEIP1193Provider constructor takes 2 args: (openkey, authResult)
const provider = new OpenKeyEIP1193Provider(openkey, authResult);

const tc = new TinyCloudWeb({
  provider,
  // ... other options
});
```

## SQL Rows Are Arrays, Not Objects

SQLService (node-sdk only) returns rows as `T[][]` (arrays of arrays), not as objects with named properties.

```typescript
const result = await tc.sql.query('SELECT id, name FROM users');
if (result.ok) {
  // result.data.columns = ['id', 'name']
  // result.data.rows = [[1, 'Alice'], [2, 'Bob']]
  for (const row of result.data.rows) {
    const id = row[0];    // number — access by index
    const name = row[1];  // string — access by index
  }
}

// WRONG: treating rows as objects
for (const row of result.data.rows) {
  console.log(row.name);  // undefined — rows are arrays
  console.log(row.id);    // undefined
}
```

Map columns to names manually if needed:

```typescript
if (result.ok) {
  const { columns, rows } = result.data;
  const objects = rows.map(row =>
    Object.fromEntries(columns.map((col, i) => [col, row[i]]))
  );
  // objects = [{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }]
}
```

## Content-Addressed Storage

Same content produces the same hash. This is by design for deduplication. Do not rely on separate puts of identical content creating distinct entries.

## Space Prefix Collision

Multiple apps sharing a space can collide on key names. Use reverse domain notation for app prefixes:

```typescript
// WRONG: generic prefix, risk of collision
await tc.kv.put('settings', { ... });

// CORRECT: app-scoped prefix
const appKV = tc.kv.withPrefix('/app.myapp.xyz/');
await appKV.put('settings', { ... });
```

## OpenKeyEIP1193Provider Constructor

Takes exactly 2 arguments: `(openkey, authResult)`.

```typescript
import { OpenKeyEIP1193Provider } from '@openkey/sdk';

// WRONG: single arg or 3 args
const provider = new OpenKeyEIP1193Provider(openkey);
const provider = new OpenKeyEIP1193Provider(openkey, authResult, config);

// CORRECT: 2 args
const provider = new OpenKeyEIP1193Provider(openkey, authResult);
```

## Polling Loops Instead of Write Hooks or Delta Sync

Never run short `setInterval` timers calling `kv.list()`, `batchHead()`, or `kv.get()` to detect changes:

- Use `tc.hooks.subscribe()` (SSE) with `onReady` triggering a `tc.kv.changes()` catch-up pass on initial ready and reconnects.
- Use `tc.hooks.register()` webhooks for backend consumers.
- When fallback polling cannot be avoided, enforce intervals `>= 5` minutes (`300_000` ms), pause while `document.visibilityState !== 'visible'`, and apply exponential backoff on errors or empty diffs.
- Request `tinycloud.kv/sync` explicitly (`KVAction.SYNC`); wildcards `*` and `tinycloud.kv/*` never imply it.

## N+1 KV Scans Instead of Batching or SQLite

```typescript
// WRONG: N+1 scan on every render or request
const list = await tc.kv.list({ prefix: 'items/' });
if (list.ok) {
  const items = await Promise.all(list.data.keys.map((k) => tc.kv.get(k)));
}
```

- For structured or queryable collections over ~10–20 items, store rows in SQLite (`tc.sql`) so filtering, sorting, and pagination run in a single `query()`. Keep large blobs in KV with a SQLite metadata index if needed.
- For bounded initial KV hydration of known keys, use `tc.kv.batchGet()` / `tc.kv.batchHead()` (up to 100 keys per call) or read-through local replicas (`replication: { enabled: true }`).

## Post-Put Readbacks and Hot-Path `{ source: 'network' }`

```typescript
// WRONG: redundant network round trip after every write
await tc.kv.put('notes/today', doc);
const reread = await tc.kv.get('notes/today', { source: 'network' });

// CORRECT: keep the committed ETag from put() and let caches/hooks serve reads
const res = await tc.kv.put('notes/today', doc, { ifMatch: knownEtag });
if (res.ok) knownEtag = res.data.headers.etag;
```

Reserve `{ source: 'network' }` strictly for authoritative existence checks or conflict resolution, never hot render/API paths.

## Re-Signing or Minting Throwaway Keys in Request Loops

- In browsers, keep `persistSession: true` and call `restoreSession()` / `signIn()` instead of forcing repeated wallet prompts.
- In Node backends/workers, persist `tc.restorableSession` securely and restore with `tc.restoreSession(savedSession)`, and reuse `tc.useDelegation(delegation)` handles across requests instead of minting ephemeral keys or re-running delegation activation on every call.
- Full guide: https://docs.tinycloud.xyz/guides/data-access-best-practices.
