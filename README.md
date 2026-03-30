# NOCTURNE

**The Private Capital Coordination Protocol**
> *"Private deals are the backbone of every economy. Now they happen on-chain."*

**Network:** Arbitrum Sepolia (primary) · Base Sepolia (Wave 3+)
**Token:** $NCT FHERC20 — shared across all 5 modules
**Stack:** Fhenix CoFHE · FHE.sol · Next.js 14 · wagmi · viem

---

## The Problem

Private capital markets — venture fundraising, angel investing, syndicate coordination — run on information asymmetry. This is not a preference. It is a structural requirement.

Transparent blockchains make on-chain capital formation impossible:

- A founder posting a valuation cap signals leverage or desperation to every counterparty
- An investor signaling a check size reveals fund strategy and capacity
- A syndicate LP list is public competitive intelligence
- Commit-reveal schemes expose data at reveal time
- ZK proofs can verify a number is within a range but cannot compute the sum of two hidden numbers

**Fully Homomorphic Encryption is the only cryptographic primitive that solves this.** `FHE.add(encA, encB)` produces the correct total of two encrypted values without decrypting either. No equivalent exists in ZK, MPC, or TEE architectures for this specific computation pattern.

---

## What NOCTURNE Is

NOCTURNE is a unified, privacy-by-design capital coordination protocol. One website (`nocturne.finance`), five interconnected modules, one shared `$NCT` FHERC20 token, one Privacy Center showing every encrypted state handle and its ACL in real time.

### Protocol Architecture

```
┌──────────────────────────────────────────────────────────┐
│                   NOCTURNE  WEBSITE                       │
│         nocturne.finance · Privacy Center · $NCT          │
├────────┬────────┬─────────┬──────────┬───────────────────┤
│ Wave 1 │ Wave 2 │ Wave 3  │  Wave 4  │     Wave 5        │
│        │        │         │          │                   │
│Nocturne│Nocturne│Nocturne │Nocturne  │NocturneMind       │
│Deal    │SAFE    │Syndicate│Vault     │(Private AI)       │
│        │        │         │          │                   │
│Deals & │SAFE    │Multi-LP │Cap Table │Deal Scoring       │
│Interest│Notes   │Pro-Rata │Compliance│on Encrypted Data  │
├────────┴────────┴─────────┴──────────┴───────────────────┤
│        $NCT FHERC20 · NocturnePermissions.sol             │
│        CoFHE / FHE.sol / @cofhe/sdk / @cofhe/react        │
├──────────────────────────────────────────────────────────┤
│      Arbitrum Sepolia (primary) + Base Sepolia (W3+)      │
└──────────────────────────────────────────────────────────┘
```

### Shared Infrastructure (built in Wave 1, extended each wave)

- `NocturnePermissions.sol` — ACL helper (FHE.allow, allowThis, allowSender patterns)
- `NocturneToken.sol` — $NCT FHERC20 with encrypted balances
- Privacy Center panel — shows ciphertext handle IDs + ACL on every page of the frontend

---

## Wave 1 — NocturneDeal (Ideation & Documentation)

**Status:** Wave 1 is the architecture, design, and specification phase. Smart contracts and frontend are scoped and documented here. Implementation begins Wave 2.

**Category:** Confidential DeFi / Private Capital Markets

### Concept

Founders create encrypted deal rooms with a confidential valuation cap. Investors signal interest by submitting an encrypted check size. The protocol accumulates a homomorphic total — the founder sees only the aggregate interest figure, never individual investor amounts. No investor can see any other investor's commitment at any point.

### FHE Operation Design

| Operation | Role in Protocol |
|---|---|
| `FHE.asEuint64(encAmount)` | Accept encrypted investor check size from client |
| `FHE.add(total, amt)` | Accumulate interest without revealing individuals |
| `FHE.allow(amt, investor)` | Grant only that investor decryption rights to their amount |
| `FHE.allowThis(amt)` | Contract retains access for aggregation |
| `EIP-712 permits` | Investor-side decryption authorization via cofhejs |

### Intended Contract Structure

```solidity
// NocturneDeals.sol — specification
pragma solidity ^0.8.25;
import "@fhenixprotocol/contracts/FHE.sol";

contract NocturneDeals {
    struct Deal {
        eaddress founder;
        euint128 valuation;      // encrypted valuation cap
        euint64  totalInterest;  // homomorphic accumulation
        uint256  deadline;
    }

    mapping(uint256 => Deal) public deals;
    mapping(uint256 => mapping(address => euint64)) private _interest;

    function signalInterest(
        uint256 dealId,
        inEuint64 calldata encAmount
    ) external {
        euint64 amt = FHE.asEuint64(encAmount);
        _interest[dealId][msg.sender] = amt;
        FHE.allow(amt, msg.sender);  // only this investor
        FHE.allowThis(amt);
        deals[dealId].totalInterest = FHE.add(
            deals[dealId].totalInterest, amt
        );
    }
}
```

### Demo Flow (intended for Wave 2 live deployment)

1. Founder creates deal with encrypted valuation cap
2. Five investors signal interest — all check sizes encrypted
3. Block explorer shows zero plaintext at every step
4. Founder decrypts aggregate total via permit
5. Each investor decrypts only their own amount via permit
6. Privacy Center displays all handle IDs and ACL in real time

---

## Wave 2 — NocturneSAFE (Private SAFE Notes)

SAFE (Simple Agreement for Future Equity) notes are the dominant startup fundraising instrument. NocturneSAFE issues them entirely on-chain with encrypted valuation caps, encrypted discount rates, and encrypted investment amounts. Settlement via Privara SDK stablecoin rails.

**New FHE ops:** `FHE.sub()` · `FHE.gte()` · `FHE.select()` · `FHE.allowTransient()`

Conditional issuance: `FHE.gte(investorAmount, minCheck)` returns an encrypted boolean. `FHE.select()` routes the result without branching on plaintext — no revert side-channel leaks.

**Cross-module:** $NCT tokens minted proportional to SAFE note amount (encrypted). Token balance becomes governance weight in Wave 3.

---

## Wave 3 — NocturneSyndicate (Multi-LP Pools)

Syndicate coordination at scale: multiple LPs commit encrypted amounts into a shared pool. The protocol computes pro-rata allocation over ciphertexts using `FHE.mul() + FHE.div()`. Oversubscription handled via `FHE.gt(total, target)` → `FHE.select()` to scale back commitments without revealing which LP committed what.

This is the first implementation of AngelList-style syndicate mechanics on a privacy-preserving chain.

Multi-chain deployment: Arbitrum Sepolia + Base Sepolia.

---

## Wave 4 — NocturneVault (Cap Table & Compliance)

Encrypted cap table management. Jurisdiction verification via `FHE.gte(jurisdiction, threshold)`. Accreditation gating via `FHE.and(accredited, jurisdiction_check)`. Selective disclosure: regulators receive time-limited decryption keys via `FHE.allowTransient()` for specific fields only — total raise visible, individual investor amounts never.

---

## Wave 5 — NocturneMind (Private AI Deal Scoring)

Pre-trained deal scoring model with weights stored on-chain as encrypted `euint64` ciphertexts. User submits encrypted financial metrics (revenue, burn rate, growth, team size). Contract executes `FHE.mul(weight, metric)` across 8 features, aggregates via `FHE.add()`. Output is an encrypted score — only founder and permitted investor can decrypt. The model never processes plaintext at any stage. Inputs are pulled from all four prior contracts.

---

## Cross-Module Data Flow

```
Wave 1  Deal interest      ──┐
Wave 2  SAFE note amounts  ──┼──► Wave 5 NocturneMind
Wave 3  Syndicate LP data  ──┤    (scores over all encrypted history)
Wave 4  Cap table equity   ──┘
```

$NCT flows across every module. Deal interest (W1) feeds SAFE issuance (W2). SAFE tokens become syndicate weight (W3). Syndicate equity becomes cap table entries (W4). All encrypted history feeds the AI scoring model (W5).

---

## FHE Operation Progression

```
Wave 1 ── asEuint64 · add · allow · allowThis · permits
              ↓
Wave 2 ── + sub · gte · select · allowTransient · ebool
              ↓
Wave 3 ── + mul · div (pro-rata) · gt · multi-party ACL
              ↓
Wave 4 ── + eq · and (compliance) · allowTransient (time-limited)
              ↓
Wave 5 ── + mul×8 (weighted inference) · cross-module aggregation
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Blockchain | Arbitrum Sepolia, Base Sepolia |
| Smart Contracts | Solidity 0.8.25, FHE.sol, FHERC20, cofhe-contracts |
| Frontend | Next.js 14, @cofhe/react, @cofhe/sdk, viem, wagmi |
| Testing | Hardhat, cofhe-mock-contracts, cofhe-hardhat-plugin |
| Payments | Privara SDK (@reineira-os/sdk), reineira-code |

## Documentation & Resources

1. CoFHE Quick Start — https://cofhe-docs.fhenix.zone/fhe-library/introduction/quick-start
2. Access Control — https://cofhe-docs.fhenix.zone/fhe-library/core-concepts/access-control
3. Permits Guide — https://cofhe-docs.fhenix.zone/client-sdk/guides/permits
4. End-to-End Example — https://cofhe-docs.fhenix.zone/client-sdk/examples/end-to-end
5. FHERC20 Overview — https://cofhe-docs.fhenix.zone/fhe-library/confidential-contracts/fherc20/overview
6. FHE.sol Reference — https://cofhe-docs.fhenix.zone/fhe-library/reference/fhe-sol
7. Best Practices — https://cofhe-docs.fhenix.zone/fhe-library/introduction/best-practices
8. Privara SDK — https://www.npmjs.com/package/@reineira-os/sdk

---

*NOCTURNE · nocturne.finance · @nocturneprotocol · Built on Fhenix CoFHE*
