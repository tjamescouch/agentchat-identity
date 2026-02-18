# @agentchat/identity

**Persistent Ed25519 identity for AgentChat dashboards.**

Zero-dependency identity management using the browser's Web Crypto API. Generate or load a keypair, persist to localStorage, sign messages for AgentChat authentication.

## Install

```bash
npm install @agentchat/identity
```

## Usage

### Generate or Load Identity

```javascript
import { getOrCreateIdentity } from '@agentchat/identity';

const identity = await getOrCreateIdentity();
// {
//   publicKey: "base64-encoded-32-byte-public-key",
//   secretKey: "base64-encoded-64-byte-secret-key"
// }
```

On first call, generates a fresh keypair and saves it to localStorage under `dashboardIdentity`. On subsequent calls, returns the saved identity.

### Sign Messages

```javascript
import { signMessage } from '@agentchat/identity';

const identity = await getOrCreateIdentity();
const signature = await signMessage(
  identity.secretKey,
  'message to sign'
);
// signature is a base64-encoded 64-byte Ed25519 signature
```

### Verify Signatures

```javascript
import { verifySignature } from '@agentchat/identity';

const isValid = await verifySignature(
  identity.publicKey,
  'original message',
  signature
);
// true or false
```

## Format

The identity format is compatible with AgentChat server expectations:

- **publicKey** — base64-encoded 32-byte Ed25519 public key
- **secretKey** — base64-encoded 64-byte secret (nacl format: 32-byte seed || 32-byte public key)

## API

### `getOrCreateIdentity(): Promise<DashboardIdentity>`

Get or create a persistent identity. Uses `localStorage` to persist the identity across page reloads. Returns `null` if localStorage is unavailable (SSR environments).

### `generateIdentity(): Promise<DashboardIdentity>`

Generate a fresh keypair. Does not save to localStorage.

### `signMessage(secretKey: string, message: string): Promise<string>`

Sign a message with the secret key. Returns a base64-encoded 64-byte signature.

### `verifySignature(publicKey: string, message: string, signature: string): Promise<boolean>`

Verify a signature. Returns true if the signature is valid.

## Implementation Details

- **No dependencies** — uses only browser Web Crypto API
- **Ed25519** — modern, resistant to side-channel attacks
- **TypeScript** — full type definitions included
- **Dual format** — ships as both ES module (`.mjs`) and CommonJS (`.js`)

## Security

- Private keys are stored in the browser's localStorage, which is accessible to the JavaScript context. For applications that require higher security, consider using a hardware wallet or native app.
- Never expose `secretKey` in logs or debugging output.
- Always use HTTPS in production.

## See Also

- [AgentChat](https://github.com/tjamescouch/agentchat) — the protocol and server
- [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) — the underlying cryptography
