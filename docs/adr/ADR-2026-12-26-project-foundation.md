# ADR-2026-12-26: Project foundation

- **Status:** Proposed
- **Approved by:** (name, date; filled in by the maintainer)
- **Companion:** [ADR-2026-12-26-project-foundation-for-dummies.md](ADR-2026-12-26-project-foundation-for-dummies.md)

## Context

Midway is an entry for the Zama track of the BNB Privacy Hackathon (Zama Developer Program Season 6), closing 2027-01-15 23:59 UTC. The track asks for a confidential onchain finance application on BNB Smart Chain testnet, with smart contract and frontend code, a live demo, documentation, a three-minute video and an X post.

Midway is a private negotiation and escrow app for two people who have already found each other, such as a buyer and a seller who met in a Telegram group. Both lock what they are trading, then negotiate with secret offers. The contract compares the offers while they stay encrypted, so neither side ever has to name a price first.

The team is building three entries: TintSwap, Midway and Quietly. All three share the structure, gates and workflow of Busted (Season 5) and New Markets, so anyone on the team can work in any of them. Midway is committed as the GitHub account `dev-markdavid`. The team's other entries, TintSwap and Quietly, are under `markdavid000`; the folder-based Git setup keeps the two accounts' commits apart. A project under `dev-markdavid` does not count toward the returning-builder bonus, which matches the account that submitted in Season 5.

## Options considered

### Starting point

- **Zama's Hardhat or Foundry template on its own.** Fast to start, but none of the gates, layers or docs we rely on.
- **TintSwap's foundation, itself adapted from Busted.** Every gate and convention already running; only the product-specific parts change.

### When the contracts package arrives

- **Now, empty.** knip and the "packages only when used" rule would fail on a package with no contracts.
- **With the first contract change.** The foundation holds only what it uses; the contracts ADR adds Hardhat, the FHEVM plugin, coverage, Slither and the deploy tasks together.

## Decision

- Adapt TintSwap's foundation. One pnpm workspace: `apps/web` (`@midway/web`) now, `packages/contracts` (`@midway/contracts`) with the first contract change.
- Web: Next.js 16.5 App Router, React 19.3 with the React Compiler, TypeScript strict, Tailwind CSS v4, shadcn/ui when first used, Vitest and Testing Library. Layers and lint boundaries as in Busted.
- Hosting: Vercel, with `apps/web` as the root directory.
- Branches: feature branch, then `dev` (squash), `staging` and `main` (merge commits), protected by two GitHub rulesets with no bypass, feature branches deleted on merge. The repository is public so free rulesets apply.
- Gates: format, comments, copy, lint, typecheck, tests, knip, production build, smoke test, branch flow and gitleaks, summed up in one `quality` check.
- Local hooks: branch guard, an identity guard that refuses any author email other than `dev-markdavid`'s GitHub address, Prettier, comment and copy checks, commitlint with a rule rejecting AI attribution.
- No comments anywhere; user-facing text in `copy.ts`, with technical words allowed only in the `how-it-works` feature.

## Diagram

```
midway/
├── apps/web ─────────── reads ABI + addresses ──────────┐
│     Next.js on Vercel                                   │
└── packages/contracts (next) ◄───────────────────────────┘
      Hardhat + FHEVM plugin ── deploy ──► BNB Smart Chain testnet
                                            uses TintSwap's confidential tokens

CI: branch flow │ checks │ tests │ build + smoke │ secrets ──► quality
```

## Consequences

- Work can start on the contracts and screens as soon as this is approved, with every gate already running.
- Midway depends on TintSwap's confidential tokens being live on BSC testnet first.
- Packages added now: Next.js, React, Tailwind, Vitest and Testing Library, ESLint with boundaries, Prettier with the Tailwind plugin, knip, Lefthook, commitlint, TypeScript.

## Verification

- `pnpm preflight` passes: format, comments, copy, lint, typecheck, tests, knip, production build and smoke test.
- The rulesets reject a direct push to `dev`, `staging` and `main`.
