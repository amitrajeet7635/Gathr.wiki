# Installation Guide

This guide explains how to set up and run the **Gathr Mobile Application** locally.

Currently, the mobile app is connected to a **hosted backend instance running on Railway**, and the backend endpoint is **hardcoded in the application configuration**.

---

# Mobile App Setup

Follow the steps below to run the mobile application locally.

#### 1. Fork the Repository

Fork the project repository to your GitHub account.

Click **Fork** on the repository page.

#### 2. Clone the Repository

Clone your forked repository to your local machine.

```bash
git clone https://github.com/YOUR-USERNAME/gathr.git
```

Navigate into the project directory:

```bash
cd gathr
```

#### 3. Open the Project in Android Studio

1. Launch **Android Studio**
2. Click **Open**
3. Select the cloned `gathr` project folder
4. Wait for Gradle to sync the project

Android Studio will automatically download the required dependencies.

#### 4. Configure an Android Device

To run the application you will need either:

- A **physical Android device** (recommended for BLE and NFC testing)
- An **Android emulator**

> ⚠️ BLE discovery and NFC interactions require a **physical device with Bluetooth and NFC support**.


#### 5. Build the Project

From Android Studio:

```
Build → Make Project
```

Or using Gradle:

```bash
./gradlew build
```


#### 6. Run the Application

Run the app from Android Studio:

```
Run → Run 'app'
```

Or using Gradle:

```bash
./gradlew installDebug
```

This will install the application on the connected device or emulator.

---

# Required Permissions

When running the application for the first time, make sure the following permissions are granted:

- Bluetooth
- Bluetooth Scanning
- Location (required for BLE scanning)
- NFC access

These permissions are required for **attendee discovery and event check-ins**.

---

# Backend Configuration

The current version of the mobile application is connected to a **hosted backend instance running on Railway**.

The backend API endpoint is **hardcoded in the application configuration** for demo purposes.

Because of this:

- No backend setup is required to run the mobile app.
- The application will automatically communicate with the hosted backend.

---

# Backend Setup Guide 



```
Backend Setup Guide
## Prerequisites

- Node.js 20 LTS
- pnpm 9+
- Solana CLI 3.0+
- Anchor CLI 0.32.1
- A funded devnet keypair at `~/.config/solana/gathr-dev.json`

---

## Environment Setup

```bash
cp .env.example .env
# Fill in all required variables — server will not start with missing config
```

Required variables are validated at startup using Zod. See `src/config/env.ts` for the full schema. The server exits with a descriptive error message if any required variable is absent or malformed.

---

## Running Migrations

```bash
# Migrations are raw SQL files in src/db/migrations/
# Run in order — they are idempotent (IF NOT EXISTS on all objects)
psql $DATABASE_URL -f src/db/migrations/001_create_events.sql
psql $DATABASE_URL -f src/db/migrations/002_create_attendances.sql
psql $DATABASE_URL -f src/db/migrations/003_create_sparks.sql
psql $DATABASE_URL -f src/db/migrations/004_create_metadata_cache.sql
```

---

## Running the Dev Server

```bash
pnpm install
pnpm dev
# Fastify starts on PORT from .env (default 3000)
# pino-pretty formats logs in development
```

---

## Running Tests

```bash
pnpm test              # vitest unit + integration
pnpm test:coverage     # with @vitest/coverage-v8
```

---

## One-Time Infrastructure Setup

These scripts run once per environment. They create permanent on-chain infrastructure that the application depends on.

```bash
# Create Bubblegum V2 Merkle trees for POAP and Spark cNFTs
pnpm tsx scripts/setup/create-trees.ts

# Register Helius webhooks for all five program IDs
pnpm tsx scripts/setup/register-webhooks.ts

# After mainnet deploy: move upgrade authority to Squads multisig
pnpm tsx scripts/admin/update-program-authority.ts
```

---

## Project Structure

```
src/
├── config/         env validation, Solana RPC, Anchor provider, Pino logger
├── programs/       Anchor IDLs, typed clients, account type definitions
├── services/       IPFS, cNFT, DAS, Transaction, Reputation, Notification
├── routes/         Fastify route plugins — one folder per domain
├── webhooks/       Helius webhook entry + per-program event handlers
├── jobs/           BullMQ queue definitions + worker implementations
├── db/             pg-pool client, SQL migrations, typed repositories
├── middleware/     Wallet signature auth, Seeker attestation check
└── utils/          PDA derivation, Result<T,E> type, base58 helpers
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20 LTS |
| Framework | Fastify v4 + fastify-plugin |
| Language | TypeScript 5 (strict mode, no `any`) |
| Blockchain SDK | @coral-xyz/anchor 0.32.1 + @solana/web3.js |
| cNFT | @metaplex-foundation/mpl-bubblegum v4 (Bubblegum V2) |
| RPC + Webhooks | Helius |
| IPFS | helia + @helia/unixfs |
| Pinning | pinata-web3 |
| Permanent Storage | Arweave via NFT.Storage |
| Database | PostgreSQL 16 via pg + pg-pool (no ORM) |
| Cache + Queues | Redis via ioredis + BullMQ |
| Push | firebase-admin (FCM) |
| Validation | zod |
| Logging | pino + pino-pretty |
| Testing | vitest + @vitest/coverage-v8 |

```

---

### Notes

- BLE discovery only works when the user explicitly enables it inside the app.
- NFC check-ins require physical NFC tags to test the full flow.
- The project was developed during a hackathon and some components may still be experimental.
- The events injected in the community page has been done through backend POST request and not via Admin Panel
- In the final version launch on dApp store will have the entire Admin control as well