# KV Service Reference

The KV (Key-Value) service is TinyCloud's primary storage API. Every TinyCloud app uses KV for structured and unstructured data storage within a user's space.

Available on both web-sdk (`TinyCloudWeb`) and node-sdk (`TinyCloudNode`).

## IKVService Interface

```typescript
interface IKVService extends IService {
  get<T = unknown>(key: string, options?: KVGetOptions): Promise<Result<KVResponse<T>>>;
  put(key: string, value: unknown, options?: KVPutOptions): Promise<Result<KVResponse<void>>>;
  list(options?: KVListOptions): Promise<Result<KVListResponse>>;
  delete(key: string, options?: KVDeleteOptions): Promise<Result<void>>;
  head(key: string, options?: KVHeadOptions): Promise<Result<KVResponse<void>>>;
  withPrefix(prefix: string): IPrefixedKVService;
  readonly config: KVServiceConfig;
}
```

All methods return `Result<T>` — always check `.ok` before accessing `.data`. See [common-pitfalls.md](common-pitfalls.md) for the Result pattern.

## Option Types

### KVGetOptions

```typescript
interface KVGetOptions {
  prefix?: string;
  raw?: boolean;        // Return raw text instead of parsed JSON
  timeout?: number;
  signal?: AbortSignal;
}
```

### KVPutOptions

```typescript
interface KVPutOptions {
  prefix?: string;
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
  path?: string;          // Additional path appended to prefix
  removePrefix?: boolean; // Return keys relative to prefix
  raw?: boolean;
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
}
```

## KVAction Constants

Used when creating delegations that grant KV permissions.

```typescript
const KVAction = {
  GET: 'tinycloud.kv/get',
  PUT: 'tinycloud.kv/put',
  LIST: 'tinycloud.kv/list',
  DELETE: 'tinycloud.kv/del',
  HEAD: 'tinycloud.kv/metadata',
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
