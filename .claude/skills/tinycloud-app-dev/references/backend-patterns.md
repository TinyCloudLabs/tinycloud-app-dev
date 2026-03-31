# Backend Patterns Reference

## Three-Actor Architecture

Most TinyCloud apps use a **three-actor pattern**:

```
Frontend (browser)              Backend (server)              TinyCloud
    │                               │                            │
    ├─ OpenKey auth ────────────────┤                            │
    │  (JWT tokens)                 │                            │
    │                               │                            │
    ├─ TinyCloud signIn ────────────┼────────────────────────────┤
    │  (space created)              │                            │
    │                               │                            │
    ├─ createDelegation ──► POST /api/delegations                │
    │  (grants backend access)      │                            │
    │                               ├─ useDelegation ────────────┤
    │                               │  (DelegatedAccess)         │
    │                               │                            │
    ├─ GET /api/items ──────────────┤                            │
    │                               ├─ delegatedAccess.kv.list ──┤
    │                               │◄── Result<KVListResponse>  │
    │  ◄── { items: [...] }         │                            │
```

**Why a backend?** The backend handles business logic, third-party API calls (Fireflies, Google Meet, etc.), and data processing that shouldn't run in the browser. The user delegates specific capabilities to the backend, which then operates on the user's TinyCloud space.

**Direct mode** (no backend) also works for simpler apps. The browser talks directly to TinyCloud via `tcw.kv.*` / `tcw.sql.*`. See the main SKILL.md for this pattern.

## The Official Boilerplate: tinyboilerplate

**Repo:** https://github.com/TinyCloudLabs/tinyboilerplate

> Full-stack boilerplate for TinyCloud + OpenKey. Framework-agnostic core with example apps.

### Quick Start

```bash
git clone https://github.com/TinyCloudLabs/tinyboilerplate.git
cd tinyboilerplate
bun install
bun run build           # core → client → server (order matters)
bun run generate-key    # Generate BACKEND_PRIVATE_KEY
# Set VITE_OPENKEY_CLIENT_ID in .env
bun run dev             # Frontend :5173 + Backend :3001
```

### Package Map

```
@tinyboilerplate/core     → shared types + constants (no runtime deps)
@tinyboilerplate/client   → browser: OpenKey auth, TC sign-in, delegation, API client
@tinyboilerplate/server   → server: TC identity, delegation store/cache, JWT verification
```

### Example Apps

- **react-express** — CRUD items app with KV + SQL toggle, delegation management UI
- **conversation-sync** — Real-world app syncing Fireflies + Google Meet transcripts

## Two Auth Layers

### Layer 1: Authentication (OpenKey JWT)

Frontend authenticates user via OpenKey OAuth 2.1 PKCE. Backend verifies JWT via JWKS endpoint.

```typescript
// Frontend: OpenKey auth
import { createOpenKey, connectWallet, startOAuthFlow } from '@tinyboilerplate/client';

const openkey = createOpenKey({ host: 'https://openkey.so', appName: 'My App' });
const { address, provider } = await connectWallet(openkey, {
  clientId: import.meta.env.VITE_OPENKEY_CLIENT_ID,
  redirectUri: window.location.origin,
});
```

```typescript
// Backend: JWT verification
import { createJWTVerifier, fetchUserInfo } from '@tinyboilerplate/server';

const verifyJWT = createJWTVerifier('https://openkey.so');
const { claims } = await verifyJWT(req.headers.authorization);
const { address } = await fetchUserInfo('https://api.openkey.so', accessToken);
```

### Layer 2: Authorization (TinyCloud Delegation)

After auth, user creates a delegation granting the backend access to their space.

```typescript
// Frontend: Create delegation for backend
import { createTinyCloudWeb, signIn, createDelegation, sendDelegation } from '@tinyboilerplate/client';

const tcw = createTinyCloudWeb(provider);
await signIn(tcw);

const serialized = await createDelegation(tcw, backendDID, {
  actions: ['tinycloud.kv/get', 'tinycloud.kv/put', 'tinycloud.kv/del', 'tinycloud.kv/list'],
  expiryMs: 7 * 24 * 60 * 60 * 1000, // 7 days
});
await sendDelegation(backendUrl, serialized, accessToken);
```

```typescript
// Backend: Receive and activate delegation
import { createBackendIdentity, DelegationStore, DelegationCache } from '@tinyboilerplate/server';

const { node, did } = await createBackendIdentity({
  privateKey: process.env.BACKEND_PRIVATE_KEY,
  autoCreateSpace: true,
});

const store = new DelegationStore(node);
const cache = new DelegationCache();

// In delegation route handler:
await store.store(address, serialized, { expiresAt, actions, path });

// In data route middleware:
let access = cache.get(address);
if (!access) {
  const stored = await store.load(address);
  access = await node.useDelegation(stored.serialized);
  cache.set(address, access);
}

// In route handler:
const items = await access.kv.list({ prefix: 'items/' });
```

## Backend Identity

The backend has its own TinyCloudNode with a private key. This gives it:
- A DID that users can delegate to
- Its own KV space for storing delegation metadata
- The ability to activate user delegations via `node.useDelegation()`

```typescript
import { createBackendIdentity } from '@tinyboilerplate/server';

const { node, did } = await createBackendIdentity({
  privateKey: process.env.BACKEND_PRIVATE_KEY,  // 0x-prefixed hex
  host: 'https://node.tinycloud.xyz',
  prefix: 'myapp-backend',
  autoCreateSpace: true,
});

console.log(did); // did:pkh:eip155:1:0xBackend...
```

Generate a key: `bun run generate-key` or:
```bash
node -e "console.log('0x' + require('crypto').randomBytes(32).toString('hex'))"
```

## DelegationStore + DelegationCache

### DelegationStore (Persistent — in backend's own KV)

Stores serialized delegations so they survive server restarts.

```typescript
const store = new DelegationStore(node);
await store.store(address, serialized, { expiresAt, actions, path });
const stored = await store.load(address);   // StoredDelegation | null
await store.remove(address);                // Revoke
const active = await store.isActive(address);
```

### DelegationCache (In-Memory — 50-min TTL)

Caches activated `DelegatedAccess` objects. TTL is 50 minutes because TinyCloud sub-sessions cap at 1 hour.

```typescript
const cache = new DelegationCache();
cache.set(address, delegatedAccess);
const access = cache.get(address);  // DelegatedAccess | null
cache.evict(address);
```

## Request Pipeline

```
Request
  → authMiddleware: JWT → req.user = { sub, address }
  → delegationMiddleware: address → DelegatedAccess → req.delegatedAccess
  → route handler: uses req.delegatedAccess.kv / req.delegatedAccess.sql
```

## withSessionRefresh

Auto-retry pattern for session expiry:

```typescript
import { withSessionRefresh } from '@tinyboilerplate/server';

await withSessionRefresh(node, async () => {
  await node.kv.put('key', 'value');
});
```

If the operation fails with a session/auth error, it re-signs-in and retries once.

## Environment Variables

### Backend
| Variable | Default | Notes |
|----------|---------|-------|
| `BACKEND_PRIVATE_KEY` | (required) | 0x-prefixed 32-byte hex |
| `TINYCLOUD_HOST` | `https://node.tinycloud.xyz` | |
| `OPENKEY_ISSUER_URL` | `https://openkey.so` | |
| `PORT` | `3001` | |

### Frontend (Vite — prefix with VITE_)
| Variable | Default | Notes |
|----------|---------|-------|
| `VITE_OPENKEY_CLIENT_ID` | (required) | Register at openkey.so |
| `VITE_OPENKEY_HOST` | `https://openkey.so` | |
| `VITE_TINYCLOUD_HOST` | `https://node.tinycloud.xyz` | |
| `VITE_BACKEND_URL` | `http://localhost:3001` | |

## Default Constants

```typescript
DEFAULT_DELEGATION_ACTIONS = [
  'tinycloud.kv/get', 'tinycloud.kv/put', 'tinycloud.kv/del', 'tinycloud.kv/list',
  'tinycloud.sql/read', 'tinycloud.sql/write',
  'tinycloud.duckdb/read', 'tinycloud.duckdb/write',
];
DEFAULT_DELEGATION_PATH = '';          // Full space access
DEFAULT_DELEGATION_EXPIRY_MS = 365 * 24 * 60 * 60 * 1000;  // 1 year
DELEGATION_CACHE_TTL_MS = 50 * 60 * 1000;  // 50 minutes
```

## When to Use Backend vs Direct

| Scenario | Pattern | Why |
|----------|---------|-----|
| Simple CRUD app (notes, settings) | Direct (browser → TinyCloud) | No backend needed, simpler |
| Third-party API integration | Backend-mediated | API keys shouldn't be in browser |
| Data processing / transforms | Backend-mediated | Heavy compute in server |
| Multi-user collaboration | Either | Direct works with delegations, backend adds orchestration |
| Public/anonymous access | Backend-mediated | Backend can serve public data without user auth |
