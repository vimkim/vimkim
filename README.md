# Daehyun Kim (`vimkim`)

Database Engine Engineer at [CUBRID](https://github.com/CUBRID/cubrid) focused on C/C++ storage internals, WAL crash durability, buffer-pool concurrency, formal verification (TLA+ / Lean 4), and Rust systems tooling.

C++ · C · Rust · Python · Go · Linux

[CV (vimkim.dev)](https://vimkim.dev) · [Blog (blog.vimkim.dev)](https://blog.vimkim.dev)

## Production DBMS engineering

220+ merged pull requests and 381+ pull request reviews in [CUBRID/cubrid](https://github.com/CUBRID/cubrid) (1.4M-LOC C/C++ DBMS) since May 2024.

| Area | Highlights & measured impact |
| --- | --- |
| **Out-of-Row Overflow Storage (OOS)** | Led OOS architecture into `develop` ([#7990](https://github.com/CUBRID/cubrid/pull/7990), 183 files, +44.9K/-1.1K LOC) with 24-byte inline stubs, 3-tier `OOS_BESTSPACE_CACHE`, WAL recovery, HA, and TDE. Replaced reversible deletes with ADR-0008 postpone-only reclamation ([#8434](https://github.com/CUBRID/cubrid/pull/8434)) and chain reuse (`#8559`, `#8956`), cutting 8 KB `UPDATE` CPU instructions to `0.15x` (I/O) / `0.28x` (warm) while verifying 3 safety invariants and liveness in **TLA+**. |
| **WAL Crash Durability & Recovery** | Fixed a `logpb_flush_pages()` boundary condition ([#8642](https://github.com/CUBRID/cubrid/pull/8642), +2/-7 lines) eliminating `20/20` lost acknowledged commits under `SIGKILL` crash tests with unchanged `fsync`/commit rate. Restored permanent-volume `fsync` on checkpoints when `double_write_buffer_size=0` ([#7521](https://github.com/CUBRID/cubrid/pull/7521), verified via `strace`) and backported across 10.2–11.4. |
| **Buffer-Pool Concurrency** | Eliminated LRU frame leaks from refused conditional latches ([#8753](https://github.com/CUBRID/cubrid/pull/8753), `57–167 → 0` stranded frames out of 1,024) and resolved a 300s vacuum-vs-insert page-latch deadlock (`#8350`). |
| **Vector Search & SIMD** | Built `DB_TYPE_VECTOR`, SQL distance operators, and `CREATE VECTOR INDEX` DDL (`#5693`, `#6117`). Profiled `usearch` `metric_cos_gt` at >69% of `perf` CPU samples and enabled per-target AVX2 SIMD vectorization ([#6350](https://github.com/CUBRID/cubrid/pull/6350), verified via `objdump`). |
| **Formal Verification** | Executable **Lean 4** model, correctness proofs, and counterexamples verifying a CUBRID B-tree radix sort design ([cubrid-dev2-btree-radix-sort-lean-verification](https://github.com/vimkim/cubrid-dev2-btree-radix-sort-lean-verification)), alongside TLA+ safety and liveness verification for OOS reclamation. |

**Talks**: *Rebuilding a 10-Year Neovim Workflow for the Coding-Agent Era* (**VIMRC 2026**) · *Improving Large-Column Storage Architecture in CUBRID* (**CUBRID Engineering 2025**) — slides, videos, and full CV at [vimkim.dev](https://vimkim.dev).

## Selected projects

### Storage, binaries & systems tooling

| Project | What it helps with |
| --- | --- |
| [volmap-sqlite](https://github.com/vimkim/volmap-sqlite) · [volmap](https://github.com/vimkim/volmap) | Inspect SQLite and CUBRID volumes, pages, B-trees, overflow chains, and records offline through a TUI, CLI, or web viewer. |
| [simdscan](https://github.com/vimkim/simdscan) | Rust CLI (`crates.io`) that classifies SSE, AVX, and AVX-512 instructions in x86-64 binaries. |
| [cubrid-dev2-btree-radix-sort-lean-verification](https://github.com/vimkim/cubrid-dev2-btree-radix-sort-lean-verification) | Executable Lean 4 model, correctness proofs, and counterexamples for a CUBRID B-tree radix sort design. |
| [hc-commander](https://github.com/vimkim/hc-commander) · [work-tracker](https://github.com/vimkim/work-tracker) | Multi-agent `herdr-core` orchestrator (CLI, daemon, web UI, plugin host) and Rust SQLite WAL task ledger. |

### CUBRID SQL, CI & Jira developer tools

| Project | What it helps with |
| --- | --- |
| [csql-future](https://github.com/vimkim/csql-future) | Add searchable SQL history, schema-aware completion, and multiline editing to CSQL. |
| [cubrid-language-tools](https://github.com/vimkim/cubrid-language-tools) · [cubrid.nvim](https://github.com/vimkim/cubrid.nvim) · [cubrid-vscode](https://github.com/vimkim/cubrid-vscode) | Shared CUBRID SQL LSP/engine with highlighting, completion, and diagnostics in Neovim and VS Code (public alpha). |
| [cubrid-conf-tui](https://github.com/vimkim/cubrid-conf-tui) | Find and edit CUBRID `[common]` settings with fuzzy search and offline parameter metadata. |
| [cubrid-gha-monitor](https://github.com/vimkim/cubrid-gha-monitor) | Track CUBRID GitHub Actions runner queues and estimated job start and finish times. |
| [jql-tui](https://github.com/vimkim/jql-tui) | Build Jira queries with nested AND/OR groups, live JQL previews, and Korean explanations. |

### Colemak + Korean input stack

I maintain an OS-agnostic Colemak-for-programmers layout specification (`colemakp`) with global Windows/Linux implementations, plus dedicated Korean Dubeolsik IMEs with `Right Alt` switching.

| Project | What it helps with |
| --- | --- |
| [colemakp](https://github.com/vimkim/colemakp) | OS-agnostic ANSI-104 layout SSOT (`spec/colemakp.json`) with global Windows (`KbdLayerDescriptor` DLLs) and Linux (pure XKB) implementations. |
| [colemak-hangul-win](https://github.com/vimkim/colemak-hangul-win) | Native Windows TSF IME in Rust (4 immutable DLL variants) pairing Colemak / Colemakp with Korean Dubeolsik and `Right Alt` switching. |
| [colemak-hangul-linux](https://github.com/vimkim/colemak-hangul-linux) | Linux XKB layouts (`fcitx5` and `kime`) and Python/`uv` CLI pairing Colemak / Colemakp with Korean Dubeolsik and `Right Alt` switching. |

## How I work

- **Continuous intake & Herdr orchestration**: `daily-briefing` pulls **Company JIRA**, **GitHub**, and `work-tracker` into `hc-commander` (`hcc`), coordinating grouped `herdr-core` agent terminals with fail-closed policy guards, zero-token delta checks, and background supervision while keeping coordinator context lean.
- **`pwd`-scoped session memory**: `work-tracker` acts like `claude-mem` for deterministic task state—persisting per-directory status, notes, and history in SQLite WAL and injecting a resume brief on `startup | clear | compact` so fresh or compacted sessions continue seamlessly.
- **Single-server multi-env isolation**: `cubrid-worktree` and `cubrid-workenv` run parallel CUBRID branches on one Linux host by automatically allocating and reclaiming master/broker TCP ports, SysV shared memory (SHM), socket paths, install prefixes, and databases per worktree.
- **Closed-loop PR, comment-fix, CI & issue escalation**: dedicated skills, CLIs, and `systemd --user` daemons handle review-comment fixes, CI failure triage, HITL bug escalation to **Company JIRA**, **Discord** notifications, and gated merges.
- **Self-improving failure ledger & rule-to-code contract**: `failure-tracker` deduplicates recurring workflow, skill, hook, and tool failures so parallel `improve-failures` workers claim and fix root causes, while `my-cubrid-workflow` detects rule drift via `sync-lock.toml` SHA-256 digests.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-overview-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/workflow-overview-light.svg">
  <img alt="CLI-First Multi-Agent, Continuous Intake, and HITL Delivery Architecture" src="assets/workflow-overview-light.svg">
</picture>

*Architecture overview: external sources and doc repos, `daily-briefing` intake, `work-tracker` `pwd` session memory, `cubrid-workenv` single-host isolation, `hc-commander` orchestration, the PR/comment/CI/Discord/HITL loop, and `failure-tracker` self-improvement. Read the full deep dive in [docs/workflow.md](docs/workflow.md).*

### Workflow tools & daemons

| Tool | Type | Stage | What it does |
| --- | --- | --- | --- |
| [my-cubrid-workflow](https://github.com/vimkim/my-cubrid-workflow) *(private)* | Rules · Daemons | Intake / Rules | Habit rules (`sync-lock.toml` drift checks) plus `daily-briefing` intake and merge-handoff daemons. |
| [work-tracker](https://github.com/vimkim/work-tracker) | CLI · Web | Memory | Persists `pwd`-scoped task state in SQLite WAL and injects resume briefs on `startup` / `clear` / `compact`. |
| [hc-commander](https://github.com/vimkim/hc-commander) | CLI · Daemon · Web · Skill | Orchestration | `hcc` CLI, background supervision daemon, status web UI, and plugin host for orchestrating `herdr-core` agent terminals. |
| [cubrid-worktree](https://github.com/vimkim/cubrid-worktree) | CLI · Skill | Isolation | Manages ticket-first CUBRID Git worktrees, PR review checkouts, and Herdr workspaces/tabs. |
| [cubrid-workenv](https://github.com/vimkim/cubrid-workenv) | CLI | Isolation | Allocates and reclaims per-worktree TCP ports, SysV SHM keys, install prefixes, and DBs on one host. |
| [my-cubrid-skills](https://github.com/vimkim/my-cubrid-skills) · [my-skills](https://github.com/vimkim/my-skills) | Skills | Workflows | Reusable AI agent skills for CUBRID PR/CI/JIRA workflows, code review, work tracking, and handoffs. |
| [cubrid-xref](https://github.com/vimkim/cubrid-xref) | CLI | Intake / PR | Cached two-way lookup between CUBRID GitHub PRs (engine & testcase repos) and CBRD JIRA issues. |
| [cubrid-pr-flow](https://github.com/vimkim/cubrid-pr-flow) *(private)* | Daemon | PR / Review | Orchestrates review state, worker comment-fix loops, CI AND-Join gates, and confirmed follow-ups. |
| [gh-pr-comments-fetch](https://github.com/vimkim/gh-pr-comments-fetch) | CLI | PR / Review | Exports inline review comments, review summaries, and discussion threads into context-rich Markdown. |
| [cubrid-ci-watch](https://github.com/vimkim/cubrid-ci-watch) | Daemon · CLI | CI | Tracks requested CUBRID `gha-ci` runs in a local SQLite ledger for downstream triage and alerts. |
| [cubrid-ci](https://github.com/vimkim/cubrid-ci) | CLI | CI | Inspects PR status and collects exact-commit GitHub Actions evidence for test failure analysis. |
| [cubrid-tc-chronicle](https://github.com/vimkim/cubrid-tc-chronicle) · [cubrid-tc-registry](https://github.com/vimkim/cubrid-tc-registry) | CLI · Web | CI Triage | Traces testcase failure history across commits and stores curated failure signatures and known-issue rules. |
| [cubrid-tc-health](https://github.com/vimkim/cubrid-tc-health) *(private)* | Daemon · CLI · Skill | CI Triage | Surfaces per-commit confirmed failing, flaky, and repeated CUBRID testcases with tracking issues via web, REST API, CLI, and skill. |
| [cubrid-jira](https://github.com/vimkim/cubrid-jira) · [cubrid-jira-duplicate](https://github.com/vimkim/cubrid-jira-duplicate) | CLI | JIRA | Searches/publishes Company JIRA issues and ranks duplicates before filing new bugs. |
| [hermes-notify](https://github.com/vimkim/hermes-notify) | Daemon | Notify | Idempotent SQLite outbox that routes deduped CI/PR status cards with Actions URLs to Discord. |
| [failure-tracker](https://github.com/vimkim/failure-tracker) | CLI | Self-Improve | SQLite failure ledger for deduplicating recurring workflow/skill/tool errors so parallel workers can claim and fix root causes. |

<img width="2482" height="1547" alt="image" src="https://github.com/user-attachments/assets/7f0f06dc-3c3f-49fa-8365-9380e1991dc0" />

*My daily workspace: project spaces on the left, the active agent session on the right.*

## All projects

<details>
<summary>Browse the full project catalog</summary>

Dates show the latest commit on each project's default branch (UTC), refreshed weekly.

### Colemak + Korean input (colemakp)

- [colemakp](https://github.com/vimkim/colemakp) <sub>updated 2026-12-30</sub> — OS-agnostic ANSI-104 keyboard layout SSOT with global Windows and Linux implementations (no AltGr or IME toggle)
- [colemak-hangul-win](https://github.com/vimkim/colemak-hangul-win) <sub>updated 2026-12-30</sub> — Native Windows TSF IME in Rust offering Colemak and Colemakp layouts with Korean Dubeolsik and Right Alt switching
- [colemak-hangul-linux](https://github.com/vimkim/colemak-hangul-linux) <sub>updated 2026-12-30</sub> — Linux XKB layouts (`fcitx5` and `kime`) and Python/`uv` CLI pairing Colemak and Colemakp with Korean Dubeolsik and Right Alt switching

### Storage inspectors (Volmap)

- [volmap](https://github.com/vimkim/volmap) <sub>updated 2026-12-29</sub> — Read-only offline explorer for CUBRID volumes, pages, files, and records through a TUI, CLI, and web viewer
- [volmap-sqlite](https://github.com/vimkim/volmap-sqlite) <sub>updated 2026-12-30</sub> — Read-only SQLite storage inspector with a page atlas, schema flow, and B-tree and overflow inspection

### CUBRID SQL shell, LSP & editors

- [csql-future](https://github.com/vimkim/csql-future) <sub>updated 2026-12-29</sub> — Adds persistent searchable history, schema-aware completion, and multiline editing to CUBRID's CSQL client
- [cubrid-language-tools](https://github.com/vimkim/cubrid-language-tools) <sub>updated 2026-12-29</sub> — Shared CUBRID SQL completion and syntax-checking engine with library, CLI, and LSP interfaces
- [cubrid.nvim](https://github.com/vimkim/cubrid.nvim) <sub>updated 2026-12-29</sub> — Neovim plugin for CUBRID SQL syntax highlighting, indentation, completion, and diagnostics
- [cubrid-vscode](https://github.com/vimkim/cubrid-vscode) <sub>updated 2026-12-29</sub> — Public alpha VS Code extension for CUBRID SQL highlighting, indentation, completion, and diagnostics through the shared language server

### CUBRID CI & testcase triage

- [cubrid-ci](https://github.com/vimkim/cubrid-ci) <sub>updated 2026-12-30</sub> — Reports CUBRID pull-request status and collects exact-commit GitHub Actions evidence for `test_medium`, `test_sql`, and `test_shell` analysis
- [cubrid-ci-watch](https://github.com/vimkim/cubrid-ci-watch) <sub>updated 2026-12-29</sub> — Tracks requested CUBRID `gha-ci` runs in a local SQLite ledger without triggering, cancelling, or notifying
- [cubrid-gha-monitor](https://github.com/vimkim/cubrid-gha-monitor) <sub>updated 2026-12-29</sub> — Local dashboard for CUBRID GitHub Actions jobs, runner queues, and estimated start and finish times
- [cubrid-qahome](https://github.com/vimkim/cubrid-qahome) <sub>updated 2026-11-28</sub> — Python CLI for authenticated fetching and offline parsing of CUBRID QA portal pages (private)
- [cubrid-tc-chronicle](https://github.com/vimkim/cubrid-tc-chronicle) <sub>updated 2026-12-29</sub> — CLI and read-only web UI for searching testcase failure history across CUBRID commits and GitHub Actions runs
- [cubrid-tc-health](https://github.com/vimkim/cubrid-tc-health) <sub>updated 2026-12-29</sub> — Web dashboard, REST API, CLI, and agent skill tracking per-commit confirmed failing, flaky, and repeated CUBRID testcases (private)
- [cubrid-tc-registry](https://github.com/vimkim/cubrid-tc-registry) <sub>updated 2026-12-30</sub> — Curated per-testcase CI knowledge for CUBRID: failure signatures, issue links, notes, and human-approved known-issue rules
- [cubrid-test-ai-reporter](https://github.com/vimkim/cubrid-test-ai-reporter) <sub>updated 2026-03-23</sub> — AI-powered test result reporter for CUBRID

### CUBRID PR, JIRA & Teams automation

#### PR & JIRA

- [cubrid-dev2-pr](https://github.com/vimkim/cubrid-dev2-pr) <sub>updated 2026-12-29</sub> — CLI/TUI for tracking open CUBRID Dev2 teammate PRs with approval progress and review state
- [cubrid-jira](https://github.com/vimkim/cubrid-jira) <sub>updated 2026-12-29</sub> — Provides `cubrid-jira-search` utility for AI agent skills and automation
- [cubrid-jira-duplicate](https://github.com/vimkim/cubrid-jira-duplicate) <sub>updated 2026-12-29</sub> — Ranks possible duplicate and related CUBRID Jira issues before you file a new one
- [cubrid-pr-flow](https://github.com/vimkim/cubrid-pr-flow) <sub>updated 2026-12-30</sub> — Background PR orchestrator that chains code review, CI, failure analysis, and confirmed follow-up actions (private)
- [cubrid-xref](https://github.com/vimkim/cubrid-xref) <sub>updated 2026-12-29</sub> — Cached two-way lookup between CUBRID GitHub PRs (engine and testcase repos) and CBRD JIRA issues
- [my-cubrid-prs](https://github.com/vimkim/my-cubrid-prs) <sub>updated 2026-12-29</sub> — Dashboard and CLI showing whose turn each open CUBRID PR is across CI, reviewers, and author (private)

#### Dev2 Teams bots & calendar

- [cubrid-dev2-pr-calendar](https://github.com/vimkim/cubrid-dev2-pr-calendar) <sub>updated 2026-12-29</sub> — Combines Teams PR review deadlines and GitHub review activity in a shared calendar (private)
- [cubrid-teams-automation](https://github.com/vimkim/cubrid-teams-automation) <sub>updated 2026-12-29</sub> — Headless Playwright CLI runtime for reading Teams channels into SQLite/Markdown reports and posting verified thread replies (private)
- [cubrid-teams-dev2-vimkim-bot](https://github.com/vimkim/cubrid-teams-dev2-vimkim-bot) <sub>updated 2026-12-16</sub> — Personal CLI for reading Teams channels and posting thread replies with mentions and links (private)
- [cubrid-teams-dev2bot](https://github.com/vimkim/cubrid-teams-dev2bot) <sub>updated 2026-12-29</sub> — Sends PR review, expense, and meeting reminders in Teams on Korean working days (private)

### CUBRID build, worktree, ops & debugging

#### Worktree & build isolation

- [cubrid-build-coordinator](https://github.com/vimkim/cubrid-build-coordinator) <sub>updated 2026-12-29</sub> — Coordinates CUBRID builds and defers installation while an installation prefix is in use
- [cubrid-workenv](https://github.com/vimkim/cubrid-workenv) <sub>updated 2026-12-29</sub> — Prepares dedicated CUBRID installations and separate runtime resources for each source worktree
- [cubrid-worktree](https://github.com/vimkim/cubrid-worktree) <sub>updated 2026-12-30</sub> — Ticket-first CLI for managing CUBRID Git worktrees, PR review checkouts, build preparation, and Herdr workspaces/tabs
- [my-cubrid-dev-containers](https://github.com/vimkim/my-cubrid-dev-containers) <sub>updated 2025-02-19</sub> — Dev Containers for CUBRID development
- [my-cubrid-justfiles](https://github.com/vimkim/my-cubrid-justfiles) <sub>updated 2026-07-15</sub> — Personal per-ticket CUBRID justfiles (private)

#### Config, HA & diagnostics

- [cubrid-bench-tune](https://github.com/vimkim/cubrid-bench-tune) <sub>updated 2026-12-29</sub> — Reversible Linux kernel and hardware tuning CLI for CUBRID benchmarking with JSON snapshot restore
- [cubrid-conf-tui](https://github.com/vimkim/cubrid-conf-tui) <sub>updated 2026-12-29</sub> — Terminal editor for CUBRID `[common]` settings, with fuzzy search, offline parameter metadata, and validated edits where supported
- [cubrid-ha-oneclick](https://github.com/vimkim/cubrid-ha-oneclick) <sub>updated 2025-12-10</sub> — One-click CUBRID HA setup
- [cubrid-logtopbind-rs](https://github.com/vimkim/cubrid-logtopbind-rs) <sub>updated 2026-12-29</sub> — CLI utility that rebinds CUBRID broker logs
- [cubrid-memmondiff](https://github.com/vimkim/cubrid-memmondiff) <sub>updated 2026-12-29</sub> — CLI utility for diffing memmon dumps

#### Dev2 server & observability

- [cubrid-dev2-custom-watchdog](https://github.com/vimkim/cubrid-dev2-custom-watchdog) <sub>updated 2026-12-08</sub> — Custom SSH and systemd watchdog guard for the dev2 server (private)
- [cubrid-dev2-pid-io-observability](https://github.com/vimkim/cubrid-dev2-pid-io-observability) <sub>updated 2026-07-02</sub> — PID/process/cgroup-level I/O observability toolkit for dev2 incident attribution (private)
- [cubrid-dev2-server](https://github.com/vimkim/cubrid-dev2-server) <sub>updated 2026-12-29</sub> — Dev server environment setup for CUBRID development
- [cubrid-dev2-site](https://github.com/vimkim/cubrid-dev2-site) <sub>updated 2026-12-29</sub> — Portal listing local dev server web tools with live HTTP health status (private)
- [cubrid-dev2-sos](https://github.com/vimkim/cubrid-dev2-sos) <sub>updated 2026-12-29</sub> — Dev server telemetry dashboard with 24-hour resource trends, host protection checks, and benchmark readiness verdicts (private)
- [cubrid-remote-bench](https://github.com/vimkim/cubrid-remote-bench) <sub>updated 2026-12-29</sub> — Tailscale-ready Linux daemon and CLI (`rbox`) for remote CUBRID builds, benchmarks, worktree sync, and headless agents

### CUBRID OOS project suite

- [cubrid-oos-context](https://github.com/vimkim/cubrid-oos-context) <sub>updated 2026-12-30</sub> — Authoritative CUBRID OOS project context docs consumed by AI agent skills
- [cubrid-oos-search](https://github.com/vimkim/cubrid-oos-search) <sub>updated 2026-03-30</sub> — Semantic search over the CUBRID OOS knowledge vault (LlamaIndex + ChromaDB)
- [cubrid-oos-test](https://github.com/vimkim/cubrid-oos-test) <sub>updated 2026-06-15</sub> — Simple test framework (just + shell automation) for CUBRID OOS project
- [cubrid-oos-vault](https://github.com/vimkim/cubrid-oos-vault) <sub>updated 2026-04-01</sub> — CUBRID OOS knowledge vault published as a Quartz digital garden

### CUBRID docs, scripts & workflow rules

- [cubrid-dev2-btree-radix-sort-lean-verification](https://github.com/vimkim/cubrid-dev2-btree-radix-sort-lean-verification) <sub>updated 2026-12-30</sub> — Executable Lean 4 model, correctness proofs, and counterexamples verifying a CUBRID B-tree radix sort design
- [my-cubrid](https://github.com/vimkim/my-cubrid) <sub>updated 2026-12-30</sub> — CUBRID-related utility scripts and settings (private)
- [my-cubrid-docs](https://github.com/vimkim/my-cubrid-docs) <sub>updated 2026-12-30</sub> — Personal knowledge base of CUBRID design notes and architecture docs
- [my-cubrid-doxygen](https://github.com/vimkim/my-cubrid-doxygen) <sub>updated 2025-09-15</sub> — Personal Doxygen config for CUBRID source
- [my-cubrid-jira](https://github.com/vimkim/my-cubrid-jira) <sub>updated 2026-12-30</sub> — CUBRID JIRA issues and drafts in Markdown (private)
- [my-cubrid-page-buffer-seminar](https://github.com/vimkim/my-cubrid-page-buffer-seminar) <sub>updated 2026-12-29</sub> — Bilingual CUBRID page-buffer seminar, English maintainer guide, and source-grounded evidence
- [my-cubrid-wiki](https://github.com/vimkim/my-cubrid-wiki) <sub>updated 2026-12-29</sub> — Korean CUBRID architecture wiki, web viewer, periodic CodeWiki updater, study cards, and agent skill (private)
- [my-cubrid-workflow](https://github.com/vimkim/my-cubrid-workflow) <sub>updated 2026-12-30</sub> — Single source of truth for personal CUBRID work habits, `sync-lock.toml` drift checks, and tracked automations (private)

### AI agent orchestration & workflow

#### Herdr orchestration, memory & alerts

- [failure-tracker](https://github.com/vimkim/failure-tracker) <sub>updated 2026-12-29</sub> — SQLite ledger and CLI for tracking recurring workflow, skill, hook, and tool failures so parallel agents can fix root causes structurally
- [hc-commander](https://github.com/vimkim/hc-commander) <sub>updated 2026-12-30</sub> — Orchestration CLI (`hcc`), background supervision daemon, status web UI (`hcc-web`), and plugin host for `herdr-core` agent terminals
- [hc-commander-cubrid](https://github.com/vimkim/hc-commander-cubrid) <sub>updated 2026-12-30</sub> — CUBRID workflow plugin for `hc-commander` adding policy guards, CI patrol signals, provisioners, and close gates (private)
- [herdr-next-to-current](https://github.com/vimkim/herdr-next-to-current) <sub>updated 2026-12-29</sub> — Python helper for creating adjacent Herdr Spaces and interactively reordering workspaces
- [hermes-notify](https://github.com/vimkim/hermes-notify) <sub>updated 2026-12-29</sub> — Shared Discord outbox, kind-based channel router, and standalone `cubrid-ci-watch` event notifier
- [work-tracker](https://github.com/vimkim/work-tracker) <sub>updated 2026-12-30</sub> — Agent-friendly status ledger for parallel and long-running work (Rust CLI + read-only dashboard)

#### Agent skills & interactive helpers

- [claude-code-docs](https://github.com/vimkim/claude-code-docs) <sub>updated 2026-04-13</sub> — Claude Code study logs and references
- [docserve](https://github.com/vimkim/docserve) <sub>updated 2026-12-29</sub> — Serve AI-generated HTML and Markdown from an SSH server with automatic port selection, document navigation, and file/content search
- [gh-pr-comments-fetch](https://github.com/vimkim/gh-pr-comments-fetch) <sub>updated 2026-12-29</sub> — Export GitHub pull request comments into context-rich Markdown for AI-assisted review workflows
- [grill-tui](https://github.com/vimkim/grill-tui) <sub>updated 2026-12-29</sub> — Terminal worksheet for quickly answering numbered AI questions and copying the responses back to chat
- [learn-with-interview](https://github.com/vimkim/learn-with-interview) <sub>updated 2026-12-29</sub> — Claude Code plugin that turns technical papers and docs into scored Socratic study drills
- [lsp-cli](https://github.com/vimkim/lsp-cli) <sub>updated 2025-12-31</sub> — CLI LSP client for simple querying and LLM automation (WIP)
- [my-cubrid-formal-verification-skills](https://github.com/vimkim/my-cubrid-formal-verification-skills) <sub>updated 2026-12-29</sub> — Formal verification agent skills checking engine invariants directly against a CUBRID checkout (private)
- [my-cubrid-skills](https://github.com/vimkim/my-cubrid-skills) <sub>updated 2026-12-30</sub> — AI agent skills for CUBRID development (JIRA lookup, PR review, CI failure analysis, test creation, and more)
- [my-skills](https://github.com/vimkim/my-skills) <sub>updated 2026-12-30</sub> — General-purpose Codex and Claude Code skills for work tracking, PR reviews, documentation, and handoffs

### Terminal TUIs, CLIs & libraries

#### File, diff & multiplexer TUIs

- [dirpick](https://github.com/vimkim/dirpick) <sub>updated 2026-12-29</sub> — Rust TUI for file, directory, and content search with syntax previews, shell navigation, and editor integration
- [lazydiff-py](https://github.com/vimkim/lazydiff-py) <sub>updated 2025-08-18</sub> — Interactive diff/patch TUI for two directories (WIP)
- [patchers](https://github.com/vimkim/patchers) <sub>updated 2026-12-29</sub> — TUI for interactively reviewing and slicing large diff/patch files
- [pathfinder-tui](https://github.com/vimkim/pathfinder-tui) <sub>updated 2026-12-29</sub> — Rust TUI (`pafi`) for finding file paths and `path:line` references and copying them to the clipboard for AI prompts
- [shell-live-complete](https://github.com/vimkim/shell-live-complete) <sub>updated 2026-12-30</sub> — Nushell-like live-filtering Carapace completion for Bash (minimal `ble.sh` or `fzf` fallback) and Zsh (`zsh/complist`)
- [zellij-new-tab-next-to-current](https://github.com/vimkim/zellij-new-tab-next-to-current) <sub>updated 2026-12-29</sub> — Zellij plugin to open new tabs next to the current tab

#### Jira & Git utilities

- [jql-tui](https://github.com/vimkim/jql-tui) <sub>updated 2026-12-29</sub> — Terminal Jira query builder with nested AND/OR groups, live JQL and Korean explanations, saved queries, and OSC 52 clipboard support
- [markdown-to-jira-confluence-online](https://github.com/vimkim/markdown-to-jira-confluence-online) <sub>updated 2025-01-09</sub> — Convert Markdown to Jira Confluence Wiki Markup online, powered by Rust and WASM
- [my-git-utils](https://github.com/vimkim/my-git-utils) <sub>updated 2026-12-29</sub> — Personal Git command-line utilities (`git-log`, `git-log-pick`, and `git-log-pr`)

#### Systems, libraries & research

- [cpuperf-tui](https://github.com/vimkim/cpuperf-tui) <sub>updated 2026-12-29</sub> — CLI and Textual TUI to inspect, plan, verify, and apply Linux CPU frequency policy across TuneD, `cpupower`, and `sysfs`
- [cubrid-rust](https://github.com/vimkim/cubrid-rust) <sub>updated 2026-12-29</sub> — Experimental Rust rewrite of CUBRID targeting native storage format, client, and regression compatibility (private)
- [depthlog-cpp](https://github.com/vimkim/depthlog-cpp) <sub>updated 2026-01-21</sub> — Depth logging library in C++
- [depthlog-rust](https://github.com/vimkim/depthlog-rust) <sub>updated 2026-01-16</sub> — Depth logging library in Rust (WIP)
- [forticlient-ipsec-cli](https://github.com/vimkim/forticlient-ipsec-cli) <sub>updated 2026-12-29</sub> — Windows headless CLI wrapper for FortiClient IKEv2 IPsec VPN tunnels via the official COM Automation API
- [ledtui](https://github.com/vimkim/ledtui) <sub>updated 2026-12-29</sub> — Go TUI and CLI for controlling MSI Mystic Light motherboard ARGB headers over Linux `hidraw`
- [my-docs](https://github.com/vimkim/my-docs) <sub>updated 2026-12-29</sub> — Technical guides on Linux performance, code analysis, and development workflows
- [playground](https://github.com/vimkim/playground) <sub>updated 2026-10-31</sub> — Terminal dodge games in Go, Python, and Rust, plus Go and Rust concurrency examples
- [simdscan](https://github.com/vimkim/simdscan) <sub>updated 2026-12-30</sub> — Rust CLI that classifies SSE, AVX, and AVX-512 instructions in x86-64 binaries
- [skewness-horizon-revisited](https://github.com/vimkim/skewness-horizon-revisited) <sub>updated 2026-12-29</sub> — Immutable 2017 McGill finance research archive paired with a 2026 SQLite + DuckDB revalidation of U.S. stock return skewness across investment horizons

### Dotfiles, desktop & personal sites

- [blog](https://github.com/vimkim/blog) <sub>updated 2026-12-29</sub> — Bilingual Korean and English technical blog built with Astro 5 and deployed to GitHub Pages
- [dotfiles](https://github.com/vimkim/dotfiles) <sub>updated 2026-12-30</sub> — Personal Linux dotfiles managed with chezmoi for Nushell, Zsh, terminal tools, and shared scripts
- [dotfiles-windows](https://github.com/vimkim/dotfiles-windows) <sub>updated 2026-12-30</sub> — Windows-native dotfiles managed with chezmoi without requiring Bash or WSL
- [vimkim.github.io](https://github.com/vimkim/vimkim.github.io) <sub>updated 2026-12-29</sub> — Static bilingual CV site (`vimkim.dev`) compiled from a single validated YAML source
- [wallpaper-deliberate-practice](https://github.com/vimkim/wallpaper-deliberate-practice) <sub>updated 2026-12-30</sub> — Per-monitor pixel-exact HTML/CSS wallpaper renderer and Windows desktop/lock-screen applier

### Deprecated projects

CUBRID CI is moving away from CircleCI; the older Markdown uploader is also deprecated.

- [codex-view](https://github.com/vimkim/codex-view) <sub>updated 2026-10-22</sub> — Deprecated; use [herdr](https://github.com/herdrdev/herdr) and [herdr-web-ui](https://github.com/devswha/herdr-web-ui) instead to manage and view agent sessions
- [cubrid-circleci-failcases-fetcher](https://github.com/vimkim/cubrid-circleci-failcases-fetcher) <sub>updated 2026-03-25</sub> — CircleCI fail cases fetcher for CUBRID
- [cubrid-ini-fzf](https://github.com/vimkim/cubrid-ini-fzf) <sub>updated 2026-10-22</sub> — Deprecated; use [cubrid-conf-tui](https://github.com/vimkim/cubrid-conf-tui) instead. The replacement currently edits `[common]`; broader section support is planned
- [herdr-commander](https://github.com/vimkim/herdr-commander) <sub>updated 2026-12-21</sub> — Deprecated; use [hc-commander](https://github.com/vimkim/hc-commander) instead for `herdr-core` (`hc`) multi-agent orchestration
- [icsql-rs](https://github.com/vimkim/icsql-rs) <sub>updated 2025-10-19</sub> — Archived interactive CSQL prototype in Rust; use [csql-future](https://github.com/vimkim/csql-future) instead (private)
- [md-to-jira-uploader](https://github.com/vimkim/md-to-jira-uploader) <sub>updated 2026-10-22</sub> — Markdown to JIRA uploader for jira.cubrid.org

</details>

<details open>
<summary>Notes and influences</summary>

> "What I cannot create, I do not understand" — Richard Feynman

- [How Neovim helped improve my productivity](https://kaustubhpatange.medium.com/how-neovim-helped-improve-my-productivity-4214dd099340)
- [Vim As Your Editor](https://www.youtube.com/watch?v=X6AR2RMB5tE&list=PLm323Lc7iSW_wuxqmKx_xxNtJC_hJbQ7R)
- [Before AI: my previous terminal setup](https://github.com/user-attachments/assets/89eb7758-6d95-47ed-8091-48a2f5444961)

</details>

<details open>
<summary>Contribution activity</summary>

![3D GitHub contribution graph](profile-3d-contrib/profile-night-green.svg)

</details>

## Contact

[kimdhyungg@gmail.com](mailto:kimdhyungg@gmail.com) · [vimkim.dev](https://vimkim.dev) · [blog.vimkim.dev](https://blog.vimkim.dev)
