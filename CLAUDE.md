# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

The Keypo SDK is a TypeScript library for encrypted data management with Web3 integration. It enables encrypting data, storing it on IPFS, managing access permissions via smart contracts, and decrypting with session-based authentication.

**Note:** This SDK is designed for browser/client environments. Server environments should use `@keypo/typescript-sdk-server`.

## Commands

```bash
# Build (outputs dual ESM/CJS to dist/)
npm run build

# Run all tests
npm test

# Run a single test file
npx jest tests/encrypt.test.ts
```

## Architecture

### Data Flow
1. **Input** → `preProcess()` converts any data type (File, Blob, string, object, TypedArray, etc.) to Uint8Array with metadata
2. **Encrypt** → `encrypt()` sends data to API, registers on blockchain, mints owner NFT
3. **Storage** → Encrypted data stored on IPFS, permissions tracked in smart contract registry
4. **Retrieval** → `list()` or `search()` queries files by owner/recipient with filtering
5. **Decrypt** → `decrypt()` authenticates via Lit Protocol session, retrieves and decrypts
6. **Output** → `postProcess()` restores original data type from Uint8Array

### Key Dependencies
- **Lit Protocol** (`@lit-protocol/*`) - Encryption/decryption with session authentication
- **ZeroDev SDK** (`@zerodev/*`) - Account abstraction for gasless blockchain transactions
- **Viem** - Ethereum client interactions and wallet management
- **Ethers v5** (peer dependency) - Legacy signing support

### Source Structure
- `src/index.ts` - Central exports
- `src/*.ts` - Main operations: encrypt, decrypt, share, delete, list, search, etc.
- `src/utils/` - Utilities: types, Lit session auth, kernel client, contract ABIs, conditions

### Config Pattern
All operations use typed config objects (e.g., `EncryptConfig`, `DecryptConfig`) containing:
- API URLs and blockchain RPC endpoints
- Contract addresses (registry, validator)
- Chain configuration

Most functions accept an optional `debug` boolean as the last parameter for verbose logging.

## Testing

Tests are in `tests/` and require environment variables from `.env.development`:
- `CLIENT_PK` - Private key for test wallet
- `CLIENT_KEYPO_API` - Keypo API endpoint
- `ZERODEV_RPC` - ZeroDev bundler RPC
- `CLIENT_VALIDATOR_ADDRESS` - Validation contract address
- `CLIENT_REGISTRY_CONTRACT_ADDRESS` - Permissions registry contract
- `RPC_URL` - Blockchain RPC (e.g., Alchemy)
- `CLIENT_CHAIN` - Chain name (e.g., baseSepolia)

Tests create actual blockchain transactions on Base Sepolia testnet.

## Build Output

Dual module build:
- `dist/esm/` - ES Modules
- `dist/cjs/` - CommonJS

The `scripts/fix-esm-imports.js` post-build script adds `.js` extensions to relative imports in ESM output.
