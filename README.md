<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Mahammad Salman — AI/ML Engineer | Full-Stack Developer" />

  <br />

  <a href="https://github.com/NousResearch/hermes-agent/graphs/contributors">
    <img src="https://img.shields.io/badge/Hermes_Agent-Top_35_Contributor-6366f1?style=for-the-badge&logo=github&logoColor=white" alt="Top 35 Contributor" />
  </a>
  <a href="https://github.com/NousResearch/hermes-agent/commits?author=salch-cred">
    <img src="https://img.shields.io/badge/Hermes_Agent_Commits-94%2B-0ea5e9?style=for-the-badge&logo=git&logoColor=white" alt="94+ Commits" />
  </a>
  <a href="https://github.com/NousResearch/hermes-official-plugins/pulls?q=is%3Apr+author%3Asalch-cred">
    <img src="https://img.shields.io/badge/Official_Plugins_PRs-65%2B-10b981?style=for-the-badge&logo=probot&logoColor=white" alt="65+ Plugin PRs" />
  </a>
  <img src="https://img.shields.io/badge/Catalog_Plugins-12%2B-f59e0b?style=for-the-badge&logo=sparkles&logoColor=white" alt="12+ Catalog Plugins" />

  <br /><br />

  <a href="mailto:salmanchamumu@gmail.com">
    <img src="https://img.shields.io/badge/Email-salmanchamumu%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://x.com/salmanch_">
    <img src="https://img.shields.io/badge/X-@salmanch__-000000?style=flat-square&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="https://paymateagent.xyz">
    <img src="https://img.shields.io/badge/Web-paymateagent.xyz-6366f1?style=flat-square&logo=vercel&logoColor=white" alt="PayMate" />
  </a>
  <img src="https://img.shields.io/badge/Location-Mangaluru%2C%20India-1e293b?style=flat-square" alt="Mangaluru, India" />
</div>

<br />

> **AI/ML & Full-Stack Engineer** building agent infrastructure: settlement rails, permission layers, and reliability work for long-running systems. Upstream contributor to **Nous Research Hermes Agent** across the gateway, tool execution, state, and desktop layers. MCA candidate in AI/ML Engineering & Data Science.

<br />

<div align="center"><img src="assets/rule.svg" width="100%" alt="" /></div>

<br />

<div align="center"><img src="assets/sec-01.svg" width="100%" alt="01 — Projects & Experience" /></div>

<br />

### Open Source — Nous Research · Hermes Agent (`Jul 2026 – Present`)
- **94+ commits** on `NousResearch/hermes-agent` (**Top 35 contributor**), **65+ PRs** on `hermes-official-plugins`, and **12+ plugins** in the Hermes plugin catalog.
- Hardened gateway lifecycle in Python: durable startup-failure stamps, unprovable-ownership handling for restart loops, liveness probe diagnostics, and stale system-service update guards (`#161752`).
- Bounded tool availability probes, detached Windows worker stdin pipes (`#161798`), bounded Discord disconnect cancellation (`#161790`), and scoped git force-push approval patterns.
- Improved SQLite state and cron reliability, stable tool identity for display rows, and published **10 standalone Hermes skills** for monitoring and digests.

### Featured Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[PayMate](https://paymateagent.xyz)** | `Next.js` · `TypeScript` · `Solidity` · `x402` · `PostgreSQL` · `Mistral` | Non-custodial USDC invoicing & x402 pay-per-use billing for AI agents live on GOAT mainnet, with escrow contracts, ERC-8004 reputation credentials, LLM dispute arbitration, and an idempotent relayer ledger |
| **MediVault** | `TypeScript` · `Solidity` · `0G` · `ERC-7857` | Private AI health vault with client-side encryption and ERC-7857 records, live on mainnet |
| **GenLayer Adjudication** | `GenLayer` · `TypeScript` · `LLM consensus` | Shipped 4 protocols (**Veritas**, **PolicyCourt**, **AeroSure**, **AgentPassport**) running LLM consensus inside contracts for fact-checking, disputes, insurance, and bounties |
| **Cat Wallet** | `Next.js` · `TypeScript` · `Solidity` · `Hardhat` | Telegram-native wallet with onboarding, swaps, staking, payments, smart contracts, and liquidity pools |
| **Client Systems** | `Next.js` · `TypeScript` · `PostgreSQL` | Production software for two businesses: travel company website + ERP + desktop billing app, and hardware store site + admin console + billing POS |

<br />

<div align="center"><img src="assets/sec-02.svg" width="100%" alt="02 — Hermes Agent" /></div>

<br />

| PR | Area | What it fixes |
| :--- | :--- | :--- |
| [`hermes-agent#161752`](https://github.com/NousResearch/hermes-agent/pull/161752) | `update` | Refuses restarting a stale system gateway unit into an old Python runtime |
| [`hermes-agent#161798`](https://github.com/NousResearch/hermes-agent/pull/161798) | `agent` | Detaches managed worker control stdin pipe from fd 0 on Windows |
| [`hermes-agent#161790`](https://github.com/NousResearch/hermes-agent/pull/161790) | `discord` | Bounds `_cancel_bot_task` with `asyncio.wait` on disconnect |
| [`hermes-agent#154463`](https://github.com/NousResearch/hermes-agent/pull/154463) | `a2a` | Verifies peer Agent Card signatures (A2A v1.0 §8.4) |
| [`hermes-agent#156097`](https://github.com/NousResearch/hermes-agent/pull/156097) | `agent` | Preserves unread tool rounds through the context-pressure pass |
| [`hermes-agent#140922`](https://github.com/NousResearch/hermes-agent/pull/140922) | `gateway` | Stamps unproven `--replace` refusal as `startup_failed` |
| [`hermes-official-plugins#605–#634`](https://github.com/NousResearch/hermes-official-plugins/pulls?q=is%3Apr+author%3Asalch-cred) | `plugins` | 30+ hardening fixes across `feishu`, `qqbot`, `google-meet`, `teams-pipeline`, `weixin`, `spotify`, `langfuse`, `memory-wiki`, `camofox`, `mcp-serve` |

<br />

<div align="center"><img src="assets/rule.svg" width="100%" alt="" /></div>

<br />

### Skills & Education

- **Languages:** Python, TypeScript, JavaScript, SQL, Solidity, Move, Rust, Bash
- **AI & Agents:** PyTorch, TensorFlow, scikit-learn, pandas, NumPy, Hugging Face, LlamaIndex, RAG, MCP, ACP, x402, tool calling, memory stores, sandboxes
- **Web, Data & Cloud:** React, Next.js, Node.js, FastAPI, Flask, Express, GraphQL, tRPC, PostgreSQL, Redis, SQLite, MongoDB, pgvector, ClickHouse, Docker, GitHub Actions, Vercel, Cloudflare Workers, Linux, Terraform
- **Web3 & Testing:** Hardhat, Foundry, viem, wagmi, EVM, ERC-8004, ERC-7857 · Pytest, Vitest, Playwright
- **Education:** MCA in AI/ML Engineering & Data Science (Yenepoya University, in progress) · BCA in Software Development & Web Design (Srinivas University, completed)
