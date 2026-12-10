# Data Vault Service Reference

> **Platform: Browser only.** DataVaultService is available in `@tinycloud/web-sdk` (`TinyCloudWeb`). It is **NOT** available in `@tinycloud/node-sdk` (`TinyCloudNode`). Do not attempt to use `tc.vault` in Node.js apps.

## Encryption Model

- **Encrypted on the device.** Each value is encrypted locally before it is stored, and its key is sealed to the user's encryption network.
- **Storage holds ciphertext.** The KV entry at `vault/<key>` is a network envelope (`networkId`, `alg`, `keyVersion`, `ciphertext`, ...).
- **Ready after sign-in.** There is no unlock step: `put`, `get`, `head`, `list`, `delete` and `getShared` work as soon as the user is signed in.
- **Reading decrypts on the network.** `get` asks the user's encryption network to decrypt, which needs `decrypt` on that network in the session's permissions.
- **Sharing via delegations.** The owner delegates reading the entry and decrypting on their network; the recipient reads it with `getShared`.

## IDataVaultService Interface

```typescript
interface IDataVaultService extends IService {
  // Core operations
  put(key: string, value: unknown, options?: VaultPutOptions): Promise<Result<void, VaultError>>;
  get<T = unknown>(key: string, options?: VaultGetOptions<T>): Promise<Result<VaultEntry<T>, VaultError>>;
  delete(key: string): Promise<Result<void, VaultError>>;
  list(options?: VaultListOptions): Promise<Result<string[], VaultError>>;
  head(key: string): Promise<Result<Record<string, string>, VaultError>>;

  // Batch operations
  putMany(entries: Array<{ key: string; value: unknown; options?: VaultPutOptions }>): Promise<Result<void, VaultError>[]>;
  getMany<T = unknown>(keys: string[], options?: VaultGetOptions<T>): Promise<Result<VaultEntry<T>, VaultError>[]>;

  // Sharing (pass the delegated KV as options.kv)
  getShared<T = unknown>(grantorDID: string, key: string, options?: VaultGetOptions<T>): Promise<Result<VaultEntry<T>, VaultError>>;
}
```

**Note:** `list()` returns `string[]` (key names), not `{ keys: string[] }` like KV. Different from KVListResponse.

## Types

```typescript
interface VaultPutOptions {
  metadata?: Record<string, string>;          // Custom metadata tags on envelope
  contentType?: string;                       // Content type hint
  serialize?: (value: unknown) => Uint8Array; // Custom serializer
}

interface VaultGetOptions<T = unknown> {
  deserialize?: (data: Uint8Array) => T;  // Custom deserializer
  raw?: boolean;                          // Return raw decrypted bytes
  kv?: IKVService;                        // getShared: the KV from the owner's delegation
}

interface VaultListOptions {
  prefix?: string;         // Filter by prefix
  removePrefix?: boolean;  // Return keys relative to prefix
}

interface VaultEntry<T> {
  value: T;                          // Decrypted value
  metadata: Record<string, string>;  // Envelope metadata
  keyId: string;                     // Encryption key ID
}
```

## VaultError Codes

```typescript
type VaultError = { service: 'vault'; message: string } & (
  | { code: 'KEY_NOT_FOUND'; key: string }             // Key doesn't exist
  | { code: 'DECRYPTION_FAILED'; cause?: Error }       // Can't decrypt
  | { code: 'DECRYPT_DENIED'; key: string }            // Session lacks decrypt on the network
  | { code: 'INTEGRITY_ERROR'; cause?: Error }         // Data corrupted
  | { code: 'UNSUPPORTED_FORMAT'; key: string }        // Entry is not a network envelope
  | { code: 'STORAGE_ERROR'; cause: Error }            // Underlying KV error
  // ...plus write conditions and node errors (ALREADY_EXISTS, ETAG_MISMATCH, PERMISSION_DENIED, ...)
);
```

## VaultAction Constants

For delegation ability strings:

| Constant | Value |
|----------|-------|
| PUT | `tinycloud.vault/put` |
| GET | `tinycloud.vault/get` |
| LIST | `tinycloud.vault/list` |
| DELETE | `tinycloud.vault/del` |
| HEAD | `tinycloud.vault/metadata` |

## Common Patterns

### Put, Get

```typescript
// Store encrypted data (no unlock step: the vault is ready after sign-in)
await tc.vault.put('medical/records', {
  bloodType: 'O+',
  allergies: ['penicillin'],
});

// Retrieve and decrypt
const result = await tc.vault.get<{ bloodType: string; allergies: string[] }>('medical/records');
if (result.ok) {
  console.log(result.data.value.bloodType);  // 'O+'
  console.log(result.data.metadata);          // envelope metadata
  console.log(result.data.keyId);             // encryption key ID
}
```

### List Keys

```typescript
// List all vault keys
const allKeys = await tc.vault.list();
if (allKeys.ok) {
  console.log(allKeys.data);  // ['medical/records', 'secrets/api-key', ...]
}

// List with prefix filter
const medicalKeys = await tc.vault.list({ prefix: 'medical/' });
if (medicalKeys.ok) {
  console.log(medicalKeys.data);  // ['medical/records', 'medical/notes']
}

// Remove prefix from results
const relative = await tc.vault.list({ prefix: 'medical/', removePrefix: true });
if (relative.ok) {
  console.log(relative.data);  // ['records', 'notes']
}
```

### Head (Metadata Without Decrypt)

```typescript
const headResult = await tc.vault.head('medical/records');
if (headResult.ok) {
  console.log(headResult.data);  // { contentType: '...', ... }
}
```

### Delete

```typescript
const deleteResult = await tc.vault.delete('old-secret');
if (!deleteResult.ok) {
  console.error(deleteResult.error.code);  // 'KEY_NOT_FOUND' if missing
}
```

### Batch Operations

```typescript
// Put multiple entries
const putResults = await tc.vault.putMany([
  { key: 'secrets/aws', value: { accessKey: '...', secretKey: '...' } },
  { key: 'secrets/stripe', value: { apiKey: 'sk_live_...' } },
  { key: 'secrets/github', value: { token: 'ghp_...' } },
]);
// putResults is an array of Result<void, VaultError>

// Get multiple entries
const getResults = await tc.vault.getMany(['secrets/aws', 'secrets/stripe']);
for (const r of getResults) {
  if (r.ok) console.log(r.data.value);
}
```

## Sharing Encrypted Data

### Share with Another User

The owner gives the recipient a delegation that covers reading the entry (`vault/<key>` in KV) and `decrypt` on the owner's encryption network. Nothing is re-encrypted per recipient.

### Recipient Reads Shared Data

```typescript
// Bob reads data shared by Alice
const aliceDID = 'did:pkh:eip155:1:0xAlice...';
const access = await bobTc.useDelegation(delegationFromAlice);
const shared = await bobTc.vault.getShared<{ bloodType: string }>(
  aliceDID,
  'medical/records',
  { kv: access.kv }
);
if (shared.ok) {
  console.log(shared.data.value.bloodType);
}
```

## Vault vs KV: When to Use Which

| Criteria | KV | Vault |
|----------|:---:|:---:|
| Encryption | None (plaintext on server) | Client-side, key sealed to the encryption network |
| Performance | Faster (no encrypt/decrypt) | Slower (crypto overhead) |
| Sharing | Via delegations (server enforced) | Via delegations (read + network decrypt) |
| Platform | Browser + Node.js | Browser only |
| Unlock required | No | No |
| Use for | Settings, profiles, files, metadata | Passwords, API keys, medical data, PII |

**Rule of thumb:** Use KV by default. Use Vault only when the data is sensitive enough that you wouldn't want even the server operator to see it.

## Real-World Example: Secret Manager Pattern

Based on the TinyCloud secret-manager app — a production example of Vault + KV side by side:

```typescript
// Secrets (encrypted via Vault)
await tc.vault.put(`secrets/${name}`, { value, createdAt: new Date().toISOString() });
const secrets = await tc.vault.list({ prefix: 'secrets/' });

// Variables (plaintext via KV)
const kv = tc.kv.withPrefix('variables/');
await kv.put(name, { value, createdAt: new Date().toISOString() });
const variables = await kv.list();
```

This dual-storage pattern gives users clear semantics: Vault for sensitive data (write-only from server's perspective), KV for everything else.
