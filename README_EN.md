# Antigravity Global Rules · Lightweight Dual Editions (`GEMINI.md`)

<p align="center">
  <img src="https://img.shields.io/badge/Antigravity-GEMINI.md%20%2F%20AGENTS.md-2ea44f" alt="Antigravity Global Rules" />
  <img src="https://img.shields.io/badge/Context-~600--700%20Tokens-6f42c1" alt="Lightweight Context" />
  <img src="https://img.shields.io/badge/Editions-With%20Codex%20%7C%20Standard-0071E3" alt="Dual Editions" />
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | <strong>English</strong>
</p>

Two battle-tested, **low-overhead (~600–700 tokens), zero-bloat** global rule presets for **Google Antigravity** (`~/.gemini/config/GEMINI.md`). Designed for daily engineering, restrained UI design, cross-platform macOS/Windows media & AIGC production safety, and multilingual repository workflows—without forcing slow background browser sweeps or bloated HTML artifacts on every turn.

> **Note:** Both downloadable rule files under `rules/` are written in **Simplified Chinese** (targeting Simplified Chinese communication and documentation workflows).

This repository ships **two companion editions**:

1. **With Codex CLI Cross-Review Edition (8 rules · [`rules/GEMINI.with-codex.md`](./rules/GEMINI.with-codex.md))** — Adds confirmation-gated Codex CLI code review for medium/high-complexity changes so the agent **always asks via an interactive confirmation dialog before running `codex review`**.
2. **Standard Edition without Codex CLI (7 rules · [`rules/GEMINI.standard.md`](./rules/GEMINI.standard.md))** — Zero external CLI dependencies. Focuses purely on language & naming conventions, recommended decision options, direct non-sycophantic feedback, interactive secret/config scripts, restrained UI copy, read-only source media safety, and multilingual sync prompts.

---

## Edition Comparison

| Feature | With Codex Review ([View](./rules/GEMINI.with-codex.md) · [Raw Download](https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.with-codex.md)) | Standard Edition ([View](./rules/GEMINI.standard.md) · [Raw Download](https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.standard.md)) |
| :--- | :--- | :--- |
| **Rule Count** | **8 Rules** | **7 Rules** |
| **Always-On Context Cost** | ~`650–700 tokens` (well under the `24 KB` per-file cap) | ~`500–550 tokens` |
| **External CLI Required** | Local `codex` CLI signed in (tested with `codex-cli 0.179.0`) | **None (0 external dependencies)** |
| **Cross-Model Code Review** | Confirmation modal before high-complexity delivery → `codex review` → verify & fix P0/P1/P2 | Not included |
| **Daily Latency Impact** | Virtually zero (Codex runs only after explicit confirmation) | Zero extra tool latency |
| **Best For** | Developers running Antigravity alongside ChatGPT / Codex CLI | Any Antigravity user wanting a fast, drop-in global ruleset |

---

## Workflow & Trigger Architecture

```mermaid
flowchart LR
    subgraph G1["① Always-On Lightweight Rules (Zero Extra Tool Latency)"]
        R1["Simplified Chinese & Natural Naming"]
        R2["Decision Options w/ Recommendation"]
        R3["Direct Critique · No Sycophancy"]
        R4["Restrained UI Copy · Real Context"]
        R5["Read-Only Raw Media · UTF-8 LF"]
        R6["Multilingual Sync Reminders"]
    end

    subgraph G2["② On-Demand Triggers"]
        CFG["Multi-Field .env / Secret Setup"] --> SCRIPT["Interactive Setup Script + chmod 600 + Check"]
        CODE["Code Change Complexity Check"] --> CHK{"≥3 Files or Core/High-Risk?"}
    end

    subgraph G3["③ Codex CLI Cross-Review (With-Codex Edition Only)"]
        ASK["Confirmation Modal<br/>Run Review / Skip"]
        RUN["codex review --uncommitted<br/>or --base branch"]
        FIX["Verify & Fix P0/P1/P2<br/>Re-run Checks & Tests"]
        DONE["Deliver Result"]
    end

    G1 --> G2
    CHK -- "No (Light Edit)" --> DONE
    CHK -- "Yes (Triggered)" --> ASK
    ASK -- "Confirmed" --> RUN
    ASK -- "Skipped" --> DONE
    RUN --> FIX
    FIX --> DONE
```

---

## Rule Breakdown

| Module | Core Behavior | With Codex | Standard |
| :--- | :--- | :---: | :---: |
| **Language & Naming** | Simplified Chinese replies, comments, docstrings, and plans; concise Chinese titles/filenames while preserving code identifiers, multilingual external docs (`README_EN.md`, `en.js`), and shot/asset IDs (`EP01_S02`) | Rule 1 | Rule 1 |
| **Decision Recommendations** | Whenever presenting multiple choices, explicitly mark one **Recommended** option with a concise rationale (benefit, risk, or cost) | Rule 2 | Rule 2 |
| **Direct & Non-Sycophantic** | No hollow praise or blind agreement; surface logical flaws, data risks, or better alternatives directly and neutrally | Rule 3 | Rule 3 |
| **Codex CLI Cross-Review** | Evaluate only on medium/high-complexity changes; **never run silently**—always confirm via modal first, then run `codex review` and fix valid P0/P1/P2 issues (falls back to local `git diff` review if offline) | Rule 4 | — |
| **Interactive Config Scripts** | For multi-field `.env`, tokens, or cross-machine configs, provide a ready-to-run interactive script (masked secrets, keep-existing on Enter, `chmod 600`, post-save check); handle 1–2 simple non-sensitive values directly in chat | Rule 5 | Rule 4 |
| **Restrained UI Copy** | Keep UI density minimal; tuck supplementary explanations into `i` popovers while keeping destructive warnings, read-only notices, and validation errors visible; forbid placeholder/test copy | Rule 6 | Rule 5 |
| **Source Media & Encoding** | Keep raw camera media (`.RSV`/`.MP4`/RAW), reference stills, and frozen prompt packs strictly read-only; default cross-platform Mac/Windows handoff text files to UTF-8 (no BOM) + LF | Rule 7 | Rule 6 |
| **Multilingual Sync Prompt** | In bilingual/multilingual repos, ask whether to sync other language files after core Chinese edits rather than silently skipping or overwriting them | Rule 8 | Rule 7 |

---

## Quick Start

### Option A — Paste in Antigravity UI (Easiest)

1. Open your preferred edition ([With Codex](./rules/GEMINI.with-codex.md) or [Standard](./rules/GEMINI.standard.md)) and copy its content.
2. In Antigravity, open **`Customizations → Installed → Rules`** from the left sidebar.
3. Open your global rules file (`~/.gemini/config/GEMINI.md`), paste, save, and start a new conversation.

### Option B — One-Line Terminal Install (Auto-Backs Up Existing `GEMINI.md`)

**macOS / Linux (Bash / Zsh):**

```bash
# 1. Back up existing global rules if present
mkdir -p ~/.gemini/config
[ -f ~/.gemini/config/GEMINI.md ] && cp ~/.gemini/config/GEMINI.md ~/.gemini/config/GEMINI.md.bak

# 2. Choose one edition — With Codex CLI Cross-Review:
curl -fsSL https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.with-codex.md \
  -o ~/.gemini/config/GEMINI.md

# Or Standard Edition (no Codex CLI):
# curl -fsSL https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.standard.md \
#   -o ~/.gemini/config/GEMINI.md
```

**Windows (PowerShell):**

```powershell
$Dir = "$HOME\.gemini\config"
$Target = "$Dir\GEMINI.md"
New-Item -ItemType Directory -Force -Path $Dir | Out-Null
if (Test-Path $Target) { Copy-Item $Target "$Target.bak" -Force }

# With Codex edition (replace GEMINI.with-codex.md with GEMINI.standard.md for Standard edition)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/simonzhang-film/antigravity-global-rules/main/rules/GEMINI.with-codex.md" `
  -OutFile $Target
```

### Prerequisite Check (With-Codex Edition)

If you install `GEMINI.with-codex.md`, verify that `codex` is on your `PATH` and authenticated:

```bash
codex --version
codex login status
```

---

## Design Rationale & Trade-Offs

> **Why omit forced auto-preview servers, mandatory dual-viewport checks, forced HTML artifacts, and mandatory full-state mockups from global rules?**
> - **Heavy actions—not rule text—cause slowdowns:** A ~650-token ruleset barely affects prompt latency (especially with prefix caching), whereas automatically spawning browser subagents or emitting 300–600 lines of standalone HTML on every edit adds 20–120s and heavy output tokens. Keeping global rules lean ensures zero overhead on backend, CLI, media, and scripting tasks; request previews or dashboards explicitly when needed.
> - **Single global file prevents drift:** Antigravity merges rules across `~/.gemini/config/GEMINI.md` and `AGENTS.md`. Keeping everything consolidated inside `~/.gemini/config/GEMINI.md` avoids duplicate context usage and out-of-sync edits.
> - **Explicit control over Codex quota:** Gating `codex review` behind a confirmation modal ensures you decide when to spend external review time and quota—never triggered silently on minor edits.

---

## Repository Structure

```text
antigravity-global-rules/
├── rules/
│   ├── GEMINI.with-codex.md    # With Codex CLI Cross-Review Edition (8 rules)
│   └── GEMINI.standard.md      # Standard Edition without Codex CLI (7 rules)
├── .github/
│   └── FUNDING.yml             # Sponsor configuration
├── README.md                   # Primary README (Simplified Chinese)
├── README_EN.md                # English README (this file)
├── .gitignore
└── LICENSE                     # MIT License
```

---

## License & Acknowledgments

Released under the [MIT License](./LICENSE). Crafted and verified by `simonzhang-film` in collaboration with **Gemini / Google Antigravity**.
