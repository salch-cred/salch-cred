<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Salman — AI/ML Engineer" />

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
</div>

<br />

> **Full-stack & AI/ML Engineer** building the infrastructure underneath autonomous agents — settlement rails, permission layers, adjudication, and runtime reliability.

<br />

<div align="center"><img src="assets/rule.svg" width="100%" alt="" /></div>

<br />

<div align="center"><img src="assets/sec-01.svg" width="100%" alt="01 — Now" /></div>

<br />

| Project | Role | Status |
| :--- | :--- | :--- |
| **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — agent runtime & plugin catalog | Upstream Contributor | **94+ commits** · Top 35 contributor |
| **[Hermes Official Plugins](https://github.com/NousResearch/hermes-official-plugins)** — official platform & tool plugins | Upstream Contributor | **65+ PRs** · hardening & reliability |
| **PayMate** — non-custodial USDC billing rail for agents | Author | Live on GOAT mainnet |
| **MediVault** — private AI health vault on 0G | Author | Live · ERC-7857 contract on mainnet |
| **GenLayer Adjudication** — evidence-first verdict contracts | Author | 4 protocols shipped |

<br />

<div align="center"><img src="assets/sec-02.svg" width="100%" alt="02 — Hermes Agent" /></div>

<br />

Hermes is an agent runtime with desktop apps, gateways, channels, sandboxes, memory, and a plugin catalog. My upstream work focuses on production reliability:

- **Gateway & Process Lifecycle:** Fixing stale PID / `--replace` deadlocks, bounding async task cancellation (`#161790`), detaching Windows worker stdin pipes (`#161798`), and preventing stale system-service restarts during updates (`#161752`).
- **Windows & Cross-Platform Hardening:** Non-ASCII profile paths, MSYS2/Cygwin `bash -c` truncation, Windows `System32` tool resolution, and `taskkill` timeout/fallback handling.
- **State & Storage Reliability:** SQLite WAL-lock safety, kanban summary/archive backfills, and corrupt JSON/null-field resilience across `teams-pipeline`, `feishu`, `qqbot`, `homeassistant`, `weixin`, `google-meet`, `spotify`, `langfuse`, and `memory-wiki`.
- **Plugin Catalog:** 12+ plugins published to `hermes-agent`'s plugin catalog (`aftercare`, `calm-mode`, `deja-fix`, `language-lock`, `shadow`, and more).

### Recent Upstream Highlights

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

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</div>
