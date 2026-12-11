# KV Service Reference

The KV (Key-Value) service is TinyCloud's primary storage API. Every TinyCloud app uses KV for structured and unstructured data storage within a user's space.

Available on both web-sdk (`TinyCloudWeb`) and node-sdk (`TinyCloudNode`).

## IKVService Interface

```typescript
interface IKVService extends IService {
  get<T = unknown>(key: string, options?: KVGetOptions): Promise<Result<KVResponse<T>>>;
  batchGet<T = unknown>(keys: string[], options?: KVGetOptions): Promise<Result<KVBatchReadResponse<T>>>;
  put(key: string, value: unknown, options?: KVPutOptions): Promise<Result<KVResponse<void>>>;
  batchPut(items: KVBatchPutItem[], options?: KVBatchPutOptions): Promise<Result<KVBatchPutResponse>>;
  list(options?: KVListOptions): Promise<Result<KVListResponse>>;
  changes(options: KVChangesOptions): Promise<Result<KVChangesResponse>>;
  delete(key: string, options?: KVDeleteOptions): Promise<Result<KVResponse<void>>>;
  head(key: string, options?: KVHeadOptions): Promise<Result<KVResponse<void>>>;
  batchHead(keys: string[], options?: KVHeadOptions): Promise<Result<KVBatchReadResponse<void>>>;
  withPrefix(prefix: string): IPrefixedKVService;
  readonly config: KVServiceConfig;
}
```

Use KV for unstructured blobs, documents, preferences, and per-key state. For structured or queryable collections over ~10–20 items, use [SQLite](sql-service.md) so filtering and sorting take one query instead of `list()` + *N* `get()` calls.

All methods return `Result<T>` — always check `.ok` before accessing `.data`. See [common-pitfalls.md](common-pitfalls.md) for the Result pattern.

## Option Types

### KVGetOptions

```typescript
interface KVGetOptions {
  prefix?: string;
  source?: 'network';       // Bypass local read-through replica ONLY when strictly required
  raw?: boolean;            // Return raw text instead of parsed JSON
  binary?: boolean;         // Return Uint8Array bytes
  maxResponseBytes?: number;
  timeout?: number;
  signal?: AbortSignal;
}
```

### KVPutOptions

```typescript
interface KVPutOptions {
  prefix?: string;
  ifMatch?: string;                  // Conditional update matching ETag
  ifNoneMatch?: '*';                 // Write only if key does not exist yet
  contentType?: string;              // Default: 'application/json' for objects
  metadata?: Record<string, string>; // Custom metadata headers
  timeout?: number;
  signal?: AbortSignal;
}
```

### KVListOptions

```typescript
interface KVListOptions {
  prefix?: string;
  source?: 'network';     // Bypass local read-through replica ONLY when strictly required
  path?: string;          // Additional path appended to prefix
  removePrefix?: boolean; // Return keys relative to prefix
  raw?: boolean;
  limit?: number;         // 1..1000
  cursor?: string;        // Opaque pagination cursor
  timeout?: number;
  signal?: AbortSignal;
}
```

### KVChangesOptions

```typescript
interface KVChangesOptions {
  prefix: string;         // Space-relative non-empty prefix (omitted on IPrefixedKVService)
  cursor?: string;        // Opaque cursor from previous page
  limit?: number;         // 1..1000 (node default 500)
  retentionGrant?: string;
  timeout?: number;
  signal?: AbortSignal;
}
```

### KVDeleteOptions

```typescript
interface KVDeleteOptions {
  prefix?: string;
  timeout?: number;
  signal?: AbortSignal;
}
```

### KVHeadOptions

```typescript
interface KVHeadOptions {
  prefix?: string;
  timeout?: number;
  signal?: AbortSignal;
}
```

## Response Types

### KVResponse

```typescript
interface KVResponse<T = unknown> {
  data: T;
  headers: KVResponseHeaders;
}
```

### KVResponseHeaders

```typescript
interface KVResponseHeaders {
  etag?: string;
  contentType?: string;
  lastModified?: string;
  contentLength?: number;
  get(name: string): string | null;
}
```

### KVListResponse

```typescript
interface KVListResponse {
  keys: string[];
  truncated?: boolean;
  nextCursor?: string;
}
```

### KVBatchReadResponse and KVBatchPutResponse

```typescript
interface KVBatchReadResponse<T = unknown> {
  results: Array<{ key: string; result: Result<KVResponse<T>> }>;
  count: number;
}

interface KVBatchPutResponse {
  written: string[];
  count: number;
}
```

### KVChangesResponse

```typescript
type KVChange =
  | { key: string; deleted: false; etag: string; metadata: Record<string, string> }
  | { key: string; deleted: true };

interface KVChangesResponse {
  changes: KVChange[];
  more: boolean;
  cursor: string;
  source: { nodeDid: string; space: string; prefix: string };
  authority: { notBefore: string | null; expiresAt: string | null; retainUntil: string | null };
}
```

## KVAction Constants

Used when creating delegations or manifests that grant KV permissions. `SYNC` and `RETAIN` must be granted explicitly; neither `*` nor `tinycloud.kv/*` implies them.

```typescript
const KVAction = {
  GET: 'tinycloud.kv/get',
  PUT: 'tinycloud.kv/put',
  LIST: 'tinycloud.kv/list',
  DELETE: 'tinycloud.kv/del',
  HEAD: 'tinycloud.kv/metadata',
  SYNC: 'tinycloud.kv/sync',
  RETAIN: 'tinycloud.kv/retain',
} as const;
```

## Prefix Isolation Patterns

| Pattern | Use case | Example |
|---------|----------|---------|
| `/app.{domain}/` | App-private data | `/app.photos.xyz/settings.json` |
| `/{type}/` | Data type grouping | `/photos/vacation.jpg` |
| `/.{name}/` | Hidden/system data | `/.cache/thumbnails/` |
| `/public/` | Explicitly shareable | `/public/profile.json` |

Use reverse domain notation for app prefixes to avoid collisions between apps sharing the same space.

## IPrefixedKVService

Created via `kv.withPrefix(prefix)`. Has the same methods as `IKVService` but automatically prepends the prefix to all keys. Supports nesting.

```typescript
const appKV = tc.kv.withPrefix('/app.myapp.xyz/');

// These are equivalent:
await tc.kv.put('/app.myapp.xyz/settings', { theme: 'dark' });
await appKV.put('settings', { theme: 'dark' });

// Nested prefix
const userKV = appKV.withPrefix('users/');
// Equivalent to: tc.kv.put('/app.myapp.xyz/users/alice', ...)
await userKV.put('alice', { name: 'Alice' });
```

## Common Patterns

### Basic CRUD

```typescript
// Put a JSON value
const putResult = await tc.kv.put('profile', { name: 'Alice', age: 30 });
if (!putResult.ok) {
  console.error(putResult.error.code, putResult.error.message);
  return;
}

// Get a typed value
const getResult = await tc.kv.get<{ name: string; age: number }>('profile');
if (getResult.ok) {
  console.log(getResult.data.data.name); // 'Alice'
  console.log(getResult.data.headers.etag); // version tag
}

// List all keys
const listResult = await tc.kv.list();
if (listResult.ok) {
  console.log(listResult.data.keys); // ['profile', ...]
}

// Delete
const delResult = await tc.kv.delete('profile');
if (!delResult.ok) {
  console.error(delResult.error.message);
}
```

### Check Existence with head()

`head()` retrieves metadata without downloading the value body. Use it to check if a key exists or read headers cheaply.

```typescript
const headResult = await tc.kv.head('large-file');
if (headResult.ok) {
  console.log('Exists, size:', headResult.data.headers.contentLength);
  console.log('Type:', headResult.data.headers.contentType);
  console.log('Modified:', headResult.data.headers.lastModified);
} else if (headResult.error.code === 'KV_NOT_FOUND') {
  console.log('Key does not exist');
}
```

### Store Binary Data with contentType

```typescript
// Store an image
const imageBlob = await fetch('/photo.jpg').then(r => r.blob());
await tc.kv.put('photos/vacation.jpg', imageBlob, {
  contentType: 'image/jpeg',
  metadata: { 'x-caption': 'Beach sunset' },
});

// Store plain text
await tc.kv.put('notes/readme.txt', 'Hello, world!', {
  contentType: 'text/plain',
});
```

### Get Raw Text (Skip JSON Parsing)

```typescript
// By default, get() parses JSON. Use raw: true for plain text.
const rawResult = await tc.kv.get('notes/readme.txt', { raw: true });
if (rawResult.ok) {
  const text: string = rawResult.data.data as string;
}
```

### Abortable Requests

```typescript
const controller = new AbortController();

// Cancel after 5 seconds
setTimeout(() => controller.abort(), 5000);

const result = await tc.kv.get('large-data', {
  signal: controller.signal,
  timeout: 10000,
});

if (!result.ok && result.error.code === 'TIMEOUT') {
  console.log('Request timed out or was aborted');
}
```

### Custom Metadata Headers

```typescript
await tc.kv.put('document.pdf', pdfData, {
  contentType: 'application/pdf',
  metadata: {
    'x-author': 'Alice',
    'x-version': '2',
    'x-tags': 'report,quarterly',
  },
});

// Read metadata back
const head = await tc.kv.head('document.pdf');
if (head.ok) {
  const author = head.data.headers.get('x-author');
}
```

### List with Prefix Filtering

```typescript
// List only photo keys
const photos = await tc.kv.list({ prefix: '/photos/' });
if (photos.ok) {
  console.log(photos.data.keys);
  // ['/photos/vacation.jpg', '/photos/portrait.jpg']
}

// Remove prefix from returned keys
const relative = await tc.kv.list({
  prefix: '/photos/',
  removePrefix: true,
});
if (relative.ok) {
  console.log(relative.data.keys);
  // ['vacation.jpg', 'portrait.jpg']
}

// Combine prefix + path
const albumPhotos = await tc.kv.list({
  prefix: '/photos/',
  path: 'album-2024/',
});
// Lists keys under /photos/album-2024/
```

### Nested Prefix Isolation

```typescript
const appKV = tc.kv.withPrefix('/app.myapp.xyz/');
const settingsKV = appKV.withPrefix('settings/');
const cacheKV = appKV.withPrefix('.cache/');

// App settings — stored at /app.myapp.xyz/settings/theme
await settingsKV.put('theme', { mode: 'dark', accent: '#3b82f6' });

// App cache — stored at /app.myapp.xyz/.cache/thumbnails
await cacheKV.put('thumbnails', thumbnailIndex);

// List only settings keys
const settings = await settingsKV.list();
```

### Space-Scoped KV

Operate on a different space (not the user's default space).

```typescript
// Access a public/shared space
const publicKV = tc.getPublicKV?.();

// Access KV for a specific space
const spaceKV = tc.space('photos').kv;
await spaceKV.put('album/vacation', { photos: ['a.jpg', 'b.jpg'] });

// Read from another user's space (requires delegation)
const sharedKV = tc.space(sharedSpaceId).kv;
const result = await sharedKV.get<{ photos: string[] }>('album/vacation');
```

Space-scoped KV requires either ownership of the target space or a valid delegation granting the appropriate `KVAction`.

### Batch Reads and Writes (Max 100 Keys for Reads)

Use `batchGet()` or `batchHead()` (maximum **100 keys** per invocation) for bounded initial hydration or metadata checks, and `batchPut()` for writing multiple related keys in one call. Never place `batchGet()` or `batchHead()` inside a polling loop.

```typescript
const chunk = keys.slice(0, 100);
const batch = await tc.kv.batchGet<{ title: string }>(chunk);
if (batch.ok) {
  for (const item of batch.data.results) {
    if (item.result.ok) {
      cache.set(item.key, item.result.data.data, item.result.data.headers.etag);
    }
  }
}
```

### Delta Sync with `changes()` and Write Hooks

Prefer `tc.hooks.subscribe()` (with `onReady` calling `changes()`) or `tc.hooks.register()` webhooks over polling timers. Keep `page.data.cursor` and page while `page.data.more` is true; reset `cursor` to `undefined` on `KV_SYNC_RESET_REQUIRED`. Remember that `tinycloud.kv/sync` must be requested explicitly.

```typescript
let cursor: string | undefined;
let more = true;
while (more) {
  const page = await tc.kv.changes({ prefix: 'notes/', cursor, limit: 100 });
  if (!page.ok) {
    if (page.error.code === 'KV_SYNC_RESET_REQUIRED') {
      cursor = undefined;
      continue;
    }
    break;
  }
  for (const change of page.data.changes) {
    if (change.deleted) cache.delete(change.key);
    else if (cache.etag(change.key) !== change.etag) await refreshKey(change.key);
  }
  cursor = page.data.cursor;
  more = page.data.more;
}
```

### Read-Through Replicas and ETag-on-Put

- Configure `replication: { enabled: true, prefixes: ['notes/'] }` (`registerBrowserReplica(browserReplicaPlugin)` on web; `sqliteReplicaStorage` on Node) so repeated reads stay local and avoid `{ source: 'network' }` on hot paths.
- Keep `putRes.data.headers.etag` returned by `tc.kv.put()` instead of doing a redundant read-after-write `kv.get()`, and pass `{ ifMatch }` / `{ ifNoneMatch: '*' }` for optimistic concurrency.
- Full guide: https://docs.tinycloud.xyz/guides/data-access-best-practices.
