---
title: AnchorPad Product Brief
status: final
created: 2026-06-27
updated: 2026-06-27
---

# Product Brief: AnchorPad

## Executive Summary

AnchorPad is a **Solana token creation platform with white-label SaaS capabilities**. It serves two markets simultaneously: direct-to-founder token creation (B2C) and white-label platform licensing for agencies, exchanges, and incubators (B2B).

The platform differentiates through **Token-2022 (Token Extensions) support** — a next-generation Solana token standard that enables transfer taxes, transfer hooks, interest-bearing tokens, and compliance features that no existing no-code tool properly supports. Combined with a fully customizable multi-tenant architecture, AnchorPad is built to be deployed once and sold many times.

No custom smart contract is required. The platform leverages existing Solana programs (SPL Token, Token-2022, Metaplex) for all on-chain interactions. White-labeling is purely frontend + configuration — every tenant uses the same battle-tested on-chain infrastructure.

## The Problem

**For Founders:** Token creation tools exist (Smithii, SolTokenCreator), but they're stuck on the old SPL Token standard. As Solana's ecosystem moves to Token-2022, founders who want transfer taxes, compliance hooks, or interest-bearing tokens have no no-code option — they must hire Rust developers at $100-200/hour.

**For Agencies/Exchanges/Incubators:** They want their own branded token launchpad but the only options are custom development services ($15,000-500,000) from firms like Antier and SotaTek, with 30-45 day delivery. There's no affordable self-serve white-label solution.

## The Solution

### Stream 1: Token Creation Platform (B2C)

A single end-to-end experience: **Create → Configure → Launch → Manage.**

- **Token-2022 First:** First no-code platform supporting Token Extensions — transfer tax, transfer hooks, non-transferable tokens, interest-bearing tokens, permanent delegate.
- **Smart Creation UX:** Intelligent defaults, preview before mint, guardrail warnings for risky configurations.
- **Safe Launch Badge:** On-chain verification (reads mint/freeze authority status + LP existence) presented as an embeddable trust signal.
- **Owner Dashboard:** Token stats, holder count, chart embed, authority management, airdrop tool — one place.
- **Post-Launch Growth Kit:** Auto-generated social templates (Twitter/X, Telegram, info card).

### Stream 2: White-Label SaaS (B2B)

One codebase, multiple brands. Each white-label client gets:

- **Custom branding:** Logo, colors, fonts, favicon — fully customizable theme engine.
- **Custom domain:** client1.com runs the same platform with their brand.
- **Custom pricing:** Client sets their own fees for their users.
- **Fee wallet routing:** Platform fees go directly to the client's wallet.
- **Feature toggles:** Enable/disable Token-2022, airdrop, badge, social kit per tenant.
- **Admin dashboard:** Analytics, revenue tracking, user management.

No additional smart contract deployment. Same on-chain programs for all tenants.

## What Makes This Different

| Existing Tools | AnchorPad |
|---|---|
| Old SPL Token standard | Token-2022 Extensions (transfer tax, hooks, compliance) |
| Single-brand platform | Multi-tenant white-label SaaS |
| Create-and-forget | Dashboard + growth toolkit |
| $15K-500K for white-label | $200-500/month self-serve |
| Fragmented UX | Guided flow with guardrails |

**Honest moat assessment:**
- **Token-2022 support** = Real technical differentiator (first-mover)
- **White-label** = Architecture advantage (build once, sell many)
- **UX** = Execution advantage (not a moat, but compounds with scale)

## Who This Serves

**Primary (B2C): Serious Token Founders**
Crypto startups, DeFi projects, DAO founders, utility token creators. They need Token-2022 features (transfer tax, compliance hooks) and want a professional launch experience. Willing to pay $20-50.

**Primary (B2B): White-Label Clients**
- Blockchain agencies wanting branded token tools for their clients
- Small crypto exchanges wanting to add token creation services
- Incubators/accelerators wanting branded launch infrastructure
- Web3 studios offering token services

**Secondary: Token Investors**
Use the Safe Launch Badge to evaluate token legitimacy. Drive demand indirectly.

## Tech Stack

### Architecture: Nx Monorepo + SSR BFF Proxy

```
anchorpad/
├── apps/
│   ├── web/                    # Nuxt.js (SSR) — User-facing platform
│   └── api/                    # NestJS — BFF Proxy + Business logic
├── packages/
│   └── ui/                     # Shared UI components (UnoCSS)
├── prisma/
│   └── schema.prisma           # Database schema
├── nx.json
└── package.json
```

### Stack Details

| Layer | Technology | Rationale |
|---|---|---|
| **Monorepo** | Nx | Shared code, consistent builds, scalable workspace |
| **Frontend** | Nuxt.js (Vue 3, SSR) | SEO-friendly SSR, file-based routing, auto-imports |
| **Styling** | UnoCSS | Atomic CSS, instant HMR, highly configurable |
| **Shared UI** | packages/ui | Reusable components across tenants |
| **Backend** | NestJS | Modular architecture, decorators, DI, guards for multi-tenancy |
| **ORM** | Prisma | Type-safe queries, migrations, MySQL support |
| **Database** | MySQL | Reliable, proven, tenant config storage |
| **Rendering** | SSR + BFF Proxy | Nuxt SSR → NestJS BFF → Solana RPC / External APIs |
| **Wallet** | Solana Wallet Adapter (Vue) | Phantom, Solflare, Backpack support |
| **On-chain** | SPL Token + Token-2022 + Metaplex | No custom contract needed |
| **File Storage** | Pinata (IPFS) | Token logos, metadata JSON |
| **RPC / Data** | Helius API | Holder data, webhooks, enhanced RPC |
| **Charts** | Dexscreener Embed | Live price charts |
| **Hosting** | Vercel (frontend) + Railway/Fly (backend) | SSR + API hosting |

### BFF Proxy Pattern

```
Browser → Nuxt.js (SSR) → NestJS BFF → Solana RPC
                                      → Helius API
                                      → Pinata API
                                      → MySQL (Prisma)

Why BFF:
→ API keys hidden from client (Helius, Pinata)
→ Request validation + rate limiting
→ Tenant resolution (which client is this?)
→ Fee calculation + payment verification
→ Caching layer for on-chain reads
```

### Multi-Tenant Architecture

```
Request Flow:
1. User visits client1.com
2. Nuxt middleware reads domain → resolves tenant
3. Tenant config loaded from MySQL:
   → theme (colors, logo, font)
   → fee_wallet (client's Solana wallet)
   → pricing (what to charge users)
   → features (what's enabled)
4. UI renders with tenant's branding
5. On-chain TX uses tenant's fee_wallet for platform fee
6. Same SPL/Token-2022/Metaplex programs for ALL tenants

Database (tenants table):
┌──────────┬─────────────┬──────────────┬─────────────┐
│ id       │ domain      │ fee_wallet   │ theme_json  │
├──────────┼─────────────┼──────────────┼─────────────┤
│ 1        │ anchorpad.io│ AaPd...xyz   │ {dark,purple}│
│ 2        │ client1.com │ C1Wa...abc   │ {blue,white} │
│ 3        │ client2.xyz │ C2Wa...def   │ {green,dark} │
└──────────┴─────────────┴──────────────┴─────────────┘
```

## Revenue Model

| Stream | Pricing | Target |
|---|---|---|
| **B2C: Token Creation** | $20-50 per launch (in SOL) | 10-20 launches/month |
| **B2B: White-Label** | $200-500/month per client | 3-5 clients by month 6 |
| **B2B: Per-Launch Cut** | $2-5 per token created on client platform | Passive income |

### Projection

```
Month 1-3:  B2C only → 10 launches × $30 = $300/month
Month 4-6:  + White-label → $300 + (3 clients × $300) = $1,200/month
Month 7-12: Scale → $500 + (8 clients × $400) = $3,700/month
Year 2:     Mature → $1,000 + (20 clients × $500) = $11,000/month
```

## Scope

### Phase 1 — MVP (Token Creation + Foundation)

**IN:**
- Token creation (SPL Token + Token-2022 Extensions)
- Metaplex metadata (name, symbol, logo via IPFS)
- Authority management (revoke mint/freeze)
- Owner dashboard (stats, chart embed, quick actions)
- Safe Launch Badge (on-chain state read)
- Airdrop / bulk send tool
- Post-launch social kit
- Smart defaults + guardrail UX
- Raydium liquidity link
- Nx monorepo + Nuxt SSR + NestJS BFF + Prisma + MySQL setup

**OUT (Phase 2):**
- White-label multi-tenant system
- Theme engine + admin panel
- Custom domain support
- Per-tenant billing

**OUT (Phase 3):**
- Vesting contract (custom Anchor program)
- Liquidity lock contract
- On-chain badge as NFT

### Build Timeline

```
Week 1-2:  Nx monorepo setup + Nuxt + NestJS + Prisma + MySQL
           BFF proxy pattern + Solana wallet integration
Week 3-4:  Token creation flow (SPL + Token-2022)
           Metaplex metadata + IPFS upload
Week 5:    Dashboard + authority management + badge system
Week 6:    Airdrop tool + social kit + Raydium link
Week 7:    Testing on Devnet → Mainnet deploy

--- B2C LIVE ---

Week 8-10: Multi-tenant architecture + theme engine
Week 11:   White-label admin panel
Week 12:   Custom domain support + per-tenant billing

--- WHITE-LABEL LIVE ---
```

## Success Criteria

| Metric | Target (Month 3) | Target (Month 6) |
|---|---|---|
| Tokens launched (own platform) | 30+ | 60+ |
| Token-2022 tokens created | 10+ | 30+ |
| White-label clients | 0 | 3+ |
| Monthly revenue | $300+ | $1,200+ |
| Tokens alive after 7 days | >40% | >50% |

## Vision

**Year 1:** Establish AnchorPad as the go-to platform for Token-2022 token creation. Launch white-label offering. Build reputation through Safe Launch Badge adoption.

**Year 2:** Scale white-label to 20+ clients. Add vesting and liquidity lock contracts (Phase 3). Become the full token lifecycle platform: create → launch → vest → lock → manage → grow.

**Year 3:** Multi-chain expansion (Base, Sui). License the multi-tenant infrastructure. AnchorPad becomes the "Shopify of token launches" — not because regular businesses use it, but because crypto businesses run their own branded platforms on it.
