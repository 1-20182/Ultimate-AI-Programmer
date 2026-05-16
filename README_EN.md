# Ultimate AI Programmer 🤖

> A multi-agent AI programmer system skill covering the full software engineering lifecycle (v2.2).

## Overview

Ultimate AI Programmer is a system-level Skill based on the **MetaGPT multi-agent collaboration paradigm**. It encapsulates 6 specialized roles into a closed-loop team, supporting both **full generation** (greenfield) and **incremental** (brownfield) modes.

## Version History

| Version | Theme | Improvements |
|---------|-------|-------------|
| v2.2 | Robustness & DX | 10 items |
| v2.1 | Trustworthiness & Maintenance | 6 items |
| v2.0 | Architecture Upgrade | 18 items |
| v1.0 | Initial Release | Baseline |

See [CHANGELOG_EN.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/CHANGELOG_EN.md) for full details. 中文版请查看 [CHANGELOG_CN.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/CHANGELOG_CN.md)。

## What's New in v2.2

- **First-run build validation** — ARCH declares system deps + ENG auto-injects into Dockerfile + Hello World verification
- **Unified JUnit XML test format** — All languages output JUnit XML; QA merges into cross-language summary table
- **Fix pattern library** — `.fix_patterns/` YAML regex matching; common errors fixed in seconds (skip LLM)
- **Config security scanning** — SAST extended to config files; gitleaks/trufflehog integration
- **Performance normalization** — Reference task coefficient eliminates hardware bias
- **Execution summaries** — 3-5 line natural language summary per phase; detailed logs in `logs/`
- **Requirement contradiction detection** — PM rule engine auto-detects conflicts, generates CONFLICT.md
- **Multi-environment config** — `required_env_vars.yaml` + dev/staging/prod docker-compose overrides
- **Fix round early warning** — Intervention at round N-1 with 4 options + LAST_KNOWN_GOOD snapshot
- **Pre-submit self-check** — ENG syntax check + module smoke test; internal fix, not reported

18 major improvements over v1.0:

- **Parallel Pipelines** — Fast Gates and Deep Gates run in tiers; ENG and QA work simultaneously
- **Human-in-the-Loop** — Interactive / Silent / Hybrid modes with `/status`, `/rollback` commands
- **Adaptive Gates** — Project-type-aware thresholds (library / crud-app / prototype, etc.) with exemption mechanism
- **Dynamic Timeouts** — Error-type-specific timeouts (syntax 30s / logic 90s / perf-sec 300s)
- **DAST Security** — Runtime dynamic security testing (SQL injection, XSS payload injection)
- **Weight Profiles** — 5 project profiles (balanced / performance-critical / security-first, etc.) with custom weight support
- **Incremental Mode** — Augment, refactor, or fix existing codebases
- **Cost Control** — Token budget management, cost prediction, lightweight mode auto-switch
- **Enhanced Messaging** — correlation_id, ttl, retry, signature fields
- **Observability** — OpenTelemetry integration, structured logs, progress bar, /metrics endpoint
- **Hardened Sandbox** — gVisor/Kata containers, cgroup limits, eBPF network policies
- **Fix Pattern Library** — Historical fix cache for instant patch application
- **Progressive Delivery** — Preview versions even when not all gates pass
- **UAT Scenarios** — Auto-generated user acceptance test scripts
- **Requirement Traceability** — Bidirectional traceability matrix (function → PRD entry)
- **Git Integration** — Auto branch, commit, PR description generation
- **SBOM Supply Chain** — Software Bill of Materials generation and signing
- **Limitations Documentation** — Honest documentation of 5 categories of fundamental challenges

## Key Features

- **6-Agent Team** — PM, Architect, Engineer, QA, Security, DevOps
- **5-Gate System (Tiered)** — Fast Gates (Static + Style) → Deep Gates (Test + Perf + Security, parallel)
- **Hardened Sandbox** — gVisor/Kata + cgroup limits + eBPF network isolation
- **Unified Metrics** — E2E-RI index with 5 weight profiles + custom weights
- **Cross-Language** — Python, JS/TS, Java, Go, Rust, C/C++

## Workflow

```
Requirements → PM → ARCH → [Decision Gate] → ENG ∥ QA → Fast Gates → Deep Gates(parallel) → OPS → Deliver
                                        ↑                                                        ↓
                                     User Confirm                                         Cost Report + E2E-RI
```

## Quick Start

### Option 1: Import as Skill

For **Trae, Cursor, Claude Code, Windsurf** and similar platforms:

1. Download [SKILL.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/SKILL.md)
2. Import via **Settings → Skills → Import**
3. Trigger in conversation

### Option 2: Use as System Prompt

For any AI platform supporting custom System Prompts:

1. Copy the body of [SKILL.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/SKILL.md) (after YAML frontmatter)
2. Paste as System Prompt

### Examples

```
# Full generation
Create a user management REST API with Python + FastAPI + PostgreSQL, profile: security-first

# Incremental mode
Add password reset to this Flask project at ./my-app, use incremental mode

# Security fix
Scan this Java project for vulnerabilities and fix all High-severity issues, budget: 100k tokens
```

## Compatible Platforms

| Platform | How to Use |
|----------|-----------|
| Trae | Settings → Rules & Skills → Skills → Import SKILL.md |
| Cursor | Place in `.cursor/skills/` |
| Claude Code | Place in `.claude/skills/` |
| Windsurf | Place in `.windsurfrules/` |
| ChatGPT / Claude / DeepSeek | Paste as System Prompt |
| Custom Agent Systems | Use as multi-agent orchestration prompt template |

## File Structure

```
ultimate-ai-programmer/
├── SKILL.md              # Skill file (core, v2.2)
├── CHANGELOG_CN.md       # Changelog (中文)
├── CHANGELOG_EN.md       # Changelog (English)
├── README.md             # Chinese readme
├── README_EN.md          # This file
└── examples/
    └── input.md          # Usage examples
```

## License

GNU General Public License v3.0 (GPL-3.0)
