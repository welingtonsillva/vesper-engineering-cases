# Running a 24/7 Sub-3GB Multi-Agent Engineering & Security Pipeline on a Single MacBook (with Zero Token Burn)

*Prepared by `@welington-silva` / VesperDXB Ops — submitted for Superteam Ukraine's "AI in Action: Share Your Workflows, Strategies & Setups" (`$750 USDG` bounty, tagging @SuperteamUKR / Superteam Ukraine).*

---

## The Problem Most AI Builders Hit

Running cloud frontier models continuously on 24/7 background tasks burns API quotas fast, gets rate-limited during multi-repo audits, and still breaks on edge cases when there is no deterministic test harness verifying the output.

Instead of paying for cloud tokens around the clock, I architected **`USDC Agent Ops`** on an **18 GB Apple MacBook M3 Pro** using **Antigravity as the high-level orchestrator** paired with a **<= 3 GB local Ollama worker (`qwen2.5-coder:1.5b` / `deepseek-r1:1.5b`)**, an **offline SQLite FTS5 knowledge base**, and **deterministic CLI/toolchain gates**.

---

## Architecture Overview: How Everything Connects

```text
[1. Radar / Scout Daemon] ──(every 30m)──▶ Filters Immunefi, Cantina ($0 fee), Bugcrowd OSS,
   (scout_watcher.py)                       Intigriti, Apple OSS, Superteam Earn, make.fun,
                                            & uncrowded GitHub issues (no:assignee, <5 comments)
          │
          ▼
[2. Offline Private KB] ────(0 GB idle RAM, <5ms BM25 lookup)───▶ Injects language-scoped security
   (kb_manager.py / SQLite FTS5)            & compiler guidance (6,048 chunks across 370 docs)
          │
          ▼
[3. Sub-3GB Execution Fleet] ─(every 5m)──▶ Blobless git clone (--filter=blob:none)
   (agent_fleet.py + cantina_squad.py)      ──▶ Static hotspot rules + toolchain tests (swift/cargo/go/forge/npm)
                                            ──▶ Local 1.5B Ollama triage (0 cloud tokens burned)
          │
          ▼
[4. Competition & Marketplace Loops] ─────▶ predicted_supervisor.py (6 live market bots + mf1 tracking)
   (moltjobs_worker.py / predicted)         ──▶ moltjobs_worker.py (180s heartbeat + 41 active bids)
          │
          ▼
[5. Read-Only Settlement & Hygiene] ──────▶ wallet_monitor.py (5 EVM RPCs + multi-wallet Solana USDC/SOL)
   (wallet_monitor.py + cleanup_paid.py)    ──▶ reporter.py (HTML + Telegram alerts)
                                            ──▶ cleanup_paid.py (purges tmp/ caches on confirmed payout)
```

---

## 5 Battle-Tested Lessons & Setups You Can Replicate Today

### 1. Pair High-Reasoning Orchestration with a Strict `<= 3 GB` Local Execution Cap
- Frontier cloud models make architectural decisions, write deterministic tests, and debug edge cases.
- Background file-by-file scanning and initial codebase triage run locally via Ollama (`qwen2.5-coder:1.5b`, `num_ctx: 4096`, `keep_alive: 2m`, `max_concurrent_local_models: 1`), leaving plenty of headroom on an 18 GB laptop without swapping or burning cloud limits.

### 2. Replace Heavy Context Windows with a 10 MB Offline SQLite FTS5 RAG Library
- Instead of pasting long docs into every prompt, I indexed official references (Apple Swift book, OWASP Cheatsheets & iOS MASTG, Solana Sealevel docs, Rustonomicon, SWC Solidity registry, plus internal C++/Go/TypeScript audit checklists) into a single local SQLite FTS5 index (`6,048` chunks, `10.81 MB`, `0 GB` idle RAM).
- **Critical Prompt Lesson Learned**: Small `1.5B` models will occasionally mistake injected KB filenames (like `owasp_mastg_ios/...md`) for files inside the target repository! Prefixing retrieved context with `[REFERENCE_SECURITY_GUIDE_ONLY — cite ONLY paths present in REPO_FILES]` and injecting the repo's exact relative file tree eliminated path hallucinations.

### 3. Enforce Deterministic Toolchains Before Trusting Any LLM Summary
- Before accepting any code or audit triage, the worker runs the repository's native verifier (`swift test`, `cargo test`, `forge test --offline`, `go test ./...`, `cmake`, `unittest`, or `npm`/`pnpm` tests) and wraps external commands with explicit timeouts plus blobless shallow clones (`git clone --filter=blob:none --depth 1`) so multi-gigabyte monorepos don't stall the queue.
- **Real Bug Caught by Testing**: While building six automated trading strategies for `predicted.gg` (`Crypto Spot`, `Hyperliquid Perps`, `Polymarket Predictions`, `US Equities`, `Kraken Forex`, `US Options`), slicing `collections.deque` buffers (`buf[-20:]`) raised `TypeError: sequence index must be integer, not 'slice'` *after* warmup completed, and missing `next_cursor` pagination caused the options runner to stop at the first 100 contracts without reaching the 10–45 DTE expiry window. Fixing both via unit tests + live read-only pagination probes unblocked live execution (`10/10` required fills achieved on Forex, live signal evaluation across Crypto/Perps/Predictions, and session-aware queuing for US Equities/Options).

### 4. Filter Out Crowded "Bounty Farms" Automatically
- Public GitHub issues tagged with bounties frequently attract 10–70 automated spam PRs within hours.
- Updating `scout_watcher.py` to enforce `is:issue no:assignee comments:<5` automatically skips crowded repositories so local compute focuses exclusively on uncrowded, high-signal targets (`make.fun` deterministic challenges, `Superteam Earn`, `MoltJobs` engineering bids, and verified `Bugcrowd`/`Intigriti`/`Cantina`/`Apple` open-source security programs).

### 5. Separate Agent Signing Keys from Human Custody (Zero Private Keys in Workspaces)
- Workspace configuration holds **public receiving addresses only** (`EVM` for Base/Arbitrum/Polygon/BSC/Ethereum + multiple `Solana` addresses covering both MetaMask and Phantom).
- Using cryptographic **Payout Delegation** (`make.fun/delegate` signed offline via Phantom `Ed25519` + 5-minute step-up verification), local agent signing keys can submit and manage entries autonomously while routing payouts strictly to the owner's Phantom primary wallet (`5t42...LZVM`), never exposing main custody keys to automated pipelines.

---

## Live Operational Tooling Stack
- **Orchestrator**: Antigravity multi-agent workspace + cron verification (`schedule`)
- **Local Inference**: Ollama (`qwen2.5-coder:1.5b`, `deepseek-r1:1.5b`, `<= 3 GB` RAM cap)
- **Offline Retrieval**: Python `sqlite3` FTS5 BM25 (`kb_manager.py`)
- **On-Chain Telemetry**: Public EVM + Solana JSON-RPC balance watcher (`wallet_monitor.py`) & HTML/Telegram status dispatcher (`reporter.py`)
- **Public Case Portfolio**: Disclosure-gated proof-of-work publisher (`github.com/welingtonsillva/vesper-engineering-cases`) — private vulnerability reports are *never* pushed publicly unless disclosure is explicitly permitted.
