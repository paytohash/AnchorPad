# AnchorPad Brief — Addendum

This document captures research findings, competitor details, technical depth, and rejected alternatives that informed the brief but do not belong in its concise narrative.

## Market Research Summary

### Market Size & Validation

- **Pump.fun revenue:** $1B+ cumulative by March 2026 ($321M in 2024, $664M in 2025, $98M Q1 2026)
- **Token volume:** 18.67 million tokens launched on Pump.fun alone (Jan 2024 – Jun 2026)
- **Churn rate:** 68.67% of tokens stop trading same day; only 4.55% survive 90+ days
- **Graduation rate:** <1-2% of Pump.fun tokens graduate to DEX
- **Implication:** Massive demand for token creation, massive failure rate post-launch — the gap AnchorPad targets

### Competitor Landscape

| Platform | Category | Strengths | Weakness (AnchorPad opportunity) |
|---|---|---|---|
| **Pump.fun** | Meme launchpad | Massive volume, bonding curve, zero-friction | No post-launch tools, no trust signals, meme-only |
| **Smithii** | No-code toolkit | Modular pricing, multi-chain, volume bots | Fragmented tools, no anti-snipe, no growth kit |
| **SolTokenCreator** | All-in-one creator | Flat pricing, simple UX | Create-and-forget, no launch strategy |
| **Orion Tools** | Token manager | Clean UX | Limited feature set |
| **Streamflow** | Infrastructure | Vesting, locks, staking, payroll, audited contracts | Enterprise-focused, not beginner-friendly, no creation flow |
| **Moonshot** | Meme launchpad | Community-driven | Same problems as Pump.fun |

### Key Insight

No platform currently bundles: smart creation + anti-snipe launch + trust verification + post-launch growth + management dashboard. Each piece exists somewhere, but the integrated experience does not.

## Technical Implementation Notes

### Anti-Snipe Launch Mode — How It Works Without Custom Contract

The anti-snipe protection is behavioral, not contractual:

1. Token is created (mint + metadata in one TX via wallet adapter)
2. Token address is stored in Supabase, NOT publicly shared
3. Founder prepares their launch: sets social kit, confirms LP amount
4. When founder clicks "Launch Now":
   - Frontend generates Raydium LP creation TX → user signs
   - On TX confirmation, social kit becomes copyable/shareable
   - Token page goes live on AnchorPad

**Why this works:** Sniper bots scan the mempool and new Raydium pools for token addresses. By keeping the address private until the LP TX and social announcement happen simultaneously, bots get no advance window.

**Limitation:** ~~[ASSUMPTION]~~ **[ACCEPTED]** This is not on-chain enforced. A sophisticated attacker monitoring Raydium pool creation TX in the mempool could still front-run. True on-chain anti-snipe would require a custom contract (Phase 2 consideration). For MVP, the timed approach blocks 90%+ of opportunistic bots. *User accepted this trade-off for MVP.*

### Safe Launch Badge — Verification Logic

```
Badge checks (all read-only, no contract needed):

1. Mint Authority Revoked?
   → RPC call: getAccountInfo(mintAddress)
   → Check: mintAuthority === null

2. Freeze Authority Revoked?
   → RPC call: getAccountInfo(mintAddress)
   → Check: freezeAuthority === null

3. Liquidity Pool Exists?
   → Helius API or Raydium API
   → Check: pool with this token exists AND has minimum SOL

Badge levels:
🛡️ Verified Safe Launch = all 3 checks pass
⚠️ Partial Verification = 1-2 checks pass
❌ Unverified = 0 checks pass
```

### Airdrop Tool — Batch Transaction Design

Solana TX limit = ~1232 bytes, which fits approximately 5-7 token transfer instructions per transaction. For larger airdrops:
- Split CSV into batches of 5-7 recipients
- Execute transactions sequentially
- Show progress bar to user
- Retry failed batches

## Rejected Alternatives

### Bonding Curve (Pump.fun model)
**Rejected because:** Positions the platform as a meme coin launcher. Contradicts the "serious founders" positioning. The bonding curve is the core mechanic that attracts speculation over utility.

### On-Chain Badge as NFT
**Deferred to Phase 2:** Minting a badge NFT on-chain would require a custom contract and adds cost. For MVP, reading on-chain state and displaying it is equally verifiable and costs nothing.

### Multi-Chain from Day 1
**Rejected because:** Adds massive scope. Solana is the target ecosystem with proven demand. Multi-chain is a Year 3 vision item, not MVP.

## Pricing Rationale

- **$20 Basic** is competitive with Smithii (~0.4-0.5 SOL ≈ $20-30) and SolTokenCreator (~0.5 SOL)
- **$40 Pro** is justified by anti-snipe + badge + airdrop — features no competitor bundles together
- **$10/month Dashboard** is recurring revenue that compounds as more tokens are launched
- All payments in SOL directly to platform wallet — no payment processor, no middleman
