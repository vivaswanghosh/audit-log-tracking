# AuditChain — Immutable Audit Log on Stellar

An on-chain audit logging system built on Stellar Soroban. Log actions, track access patterns, flag anomalies, and query the entire audit trail with cryptographic guarantees of immutability.

**Contract Addresss -** https://stellar.expert/explorer/testnet/contract/CCQKTWJ3PMNNKCR2N5S4PV2KUXJOMS22637U5MH6C5OZCRL2BDNHHKY5

## Table of Contents

1. [Features](#features)
2. [UI Screenshots](#ui-screenshots)
3. [Project Structure](#project-structure)
4. [Tech Stack](#tech-stack)
5. [Getting Started](#getting-started)
6. [Contract Methods](#contract-methods)
7. [Contract Address (Testnet)](#contract-address-testnet)
8. [Deployment](#deployment)
9. [Data Model](#data-model)
10. [Error Codes](#error-codes)
11. [Development & Build](#development--build)
12. [License](#license)

## Features

- **Tamper-proof records**: Once written to the Stellar blockchain, no entry can be altered
- **Real-time flagging**: Mark suspicious entries instantly with audit reasons
- **Queryable state**: Read entry counts, flagged totals, and individual records via free simulations
- **Auth-gated writes**: Every write operation requires cryptographic signatures from actors/auditors
- **Severity levels 0–5**: Classify events from informational through critical
- **Stellar Soroban native**: Built in Rust on Soroban with 5-second finality and low fees

## UI Screenshots

### 1. Landing Page

Shows the marketing/overview page with project positioning, section navigation, and primary call-to-action to launch the console.

![AuditChain landing page](public/ss1.png)

### 2. Console - Log Action Flow

Shows the connected app interface for entering audit action data (entry ID, actor, action type, target, description, severity) and preparing signed write operations.

![AuditChain console log action view](public/ss2.png)

### 3. Console - Flag and Query Flow

Shows the flagging workflow and query controls used to mark suspicious entries, fetch entry lists, refresh counters, and inspect console output.

![AuditChain console flag and query view](public/ss3.png)

## Project Structure

```
my-stellar-app/
├── index.html              # Landing page (features, how-it-works, contract info)
├── app.html                # Security console application
├── src/
│   ├── App.jsx             # React security console component
│   ├── App.css             # Console UI styles
│   ├── main.jsx            # ReactDOM entry point
│   ├── index.css           # Global styles
│   └── assets/             # Images and static assets
├── lib/
│   └── stellar.js          # Stellar SDK integration + contract methods
├── contract/
│   └── contracts/hello-world/
│       └── src/
│           ├── lib.rs      # Soroban smart contract implementation
│           └── test.rs     # Contract tests
├── public/                 # Static public files
├── vite.config.js          # Vite configuration with multi-page build
└── package.json            # Dependencies

```

## Tech Stack

- **Frontend**: React 19 + Vite
- **Blockchain**: Stellar Soroban (Testnet)
- **Smart Contract**: Rust + soroban-sdk
- **Wallet**: Freighter (Stellar wallet)
- **SDK**: @stellar/stellar-sdk, @stellar/freighter-api

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- Freighter wallet extension (for wallet interactions)
- Rust toolchain (for contract development)

### Installation

```bash
npm install
```

### Development Server

```bash
npm run dev
```

- Landing page: http://localhost:5173/
- Security console: http://localhost:5173/app.html

### Build

```bash
npm run build
```

Generates optimized builds for both index.html and app.html in the `dist/` folder.

### Contract Development

```bash
cd contract/contracts/hello-world
cargo build --target wasm32-unknown-unknown --release
make
```

## Contract Methods

### Write Operations (Auth Required)

- **log_action** — Record a system action with actor, type, target, description, and severity
- **log_access** — Log resource access with type (read/write/delete)
- **flag_entry** — Mark an entry as suspicious with an audit reason

### Read Operations (Free Simulation)

- **get_entry** — Retrieve a specific audit entry by ID
- **list_entries** — Get all entry IDs in the log
- **get_entry_count** — Total number of entries
- **get_flagged_count** — Number of flagged entries

## Contract Address (Testnet)

```
CCQKTWJ3PMNNKCR2N5S4PV2KUXJOMS22637U5MH6C5OZCRL2BDNHHKY5
```

## Deployment

1. Landing page and console are deployed as static HTML/React pages via Vite
2. Smart contract is deployed to Stellar Testnet Soroban
3. Update `CONTRACT_ID` in [lib/stellar.js](lib/stellar.js) if redeploying the contract

## Data Model

### AuditEntry

```rust
pub struct AuditEntry {
    pub actor: Address,           // Signer of the action
    pub action_type: Symbol,      // e.g., "update", "read", "delete"
    pub target: String,           // e.g., "/api/users", "database_table"
    pub description: String,      // Human-readable reason
    pub severity: u32,            // 0–5 (0=info, 5=critical)
    pub is_flagged: bool,         // Marked as suspicious
    pub flag_reason: String,      // Reason for flagging
    pub logged_at: u64,           // Unix timestamp
}
```

## Error Codes

- `InvalidDescription` (1) — Empty description
- `InvalidTimestamp` (2) — Timestamp is zero
- `NotFound` (3) — Entry ID not found
- `AlreadyFlagged` (4) — Entry already flagged (can only flag once)
- `InvalidSeverity` (5) — Severity > 5

## Development & Build

- **Lint**: `npm run lint`
- **Dev mode (HMR)**: `npm run dev`
- **Production build**: `npm run build`
- **Preview**: `npm run preview`

## License

MIT
