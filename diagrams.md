# NOCTURNE — Architecture Diagrams

---

## 1. Full Protocol Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      NOCTURNE WEBSITE                            │
│                      nocturne.finance                            │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │   Privacy Center  ·  $NCT Wallet  ·  Deal Dashboard     │   │
│   └─────────────────────────────────────────────────────────┘   │
├──────────┬──────────┬──────────┬──────────┬─────────────────────┤
│  Wave 1  │  Wave 2  │  Wave 3  │  Wave 4  │       Wave 5        │
│          │          │          │          │                     │
│ Nocturne │ Nocturne │ Nocturne │ Nocturne │   NocturneMind      │
│   Deal   │   SAFE   │Syndicate │  Vault   │    (Private AI)     │
│          │          │          │          │                     │
│ Deal     │  SAFE    │ Multi-LP │Cap Table │  Deal Scoring       │
│ Rooms &  │  Notes   │ Pro-Rata │Compliance│  on Encrypted       │
│ Interest │ Issuance │  Pools   │ & Audit  │  Financials         │
├──────────┴──────────┴──────────┴──────────┴─────────────────────┤
│     $NCT FHERC20 Token  ·  NocturnePermissions.sol              │
│     Encrypted Identity Layer  ·  Shared Privacy Center          │
├─────────────────────────────────────────────────────────────────┤
│          CoFHE / FHE.sol / @cofhe/sdk / @cofhe/react            │
├─────────────────────────────────────────────────────────────────┤
│        Arbitrum Sepolia  ·  Base Sepolia (Wave 3+)              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Wave 1 — NocturneDeal Transaction Flow

```
FOUNDER                    CONTRACT                      INVESTOR
   │                           │                             │
   │  createDeal(              │                             │
   │    encValuation,          │                             │
   │    deadline)              │                             │
   │──────────────────────────>│                             │
   │                           │  Stores:                    │
   │                           │  euint128 valuation         │
   │                           │  euint64  totalInterest=0   │
   │                           │                             │
   │                           │<────────────────────────────│
   │                           │  signalInterest(            │
   │                           │    dealId,                  │
   │                           │    encAmount ← encrypted    │
   │                           │    client-side via cofhejs) │
   │                           │                             │
   │                           │  FHE.asEuint64(encAmount)   │
   │                           │  FHE.add(total, amt)        │
   │                           │  FHE.allow(amt, investor)   │
   │                           │  FHE.allowThis(amt)         │
   │                           │                             │
   │  getTotalInterest()       │                             │
   │──────────────────────────>│                             │
   │  ← euint64 aggregate      │                             │
   │    (decrypt via permit)   │                             │
   │                           │                             │
   │  Sees: aggregate total    │  Sees: own amount only      │
   │  Cannot: see per-investor │  Cannot: see other amounts  │
   │                           │                             │
   │           Block explorer: zero plaintext at every step  │
```

---

## 3. FHE Operation Progression Across 5 Waves

```
Wave 1 ── NocturneDeal
         asEuint64 · add · allow · allowThis · permits (EIP-712)
              │
              ▼
Wave 2 ── NocturneSAFE
         + sub · gte · select · allowTransient · ebool
              │
              ▼
Wave 3 ── NocturneSyndicate  ← 30-day marathon
         + mul · div (pro-rata engine) · gt · multi-party ACL
              │
              ▼
Wave 4 ── NocturneVault
         + eq · and (compliance gate) · allowTransient (time-scoped)
              │
              ▼
Wave 5 ── NocturneMind
         + mul×8 (weighted inference) · add (aggregation)
           gte (tier threshold) · cross-module permit aggregation
```

---

## 4. Privacy Center — Live Encrypted State Panel

```
┌─────────────────────────────────────────────────────┐
│  PRIVACY CENTER                           nocturne   │
├─────────────────────────────────────────────────────┤
│  ENCRYPTED HANDLES ON-CHAIN                          │
│                                                     │
│  handle_0x4a2f…   Deal interest (investor)          │
│                   Access: investor wallet only      │
│                   [ Decrypt ↗ ]                     │
│                                                     │
│  handle_0xb81c…   Total deal interest               │
│                   Access: founder (aggregate only)  │
│                   [ Decrypt ↗ ]                     │
│                                                     │
│  handle_0x9d44…   SAFE valuation cap                │
│                   Access: founder + investor        │
│                   [ Decrypt ↗ ]                     │
│                                                     │
│  handle_0xe22a…   Syndicate LP commitment           │
│                   Access: LP + GP (aggregate only)  │
│                   [ Decrypt ↗ ]                     │
│                                                     │
│  handle_0xf17b…   AI deal score                     │
│                   Access: founder + lead investor   │
│                   [ Decrypt ↗ ]                     │
└─────────────────────────────────────────────────────┘
```

This panel is present on every page of the application. It renders FHE state concretely — users see which values are encrypted, which handles correspond to their data, and who holds decryption permissions.

---

## 5. Cross-Module Data Flow

```
Wave 1: Deal Interest
  euint64 totalInterest ─────────────────────────────────────┐
  eaddress investors[]  ──────────────────────┐              │
                                              │              │
Wave 2: SAFE Notes                            │              │
  euint128 valuationCap ──────────────────────┼──────────────┤
  euint64  noteAmount ───────┐                │              │
  $NCT minted (euint64) ─────┤                │              │
                             │                │              │
Wave 3: Syndicate            │                │              │
  euint64 lpCommit ──────────┼────────────────┤              │
  euint128 proRata           │                │              │
  $NCT LP weight ────────────┤                │              │
                             │                │              │
Wave 4: Cap Table            │                │              │
  euint128 equity ───────────┼────────────────┤              │
  ebool accredited           │                │              │
  euint32 jurisdiction       │                │              │
                             │                │              │
Wave 5: NocturneMind  ◄──────┴────────────────┘              │
  Input: encrypted metrics from W1 + W2 + W3 + W4            │
  Compute: FHE.mul(weight[i], metric[i]) × 8 features        │
  Output: euint64 score                                       │
  FHE.allow(score, founder)                                   │
  FHE.allow(score, investor)                                  │
  FHE.gte(score, tier2) → priority syndicate access ─────────┘
```

---

## 6. NocturneSAFE Conditional Issuance Flow (Wave 2)

```
INVESTOR              NOCTURNÉSAFE CONTRACT             FOUNDER
    │                         │                            │
    │  issueSAFE(             │                            │
    │    encCap,              │                            │
    │    encDiscount,         │                            │
    │    encAmount) ─────────>│                            │
    │                         │                            │
    │                         │  FHE.gte(amt, minCheck)    │
    │                         │  → ebool meetsMin          │
    │                         │                            │
    │                         │  FHE.select(               │
    │                         │    meetsMin,               │
    │                         │    amt, zero)              │
    │                         │  ← no revert side-channel  │
    │                         │                            │
    │                         │  Privara SDK ─────────────>│
    │                         │  Stablecoin settlement     │
    │                         │  USDC → founder treasury   │
    │                         │                            │
    │  FHE.allow($NCT, me) <──┤  $NCT minted (euint64)    │
    │  Decrypt own balance     │                            │
```

---

## 7. NocturneSyndicate Pro-Rata Engine (Wave 3)

```
LP Alice:  commit $100K  →  euint64 handle_alice
LP Bob:    commit $200K  →  euint64 handle_bob
LP Carol:  commit $150K  →  euint64 handle_carol
LP Dave:   commit $300K  →  euint64 handle_dave
LP Eve:    commit $250K  →  euint64 handle_eve
                  │
                  ▼  FHE.add() chain — all on ciphertext
        totalCommitted = euint128 (value unknown to all)
                  │
    ┌─────────────┴────────────┐
    │                          │
target = euint64         FHE.gt(total, target)?
(encrypted)              → ebool oversubscribed = true
    │                          │
    └────────── FHE.select() ──┘
                      │
            All allocations scaled proportionally:
            aliceAlloc = FHE.div(
              FHE.mul(handle_alice, target),
              totalCommitted
            )
                      │
            FHE.allow(aliceAlloc, alice)
            Only Alice decrypts her final allocation.
            No LP ever sees any other LP's amount.
```

---

*NOCTURNE · diagrams.md · Built on Fhenix CoFHE*
