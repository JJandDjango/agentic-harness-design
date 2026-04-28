# agentic-harness — public design surface

LLM-agnostic thread runtime for coordinating multi-agent software work. Config is the single source of truth; LLM providers plug in behind a capability seam.

This repository is the **public design surface** of the project — the L0 specification, JSON Schema for the config, and the golden example fixture. The runtime itself is currently private; this repo is intended for evaluating the design and the artifacts that bound it.

**Status:** L0 v0.1.0 shipped 2026-04-21 (private runtime repo). 621 tests passing in the runtime suite.
**Python (runtime):** ≥ 3.11. **License (this repo):** MIT.

---

## What this is

A *thread framework* (not a dev-loop tool). A "thread" is one agent instance walking a declared stage graph with scoped filesystem + shell permissions, supervised by a parent that can spawn it, cancel it, and collect its handoff. Threads compose — the root is usually a Big-capable Orchestrator spawning `dev`, `research`, and `audit` threads as the work demands. Every decision the runtime makes is driven by one `agentic.config.yaml`; LLM providers (Claude, OpenAI, Gemini) are swappable behind a capability seam because permissions and capabilities reference logical names, never provider-specific tool names.

---

## What's in this repo

| Path | What it is |
|---|---|
| [`designs/l0_thread_framework.md`](designs/l0_thread_framework.md) | **Start here.** L0 specification — frozen, 1065 lines, 27 locked decisions. |
| [`schema/agentic.config.schema.json`](schema/agentic.config.schema.json) | JSON Schema for `agentic.config.yaml` — the public surface of the runtime. |
| [`examples/libfoo-http/`](examples/libfoo-http/) | The golden fixture: complete `agentic.config.yaml` + 9 agent prompts + 2 validator prompts + 11 permission files + 6 supervision configs. |

Not in this repo: the `agentic` Python package (runtime), test suite, Docker tooling, and internal session reports.

---

## Notable design choices

- **Closed stage taxonomy, not arbitrary graphs.** Eight stage types (`regular`, `interactive`, `checkpoint`, `terminal`, `spawn`, `spawn_each`, `handoff`, `escalate`) and nothing else. Constrained primitives compose into arbitrary thread flows; the closed set is what makes the walker statically lintable and deterministic in recorded mode.
- **Permission model is config-declared, harness-enforced.** Per-agent FS + shell MCP stdio subprocesses with default-deny + deny-beats-allow, symlink resolution before access check, argv-only shell execution (`shell=False` always; `stdin=subprocess.DEVNULL` mandatory). The argv matcher uses exactly three verbs (`starts_with`, `one_of`, `equals`).
- **LLM-agnostic via a capability seam.** Permissions and prompts reference logical capability names; provider bindings live in one place (`capabilities:` in the config). Switching providers is a binding swap, not a rewrite.
- **Recursive `sub_mode` keeps user touchpoints scarce.** A `decompose_spawn` stage passes `spawn_args: { sub_mode: true }` to each child. Children short-circuit `checkpoint` and `interactive` stages; only the root's `user_review` surfaces a human prompt for the entire spawn tree. Sub-children that need attention emit a `handoff` + `escalate` instead.
- **Recorded-mode determinism.** The `RecordedStageRunner` lets the runtime's E2E test suite walk full stage graphs against fixtures rather than live LLMs — 621 tests run deterministically in <1 minute.

---

## Platform roadmap

L0 is the foundation. Everything else builds on its declared surfaces without retrofitting:

| Layer | Scope | Depends on |
|---|---|---|
| **L0** | Thread framework + permissions + supervision + harness | — *(this repo's design surface)* |
| **L1** | Validation CI — `agentic lint` runs as a PR gate; `run.jsonl` + `summary.json` validated against JSON Schemas | L0 metrics emission |
| **L2** | Plugin / marketplace — packaged thread templates + agent prompt bundles installable like pip packages | L0 config shape |
| **L3** | Docker orchestration — each thread optionally spawned in its own container with declared permission files as mounts | L0 containerizability |
| **L4** | GA self-improvement — scorer reads `summary.json` across runs, mutates `mutable_fields[]` in the config, evaluates fitness | `mutable_fields` + `fitness_emitters` declared at L0 specifically so L4 doesn't require retrofitting |

---

## License

MIT — see [`LICENSE`](LICENSE). The runtime (private `agentic` package) is licensed separately and not distributed as part of this repository.
