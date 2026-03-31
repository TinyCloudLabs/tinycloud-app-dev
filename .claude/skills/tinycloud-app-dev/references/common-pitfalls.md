# Common Pitfalls Reference

Known issues, gotchas, and platform gaps. Consult this before generating any TinyCloud application code.

## Platform Feature Matrix

| Feature | web-sdk (TinyCloudWeb) | node-sdk (TinyCloudNode) |
|---------|:---:|:---:|
| KVService | Yes | Yes |
| SQLService | **No** | Yes |
| DataVaultService | Yes | **No** |
| OpenKey auth | Yes (browser) | No (uses private key) |
| Delegations | Yes | Yes |
| Session persistence | localStorage / custom | Memory / File / custom |

Never generate SQLService code for web-sdk apps or DataVaultService code for node-sdk apps.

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
