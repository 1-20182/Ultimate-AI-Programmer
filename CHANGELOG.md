# Changelog

All notable changes to the Ultimate AI Programmer skill are documented in this file.

---

## [2.2] - 2026-05-15

### Robustness & Developer Experience (10 improvements)

**Added:**

- **First-run build validation** (§1.2, §1.3)
  - ARCH must declare system-level build dependencies in DESIGN.md
  - ENG must include all build deps in Dockerfile
  - ENG runs `docker build --no-cache` with Hello World verification before submitting to QA

- **Unified JUnit XML test format** (§1.4)
  - All test commands must output JUnit XML (pytest-junitxml, junit5, cargo2junit, go-junit-report)
  - QA merges all `*-test-results.xml` into a single cross-language summary table

- **Fix pattern library** (§2.4.1)
  - `.fix_patterns/` directory with YAML pattern definitions (regex → fix action)
  - Auto-applies known fixes without LLM invocation when `auto_apply: true` and `success_rate > 0.85`
  - New patterns auto-added after 3+ occurrences across projects

- **Configuration security scanning** (§1.5)
  - SEC extends SAST to cover all config files (`*.yml`, `*.yaml`, `*.properties`, `.env`, `Dockerfile`)
  - Detects `debug: true`, wildcard CORS, hardcoded secrets
  - Integrates `gitleaks`/`trufflehog` for sensitive string detection

- **Performance normalization** (§1.4)
  - Standard reference task (Fibonacci) runs alongside performance tests
  - Environment compute factor normalizes results across different hardware
  - User target environment specs requested in PRD

- **Execution summaries** (§1.4)
  - Each phase outputs a 3-5 line natural language summary to the user
  - Detailed logs saved to `logs/` directory (not mixed with summaries)

- **Requirement contradiction detection** (§1.1)
  - PM runs rule-based contradiction check before finalizing PRD
  - Detects: DB type vs. concurrency, response time vs. network, tech stack vs. NFRs
  - Generates `CONFLICT.md` and blocks pipeline until user resolves

- **Multi-environment configuration** (§1.2, §1.3)
  - ARCH defines `required_env_vars.yaml` (name, sensitivity, dev default)
  - ENG generates `docker-compose.override.yml` for dev/staging/prod
  - All runtime config reads from environment variables

- **Fix round early warning** (§2.4.2)
  - At round N-1, system alerts user with status and 4 options (continue/export/lower/abort)
  - On final failure, preserves `LAST_KNOWN_GOOD/` snapshot
  - Complete diagnostic report of all attempted fixes

- **Pre-submit self-check** (§1.3)
  - ENG runs syntax check + module smoke test before gate submission
  - Self-check failures fixed internally, not reported to pipeline

---

## [2.1] - 2026-05-15

### Trustworthiness & Long-Term Maintenance (6 improvements)

**Added:**

- **Explainability & trust evidence** (§12)
  - Evidence packages per gate (raw logs, coverage reports, security rule hits, performance timelines)
  - Random 10% test audit with justification
  - Gate configuration validation (detect lowered thresholds or disabled rules)

- **Environment drift detection** (§2.7)
  - Build environment fingerprint (OS, image hash, LLM model ID, tool versions)
  - Pre-build comparison against stored fingerprint
  - Critical drift triggers automatic full regression

- **Legal & ethical compliance** (§1.5, §11.8)
  - License scanning (GPL/AGPL/LGPL detection via `license-checker`)
  - PII leak detection (`console.log(password)` patterns)
  - Anti-bias test generation for filtering/ranking APIs

- **Project memory system** (§2.6)
  - `.project_memory/` directory: decisions.log, code_structure.json, test_baseline.json, etc.
  - Loaded at every invocation; updated after every successful run
  - ARCH detects conflicts with previous decisions

- **Test pollution prevention** (§2.5)
  - Clean sandbox snapshots before performance tests
  - tmpfs or `:memory:` databases
  - Resource cleanup verification step

- **Single-task assumption documented** (§11.11, §14)
  - Honest documentation of fundamental architectural limits
  - Future work: conversational pair programming, formal verification, multi-model orchestration

---

## [2.0] - 2026-05-15

### Major Upgrade (18 improvements)

**Added:**

- **Parallel pipelines** — Fast Gates (Static + Style) → Deep Gates (Test + Perf + Security, parallel)
- **Human-in-the-loop** — Interactive / Silent / Hybrid modes with `/status`, `/rollback`, `/budget`, `/exceptions`, `/mode` commands
- **Adaptive gate thresholds** — Project-type-aware (library / crud-app / prototype / core-domain / performance-critical / security-first)
- **Dynamic timeouts** — Error-type-specific (syntax 30s / logic 90s / perf-sec 300s)
- **DAST security scanning** — Runtime dynamic testing (SQL injection, XSS payload injection)
- **Weight profiles** — 5 E2E-RI presets + custom `e2e_weights.json`
- **Incremental mode** — Full / Incremental / Update execution modes
- **Cost control** — Token budget, cost prediction, lightweight mode auto-switch at 80%
- **Enhanced messaging** — correlation_id, ttl, retry, signature, trace_id fields
- **Observability** — OpenTelemetry spans, structured JSON logs, progress bar, /metrics endpoint
- **Hardened sandbox** — gVisor/Kata containers, cgroup limits, eBPF network policies
- **Fix pattern caching** — Historical fix patterns for instant re-application
- **Progressive delivery** — Preview versions even when not all gates pass
- **UAT scenarios** — Auto-generated user acceptance test scripts
- **Requirement traceability** — Bidirectional matrix (function → PRD entry)
- **Git integration** — Auto branch, commit, PR description
- **SBOM supply chain** — Software Bill of Materials with integrity signatures
- **Limitations documentation** — §11 with 5 categories of fundamental challenges
- **Exemption mechanism** — `exceptions.json` for accepted risks with justification

---

## [1.0] - 2026-05-15

### Initial Release

**Added:**

- 6-role agent team (PM, ARCH, ENG, QA, SEC, OPS)
- 5-gate closed-loop verification (Static → Dynamic → Performance → Security → Style)
- Unified E2E-RI metrics system (6 indicators, weighted composite index, S/A/B/C rating)
- Cross-language support (Python, JS/TS, Java, Go, Rust, C/C++)
- Sandbox execution specification
- MetaGPT-style collaboration workflow
- Inter-agent communication protocol (JSON message format)
- Error handling with 4-level classification (P0-P3)
- Degradation strategy (4 levels)
- Capability matrix mapping to programmer competency model
- Reference benchmarks (HumanEval, SWE-bench, ProjDevBench, SecurityEval, PerfBench)
