# Midway

**Negotiate a price without showing your hand.**

You and the other side each set a secret limit. Midway finds a deal between them, and neither of you ever sees the other's number.

Midway is a private negotiation and escrow app for two people who have already found each other, such as a buyer and a seller who met in a Telegram group. Both lock what they are trading, then negotiate with secret offers. The contract compares the offers while they stay encrypted, so neither side ever has to name a price first.

| Step                     | What happens                                                                    |
| ------------------------ | ------------------------------------------------------------------------------- |
| **Create a deal**        | The seller locks the asset, sets a secret minimum and shares a private link     |
| **Make offers**          | Each side enters a secret offer; the buyer's money is locked as well            |
| **Get a hint**           | If the offers do not meet, both see only Far apart, Getting close or Very close |
| **Improve privately**    | Up to five rounds; the seller can only go down and the buyer can only go up     |
| **Split the difference** | When they are very close, both privately accept or decline a midpoint           |
| **Settle or walk away**  | Assets swap at the same moment, or everyone gets everything back                |

> This project is not audited, endorsed or operated by Zama. Use at your own risk.
>
> It runs on a test network with test tokens that have no money value.

## Status

The repository foundation is in place. The contracts and the app screens arrive feature by feature; see [`docs/plans/`](docs/plans/) and [`docs/release-notes/`](docs/release-notes/).

## Quick start

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000.

## Read next

| Document                                                         | For                                              |
| ---------------------------------------------------------------- | ------------------------------------------------ |
| [`CONTRIBUTING.md`](CONTRIBUTING.md)                             | Setup, scripts, branches, commits, pull requests |
| [`docs/engineering-standards.md`](docs/engineering-standards.md) | The coding bar                                   |
| [`docs/architecture.md`](docs/architecture.md)                   | Packages, layers and import rules                |
| [`AGENTS.md`](AGENTS.md)                                         | Rules for AI coding agents                       |
| [`docs/adr/`](docs/adr/)                                         | Architectural decisions                          |
| [`SECURITY.md`](SECURITY.md)                                     | Reporting a vulnerability                        |

## Stack

| Concern         | Choice                                                        |
| --------------- | ------------------------------------------------------------- |
| Framework       | Next.js 16.5, App Router, React 19.3 with the React Compiler  |
| Language        | TypeScript, strict                                            |
| Styling         | Tailwind CSS v4, shadcn/ui                                    |
| Confidentiality | Zama Protocol (FHEVM), ERC-7984 confidential tokens           |
| Network         | BNB Smart Chain testnet (chain id 97)                         |
| Tests           | Vitest, Testing Library; Hardhat with the FHEVM mock          |
| Quality         | ESLint with architecture boundaries, Prettier, knip, gitleaks |
| Git hooks       | Lefthook, commitlint                                          |
| Hosting         | Vercel                                                        |
| Package manager | pnpm                                                          |
