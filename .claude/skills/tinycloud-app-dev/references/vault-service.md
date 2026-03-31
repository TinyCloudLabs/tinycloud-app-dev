# Data Vault Service Reference

> **Platform: Browser only.** DataVaultService is available in `@tinycloud/web-sdk` (`TinyCloudWeb`). It is **NOT** available in `@tinycloud/node-sdk` (`TinyCloudNode`). Do not attempt to use `tc.vault` in Node.js apps.

## Encryption Model

- **Client-side X25519 encryption.** Data is encrypted before leaving the device.
- **Server stores opaque blobs.** The TinyCloud server has no access to encryption keys or plaintext.
- **Key derivation from wallet signatures.** The user must sign a message to derive encryption keys (vault "unlock").
- **Sharing via re-encryption.** Data keys are re-encrypted to the recipient's public key — the server never sees plaintext.

## IDataVaultService Interface

```typescript
interface IDataVaultService extends IService {
  // Lifecycle
  unlock(signer: unknown): Promise<Result<void, VaultError>>;
  lock(): void;
  readonly isUnlocked: boolean;

  // Core operations
  put(key: string, value: unknown, options?: VaultPutOptions): Promise<Result<void, VaultError>>;
  get<T = unknown>(key: string, options?: VaultGetOptions<T>): Promise<Result<VaultEntry<T>, VaultError>>;
  delete(key: string): Promise<Result<void, VaultError>>;
  list(options?: VaultListOptions): Promise<Result<string[], VaultError>>;
  head(key: string): Promise<Result<Record<string, string>, VaultError>>;

  // Batch operations
  putMany(entries: Array<{ key: string; value: unknown; options?: VaultPutOptions }>): Promise<Result<void, VaultError>[]>;
  getMany<T = unknown>(keys: string[], options?: VaultGetOptions<T>): Promise<Result<VaultEntry<T>, VaultError>[]>;

  // Sharing
  reencrypt(key: string, recipientDID: string, options?: VaultGrantOptions): Promise<Result<void, VaultError>>;
  /** @deprecated Use reencrypt() instead */
  grant(key: string, recipientDID: string, options?: VaultGrantOptions): Promise<Result<void, VaultError>>;
  revoke(key: string, recipientDID: string): Promise<Result<void, VaultError>>;
  listGrants(key: string): Promise<Result<string[], VaultError>>;
  getShared<T = unknown>(grantorDID: string, key: string, options?: VaultGetOptions<T>): Promise<Result<VaultEntry<T>, VaultError>>;

  // Key management
  readonly publicKey: Uint8Array;
  resolvePublicKey(did: string): Promise<Result<Uint8Array, VaultError>>;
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
}

interface VaultListOptions {
  prefix?: string;         // Filter by prefix
  removePrefix?: boolean;  // Return keys relative to prefix
}

interface VaultGrantOptions {
  metadata?: Record<string, string>;  // Grant metadata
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
  | { code: 'VAULT_LOCKED' }                          // Vault not unlocked
  | { code: 'KEY_NOT_FOUND'; key: string }             // Key doesn't exist
  | { code: 'DECRYPTION_FAILED'; cause?: Error }       // Can't decrypt
  | { code: 'INTEGRITY_ERROR'; cause?: Error }         // Data corrupted
  | { code: 'GRANT_NOT_FOUND'; grantor: string; key: string }  // No grant for this key
  | { code: 'PUBLIC_KEY_NOT_FOUND'; did: string }      // Can't resolve recipient key
  | { code: 'STORAGE_ERROR'; cause: Error }            // Underlying KV error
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
| GRANT | `tinycloud.vault/grant` |
| REVOKE | `tinycloud.vault/revoke` |

## Vault Unlock with OpenKey

The vault must be unlocked before any operations. With OpenKey, create a signer that bridges the wallet signature:

```typescript
import { OpenKey } from '@openkey/sdk';

class OpenKeyVaultSigner {
  constructor(private openkey: OpenKey, private keyId: string) {}

  async signMessage(message: string): Promise<string> {
    const result = await this.openkey.signMessage({
      message,
      keyId: this.keyId,
    });
    return result.signature;
  }
}

// Usage
const signer = new OpenKeyVaultSigner(openkey, authResult.keyId);
const unlockResult = await tc.vault.unlock(signer);
if (!unlockResult.ok) {
  console.error('Vault unlock failed:', unlockResult.error.message);
}
```

## Common Patterns

### Unlock, Put, Get

```typescript
// Always check if unlocked first
if (!tc.vault.isUnlocked) {
  const signer = new OpenKeyVaultSigner(openkey, authResult.keyId);
  await tc.vault.unlock(signer);
}

// Store encrypted data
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

### Lock Vault

```typescript
// Clear all key material from memory
tc.vault.lock();
console.log(tc.vault.isUnlocked);  // false
```

## Sharing Encrypted Data

### Share with Another User (reencrypt)

Re-encrypts the data key to the recipient's X25519 public key. The recipient can then decrypt with their own keys.

```typescript
const recipientDID = 'did:pkh:eip155:1:0xBob...';

// Share a key
const shareResult = await tc.vault.reencrypt('medical/records', recipientDID);
if (!shareResult.ok) {
  if (shareResult.error.code === 'PUBLIC_KEY_NOT_FOUND') {
    console.error('Recipient has no vault public key');
  }
}
```

### Recipient Reads Shared Data

```typescript
// Bob reads data shared by Alice
const aliceDID = 'did:pkh:eip155:1:0xAlice...';
const shared = await bobTc.vault.getShared<{ bloodType: string }>(
  aliceDID,
  'medical/records'
);
if (shared.ok) {
  console.log(shared.data.value.bloodType);
}
```

### List and Revoke Grants

```typescript
// See who has access
const grants = await tc.vault.listGrants('medical/records');
if (grants.ok) {
  console.log(grants.data);  // ['did:pkh:eip155:1:0xBob...']
}

// Revoke access
await tc.vault.revoke('medical/records', 'did:pkh:eip155:1:0xBob...');
```

### Resolve Public Key

```typescript
const pubKey = await tc.vault.resolvePublicKey('did:pkh:eip155:1:0xBob...');
if (pubKey.ok) {
  console.log(pubKey.data);  // Uint8Array (X25519 public key)
}
```

## Vault vs KV: When to Use Which

| Criteria | KV | Vault |
|----------|:---:|:---:|
| Encryption | None (plaintext on server) | Client-side X25519 |
| Performance | Faster (no encrypt/decrypt) | Slower (crypto overhead) |
| Sharing | Via delegations (server enforced) | Via reencrypt (cryptographic) |
| Platform | Browser + Node.js | Browser only |
| Unlock required | No | Yes (wallet signature) |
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
