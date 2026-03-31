# TinyCloud Authentication Patterns

## OpenKey SDK

OpenKey provides passwordless auth via passkeys and OAuth 2.1 PKCE. It exports an EIP-1193 provider that plugs directly into TinyCloud — **no `ethers` dependency required**.

### Initialization

```typescript
import { OpenKey, OpenKeyEIP1193Provider } from '@openkey/sdk';

const openkey = new OpenKey({
  host: 'https://openkey.so',
  appName: 'My App',
  mode: 'iframe', // 'iframe' | 'popup' | 'redirect'
});
```

### Connect (Auth Flow)

```typescript
const authResult = await openkey.connect();
// authResult: { address: string, keyId: string, keyType: 'MANAGED' | 'EXTERNAL' }
```

### Create EIP-1193 Provider

```typescript
// Constructor takes 2 arguments: openkey instance + authResult object
const provider = new OpenKeyEIP1193Provider(openkey, authResult);
```

### Additional OpenKey Methods

```typescript
// Sign a message
const { signature } = await openkey.signMessage({
  message: 'Hello',
  keyId,
});

// Sign typed data (EIP-712)
const { signature } = await openkey.signTypedData({
  domain: { name: 'App', version: '1', chainId: 1 },
  types: { Message: [{ name: 'content', type: 'string' }] },
  primaryType: 'Message',
  message: { content: 'Hello' },
  keyId,
});

// Link an external wallet (MetaMask, etc.)
const { address, keyId } = await openkey.linkWallet();
```

---

## TinyCloudWeb Configuration

### Full Config Interface

```typescript
interface Config {
  providers?: {
    web3?: { driver: EIP1193Provider };
  };
  tinycloudHosts?: string[];       // Default: ['https://node.tinycloud.xyz']
  spacePrefix?: string;            // e.g., 'myapp' -> space 'myapp-default'
  autoCreateSpace?: boolean;       // Default: true
  kvPrefix?: string;               // Default KV key prefix
  signStrategy?: WebSignStrategy;  // See sign strategies table below
  spaceCreationHandler?: ISpaceCreationHandler;
  notifications?: NotificationConfig;
}
```

### Sign Strategies

`signStrategy` is an **object**, not a string.

| Strategy | Config | Use case |
|----------|--------|----------|
| Wallet popup | `{ type: 'wallet-popup' }` | Standard browser flow (default) |
| Auto-sign | `{ type: 'auto-sign' }` | Testing, automated flows |
| Callback | `{ type: 'callback', handler: fn }` | Custom approval UI |
| Event emitter | `{ type: 'event-emitter', emitter }` | Framework integration |

```typescript
// Example: auto-sign for testing
const tc = new TinyCloudWeb({
  providers: { web3: { driver: provider } },
  signStrategy: { type: 'auto-sign' },
  // ...
});
```

### Complete Browser Setup

```typescript
import { OpenKey, OpenKeyEIP1193Provider } from '@openkey/sdk';
import { TinyCloudWeb } from '@tinycloud/web-sdk';

const openkey = new OpenKey({
  host: 'https://openkey.so',
  appName: 'My App',
  mode: 'iframe',
});

const authResult = await openkey.connect();
const provider = new OpenKeyEIP1193Provider(openkey, authResult);

const tc = new TinyCloudWeb({
  providers: { web3: { driver: provider } },
  tinycloudHosts: ['https://node.tinycloud.xyz'],
  spacePrefix: 'myapp',
  autoCreateSpace: true,
  signStrategy: { type: 'wallet-popup' },
});

await tc.signIn();
// tc.did      -> did:pkh:eip155:1:0xABC...  (primary DID)
// tc.address  -> 0xABC...
```

---

## TinyCloudNode Configuration

### Full Config Interface

```typescript
interface TinyCloudNodeConfig {
  privateKey?: string;              // Hex, with or without 0x prefix
  host?: string;                    // Default: 'https://node.tinycloud.xyz'
  prefix?: string;                  // Space prefix
  domain?: string;                  // SIWE domain
  sessionExpirationMs?: number;     // Default: 3600000 (1 hour)
  autoCreateSpace?: boolean;        // Default: false
  sessionStorage?: ISessionStorage; // Default: MemorySessionStorage
  enablePublicSpace?: boolean;      // Default: true
}
```

### Complete Node.js Setup

```typescript
import { TinyCloudNode } from '@tinycloud/node-sdk';

const tc = new TinyCloudNode({
  privateKey: process.env.PRIVATE_KEY,
  host: 'https://node.tinycloud.xyz',
  prefix: 'myapp',
  autoCreateSpace: true,
  sessionExpirationMs: 7200000, // 2 hours
});

await tc.signIn();
```

---

## DID Formats

| Type | Format | Source | Persistence |
|------|--------|--------|-------------|
| Primary DID | `did:pkh:eip155:{chainId}:{address}` | Wallet / private key | Persistent across sessions |
| Session key DID | `did:key:z6Mk...#z6Mk...` | Auto-generated | Ephemeral, per instance |

**`tc.did` behavior changes based on auth state:**
- Before `signIn()`: returns session key DID (`did:key:...`)
- After `signIn()`: returns primary DID (`did:pkh:...`)

---

## Session-Only Mode (No Wallet)

Create a TinyCloudNode without a private key. Useful for delegation recipients or read-only clients:

```typescript
const bob = new TinyCloudNode(); // No privateKey
console.log(bob.did); // did:key:z6Mk... (session key DID)
// bob can receive delegations but cannot create a space
```

---

## Delegations

### Creating Delegations

```typescript
// After signIn, create a delegation for another user
const delegation = await alice.createDelegation({
  delegateDID: bob.did, // Must be primary DID (did:pkh:...)
  abilities: ['tinycloud.kv/*'],
  expiryMs: 3600000, // Milliseconds from now — NOT a Date object
});
```

**`expiryMs` is milliseconds from now** (e.g., `3600000` = 1 hour). It is not a `Date`, not an epoch timestamp.

### Delegation Chain Rules

- Child expiry must be <= parent expiry
- Child `not_before` must be >= parent `not_before`
- Server matches `delegatee == delegator` exactly (PKH format required)
- Use the recipient's **primary DID** (`tc.did` after signIn), never the session DID

---

## Sign-In Flow Internals

The sign-in flow follows a strict order:

1. **`setupSpaceSession()`** — generates spaceId and delegation header
2. **`ensureSpaceExists()`** — creates space if needed (shows modal in browser)
3. **`applyAfterSignInHooks()`** — runs extension hooks after space is ready

Extension hooks (like `TinyCloudStorage.afterSignIn`) assume the space exists. Calling them before `ensureSpaceExists()` causes "Space not found" errors.

---

## Session Persistence

### Invalid Sessions

Old persisted sessions with `orbitId` or `namespaceId` fields are invalid (legacy naming). These must be cleared:

```typescript
if (!persistedSession.tinycloudSession.spaceId) {
  await this.sessionPersistence.clearSession(address);
  return null;
}
```

### Host Consistency

`TinyCloudStorage` must use the same hosts as `UserAuthorization`:

```typescript
this.hosts = userAuth.getTinycloudHosts?.() || config?.hosts || ['https://node.tinycloud.xyz'];
```

---

## OpenKey App Registration (Admin API)

Register your app to get an OAuth client:

```bash
curl -X POST https://api.openkey.so/api/admin/oauth/clients \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My App",
    "redirectUris": ["https://my-app.com/callback"],
    "type": "spa"
  }'
```

---

## Common Mistakes

| Mistake | Correct |
|---------|---------|
| `signStrategy: 'wallet-popup'` | `signStrategy: { type: 'wallet-popup' }` |
| `expiry: new Date(...)` | `expiryMs: 3600000` (ms from now) |
| `new OpenKeyEIP1193Provider(openkey)` | `new OpenKeyEIP1193Provider(openkey, authResult)` (2 args) |
| Using `tc.sessionDid` for delegations | Use `tc.did` (primary DID, after signIn) |
| `import { ethers } from 'ethers'` | Not needed. Use EIP-1193 provider directly. |
| Treating SQL rows as objects | Rows are `T[][]` (arrays of arrays). Use `columns` for field names. |
