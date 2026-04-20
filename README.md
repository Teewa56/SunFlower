# 🛡️ SuiShield
### On-Chain Smart Contract Security Intelligence for the Sui Ecosystem

> **"Don't ape blind. Know before you go."**

[![Built on Sui](https://img.shields.io/badge/Built%20on-Sui-4DA2FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMTIgMkM2LjQ3NyAyIDIgNi40NzcgMiAxMnM0LjQ3NyAxMCAxMCAxMCAxMC00LjQ3NyAxMC0xMFMxNy41MjMgMiAxMiAyeiIgZmlsbD0iIzRkYTJmZiIvPjwvc3ZnPg==)](https://sui.io)
[![Powered by Walrus](https://img.shields.io/badge/Storage-Walrus-00C9A7?style=for-the-badge)](https://walrus.xyz)
[![Security by Ottersec](https://img.shields.io/badge/Security-Ottersec-FF6B35?style=for-the-badge)](https://osec.io)
[![OpenZeppelin](https://img.shields.io/badge/Standards-OpenZeppelin-4E5EE4?style=for-the-badge)](https://openzeppelin.com)
[![Sui Overflow 2026](https://img.shields.io/badge/Hackathon-Sui%20Overflow%202026-blueviolet?style=for-the-badge)](https://overflow.sui.io)

---

## 📋 Table of Contents

1. [The Problem](#-the-problem)
2. [The Solution](#-the-solution)
3. [Live Demo](#-live-demo)
4. [Key Features](#-key-features)
5. [How It Works](#-how-it-works)
6. [Architecture & Design](#-architecture--design)
7. [Tech Stack](#-tech-stack)
8. [Smart Contract Design](#-smart-contract-design)
9. [Walrus Integration](#-walrus-integration)
10. [Security Model](#-security-model)
11. [User Flows](#-user-flows)
12. [Dashboard & Analytics](#-dashboard--analytics)
13. [Sponsor Alignment](#-sponsor-alignment)
14. [Roadmap & Post-Hackathon Plan](#-roadmap--post-hackathon-plan)
15. [Team](#-team)
16. [Getting Started](#-getting-started)
17. [Contributing](#-contributing)

---

## 🚨 The Problem

### Billions Lost. Zero Visibility.

Every week, users pour money into Sui DeFi protocols and smart contracts with **zero reliable way to verify their security.** The status quo is broken:

```
┌─────────────────────────────────────────────────────────────────┐
│                    THE CURRENT REALITY                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   User wants to invest in Protocol X                           │
│              │                                                  │
│              ▼                                                  │
│   Checks Twitter → "Audited!" (no proof)                       │
│              │                                                  │
│              ▼                                                  │
│   Searches for audit → PDF link in a Medium post               │
│              │                                                  │
│              ▼                                                  │
│   Link is dead / PDF is unverified / audit is 2 years old      │
│              │                                                  │
│              ▼                                                  │
│   User either: (a) gives up, or (b) apes in blindly 💸        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**The numbers paint a grim picture:**

| Year | Smart Contract Exploits | Funds Lost |
|------|------------------------|------------|
| 2022 | 167 major incidents | $3.1B |
| 2023 | 220+ incidents | $1.7B |
| 2024 | Smart contract logic exploits = 40% of all stolen crypto | $2.2B+ |
| 2025 | Moonwell oracle misconfiguration alone = $1.78M in one incident | — |

> **The core issue isn't that audits don't happen — it's that there's no trusted, verifiable, living record of them.**

### Three Broken Realities

**🔴 For Users:**
- No single source of truth to check a contract's security status
- Audit reports are scattered across private emails, PDFs, Google Drives, and Twitter threads
- No way to know if an audit is current or if new vulnerabilities were found after it
- High-TVL unaudited protocols look identical to audited ones on the surface

**🔴 For Developers:**
- Audit reports have no permanent, verifiable home on-chain
- "Audited" claims are cheap, unfakeable proof is not
- No mechanism to communicate re-audit status or patch history to users
- Good actors are indistinguishable from bad actors

**🔴 For the Ecosystem:**
- No aggregate view of audit coverage across Sui DeFi
- No early warning system for vulnerability patterns
- Auditors have no standardized way to build a verifiable public track record
- Institutional capital stays away because trust infrastructure is missing

---

## ✅ The Solution

### SuiShield: Security Intelligence, Not Just a Registry

SuiShield is a **live security analytics and intelligence platform** for the Sui ecosystem. It turns fragmented, unverifiable security data into a transparent, on-chain intelligence layer that anyone — users, developers, auditors, and institutions — can rely on.

```
┌─────────────────────────────────────────────────────────────────┐
│                     THE SUISHIELD WAY                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Developer submits audit report (PDF)                         │
│              │                                                  │
│              ▼                                                  │
│   Report stored permanently on Walrus (decentralized)          │
│              │                                                  │
│              ▼                                                  │
│   Auditor signs on-chain attestation → minted as Sui object    │
│              │                                                  │
│              ▼                                                  │
│   SuiShield indexes contract + audit + risk score              │
│              │                                                  │
│              ▼                                                  │
│   Any user searches contract → instant security snapshot ✅    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**SuiShield is three things in one:**

| Layer | What It Does |
|-------|-------------|
| 🗄️ **Immutable Audit Registry** | Permanent, on-chain home for audit attestations linked to contract addresses |
| 📊 **Live Security Dashboard** | Real-time analytics: audit coverage, unaudited TVL, risk distribution |
| 🚨 **Ecosystem Intelligence** | Flags high-risk contracts, tracks vulnerability patterns, alerts on changes |

---

## 🎮 Live Demo

> 🔗 **[suishield.walrus.site](https://suishield.walrus.site)** *(hosted entirely on Walrus Sites)*

**Try these flows in the demo:**

1. **Search a contract address** → see its full audit history, risk score, and auditor profile
2. **Explore the ecosystem dashboard** → see what % of Sui TVL is audited in real-time
3. **Submit an audit** (as a developer) → upload a PDF, get a Walrus blob ID + Sui attestation
4. **View auditor leaderboards** → Ottersec, MoveBit, and others ranked by audits completed and track record

---

## ✨ Key Features

### 🔍 Contract Security Search
Paste any Sui contract address and get an instant, comprehensive security report:
- Audit status badge (Audited ✅ / Unaudited ⚠️ / Flagged 🚨)
- Full audit history with dates, auditing firm, and severity breakdown
- Walrus-stored PDF report (verifiable, permanent, decentralized)
- Risk score (0–100) based on audit recency, findings severity, and TVL exposure

### 📊 Ecosystem Security Dashboard
A living view of the entire Sui ecosystem's security posture:
- % of total Sui TVL covered by audits
- Heatmap of unaudited contracts holding significant funds
- Trending vulnerability patterns across recently deployed contracts
- Auditor activity feed and leaderboard

### 🏅 Verified Auditor Profiles
Auditing firms (Ottersec, OpenZeppelin, MoveBit, etc.) claim verified profiles:
- On-chain identity tied to their signing address
- Public track record of every attestation they've issued
- Reputation score based on re-audit rates and finding severity accuracy

### 🔔 Security Alerts & Monitoring
- Subscribe to alerts for any contract (email or on-chain notification)
- Get notified when a new audit is submitted or when a contract is flagged
- Pattern detection: alert when a deployed contract shares code patterns with known-vulnerable contracts

### 🔐 Selective Disclosure (Privacy-First)
Not everything has to be public. Developers choose what to reveal:
- **Full public**: Report + findings visible to everyone
- **Attestation only**: "Audited by X on Y date" is public; report is encrypted on Walrus via Seal
- **Gated access**: Report accessible only to specific wallet addresses (investors, partners)

---

## ⚙️ How It Works

### End-to-End Flow

```
                         SUISHIELD SYSTEM FLOW
═══════════════════════════════════════════════════════════════════

  DEVELOPER SIDE                          USER SIDE
  ─────────────                          ──────────

  1. Developer deploys                   5. User searches
     Move contract                          contract address
         │                                      │
         ▼                                      ▼
  2. Requests audit                      6. SuiShield fetches
     from auditor                           attestation from Sui
         │                                      │
         ▼                                      ▼
  3. Auditor uploads                     7. Retrieves PDF blob
     PDF to Walrus                          from Walrus
         │                                      │
     [Walrus returns blob_id]                   ▼
         │                             8. Displays full security
         ▼                                snapshot + risk score
  4. Auditor signs &
     submits on-chain
     AuditAttestation
     (Sui object)
         │
     [Sui object minted,
      linked to contract
      address + blob_id]

═══════════════════════════════════════════════════════════════════
```

### The AuditAttestation Object

At the heart of SuiShield is the `AuditAttestation` — a Sui Move object that anchors all security data:

```
┌──────────────────────────────────────────────────┐
│              AuditAttestation Object              │
├──────────────────────────────────────────────────┤
│  contract_address : address                      │
│  auditor_address  : address  (verified auditor)  │
│  audit_firm_name  : String                       │
│  audit_date       : u64     (unix timestamp)     │
│  walrus_blob_id   : String  (PDF on Walrus)      │
│  severity_critical: u8                           │
│  severity_high    : u8                           │
│  severity_medium  : u8                           │
│  severity_low     : u8                           │
│  all_resolved     : bool                         │
│  disclosure_mode  : u8  (0=public,1=gated,2=prv) │
│  risk_score       : u8  (0–100, computed)        │
│  version          : u64 (increments on re-audit) │
└──────────────────────────────────────────────────┘
```

Each attestation is signed by the auditor's verified wallet and immutably linked to both the contract address on Sui and the full report stored on Walrus. It cannot be faked, deleted, or modified — only superseded by a newer version.

---

## 🏗️ Architecture & Design

### System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SUISHIELD ARCHITECTURE                        │
└─────────────────────────────────────────────────────────────────────┘

  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐
  │   Frontend   │    │  Indexer /   │    │      Sui Blockchain       │
  │  (Walrus     │◄──►│  API Layer   │◄──►│                          │
  │   Sites)     │    │  (TypeScript)│    │  ┌────────────────────┐  │
  └──────────────┘    └──────────────┘    │  │  SuiShield Move    │  │
         │                   │            │  │  Smart Contracts   │  │
         │                   │            │  │                    │  │
         ▼                   ▼            │  │  - AuditRegistry   │  │
  ┌──────────────┐    ┌──────────────┐   │  │  - Attestation     │  │
  │   Walrus     │    │   Sui RPC /  │   │  │  - AuditorProfile  │  │
  │   Storage    │    │   GraphQL    │   │  │  - RiskOracle      │  │
  │              │    │              │   │  └────────────────────┘  │
  │  - Audit PDFs│    │  - Events    │   └──────────────────────────┘
  │  - Reports   │    │  - Objects   │
  │  - Metadata  │    │  - History   │
  └──────────────┘    └──────────────┘
         ▲                   ▲
         │                   │
  ┌──────────────────────────────────────┐
  │           External Inputs            │
  │                                      │
  │  Developers    Auditors    Monitors  │
  │  (submit)      (attest)    (alerts)  │
  └──────────────────────────────────────┘
```

### Component Breakdown

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React + TypeScript | Search UI, dashboard, auditor profiles |
| **Hosting** | Walrus Sites | Fully decentralized frontend hosting |
| **Smart Contracts** | Sui Move | AuditAttestation, AuditRegistry, AuditorProfile |
| **Storage** | Walrus | Audit PDFs, full reports, encrypted blobs |
| **Access Control** | Walrus Seal | Gated report access per wallet address |
| **Indexer** | TypeScript + Sui SDK | Indexes attestation events, builds analytics |
| **RPC** | Sui GraphQL | Real-time contract and object queries |
| **Risk Engine** | TypeScript | Computes risk scores from on-chain data |

### Frontend Design

The SuiShield UI is built around three core screens:

```
┌──────────────────────────────────────────────────────────┐
│  SCREEN 1: SEARCH / CONTRACT PROFILE                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  🔍 [  Enter contract address...          ] [Search]    │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  0x1a2b...3c4d                          ✅ AUDITED │  │
│  │  Scallop Lending Protocol v2                       │  │
│  │  Risk Score: 12 / 100  ████░░░░░░  LOW RISK       │  │
│  ├────────────────────────────────────────────────────┤  │
│  │  AUDIT HISTORY                                     │  │
│  │  ──────────────────────────────────────────────── │  │
│  │  Mar 2026  Ottersec        🟢 0C 0H 2M 4L ✅ FULL │  │
│  │  Sep 2025  MoveBit         🟡 0C 1H 3M 6L ✅ FULL │  │
│  │  Feb 2025  Ottersec        🟠 1C 2H 4M 8L ✅ FULL │  │
│  ├────────────────────────────────────────────────────┤  │
│  │  📄 View Latest Report (Walrus)   🔗 Sui Explorer │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  SCREEN 2: ECOSYSTEM DASHBOARD                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Sui DeFi Security Overview          Live • Apr 2026    │
│                                                          │
│  Total TVL Tracked    Audited TVL     Unaudited TVL      │
│  $2.4B               $1.87B (78%)    $530M (22%)        │
│                                                          │
│  ┌─────────────────┐  ┌─────────────────────────────┐   │
│  │  Risk Heatmap   │  │  Top Unaudited Protocols    │   │
│  │                 │  │  by TVL                     │   │
│  │  [visual map    │  │  1. Protocol X  $42M  ⚠️   │   │
│  │   of protocols  │  │  2. Protocol Y  $28M  ⚠️   │   │
│  │   by risk]      │  │  3. Protocol Z  $15M  🚨   │   │
│  └─────────────────┘  └─────────────────────────────┘   │
│                                                          │
│  Audit Activity (30 days)   Auditor Leaderboard         │
│  ▂▄▇█▆▄▅▇▆▅▄▇▃▅▆          1. Ottersec    47 audits    │
│                             2. MoveBit     31 audits    │
│                             3. OpenZeppelin 18 audits   │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  SCREEN 3: SUBMIT AUDIT (Developer / Auditor)            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Contract Address  [0x.....................]             │
│  Audit Firm        [Ottersec          ▼  ]              │
│  Report PDF        [Upload file...       ]              │
│  Findings          C: [0] H: [1] M: [3] L: [5]         │
│  All Resolved?     ○ Yes  ○ No                          │
│  Disclosure        ○ Public  ○ Attestation Only          │
│                    ○ Gated (specify wallets)             │
│                                                          │
│             [ Submit & Mint Attestation ]               │
│                                                          │
│  ✓ PDF → Walrus  ✓ Blob ID → Sui Object  ✓ Indexed     │
└──────────────────────────────────────────────────────────┘
```

---

## 🔧 Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Smart Contracts | **Sui Move** | Native, object-centric, unfakeable attestations |
| Decentralized Storage | **Walrus** | Permanent, cheap, programmable blob storage for PDFs |
| Access Control | **Walrus Seal** | Encrypted, wallet-gated report access |
| Frontend Hosting | **Walrus Sites** | 100% decentralized — no centralized servers |
| Frontend Framework | **React + TypeScript** | Type-safe, component-based UI |
| Blockchain SDK | **@mysten/sui** | Sui TypeScript SDK for RPC, transactions |
| Indexing | **Custom TypeScript Indexer** | Indexes AuditAttestation events into queryable store |
| Wallet | **Sui Wallet / zkLogin** | Auth for developers and auditors |
| Risk Engine | **TypeScript** | Computes composite risk scores from on-chain data |
| Styling | **Tailwind CSS** | Rapid, consistent, responsive UI |

---

## 📝 Smart Contract Design

### Module Structure

```
suishield/
├── sources/
│   ├── audit_registry.move      # Core registry, stores all attestations
│   ├── audit_attestation.move   # AuditAttestation object definition
│   ├── auditor_profile.move     # Verified auditor identity & reputation
│   ├── risk_oracle.move         # Risk score computation logic
│   └── access_control.move      # Disclosure modes, Seal integration
├── tests/
│   ├── attestation_tests.move
│   └── registry_tests.move
└── Move.toml
```

### Core Move Objects

**AuditRegistry (Shared Object)**
```move
public struct AuditRegistry has key {
    id: UID,
    // contract_address -> vector of attestation IDs
    attestations: Table<address, vector<ID>>,
    total_audits: u64,
    auditor_count: u64,
}
```

**AuditAttestation**
```move
public struct AuditAttestation has key, store {
    id: UID,
    contract_address: address,
    auditor_address: address,
    audit_firm: String,
    audit_date: u64,
    walrus_blob_id: String,
    critical: u8,
    high: u8,
    medium: u8,
    low: u8,
    all_resolved: bool,
    disclosure_mode: u8,
    risk_score: u8,
    version: u64,
}
```

**AuditorProfile (Soulbound to Auditor)**
```move
public struct AuditorProfile has key {
    id: UID,
    firm_name: String,
    website: String,
    verified: bool,
    total_audits: u64,
    reputation_score: u64,
}
```

### Key Functions

| Function | Description |
|----------|-------------|
| `submit_attestation(registry, contract, blob_id, findings...)` | Auditor submits a new audit attestation |
| `update_attestation(attestation, blob_id, findings...)` | Submit re-audit for same contract |
| `register_auditor(name, website)` | Auditor claims a verified profile |
| `get_attestations(registry, contract)` | Fetch all attestations for a contract |
| `compute_risk_score(attestation)` | On-chain risk score calculation |
| `set_disclosure_mode(attestation, mode)` | Update visibility of audit report |

---

## 🐋 Walrus Integration

Walrus is the backbone of SuiShield's storage layer. Here's exactly how it's used:

### What Gets Stored on Walrus

| Data Type | Storage Mode | Access |
|-----------|-------------|--------|
| Audit PDF reports | Blob storage | Public or Seal-encrypted |
| Supplementary findings JSON | Blob storage | Public or Seal-encrypted |
| Auditor profile metadata | Blob storage | Public |
| SuiShield frontend | Walrus Sites | Public |

### Upload Flow

```
Developer / Auditor
       │
       │ 1. Upload PDF via SuiShield UI
       ▼
SuiShield Frontend
       │
       │ 2. POST blob to Walrus publisher endpoint
       ▼
Walrus Network
       │
       │ 3. Returns blob_id (permanent content address)
       ▼
SuiShield
       │
       │ 4. Includes blob_id in AuditAttestation object
       ▼
Sui Blockchain
       │
       │ 5. AuditAttestation minted with walrus_blob_id field
       ▼
Forever on-chain ✅
```

### Seal Integration (Gated Reports)

For private or gated audit reports, SuiShield uses Walrus Seal:

- The report PDF is encrypted before upload
- A Seal policy is created: "Only wallets in this allowlist can decrypt"
- The allowlist is managed via a Sui Move object (developer can add/remove addresses)
- Investors or partners request access → get added to allowlist → Seal allows decryption

This means **private reports get all the permanence and verifiability of Walrus, with zero leakage to unauthorized wallets.**

---

## 🔐 Security Model

SuiShield is designed to be attack-resistant by default.

### Trust Guarantees

| Claim | How It's Enforced |
|-------|------------------|
| "This audit was done by Ottersec" | Signed by Ottersec's verified on-chain address |
| "This report has not been altered" | Walrus blob_id is a content hash — blob is immutable |
| "This attestation is for this contract" | contract_address is a field in the Sui object |
| "This audit happened on this date" | Sui object's creation timestamp is tamper-proof |
| "All critical findings were resolved" | On-chain field, set by the auditor, not the developer |

### What SuiShield Does NOT Do

- ❌ SuiShield does not itself perform security audits
- ❌ SuiShield does not guarantee a contract is safe (it signals trust, not certainty)
- ❌ SuiShield does not force disclosure of private findings
- ❌ SuiShield does not store user data or wallet activity

### Preventing Abuse

| Attack Vector | Mitigation |
|--------------|-----------|
| Developer fakes an audit badge | Attestation requires auditor's signature — auditor must sign the tx |
| Auditor submits fraudulent attestation | Auditor reputation is public and permanently on-chain |
| Outdated audit looks current | Attestation date is immutable; UI flags audits older than 12 months |
| Attacker deploys a copy of audited code | SuiShield tracks contract addresses, not code — copies show no attestation |
| Private report leaked via blob_id | Seal encryption ensures only authorized wallets can decrypt |

---

## 🧭 User Flows

### Flow 1: User Researching a Protocol

```
User sees new DeFi protocol on Sui
          │
          ▼
Copies contract address from Sui Explorer
          │
          ▼
Pastes into SuiShield search bar
          │
     ┌────┴────┐
     │         │
  Audited    Unaudited
     │         │
     ▼         ▼
Full audit   ⚠️ Warning:
history +    "No audits found.
risk score   $3.2M in TVL.
displayed    Proceed with
             caution."
```

### Flow 2: Developer Submitting an Audit

```
Developer receives audit PDF from Ottersec
          │
          ▼
Goes to SuiShield → "Submit Audit"
          │
          ▼
Connects Sui wallet, enters contract address
          │
          ▼
Uploads PDF → SuiShield uploads to Walrus
          │
          ▼
Walrus returns blob_id
          │
          ▼
Developer confirms tx → AuditAttestation minted
          │
          ▼
Contract now shows ✅ Audited badge on SuiShield
```

### Flow 3: Auditor Building Reputation

```
Ottersec completes 5 audits on SuiShield
          │
          ▼
Each attestation signed with Ottersec's wallet
          │
          ▼
AuditorProfile object accumulates:
- total_audits: 5
- severity_accuracy tracked over time
- re-audit rates recorded
          │
          ▼
Ottersec profile page shows full public
track record — verifiable by anyone
```

---

## 📊 Dashboard & Analytics

The SuiShield ecosystem dashboard provides intelligence that no other tool on Sui currently offers:

### Metrics Tracked

| Metric | Description | Update Frequency |
|--------|-------------|-----------------|
| **Ecosystem Audit Coverage** | % of total Sui DeFi TVL covered by recent audits | Every 5 min |
| **Unaudited TVL Exposure** | Dollar value in unaudited contracts, ranked | Every 5 min |
| **Risk Score Distribution** | How many protocols fall in each risk band | Hourly |
| **Auditor Activity** | New attestations submitted in last 30/90 days | Real-time |
| **Vulnerability Trends** | Most common finding types across recent audits | Daily |
| **Time-Since-Audit** | Distribution of audit ages across the ecosystem | Hourly |
| **Re-audit Rate** | % of protocols that get re-audited after changes | Weekly |

### Risk Score Methodology

SuiShield's risk score (0–100, lower = safer) is computed from five factors:

```
Risk Score = (
  audit_age_factor × 0.25 +
  critical_findings × 0.30 +
  unresolved_findings × 0.20 +
  auditor_reputation_inverse × 0.15 +
  tvl_exposure_factor × 0.10
) × 100
```

| Risk Band | Score Range | Badge |
|-----------|-------------|-------|
| Low Risk | 0–25 | 🟢 |
| Medium Risk | 26–50 | 🟡 |
| High Risk | 51–75 | 🟠 |
| Critical Risk | 76–100 | 🔴 |
| Unaudited | N/A | ⚠️ |

---

## 🤝 Sponsor Alignment

SuiShield was built with the Sui Overflow 2026 sponsors in mind:

### 🐋 Walrus (Headline Partner)
SuiShield is a **flagship Walrus use case**. Audit PDFs live on Walrus permanently. The entire frontend is hosted on Walrus Sites. Private reports use Walrus Seal. Without Walrus, SuiShield cannot exist — the storage layer is not a feature, it's the foundation.

### 🔐 OpenZeppelin (Prize Sponsor)
OpenZeppelin is the gold standard for smart contract security. SuiShield is the infrastructure that makes OpenZeppelin-style security visible and verifiable on Sui. An OpenZeppelin attestation on SuiShield would instantly signal institutional-grade trust. We're building the trust layer that makes their audits discoverable.

### 🦦 Ottersec (Prize Sponsor)
Ottersec is one of the most respected auditing firms in the Sui/Solana ecosystem. SuiShield is literally built to amplify their work — every Ottersec audit gets a permanent, on-chain, user-facing badge. SuiShield gives Ottersec a verifiable public track record that no one can dispute or fake.

### 🐚 Scallop (Community Award Sponsor)
Scallop itself started at a Sui hackathon and is now one of the top DeFi protocols on Sui. SuiShield would make Scallop's own audit history permanently verifiable — Scallop has direct incentive to be on SuiShield. Their community of DeFi users are exactly the people who would use SuiShield every day.

---

## 🗺️ Roadmap & Post-Hackathon Plan

### Phase 1 — Hackathon MVP (Apr 16 – May 6, 2026)
- [x] AuditAttestation Move contract (deploy on Sui Testnet → Mainnet)
- [x] Walrus upload integration (PDF → blob_id → on-chain)
- [x] Search UI with contract profile page
- [x] Ecosystem dashboard (basic metrics)
- [x] Auditor profile pages
- [x] Walrus Sites deployment
- [x] Demo with real Sui protocols

### Phase 2 — Post-Hackathon (June – August 2026)
- [ ] **Seal integration** — encrypted gated reports for private audits
- [ ] **Alerting system** — email + on-chain notifications for contract watchers
- [ ] **Pattern detection engine** — flag contracts that share code with known-vulnerable patterns
- [ ] **Auditor onboarding** — formal verification and whitelisting process for audit firms
- [ ] **API & SDK** — public API so wallets, explorers, and DeFi frontends can embed SuiShield badges

### Phase 3 — Ecosystem Integration (Q3–Q4 2026)
- [ ] **Wallet integration** — SuiShield risk badges shown in Sui Wallet and other wallets natively
- [ ] **Explorer integration** — Security badge on Sui Explorer contract pages
- [ ] **DeFi protocol integration** — Protocols embed "Audited on SuiShield" badge on their own sites
- [ ] **Bug bounty layer** — Allow protocols to post bounties alongside their audit records
- [ ] **Cross-chain expansion** — Support Aptos Move contracts (same language, new ecosystem)

### Phase 4 — Sustainability (2027)
- [ ] **Premium auditor listings** — Verified auditors pay in SUI to maintain premium profiles
- [ ] **Enterprise API** — Institutional access tier for hedge funds, VCs, and market makers doing due diligence
- [ ] **Insurance integration** — Partner with on-chain insurance protocols to offer lower premiums for high-SuiShield-score contracts
- [ ] **SuiShield DAO** — Governance token for community oversight of auditor verification

### Business Model

| Revenue Stream | Description |
|---------------|-------------|
| Premium Auditor Profiles | Verified auditors pay subscription for enhanced features |
| Enterprise API | Institutional-grade API access for funds, exchanges |
| Sponsored Alerts | Protocols pay to send security updates to their subscriber base |
| Insurance Partnerships | Revenue share with on-chain insurance providers |

---

## 👥 Team

| Name | Role | Skills |
|------|------|--------|
| [Your Name] | Full Stack + Smart Contracts | Sui Move, TypeScript, React |
| [Teammate] | Frontend + Design | UI/UX, Tailwind, Walrus Sites |
| [Teammate] | Backend + Indexer | Node.js, Sui SDK, Data Engineering |

---

## 🚀 Getting Started

### Prerequisites

```bash
# Install Sui CLI
cargo install --locked --git https://github.com/MystenLabs/sui.git --branch devnet sui

# Install Walrus CLI
# Follow: https://docs.walrus.site/usage/setup.html

# Install Node.js dependencies
npm install
```

### Clone & Setup

```bash
git clone https://github.com/yourteam/suishield
cd suishield

# Install frontend deps
cd frontend && npm install

# Build Move contracts
cd ../contracts && sui move build
```

### Deploy Contracts (Testnet)

```bash
# Deploy to Sui Testnet
sui client publish --gas-budget 100000000

# Note the package ID and registry object ID from output
# Add to frontend/.env:
echo "VITE_PACKAGE_ID=0x..." >> frontend/.env
echo "VITE_REGISTRY_ID=0x..." >> frontend/.env
```

### Run Frontend Locally

```bash
cd frontend
npm run dev
# Opens at http://localhost:5173
```

### Deploy to Walrus Sites

```bash
# Build frontend
npm run build

# Deploy to Walrus Sites
walrus site-builder deploy ./dist --config walrus-config.yaml
# Returns your .walrus.site URL
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_PACKAGE_ID` | Deployed SuiShield Move package ID |
| `VITE_REGISTRY_ID` | AuditRegistry shared object ID |
| `VITE_SUI_NETWORK` | `testnet` or `mainnet` |
| `VITE_WALRUS_PUBLISHER` | Walrus publisher endpoint URL |
| `VITE_WALRUS_AGGREGATOR` | Walrus aggregator endpoint URL |

---

## 🧪 Testing

### Running Move Tests

```bash
cd contracts
sui move test

# Expected output:
# Running Move unit tests
# [ PASS ] suishield::attestation_tests::test_submit_attestation
# [ PASS ] suishield::attestation_tests::test_duplicate_attestation
# [ PASS ] suishield::attestation_tests::test_auditor_profile_creation
# [ PASS ] suishield::registry_tests::test_registry_lookup
# [ PASS ] suishield::registry_tests::test_risk_score_computation
# Test result: OK. 5 passed; 0 failed; 0 filtered out
```

### Running Frontend Tests

```bash
cd frontend
npm run test

# Covers:
# - Contract search integration
# - Walrus upload/retrieval flow
# - Risk score rendering
# - Disclosure mode toggling
```

### End-to-End Test Scenarios

| Scenario | Expected Result |
|----------|----------------|
| Search audited contract | Full audit history + green badge |
| Search unaudited contract | Warning banner + no badge |
| Submit audit as verified auditor | Attestation minted, PDF on Walrus |
| Submit audit as unverified address | Transaction rejected |
| Access gated report without permission | Seal decryption fails gracefully |
| Access gated report with permission | PDF loads from Walrus |
| Dashboard loads | Live TVL and audit metrics render |

---

## 🌍 Why This Matters for Africa & Emerging Markets

Nigeria, Ghana, Kenya, and across Sub-Saharan Africa, crypto adoption is accelerating faster than anywhere else in the world. Sui's low fees and fast finality make it an attractive network for this wave of new users. But these users — many of whom are first-time DeFi participants — are also the most vulnerable to rug pulls, exploits, and unaudited protocols.

SuiShield is especially critical for this demographic:

- **Language-agnostic trust signals** — a green badge and a risk score communicate safety without requiring users to read a technical audit report
- **Mobile-first design** — SuiShield's frontend is responsive and optimized for lower-powered devices common in emerging markets
- **Low friction** — No sign-up, no wallet required to search. Just paste an address and get an answer
- **Local auditor ecosystem** — As African Web3 security firms emerge, SuiShield gives them a platform to build verifiable track records and compete globally

The vision is that SuiShield becomes as automatic as checking a seller's rating on an e-commerce platform — something every Sui user does before interacting with a new protocol, regardless of their technical background.

---

## 🔬 Research & Prior Art

SuiShield builds on and improves existing approaches to smart contract security transparency:

| Project | What It Does | SuiShield Difference |
|---------|-------------|---------------------|
| **DeFiSafety** | Scores EVM protocols on process quality | SuiShield is on-chain, not a centralized scorecard |
| **CertiK Skynet** | Real-time monitoring for EVM chains | SuiShield is Sui-native with Walrus-stored reports |
| **Audit Wizard** | AI-powered EVM audit tool | SuiShield is about verified attestation, not AI scanning |
| **Immunefi** | Bug bounty platform | Complementary — SuiShield shows audit history, Immunefi handles bounties |
| **Code4rena** | Competitive audit platform | SuiShield stores the output of any audit, including Code4rena results |

**The key gap SuiShield fills:** all existing tools are either EVM-only, centralized, or focused on the audit process itself. SuiShield is the only Sui-native, decentralized, storage-backed security intelligence layer.

---

## 📡 API Reference (v0.1)

SuiShield exposes a public REST API for ecosystem integrations:

### Get Contract Security Profile

```http
GET /api/v1/contract/{address}
```

**Response:**
```json
{
  "address": "0x1a2b3c4d...",
  "audit_status": "audited",
  "risk_score": 12,
  "risk_band": "low",
  "latest_audit": {
    "firm": "Ottersec",
    "date": 1743465600,
    "walrus_blob_id": "blobid_abc123",
    "findings": { "critical": 0, "high": 0, "medium": 2, "low": 4 },
    "all_resolved": true,
    "disclosure": "public"
  },
  "audit_count": 3,
  "auditor_address": "0xauditor..."
}
```

### Get Ecosystem Dashboard Stats

```http
GET /api/v1/ecosystem/stats
```

**Response:**
```json
{
  "total_tvl_tracked_usd": 2400000000,
  "audited_tvl_usd": 1872000000,
  "audited_tvl_pct": 78.0,
  "unaudited_tvl_usd": 528000000,
  "total_contracts_indexed": 847,
  "audited_contracts": 312,
  "active_auditors": 14,
  "audits_last_30_days": 23
}
```

### Get Auditor Profile

```http
GET /api/v1/auditor/{address}
```

**Response:**
```json
{
  "address": "0xottersec...",
  "firm_name": "Ottersec",
  "verified": true,
  "total_audits": 47,
  "reputation_score": 94,
  "audits": [...]
}
```

### Embed Badge (for Protocol Websites)

```html
<!-- Drop this into any protocol's website -->
<script src="https://suishield.walrus.site/badge.js"></script>
<div
  data-suishield-contract="0x1a2b3c4d..."
  data-suishield-theme="dark"
></div>
```

This renders an embeddable, live-updating security badge that protocols can add to their own websites, giving users instant confidence without leaving the protocol's UI.

---

## 🛠️ Developer Integration Guide

### For Wallet Developers

Integrate SuiShield risk scores directly into transaction confirmation screens:

```typescript
import { SuiShieldClient } from '@suishield/sdk';

const client = new SuiShieldClient({ network: 'mainnet' });

// Before showing a transaction to user
const profile = await client.getContractProfile(contractAddress);

if (profile.risk_score > 75) {
  showHighRiskWarning(profile);
} else if (profile.audit_status === 'unaudited') {
  showUnauditedWarning();
}
```

### For DeFi Protocol Developers

Add the SuiShield attestation submission to your deployment checklist:

```typescript
import { SuiShieldClient } from '@suishield/sdk';
import { WalrusClient } from '@mysten/walrus';

const walrus = new WalrusClient({ network: 'mainnet' });
const shield = new SuiShieldClient({ network: 'mainnet' });

// 1. Upload audit PDF to Walrus
const { blobId } = await walrus.store(auditPdfBuffer);

// 2. Submit attestation to SuiShield
const tx = await shield.submitAttestation({
  contractAddress: '0x...',
  blobId,
  findings: { critical: 0, high: 0, medium: 2, low: 4 },
  allResolved: true,
  disclosure: 'public',
});

await suiClient.signAndExecuteTransaction({ transaction: tx });
```

### For Block Explorers

Embed SuiShield data on contract pages via the REST API:

```javascript
// Fetch and display on contract page
const response = await fetch(
  `https://api.suishield.xyz/v1/contract/${contractAddress}`
);
const data = await response.json();

// Display risk badge inline
renderSecurityBadge({
  status: data.audit_status,
  score: data.risk_score,
  firm: data.latest_audit?.firm,
});
```

---

## 🧩 Frequently Asked Questions

**Q: Can a developer fake an audit badge?**
No. An attestation requires a signature from a registered, verified auditor address. The developer cannot sign on behalf of the auditor. If someone creates a fake auditor profile, their track record is empty and publicly visible — making it immediately suspicious.

**Q: What happens if Walrus goes down?**
Walrus is a decentralized storage network — there's no single point of failure. Even if a publisher or aggregator goes offline, the data is distributed across many nodes. The Walrus network is designed for 99.9%+ availability with erasure coding.

**Q: Does SuiShield replace the need for an audit?**
No. SuiShield is not an auditing tool. It is the infrastructure that makes audits discoverable, verifiable, and persistent. You still need to hire Ottersec or OpenZeppelin. SuiShield is where you register that you did.

**Q: How much does it cost to submit an attestation?**
The Sui transaction fee for minting an AuditAttestation object is a few cents. Walrus storage costs depend on file size and duration — a typical 50-page audit PDF costs less than $1 to store for a year on Walrus.

**Q: Can SuiShield remove a bad attestation?**
No — that's the point. Attestations are immutable. If an auditor makes a mistake, the record stays. This is what gives SuiShield its integrity. Auditors are accountable for what they sign.

**Q: What if a protocol gets re-audited after changes?**
The auditor submits a new attestation for the same contract address. SuiShield displays the full history, with the latest audit prominently shown. The risk score updates to reflect the most recent audit.

---

## 🤲 Contributing

SuiShield is built in public and welcomes contributions from the Sui community.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

### Areas We Need Help With

- 🔍 **Auditor Onboarding**: If you're an audit firm wanting to claim a profile, open an issue
- 🧠 **Risk Model**: Suggestions for improving the risk score methodology
- 🌐 **Protocol Data**: Help us index more Sui protocols into the dashboard
- 🐛 **Bug Reports**: Found something wrong? Please open an issue

---

## 📄 License

MIT License — see [LICENSE](./LICENSE) for details.

---

## 🙏 Acknowledgements

- **Mysten Labs** — for building Sui and Walrus
- **Ottersec** — for securing the Sui ecosystem
- **OpenZeppelin** — for setting the standard for smart contract security
- **Scallop** — for proving that hackathon projects can become real protocols
- **Sui Foundation** — for organizing Sui Overflow 2026

---

<div align="center">

**Built with ❤️ at Sui Overflow 2026**

*SuiShield — Because trust shouldn't be a leap of faith.*

[![Twitter](https://img.shields.io/badge/Twitter-@SuiShield-1DA1F2?style=flat-square)](https://twitter.com)
[![Telegram](https://img.shields.io/badge/Telegram-SuiShield-2CA5E0?style=flat-square)](https://t.me)
[![Discord](https://img.shields.io/badge/Discord-SuiShield-5865F2?style=flat-square)](https://discord.gg)

</div>

---

## 📚 Additional Resources

| Resource | Link |
|----------|------|
| Sui Developer Docs | https://docs.sui.io |
| Walrus Documentation | https://docs.walrus.site |
| Walrus Seal (Access Control) | https://docs.walrus.site/seal |
| Walrus Sites | https://docs.walrus.site/walrus-sites |
| Sui Move by Example | https://examples.sui.io |
| Ottersec | https://osec.io |
| OpenZeppelin | https://openzeppelin.com |
| Sui Overflow 2026 | https://overflow.sui.io |
| Sui Discord | https://discord.gg/sui |
| SuiShield Telegram | https://t.me/suishield |

---

## ⚖️ Disclaimer

SuiShield is a transparency and indexing layer. It does not constitute financial advice, security certification, or a guarantee of smart contract safety. Always do your own research before interacting with any DeFi protocol. A high SuiShield score reduces risk but does not eliminate it. No audit covers 100% of all possible attack vectors.
