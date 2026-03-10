# Gathr Backend

Solana-native event and community platform backend. Built with Node.js 20, Fastify v4, Anchor 0.32.1, and Kotlin for the Seeker mobile client.

---

## Architecture Overview

The Gathr backend is split across two distinct layers that must be understood separately before reading the diagrams below.

**On-Chain Layer (Rust + Anchor):** Five Anchor programs deployed on Solana. These own and control all state. They are not a server — they are permanent, immutable logic on a public blockchain. POAP issuance, Spark connections, Sphere Score, governance voting, and sponsor escrow all live here.

**Off-Chain Layer (Node.js + Fastify):** A conventional API server. Its job is to orchestrate — upload metadata to IPFS before transactions land on-chain, build and partially sign Anchor instructions, submit signed transactions, listen to on-chain events via Helius webhooks, and queue background jobs for cNFT minting and score updates.

Neither layer is complete without the other. The off-chain server cannot store state permanently. The on-chain programs cannot upload to IPFS or send push notifications. Every meaningful user action crosses both layers.

---

## Diagram 1 — System Overview

**What it shows:** All major components across four layers (Mobile, Backend, Blockchain, Storage) and every integration point between them.

**Key relationships to understand:**

The Kotlin app communicates with the backend exclusively over REST via Retrofit. It never calls Solana RPC directly for write operations — that goes through the backend's Transaction Service. The one exception is read operations via `sol4k`, where the app can query PDAs like the Sphere Score directly from the chain without a backend round-trip, since those are public accounts.

The IPFS Service sits at a critical junction: content must be uploaded to IPFS and pinned on Pinata *before* a CID is written on-chain. If the IPFS upload fails, the transaction is never built. This ordering is enforced in code — the transaction builder receives the CID as a required parameter and cannot proceed without it.

Helius serves two roles in the architecture. As an RPC endpoint, it handles all transaction submission and account reads. As a webhook provider, it notifies the backend when specific on-chain transactions confirm, triggering the cNFT minting and Sphere Score update jobs that follow every successful POAP or Spark instruction.

<img width="1060" height="518" alt="image" src="https://github.com/user-attachments/assets/ae1873d8-8b05-47f5-96ff-6675e00ddfd3" />


---

## Diagram 2 — Transaction Lifecycle

**What it shows:** The two-phase prepare/submit pattern for POAP issuance, end-to-end from the initial API call to the confirmed cNFT in the attendee's wallet.

**Why two phases exist:**

Solana transactions require every signer to co-sign the same serialized transaction bytes. The POAP issuance instruction requires two signatures: the event organizer (the backend's authority keypair) and the attendee (the Seeker's Seed Vault). There is no way to combine these in a single round-trip without one party holding the other's private key, which is architecturally unacceptable.

The solution is a two-phase pattern:

**Phase 1 — Prepare:** The app sends event ID and wallet address to `POST /api/poap/prepare`. The backend uploads POAP metadata to IPFS, receives a CID, builds the Anchor transaction with that CID in the event account's metadata URI field, signs it with the backend organizer keypair, and returns the base64-encoded partially-signed transaction alongside the metadata CID. The transaction exists but cannot be submitted — it is missing the attendee's signature.

**Phase 2 — Submit:** The app passes the partial transaction to the Seed Vault, which signs it inside the secure hardware enclave using the attendee's key. The key never leaves the hardware. The app sends the fully signed transaction to `POST /api/poap/submit`. The backend submits to Helius RPC with exponential retry. Once the transaction confirms on-chain, Helius fires a webhook. The backend receives it, parses the Anchor event log for the `PoapIssued` event, and enqueues two BullMQ jobs: one to mint the Bubblegum V2 soulbound cNFT to the attendee's wallet, and one to increment the Sphere Score PDA.

<img width="1129" height="583" alt="image" src="https://github.com/user-attachments/assets/1997ad54-5cbd-415e-b8fc-9e3331878275" />


**The retry strategy:** Transaction submission uses exponential backoff with jitter — 3 attempts, 500ms base delay, 2x multiplier. This handles the Solana network's occasional congestion without flooding the RPC with retries on a hard failure.

**Idempotency:** The cNFT mint worker checks the `attendances` table before minting. If an `asset_id` already exists for the event/wallet combination, the job is skipped. This prevents double-mints if a webhook is delivered more than once.

---

## Diagram 3 — On-Chain Program Architecture

**What it shows:** The five Anchor programs, their Program Derived Addresses, account data structures, and the CPI (Cross-Program Invocation) relationships between them.

**The five programs:**

| Program | Role | Key constraint |
|---|---|---|
| `gathr-poap` | POAP issuance and attendance tracking | Requires dual signature (organizer + attendee) |
| `gathr-spark` | NFC tap-to-connect records | PDA seed includes both wallets — one spark per pair per event |
| `gathr-reputation` | Sphere Score accumulation | Hub program. All other programs read or write here |
| `gathr-governance` | Community proposals and weighted voting | Vote weight = Sphere Score at snapshot time |
| `gathr-escrow` | Sponsor reward vaults | Claim requires both POAP proof and minimum Sphere Score |

**The dependency direction:**

The Reputation program is the architectural hub. POAP and Spark push score deltas into it via CPI after every confirmed instruction. Governance and Escrow read from it — they check the Sphere Score to determine vote weight and claim eligibility respectively.

This creates a clean one-way dependency: write-side programs (poap, spark) feed into the hub, read-side programs (governance, escrow) consume from it. No program depends on governance or escrow. This means the hub and its feeders can be deployed and tested independently of the consumption programs.

**PDA design:**

Every account is a PDA. No account requires the backend to track addresses — all addresses are deterministically derived from seeds.

```
EventAccount:      seeds = ["event", event_id]
AttendanceRecord:  seeds = ["attendance", event_pubkey, attendee_pubkey]
SparkRecord:       seeds = ["spark", event_pubkey, initiator_pubkey, receiver_pubkey]
ReputationAccount: seeds = ["reputation", wallet_pubkey]
Proposal:          seeds = ["proposal", proposal_id]
EscrowVault:       seeds = ["escrow", sponsor_pubkey, event_pubkey]
```
<img width="1074" height="655" alt="image" src="https://github.com/user-attachments/assets/ec73d998-0f71-457d-b9e8-40367b8a80b3" />

The Spark PDA seed design is intentional — including both wallet addresses ensures that any pair can only create one Spark per event, enforced at the program level with no application logic required. A second `create_spark` call for the same pair at the same event will fail because the PDA already exists and `init` will reject it.

**The Escrow claim verification:**

When a claimer calls `claim_reward`, the Escrow program performs two on-chain verifications before releasing tokens:

1. It reads the claimer's `ReputationAccount` PDA and checks `sphere_score >= condition_min_score`
2. It reads the `AttendanceRecord` PDA for the condition event and verifies the claimer attended

Both checks happen in a single instruction via CPI reads. If either fails, the instruction reverts with no tokens transferred. The sponsor's funds are held in a vault PDA controlled by the program — the sponsor cannot withdraw them except via `refund_expired` after the expiry timestamp.

---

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
