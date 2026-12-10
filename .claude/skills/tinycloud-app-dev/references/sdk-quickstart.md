# TinyCloud SDK Quickstart

## Package Map

| Package | Purpose | Install |
|---------|---------|---------|
| `@tinycloud/web-sdk` | Browser SDK (KV + Vault + Delegations) | `npm i @tinycloud/web-sdk` |
| `@tinycloud/node-sdk` | Node.js SDK (KV + SQL + Vault + Delegations) | `npm i @tinycloud/node-sdk` |
| `@tinycloud/sdk-core` | Shared core types | Auto-installed as dependency |
| `@tinycloud/sdk-services` | Service interfaces (IKVService, etc.) | Auto-installed as dependency |
| `@openkey/sdk` | Browser auth (passkeys, OAuth 2.1) | `npm i @openkey/sdk` |

**No `ethers` dependency required.** TinyCloud auth uses EIP-1193 providers directly.

---

## Minimal Browser Example

```typescript
import { OpenKey, OpenKeyEIP1193Provider } from '@openkey/sdk';
import { TinyCloudWeb } from '@tinycloud/web-sdk';

// 1. Auth via OpenKey (passkeys / OAuth)
const openkey = new OpenKey({ host: 'https://openkey.so', appName: 'My App' });
const authResult = await openkey.connect();
const provider = new OpenKeyEIP1193Provider(openkey, authResult);

// 2. Init TinyCloud
const tc = new TinyCloudWeb({
  providers: { web3: { driver: provider } },
  tinycloudHosts: ['https://node.tinycloud.xyz'],
  spacePrefix: 'myapp',
  autoCreateSpace: true,
});
await tc.signIn();

// 3. Use KV store
await tc.kv.put('hello', { message: 'world' });
const result = await tc.kv.get('hello');
if (result.ok) console.log(result.data.data); // { message: 'world' }
```

---

## Minimal Node.js Example

```typescript
import { TinyCloudNode } from '@tinycloud/node-sdk';

const tc = new TinyCloudNode({
  privateKey: process.env.PRIVATE_KEY,
  host: 'https://node.tinycloud.xyz',
  prefix: 'myapp',
  autoCreateSpace: true,
});
await tc.signIn();

// KV
await tc.kv.put('greeting', 'Hello!');
const result = await tc.kv.get<string>('greeting');
if (result.ok) console.log(result.data.data); // 'Hello!'

// SQL (node-sdk only)
await tc.sql.execute(
  'CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, text TEXT)'
);
await tc.sql.execute('INSERT INTO notes (text) VALUES (?)', ['My first note']);
const notes = await tc.sql.query('SELECT * FROM notes');
if (notes.ok) {
  // rows are T[][] (arrays of arrays), NOT objects
  const { columns, rows } = notes.data;
  console.log(columns); // ['id', 'text']
  for (const row of rows) {
    console.log(`id=${row[0]}, text=${row[1]}`);
  }
}
```

---

## Key Generation (Node.js)

Generate a private key for `TinyCloudNode`:

```bash
node -e "console.log('0x' + require('crypto').randomBytes(32).toString('hex'))"
```

Store as `PRIVATE_KEY` in your `.env` file.

---

## Post-signIn Properties

After `tc.signIn()` resolves, these properties are available:

| Property | Format | Description |
|----------|--------|-------------|
| `tc.did` | `did:pkh:eip155:{chainId}:{address}` | Primary DID. **Use this for delegations.** |
| `tc.address` | `0xABC...` | Ethereum address |
| `tc.sessionDid` | `did:key:z6Mk...#z6Mk...` | Ephemeral session key DID. **Do NOT use for delegations.** |

**Before signIn**, `tc.did` returns the session key DID. **After signIn**, it returns the primary DID. This distinction matters for delegation targets.

---

## KV Operations

```typescript
// Put (any JSON-serializable value)
await tc.kv.put('key', value);

// Get (typed)
const result = await tc.kv.get<MyType>('key');
if (result.ok) {
  const data = result.data.data; // MyType
}

// Delete
await tc.kv.delete('key');

// List keys
const keys = await tc.kv.list();
if (keys.ok) {
  for (const key of keys.data) {
    console.log(key);
  }
}
```

---

## SQL Operations (Node SDK Only)

```typescript
// Execute (DDL / DML — no return rows)
await tc.sql.execute('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)');
await tc.sql.execute('INSERT INTO users (name) VALUES (?)', ['Alice']);

// Query (returns rows as arrays of arrays)
const result = await tc.sql.query('SELECT * FROM users WHERE name = ?', ['Alice']);
if (result.ok) {
  const { columns, rows } = result.data;
  // columns: string[]     — ['id', 'name']
  // rows:    T[][]         — [[1, 'Alice']]
}
```

**SQL rows are `T[][]`** (arrays of arrays), not arrays of objects. Use `columns` to map indices to field names.

---

## Delegations

```typescript
// Create a delegation for another user
const delegation = await tc.createDelegation({
  delegateDID: recipientPrimaryDID, // Must be did:pkh:... (primary DID)
  abilities: ['tinycloud.kv/*'],
  expiryMs: 3600000, // Milliseconds from now (NOT a Date object)
});

// Accept a delegation
await tc.addDelegation(delegationCID);
```

**Critical rules:**
- `expiryMs` is milliseconds from now (e.g., `3600000` = 1 hour). It is NOT a `Date` object.
- Use the recipient's **primary DID** (`tc.did` after signIn), never the session DID.
- Child delegation expiry must be <= parent expiry.
- Child delegation `not_before` must be >= parent `not_before`.

---

## Error Handling Pattern

All SDK methods return result objects. Check `.ok` before accessing `.data`:

```typescript
const result = await tc.kv.get('key');
if (result.ok) {
  // Success
  console.log(result.data.data);
} else {
  // Error
  console.error(result.error);
}
```
