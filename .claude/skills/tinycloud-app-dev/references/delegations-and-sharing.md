# Delegations and Sharing Reference

TinyCloud uses **UCAN** (User Controlled Authorization Networks) for capability-based access control. A delegation is a cryptographic token that grants specific capabilities on specific resources in a specific space, from one DID to another.

## DID Formats

| Type | Format | When |
|------|--------|------|
| **Primary DID** | `did:pkh:eip155:{chainId}:{address}` | After `signIn()` — persistent identity |
| **Session key DID** | `did:key:z6Mk...#z6Mk...` | Before `signIn()` — ephemeral, per instance |

```typescript
// After signIn:
console.log(tc.did);        // did:pkh:eip155:1:0xAbC...  (primary — use for delegations)
console.log(tc.sessionDid); // did:key:z6Mk...            (session key — do NOT use for delegations)

// Before signIn (session-only mode):
console.log(tc.did);        // did:key:z6Mk...  (session key — no primary available)
```

> **CRITICAL:** Always use `tc.did` (primary DID) after `signIn()` for delegations. The server matches DIDs exactly — PKH format must match. Using the session key DID will cause silent failures.

## createDelegation API

Verified from `TinyCloudNode.ts` source:

```typescript
async createDelegation(params: {
  /** Path within the space to delegate access to */
  path: string;
  /** Actions to allow (e.g., ["tinycloud.kv/get", "tinycloud.kv/put"]) */
  actions: string[];
  /** DID of the recipient (use their tc.did — primary DID after signIn) */
  delegateDID: string;
  /** Prevent recipient from creating sub-delegations (default: false) */
  disableSubDelegation?: boolean;
  /** Expiration in milliseconds from now (default: 1 hour = 3600000) */
  expiryMs?: number;
  /** Override space ID (for non-primary spaces like public) */
  spaceIdOverride?: string;
}): Promise<PortableDelegation>
```

**Key details:**
- `expiryMs` is milliseconds from now (number), **NOT** a `Date` object
- Default expiry is 1 hour (3,600,000 ms)
- Returns a `PortableDelegation` that can be sent to the recipient
- Throws if not signed in or in session-only mode
- Actions are split by service prefix (`tinycloud.kv/`, `tinycloud.sql/`) and routed accordingly

## Ability Strings

| Service | Action | String |
|---------|--------|--------|
| KV | Read | `tinycloud.kv/get` |
| KV | Write | `tinycloud.kv/put` |
| KV | List | `tinycloud.kv/list` |
| KV | Delete | `tinycloud.kv/del` |
| KV | Metadata | `tinycloud.kv/metadata` |
| SQL | Read | `tinycloud.sql/read` |
| SQL | Write | `tinycloud.sql/write` |
| SQL | Admin | `tinycloud.sql/admin` |
| SQL | All | `tinycloud.sql/*` |
| Vault | Put | `tinycloud.vault/put` |
| Vault | Get | `tinycloud.vault/get` |
| Vault | List | `tinycloud.vault/list` |
| Vault | Delete | `tinycloud.vault/del` |
| Vault | Metadata | `tinycloud.vault/metadata` |
| Vault | Grant | `tinycloud.vault/grant` |
| Vault | Revoke | `tinycloud.vault/revoke` |

## Delegation Chain Rules

- Child delegation `expiryMs` must result in an expiry <= parent expiry
- Child delegation `not_before` must be >= parent `not_before`
- Server validates `delegatee == delegator` exactly (PKH format must match)
- Violating these constraints causes silent failures

## Full Working Example

Alice delegates KV access to Bob. Bob reads/writes to Alice's space.

```typescript
import { TinyCloudNode } from '@tinycloud/node-sdk';

// Setup
const alice = new TinyCloudNode({
  privateKey: process.env.ALICE_KEY,
  host: 'https://node.tinycloud.xyz',
  prefix: 'myapp',
  autoCreateSpace: true,
});
const bob = new TinyCloudNode({
  privateKey: process.env.BOB_KEY,
  host: 'https://node.tinycloud.xyz',
  prefix: 'myapp',
});

await alice.signIn();
await bob.signIn();

// Alice writes data
await alice.kv.put('documents/readme.txt', 'Hello from Alice');

// Alice creates delegation for Bob
const delegation = await alice.createDelegation({
  delegateDID: bob.did,           // Bob's PRIMARY DID
  path: 'documents/',             // Scope to documents/ prefix
  actions: [
    'tinycloud.kv/get',
    'tinycloud.kv/put',
    'tinycloud.kv/list',
  ],
  expiryMs: 24 * 60 * 60 * 1000, // 24 hours
});

// Transfer delegation to Bob (via API, message, etc.)
// delegation is a PortableDelegation object

// Bob uses the delegation to access Alice's space
const access = await bob.useDelegation(delegation);

// Bob reads Alice's data
const result = await access.kv.get('documents/readme.txt');
if (result.ok) {
  console.log(result.data.data);  // 'Hello from Alice'
}

// Bob writes to Alice's space
await access.kv.put('documents/response.txt', 'Hello from Bob');

// Bob lists keys in delegated path
const list = await access.kv.list({ prefix: 'documents/' });
if (list.ok) {
  console.log(list.data.keys);  // ['documents/readme.txt', 'documents/response.txt']
}
```

## Common Delegation Patterns

### Read-Only Access

```typescript
await alice.createDelegation({
  delegateDID: bob.did,
  path: 'public/',
  actions: ['tinycloud.kv/get', 'tinycloud.kv/list'],
  expiryMs: 7 * 24 * 60 * 60 * 1000,  // 7 days
});
```

### Full CRUD Access

```typescript
await alice.createDelegation({
  delegateDID: bob.did,
  path: '',  // Root — full space access
  actions: ['tinycloud.kv/get', 'tinycloud.kv/put', 'tinycloud.kv/del', 'tinycloud.kv/list'],
  expiryMs: 60 * 60 * 1000,  // 1 hour
});
```

### Path-Scoped Delegation

```typescript
// Only the shared/ prefix — Bob cannot access other paths
await alice.createDelegation({
  delegateDID: bob.did,
  path: 'shared/project-alpha/',
  actions: ['tinycloud.kv/get', 'tinycloud.kv/put'],
  expiryMs: 7 * 24 * 60 * 60 * 1000,
});
```

### Prevent Sub-Delegation

```typescript
// Bob cannot re-delegate to Charlie
await alice.createDelegation({
  delegateDID: bob.did,
  path: 'confidential/',
  actions: ['tinycloud.kv/get'],
  disableSubDelegation: true,
  expiryMs: 60 * 60 * 1000,
});
```

### SQL Delegation

```typescript
// Grant read-only SQL access
await alice.createDelegation({
  delegateDID: bob.did,
  path: '',
  actions: ['tinycloud.sql/read'],
  expiryMs: 24 * 60 * 60 * 1000,
});

// Grant full SQL access
await alice.createDelegation({
  delegateDID: bob.did,
  path: '',
  actions: ['tinycloud.sql/*'],
  expiryMs: 60 * 60 * 1000,
});
```

## SpaceService

Manage data containers (spaces) for a user.

```typescript
// List all accessible spaces (owned + delegated)
const spaces = await tc.spaces.list();
if (spaces.ok) {
  for (const space of spaces.data) {
    console.log(space.id, space.name);
  }
}

// Create a new space
const newSpace = await tc.spaces.create('photos');

// Check if a space exists
const exists = await tc.spaces.exists('photos');

// Get space info
const info = await tc.spaces.info('photos');
```

## Space-Scoped Operations

Each space has its own KV store and delegation scope:

```typescript
// Get a space by name
const photos = tc.space('photos');

// Space-scoped KV
await photos.kv.put('album/vacation', { title: 'Beach Trip', count: 42 });
const album = await photos.kv.get('album/vacation');

// Space-scoped delegations
await photos.delegations.create({
  delegateDID: friend.did,
  path: 'album/',
  actions: ['tinycloud.kv/get', 'tinycloud.kv/list'],
  expiryMs: 7 * 24 * 60 * 60 * 1000,
});

// List delegations in this space
const delegations = await photos.delegations.list();
```

## Sharing Service

### Generate Share Links

```typescript
const shareResult = await tc.sharing.generate({
  path: 'public/photos/',
  actions: ['tinycloud.kv/get', 'tinycloud.kv/list'],
  expiryMs: 7 * 24 * 60 * 60 * 1000,
});
```

### Receive Shared Data (Browser — No Auth Required)

`TinyCloudWeb.receiveShare()` is a static method — the recipient does NOT need to be signed in:

```typescript
import { TinyCloudWeb } from '@tinycloud/web-sdk';

// Receive from a share link (no signIn needed)
const result = await TinyCloudWeb.receiveShare('tc1:...');
if (result.ok) {
  console.log(result.data);  // Shared data
}
```

## Terminology

**ALWAYS use "space"** — never "namespace" or "orbit."

The codebase migrated: `OrbitId` → `NamespaceId` → `SpaceId`. Any persisted sessions with `orbitId` or `namespaceId` fields are invalid and should be cleared.
