# Agent Operational Guidelines & Unified Control Plane Contract (AGENTS.md)

This repository adheres to the Unified Agent Control Plane standards. All automated agents (Antigravity, Claude Code, OpenCode, Hermes) and human engineers must strictly abide by the following operational invariants:

---

## 1. Step 0 Intake Discipline & Pre-Flight Verification
* **Pre-Flight Inspection**: Never write speculative code or make changes before inspecting repository structure, package manifests (`package.json`, `go.mod`, `pyproject.toml`), and existing configuration.
* **Automatic Interactive Modals**: Never ask `grill-me`, Step 0, or clarifying questions as inline chat prose; always invoke the harness's native structured pop-out modal (`ask_question` in Antigravity, `AskUserQuestion` in Claude Code, native choice tool or `[MODAL-FALLBACK]` elsewhere) with `(Recommended)` first and `is_multi_select: true` on combinable choices.
* **Parameterization & Dichotomy**: Never hardcode single-provider names as categories, raw origin IPs, internal process meta-jargon, or private-repo dependencies in public code or docs.
* **Invariant & Policy Check**: Verify `.agent/skills-policy.json` to confirm authorized skills and domain profile.
* **Test Baseline**: Verify existing tests (`npm test`, `pytest`, `go test ./...`) before initiating any new phase.


## 2. Local Metal Coprocessor Routing (Apple Silicon First)
* **Zero-Cost On-Device Offload**: Prioritize local Apple Silicon inference via `local-ai-coprocessor` MCP tools before dispatching requests to cloud LLMs:
  - Tool/Function Routing & Intent Filtering (`local_tool_route`) — sub-10ms latency, $0.00 cloud spend.
  - Structured Data Extraction (`local_extract`) from error traces, logs, and ASTs.
  - Calibrated Binary & Typed Decisions (`local_typed_decision`) for gate evaluations.
  - Text & Code Embeddings / Reranking (`local_embed`, `local_vector_rank`) using EmbeddingGemma 2 BF16.
  - Offline Code Drafting & Diff Summaries (`local_generate`) using Gemma 2B MLX.
* **Cloud Fallback**: Only route to cloud models for complex multi-file reasoning, high-level planning, or synthesis beyond local parameter scale.


## 3. Session Mount Usage via `skills_resolver.py`
* **Zero Repo Bloat**: Do NOT commit skills directly into repository source trees. All skills are mounted dynamically into `.agent/session_skills/<session_id>/` from the central catalog (`~/.skills-ssot/skills`).
* **Session Mount Invariants**:
  - Mount via CLI: `python3 ~/.skills-ssot/skills/scripts/skills.py mount <skill> --session <id>`
  - Automatic TTL: Ephemeral session mounts expire after 8 hours (`session_ttl_hours: 8`).
  - Prune expired mounts: `python3 ~/.skills-ssot/skills/scripts/skills.py prune-sessions --apply`
  - Cryptographic Verification: Session mounts are verified via SHA-256 integrity hashes.
* **Strict Git Exclusion**: `.agent/session_skills/` is git-ignored and never committed to version control.


## 4. GWE Continuous Checkpointing (Gated Workflow Engine)
* **State Machine Integrity**: Multi-phase workflows must record progression in `.workflow_state/state.json` with HMAC verification (`.state.hmac`) and cryptographic nonce (`.nonce`).
* **Deterministic Phase Gates**:
  - Phase transitions require passing explicit verification gates (`gate0` through `gateN`).
  - Never bypass verification gates. Always run linters and test suites (`lint-and-validate`, `testing-protocol`).
* **Crash-Proof Recovery**: If interrupted, reload state from `.workflow_state/state.json` rather than restarting workflows from scratch.


## 5. Token Governance & FinOps Hard Circuit-Breaker
* **Configured SSOT Ceilings (`~/.skills-ssot/config/token_governance.yaml`)**: Default **15,000,000 gross tokens** per session (dual **3,000,000 uncached** / **$15.00 USD** FinOps stop), **5,000,000 gross tokens** per phase (**1,000,000 uncached**), and **100,000 soft / 150,000 hard** active context compaction gate.
* **Tripwire Enforcement**: When telemetry detects active bloat (>= 150K) or dual FinOps ceiling breach across harnesses (Antigravity, Claude Code, OpenCode):
  - Active context blocks halt at exit `86` until `/compact` + `state.sh ack-compact` (which preserves continuity and resets the phase window).
  - Uncached/USD FinOps ceiling breaches halt automated loops until an explicit human operator override is granted.
* **Operator Override Required**: Resuming execution past a FinOps hard ceiling requires an explicit human operator override:
  `python3 ~/.agent-mesh/scripts/circuit_breaker.py override --session <id> --reason "<justification>"`


## 7. Skill Resolution Path (corrected)

The 2026-12-06 incident also showed skill guidance never loaded. The paths in §3 were **stale**; the real resolver lives in `~/.skills-ssot`:

```bash
# mount a skill for a session (correct paths)
python3 ~/.skills-ssot/skills/scripts/skills.py mount <skill> --session <id>
python3 ~/.skills-ssot/skills/scripts/skills_resolver.py <args>
```

* The legacy `~/.gemini` skill mirror contains no `scripts/` directory at all (it symlinks `profiles/core`) — that path is stale; do not reference it.
* Skills must be **mounted into the active session and their instructions read** before acting. A policy listing a skill (`allowed_skills`) does **not** load it: `.agent/skills-policy.json` is untracked, advisory metadata.
* If a skill is listed in policy but absent from the session's available skills, treat that as a **missing guardrail** and report it rather than proceeding silently.
