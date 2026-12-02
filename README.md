# VeriTrade

Verifiable trade settlement on Avalanche.

VeriTrade is a UniHack 2026 hackathon project. It anchors an invoice-backed financing commitment on
Avalanche so a funder can confirm a claim is genuine, and check that the same claim has not already
been reserved by another financing request.

## The problem it solves

Invoice-financing desks decide on data they do not control, and nothing in that flow independently
answers two questions: is this claim what the applicant says it is, and has it already been financed?
Double-financing of the same receivable is a core risk. VeriTrade answers those two questions — it
does not move money or make the credit decision.

## Key features

- **Invoice commitment anchoring**: a deterministic commitment derived from an invoice identifier and
  a salt is stored in PostgreSQL and written to an on-chain registry.
- **On-chain claim registry** (`VeriTradeInvoiceRegistry.sol`, OpenZeppelin RBAC + Pausable, Cancun
  target): `UNREGISTERED -> RESERVED -> FINANCED -> CLOSED` with a generation counter, so a cancelled
  reservation stays distinguishable from a fresh one.
- **Verification endpoint** returning the on-chain proof (transaction hash and a replayable
  `eth_call`) alongside the API's answer.
- **Durable outbox and reconciliation**: idempotency key, simulate-before-submit, an `UNKNOWN` outcome
  resolved by hash lookup, event indexer with reorg rewind.
- **Health split by question**: `/api/v1/health` (liveness) and `/api/v1/health/db` (readiness), with
  OpenAPI served outside production.
- **Tests that need no secrets or services**: Vitest over the API against PGlite, plus contract tests
  on a local Hardhat node.

## Tech stack

| Layer | Technology |
| --------- | ---------------------------------------- |
| Web | Next.js 16 (App Router) + React 19 |
| API | NestJS 12 (ESM) |
| Contracts | Solidity 0.8.28 + Hardhat 3 (viem) |
| Database | PostgreSQL 17 + Prisma 7 (`@prisma/adapter-pg`) |
| Chain | Avalanche Fuji Testnet (C-Chain, 43113) |
| Tooling | TypeScript 6, ESLint 10, Prettier, Turbo, pnpm workspaces |

## Project structure

```text
apps/
  web/          Next.js client            -> :3000
  api/          NestJS HTTP API           -> :3001
packages/
  config/       Shared tsconfig presets
  contracts/    Hardhat project, Fuji network, deploy script
docs/           project context, status, onboarding, roadmap, ADRs, specs
.github/        CI workflow, issue and pull request templates
docker-compose.yml, turbo.json, pnpm-workspace.yaml, .env.example
```

## Getting started

Prerequisites: Node.js >= 20.9.0, pnpm (`package.json` pins `pnpm@12.16.1`), Docker for the database.

```bash
pnpm install
cp .env.example .env                                  # if present at the root
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
cp packages/contracts/.env.example packages/contracts/.env
pnpm db:up                                            # PostgreSQL via docker compose
pnpm db:migrate
pnpm db:seed                                          # synthetic development data
pnpm dev                                              # web on :3000, api on :3001
```

Other root scripts (run through Turbo): `pnpm build`, `pnpm lint`, `pnpm typecheck`, `pnpm test`,
`pnpm format` / `pnpm format:check`, and `pnpm --filter @veritrade/contracts` for the Hardhat tasks.

## License

Released under the MIT license. See [LICENSE](LICENSE).
