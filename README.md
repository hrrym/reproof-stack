# Reproof Stack

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

> Never cut a proof that is needed. Never build the same proof twice.

**Reproof Stack** is an Agent Skill providing a decision discipline for expensive proof work—long-running tests, full validations, acceptance runs, independent audits, and re-proofs.

Verification-first agent workflows (inspired by [pstack-claude](https://github.com/michael-denyer/pstack-claude)) ensure that agents actually prove their work instead of guessing. Once a team adopts rigorous verification, the next bottleneck is **re-proof cost explosion**: a two-minute evidence fix triggering a five-hour full re-run, or parallel workers repeating identical validation work.

Reproof Stack addresses that second problem without ever weakening proof strength or bypassing contracts.

## What It Does

- **Separates analysis from authority**: Produces an explicit analysis, never permission. It never authorizes skipping a test, reusing a proof, bypassing a gate, or relaxing freshness/independence requirements. If a contract requires a run despite technical reusability, the decision is `RUN_AS_REQUIRED` with a recorded `FOLLOWUP`.
- **Distinguishes four concepts that are often conflated**:
  - **Computation reuse** — avoiding recomputing a pure computation with identical inputs.
  - **Evidence reuse** — citing an existing valid artifact instead of regenerating it.
  - **Execution provenance** — proving *who* ran *what*, on *which inputs*, and that it terminated cleanly (identical bytes/hashes do not prove independent execution).
  - **Result ingestion** — diagnosing a parser/transport/collection failure separately from the execution itself.
- **Two operating modes**:
  - **Runtime decision** (`RUN` / `SCOPED_RUN` / `REUSE_CANDIDATE` / `RUN_AS_REQUIRED` / `HOLD`): Run before starting or re-running an expensive check.
  - **Design-time check** (*Before a requirement becomes binding*): Run when drafting or tightening an expensive proof requirement, checking `GOAL_SERVED`, `PROOF_PROPERTY_PRESERVED`, `WHY_NARROWER_PROOF_IS_INSUFFICIENT`, and `INVALIDATION_EFFECT`.
- **Fail-closed defaults**: Unknown dependency means dirty; unknown contract means no permission to skip, scope, or reuse is established.
- **Zero overhead on cheap checks**: Explicitly skips fast local checks where the analysis would cost more than running the check.

## Installation

`reproof-stack` is a pure, zero-dependency skill (`skills/reproof-stack/SKILL.md` + `references/examples.md`) packaged with native manifests for major agent harnesses.

### Agent Skills CLI (Cross-Harness)

```bash
npx skills add hrrym/reproof-stack
```

### Claude Code

```text
/plugin marketplace add hrrym/reproof-stack
/plugin install reproof-stack@reproof-stack
```

### Codex

Install from this repository's `.agents/plugins/marketplace.json` / `.codex-plugin/plugin.json`, or copy `skills/reproof-stack/` into your Codex skills directory (`~/.codex/skills/reproof-stack` or `.agents/skills/reproof-stack`).

### Antigravity

Install as a plugin (`.antigravity-plugin/plugin.json`) or copy `skills/reproof-stack/` into your workspace `.agents/skills/reproof-stack` or global skills directory.

### GitHub Copilot / Cursor / Other Harnesses

Copy or symlink `skills/reproof-stack/` into your harness's skills directory (for example `.agents/skills/reproof-stack` or `.cursor/skills/reproof-stack`).

## Repository Structure

```text
reproof-stack/
├── .agents/plugins/marketplace.json   # Codex plugin marketplace manifest
├── .antigravity-plugin/plugin.json    # Antigravity plugin manifest
├── .claude-plugin/
│   ├── marketplace.json               # Claude Code marketplace manifest
│   └── plugin.json                    # Claude Code plugin manifest
├── .codex-plugin/plugin.json          # Codex plugin manifest
├── .github/plugin/plugin.json         # GitHub Copilot plugin manifest
├── skills/
│   └── reproof-stack/
│       ├── SKILL.md                   # Skill instructions
│       └── references/
│           └── examples.md            # Six generalized worked cases
├── LICENSE
└── README.md
```

## Acknowledgments

Inspired by the verification-first workflow discipline of [pstack-claude](https://github.com/michael-denyer/pstack-claude) (and the original `pstack` by Lauren Tan).

## License

[MIT](LICENSE)
