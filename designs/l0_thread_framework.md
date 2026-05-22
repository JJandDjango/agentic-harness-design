# L0: Thread Framework Proposal

**Date:** 2026-04-17
**Scope:** Foundation layer for the agentic platform. Everything else (validation CI, plugin bundles, Docker orchestration, GA self-improvement) builds on this.
**Ships in v0.1.**

---

## 1. What L0 is and isn't

**L0 is:**
- The config schema (single source of truth, LLM-agnostic).
- Three concrete thread definitions: `dev_orchestrator` (root), `dev`, `research`, `audit`.
- The permission primitive (per-agent YAML, harness-enforced).
- The supervision primitive (recursive health-checking parent → children).
- The pointer files (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md`).
- Harness mechanism for information asymmetry (scoped MCP FS proxy, Windows-portable).
- Composition with the existing `prompt_lang` validator (with fixes carried over).

**L0 is not:**
- Plugin packaging (L2).
- Docker orchestration (L3).
- GA self-improvement engine (L4).
- CI integration (L1).
- Session control plane for peer Claude Code processes (L5).

L0 must be buildable and usable standalone. Everything L1-L5 needs from L0 is declared now (stable IDs, mutable-field annotations, fitness-emission paths, containerizability) so we don't retrofit later. Note that L5 is structurally a sibling tier rather than a downstream one — its ordering is staging convenience, not a dependency claim. See §11 staging note.

---

## 2. Mental model

### Three axes, not seven thread types

Every thread has a position on three independent axes:

| Axis | Values | Controls |
|---|---|---|
| **Shape** | Atomic / Chained / Graph | Stage structure — how many agents, in what order |
| **Autonomy** | Bookended / Long / Zero-touch | Retry budget + where humans enter |
| **Composition** | Solo / Parallel / Fusion / Big | How threads relate to other threads |

The old 7 thread types (Base, Parallel, Chained, Fusion, Big, Long, Zero-Touch) map to coordinates on these axes; they are not categories.

### Composition values are capabilities, not mandates

A Big-capable thread may run as Solo if no children are spawned this execution. A Parallel-capable thread may run as N=1. Etc. The axis describes what the thread *can* do structurally, not what it *must* do at runtime.

### Root = Big-capable Orchestrator by default

Every project's entry point is a Big-capable thread whose agent is the Orchestrator. It may spawn zero children (trivial chat/Q&A) or many (complex project with concurrent dev + research + audit). Either way, the root is structurally the same: a Big thread.

### Supervision is recursive

Standard process-tree semantics. Root supervises direct children; children supervise grandchildren. Escalation goes parent-first, then up. Root termination cascades down. Each supervision layer can set its own timeouts and detectors.

---

## 3. Format choice

**YAML + sibling JSON Schema.** Carried from the prior proposal — rationale unchanged. One parser, comments, deeply nestable, editor tooling via `agentic.config.schema.json`.

---

## 4. Config file: full schema

Filename: `agentic.config.yaml` at project root. Worked example for a project called "libfoo-http":

```yaml
# agentic.config.yaml
# Single source of truth for the agentic harness.
# CLAUDE.md, GEMINI.md, AGENTS.md all point at this file.

schema_version: "0.1.0"                # pre-1.0 = unstable, no migration shims

project:
  name: libfoo-http
  version: "0.3.0"
  description: "Minimal async HTTP client with retry semantics"
  root: "."                            # implicit; overridable for multi-repo

# -----------------------------------------------------------------------------
# Path conventions. Harness and agents resolve paths relative to project.root.
# -----------------------------------------------------------------------------
paths:
  handoff: "./handoff_report.md"       # canonical handoff, overridable per-invocation
  spec_doc: "./docs/spec/current.md"
  task_list: "./docs/spec/tasks.md"
  agent_prompts_dir: "./.agentic/agents"
  validator_prompts_dir: "./.agentic/validators"
  permissions_dir: "./.agentic/permissions"
  runtime_dir: "./.agentic/runtime"    # heartbeats, lockfiles, child-thread state
  metrics_dir: "./.agentic/metrics"    # fitness emission (used by L4 later)
  archive_dir: "./docs/spec/archive"

# -----------------------------------------------------------------------------
# LLM-agnostic capability layer. Each logical operation maps to provider
# tool names. Permissions reference capabilities by logical name, never by
# provider-specific tool name.
# -----------------------------------------------------------------------------
capabilities:
  read_file:
    description: "Read file contents from a path"
    provider_bindings:
      claude: "Read"
      openai: "fs_read_file"
      gemini: "read_file"
  write_file:
    provider_bindings: { claude: "Write", openai: "fs_write_file", gemini: "write_file" }
  edit_file:
    provider_bindings: { claude: "Edit", openai: "fs_edit_file", gemini: "edit_file" }
  run_shell:
    provider_bindings: { claude: "Bash", openai: "shell_exec", gemini: "run_shell_command" }
  search_content:
    provider_bindings: { claude: "Grep", openai: "fs_grep", gemini: "grep" }
  search_files:
    provider_bindings: { claude: "Glob", openai: "fs_glob", gemini: "glob" }
  web_fetch:
    provider_bindings: { claude: "WebFetch", openai: "web_fetch", gemini: "fetch_url" }
  spawn_thread:                         # composition capability
    description: "Create a child thread instance"
    provider_bindings: { claude: "__spawn", openai: "__spawn", gemini: "__spawn" }

# -----------------------------------------------------------------------------
# Agent definitions. Each agent has a prompt file, a model, a permission ref,
# and declares whether it is interactive or headless.
# -----------------------------------------------------------------------------
agents:
  - name: orchestrator
    role: orchestrator
    mode: interactive
    model: "claude-opus-4-7"
    prompt_file: "./.agentic/agents/orchestrator.md"
    permissions: orchestrator_perms

  - name: spec_gen
    role: spec_generator
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/agents/spec-gen.md"
    permissions: spec_gen_perms

  - name: spec_validator
    role: validator
    validator_mode: spec
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/validators/spec-mode.md"
    permissions: validator_spec_perms

  - name: developer
    role: developer
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/agents/developer.md"
    permissions: developer_perms

  - name: qa
    role: qa
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/agents/qa.md"
    permissions: qa_perms

  - name: impl_validator
    role: validator
    validator_mode: impl
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/validators/impl-mode.md"
    permissions: validator_impl_perms

  - name: researcher
    role: researcher
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/agents/researcher.md"
    permissions: researcher_perms

  - name: auditor
    role: auditor
    mode: headless
    model: "claude-sonnet-4-7"
    prompt_file: "./.agentic/agents/auditor.md"
    permissions: auditor_perms

# -----------------------------------------------------------------------------
# Thread definitions. `root_thread` names the entry point. All other threads
# must be spawnable_as_child from at least one parent or they are dead code.
# -----------------------------------------------------------------------------
root_thread: dev_orchestrator

threads:

  # ---------------------------------------------------------------------------
  # The root. Interactive Orchestrator, Big-capable (spawns dev/research/audit).
  # Graph shape because stage transitions depend on user intent.
  # ---------------------------------------------------------------------------
  dev_orchestrator:
    description: "Root thread. Interviews user, picks features, spawns work threads, handles escalations."
    axes:
      shape: graph
      autonomy: bookended
      composition: big
    agent: orchestrator
    can_spawn: [dev, research, audit]
    spawnable_as_child: false
    supervision: { $include: "./.agentic/supervision/orchestrator.yaml" }

    stages:
      - id: interview
        agent: orchestrator
        type: interactive
        description: "Build initial spec if missing"
        transitions: { on_complete: pick_feature }

      - id: pick_feature
        agent: orchestrator
        type: interactive
        description: "Decide what work to do next and which thread to run"
        transitions:
          on_dev_feature: spawn_dev
          on_research_request: spawn_research
          on_audit_request: spawn_audit
          on_session_done: exit

      - id: spawn_dev
        type: spawn
        child_thread: dev
        transitions:
          on_child_complete: pick_feature
          on_child_spec_defect: handle_defect
          on_child_stuck: handle_stuck_child
          on_child_escalation: handle_defect

      - id: spawn_research
        type: spawn
        child_thread: research
        transitions:
          on_child_complete: pick_feature
          on_child_stuck: handle_stuck_child

      - id: spawn_audit
        type: spawn
        child_thread: audit
        transitions:
          on_child_complete: pick_feature
          on_child_stuck: handle_stuck_child

      - id: handle_defect
        agent: orchestrator
        type: interactive
        description: "User decides how to resolve a spec defect or child escalation"
        transitions: { on_complete: pick_feature }

      - id: handle_stuck_child
        agent: orchestrator
        type: interactive
        description: "User decides: restart child, kill, or intervene"
        transitions: { on_complete: pick_feature }

      - id: exit
        type: terminal

  # ---------------------------------------------------------------------------
  # Dev thread. Chained + mostly zero-touch + Big-capable (can sub-spawn itself
  # for multi-sub-feature decomposition).
  # ---------------------------------------------------------------------------
  dev:
    description: "Implements a feature: spec → validate → (dev → qa → validate)* → done"
    axes:
      shape: chained
      autonomy: zero_touch
      composition: big
    can_spawn: [dev]                   # recursive: sub-features become child dev threads
    spawnable_as_child: true
    supervision: { $include: "./.agentic/supervision/dev.yaml" }

    stages:
      - id: spec_gen
        agent: spec_gen
        produces: [spec_doc, task_list, "subfeature_manifest?"]   # "?" suffix = optional artifact; quoted because YAML flow syntax rejects bare trailing `?`
        transitions: { on_complete: user_review }

      - id: user_review
        agent: orchestrator
        type: checkpoint
        description: "Surface spec + task list to user for sign-off before first dev pass"
        transitions: { on_complete: spec_validate }

      - id: spec_validate
        agent: spec_validator
        transitions:
          on_pass: decompose_spawn
          on_fail: spec_gen_retry

      - id: spec_gen_retry
        agent: spec_gen
        retry_of: spec_gen
        max_retries: 3
        transitions:
          on_complete: spec_validate
          on_exhausted: emit_spec_defect

      - id: decompose_spawn
        type: spawn_each
        child_thread: dev
        iterator: subfeature_manifest        # optional artifact from spec_gen
        skip_if_empty: true                  # no manifest = fall through to dev_pick_task
        execution: sequential                # v0.1 only. Parallel lands in L3.
        spawn_args:
          sub_mode: true                     # child skips its own user_review
        transitions:
          on_all_complete: dev_pick_task
          on_empty_iterator: dev_pick_task
          on_child_spec_defect: emit_spec_defect
          on_child_stuck: emit_spec_defect

      - id: dev_pick_task
        agent: developer
        produces: [code, unit_tests]
        description: "Grab next unchecked task from task_list, write code + unit tests"
        transitions: { on_complete: qa }

      - id: qa
        agent: qa
        produces: [functional_tests, test_results]
        description: "Write and run functional tests from spec contract only"
        transitions: { on_complete: impl_validate }

      - id: impl_validate
        agent: impl_validator
        description: "Validate Dev + QA work; on failure classify bug-in-code | bug-in-test | mismatch"
        transitions:
          on_pass_more_tasks: dev_pick_task
          on_pass_all_done: complete
          on_fail: dev_retry

      - id: dev_retry
        agent: developer
        retry_of: dev_pick_task
        max_retries: 3
        transitions:
          on_complete: qa
          on_exhausted: emit_spec_defect

      - id: emit_spec_defect
        type: handoff
        handoff_kind: spec_defect
        description: "Short-circuit to nearest Orchestrator ancestor with rationale"
        transitions: { on_complete: escalate_to_parent }

      - id: escalate_to_parent
        type: escalate
        target: parent                  # nearest ancestor that can handle

      - id: complete
        type: terminal

  # ---------------------------------------------------------------------------
  # Research thread. Chained + bookended + Solo.
  # No implementation; produces a report.
  # ---------------------------------------------------------------------------
  research:
    description: "Investigate a topic, produce a report. No code written."
    axes:
      shape: chained
      autonomy: bookended
      composition: solo
    can_spawn: []
    spawnable_as_child: true
    supervision: { $include: "./.agentic/supervision/research.yaml" }

    stages:
      - id: scope_interview
        agent: orchestrator
        type: interactive
        description: "Clarify research question and scope with user"
        transitions: { on_complete: plan_gen }

      - id: plan_gen
        agent: researcher
        produces: [research_plan]
        description: "Draft plan: sources, questions, methodology, deliverable shape"
        transitions: { on_complete: plan_review }

      - id: plan_review
        agent: orchestrator
        type: checkpoint
        description: "User reviews research plan before execution"
        transitions: { on_complete: plan_validate }

      - id: plan_validate
        agent: spec_validator
        description: "Spec-mode validator checks plan viability"
        transitions:
          on_pass: execute
          on_fail: plan_gen_retry

      - id: plan_gen_retry
        agent: researcher
        retry_of: plan_gen
        max_retries: 3
        transitions:
          on_complete: plan_validate
          on_exhausted: emit_spec_defect

      - id: execute
        agent: researcher
        produces: [research_report]
        description: "Execute plan, produce report"
        transitions: { on_complete: report_validate }

      - id: report_validate
        agent: impl_validator
        description: "Impl-mode validator checks report meets plan deliverable shape"
        transitions:
          on_pass: complete
          on_fail: execute_retry

      - id: execute_retry
        agent: researcher
        retry_of: execute
        max_retries: 3
        transitions:
          on_complete: report_validate
          on_exhausted: emit_spec_defect

      - id: emit_spec_defect
        type: handoff
        handoff_kind: spec_defect
        transitions: { on_complete: escalate_to_parent }

      - id: escalate_to_parent
        type: escalate
        target: parent

      - id: complete
        type: terminal

  # ---------------------------------------------------------------------------
  # Audit thread. Chained + zero-touch + Solo.
  # Reviews a target against criteria, emits findings.
  # ---------------------------------------------------------------------------
  audit:
    description: "Review code/docs/infra against criteria, emit findings."
    axes:
      shape: chained
      autonomy: zero_touch
      composition: solo
    can_spawn: []
    spawnable_as_child: true
    supervision: { $include: "./.agentic/supervision/audit.yaml" }

    stages:
      - id: criteria_load
        agent: orchestrator
        type: interactive
        description: "Load or derive audit criteria from user input"
        transitions: { on_complete: execute }

      - id: execute
        agent: auditor
        produces: [audit_findings]
        description: "Review target against criteria; emit findings doc"
        transitions: { on_complete: findings_validate }

      - id: findings_validate
        agent: impl_validator
        description: "Check findings cover all criteria, cite evidence"
        transitions:
          on_pass: complete
          on_fail: execute_retry

      - id: execute_retry
        agent: auditor
        retry_of: execute
        max_retries: 3
        transitions:
          on_complete: findings_validate
          on_exhausted: emit_spec_defect

      - id: emit_spec_defect
        type: handoff
        handoff_kind: spec_defect
        transitions: { on_complete: escalate_to_parent }

      - id: escalate_to_parent
        type: escalate
        target: parent

      - id: complete
        type: terminal

# -----------------------------------------------------------------------------
# Handoff kinds. First-class primitive — any stage may emit these.
# -----------------------------------------------------------------------------
handoffs:
  phase_complete:
    routes_to: next_stage
    consumes_retry: false
  retry_exhausted:
    routes_to: emit_spec_defect
    consumes_retry: false
  spec_defect:
    routes_to: nearest_orchestrator_ancestor
    consumes_retry: false
    requires_rationale: true
  user_review_required:
    routes_to: nearest_orchestrator_ancestor
    consumes_retry: false
    requires_rationale: true
    # Emitted by sub-mode children when their Spec Gen detects material deviation
    # from the parent-approved manifest. User adjudicates and resumes or reshapes.

# -----------------------------------------------------------------------------
# Permission references (see Section 6).
# -----------------------------------------------------------------------------
permissions:
  orchestrator_perms: { $include: "./.agentic/permissions/orchestrator.yaml" }
  spec_gen_perms: { $include: "./.agentic/permissions/spec-gen.yaml" }
  developer_perms: { $include: "./.agentic/permissions/developer.yaml" }
  qa_perms: { $include: "./.agentic/permissions/qa.yaml" }
  validator_spec_perms: { $include: "./.agentic/permissions/validator-spec.yaml" }
  validator_impl_perms: { $include: "./.agentic/permissions/validator-impl.yaml" }
  researcher_perms: { $include: "./.agentic/permissions/researcher.yaml" }
  auditor_perms: { $include: "./.agentic/permissions/auditor.yaml" }

# -----------------------------------------------------------------------------
# Validator criteria pointers (prompt files live alongside agent prompts).
# -----------------------------------------------------------------------------
validators:
  spec_mode:
    prompt_file: "./.agentic/validators/spec-mode.md"
    criteria_anchors:
      - spec_completeness
      - acceptance_criteria_testability
      - task_list_granularity
      - contract_explicitness
  impl_mode:
    prompt_file: "./.agentic/validators/impl-mode.md"
    criteria_anchors:
      - code_matches_spec
      - unit_tests_nontrivial
      - functional_tests_exercise_contract
      - failure_triage           # bug-in-code | bug-in-test | functional-mismatch

# -----------------------------------------------------------------------------
# L4 preparation. These fields are unused in L0 runtime but their presence
# is required so L4 (GA engine) can discover the mutation surface later.
# Keep the vocabulary stable even though the behavior ships later.
# -----------------------------------------------------------------------------
mutable_fields:
  # Fields the GA may tune without breaking the schema.
  - "agents[].model"
  - "agents[].prompt_file"           # treated as content-addressable
  - "threads[].supervision.*"
  - "threads[].stages[].max_retries"
  - "validators[].criteria_anchors"

fitness_emitters:
  # Paths where run metrics land; scorers read these.
  run_log: "./.agentic/metrics/run.jsonl"
  exit_summary: "./.agentic/metrics/summary.json"
  # Metrics: run_id, exit_code, tasks_completed, retries_used, escalations,
  #          wall_time_s, tokens_total, stuck_events, spec_defects_emitted.
```

### Notes

- `schema_version: "0.1.0"` — pre-1.0 unstable. No migration shims until the shape survives two real project bootstraps without edits.
- `$include` is a post-load expansion mechanism: stock YAML parsers load the document, then the harness walks the tree and replaces any dict containing `$include` with the parsed contents of the referenced file. Pure replacement (no base+override in L0). Recursive with cycle detection. Language-portable — no custom YAML loader needed.
- Every thread declares `axes`, `can_spawn`, `spawnable_as_child`, and `supervision`. These are the four composition contracts.
- `stages[].transitions` uses explicit event names (`on_complete`, `on_pass`, `on_fail`, `on_exhausted`, `on_child_stuck`, `on_child_spec_defect`, etc.). No implicit fallthrough.
- Stage `type` values: `regular` (default; runs an agent), `checkpoint` (surfaces artifacts for user sign-off), `interactive` (Orchestrator in dialogue with user), `spawn` (creates a single child thread), `spawn_each` (iterates over an artifact, spawns one child per item, waits per `execution`), `handoff` (emits a named handoff kind), `escalate` (bubbles to parent/ancestor), `terminal` (ends the thread).
- `spawn_each` required fields: `child_thread`, `iterator` (name of an artifact listed in a prior stage's `produces:` within the same thread), `execution` (`sequential` in v0.1; `parallel` reserved for L3). Optional: `skip_if_empty` (default true), `spawn_args` (dict of runtime arguments passed to each child). Lint rule L021: `iterator` must reference a defined upstream artifact.
- `produces:` entries suffixed with `?` are optional artifacts — the stage may complete without emitting them. Used for conditional downstream spawning (e.g., `subfeature_manifest?` feeds `spawn_each` when present, skipped when absent).
- `agents[].model` implicitly selects a **transport adapter** (Claude → MCP stdio subprocess; OpenAI/Gemini → in-process SDK interceptor). No `transport:` field on agents in v0.1. See §8 for the Tool Router interface.
- `mutable_fields` and `fitness_emitters` are L0 stubs — the behavior they enable ships in L4 but their vocabulary is fixed now so downstream fields don't churn.

---

## 5. Pointer files

Unchanged from the prior proposal. Each pointer file is under 15 lines and contains zero behavioral logic.

```markdown
<!-- CLAUDE.md -->
# Claude harness entry point

This project is governed by `./agentic.config.yaml`.
Load the config, resolve `root_thread`, and adopt its declared agent.
Claude-specific tool bindings resolve via each capability's
`provider_bindings.claude` entry. Schema version expected: 0.1.0
```

```markdown
<!-- GEMINI.md -->
# Gemini harness entry point
This project is governed by `./agentic.config.yaml`.
Load it, resolve `root_thread`, resolve capabilities via
`provider_bindings.gemini`. Schema version expected: 0.1.0
```

```markdown
<!-- AGENTS.md -->
# Agent harness entry point (vendor-neutral)
This project is governed by `./agentic.config.yaml`.
Any conforming harness reads the config, resolves `root_thread`,
and resolves capabilities via its own entry in `provider_bindings`.
Schema version expected: 0.1.0
```

---

## 6. Permission primitive

Per-agent YAML file under `.agentic/permissions/`, referenced from config by `$include`. Full example for Developer:

```yaml
# .agentic/permissions/developer.yaml
schema_version: "0.1.0"
name: developer_perms
mode: headless

tools:
  allow:
    - read_file
    - write_file
    - edit_file
    - search_content
    - search_files
    - run_shell
  block:
    - web_fetch
    - spawn_thread                     # developer does not spawn children

filesystem:
  read:
    allow:
      - "src/**"
      - "tests/unit/**"
      - "docs/spec/current.md"
      - "docs/spec/tasks.md"
      - "handoff_report.md"
      - "pyproject.toml"
      - "README.md"
    deny:
      - "tests/functional/**"
      - "tests/qa/**"
      - "tests/e2e/**"
  write:
    allow:
      - "src/**"
      - "tests/unit/**"
      - "handoff_report.md"
    deny:
      - "tests/functional/**"
      - "docs/spec/**"

network:
  allow_outbound: false
  allowed_hosts: []

# Structured allowlist. Default-deny, first-match-wins.
# Matcher vocabulary: starts_with, equals, one_of, matches (regex), allow_flags
# (glob on flag args), forbidden_args (any match = deny), max_args (hard cap),
# regex (whole-argv escape hatch). Pipes, redirects, and chaining (&&, |, >)
# are forbidden everywhere — multi-command flows go in allowlisted wrapper scripts.
pre_authorized:
  shell_commands:
    - executable: pytest
      description: "Unit test runner"
      required_first_arg:
        - starts_with: "tests/unit"
      allow_flags: ["-v", "-x", "--tb=*", "--cov*", "-k"]
      max_args: 10
    - executable: git
      description: "Read-only git ops"
      required_first_arg:
        - one_of: [status, diff, log, show, blame, grep, ls-files]
      max_args: 8
    - executable: python
      description: "Run allowlisted python modules"
      required_first_arg: [{ equals: "-m" }]
      required_second_arg:
        - one_of: [mypy, ruff, pytest, json.tool]
      max_args: 15

on_denied_action:
  policy: emit_handoff
  handoff_kind: spec_defect
  include_context: true
```

QA's permissions mirror Developer's with the reads/writes *inverted*: QA can read `tests/functional/**` and write to it; cannot read `src/**` or `tests/unit/**`. This is the harness-enforced asymmetry, not a prompt-level request.

Orchestrator permissions are broader-read, narrower-write (handoff, spec_doc, task_list, config edits only), and include `spawn_thread` capability. No direct `run_shell` unless the user explicitly grants it per-project.

---

## 7. Supervision primitive

Every thread declares a supervision block. The harness uses it to:
- Health-check the thread's own execution (is the agent making progress?).
- Health-check children (if composition is Big).
- Handle cancellation cleanly (user-initiated or budget-exhausted).
- Escalate stuck states up the tree.

Per-agent supervision file under `.agentic/supervision/`:

```yaml
# .agentic/supervision/dev.yaml
schema_version: "0.1.0"
name: dev_supervision

# --- Self-health: applies to this thread's own execution ---
self:
  heartbeat:
    path_template: "{runtime_dir}/{thread_id}.heartbeat"
    interval_seconds: 30
    silent_timeout_seconds: 300        # no heartbeat for 5 min = stuck
  stuck_detectors:
    # Built-in detectors
    - kind: no_state_change
      window_seconds: 300
      min_tool_calls: 3
    - kind: repeated_tool_failures
      threshold: 5
    - kind: bash_subprocess_timeout
      max_seconds: 600
    - kind: expected_resource_missing
      retry_threshold: 3

    # Custom detector (L0: Python only; schema reserves future transports)
    - kind: custom
      name: slack_webhook_loop
      type: python                     # reserved: python | subprocess | endpoint
      entry_point: "my_pkg.detectors:SlackWebhookLoopDetector"
      # or: file_path: "./.agentic/detectors/slack_loop.py"
      config: { webhook_url_pattern: "https://hooks.slack.com/.*", threshold: 3 }
  on_self_stuck:
    action: emit_handoff               # emit_handoff | restart_from_last_checkpoint | hard_fail
    handoff_kind: spec_defect
    include_diagnostic: true

# --- Child-health: applies only to threads with composition: big ---
children:
  poll_interval_seconds: 30
  child_silent_timeout_seconds: 600    # children get longer rope than self
  on_child_stuck:
    action: escalate                   # kill | wait | restart | escalate
    max_siblings_stuck_ratio: 0.3      # if >30% of children stuck, abort whole Big thread
  on_child_escalation:
    action: surface_to_parent          # surface_to_parent | resolve_locally | kill_child
  cascade_on_self_termination: kill_all_descendants

# --- Cancellation: two-phase, soft then hard ---
cancellation:
  grace_period_seconds: 30
  on_cancel:
    cascade_to_children: true
    preserve_state: true               # freeze state.json for possible resume
  on_force_kill:
    emit_synthetic_handoff: true       # supervisor emits on child's behalf if child hung
  triggers:
    - sigint                           # Ctrl+C on root harness
    - sigterm                          # explicit kill signal
    - budget_exhausted                 # wall-time / token budget hit
    - user_cancel_command              # Orchestrator "cancel" intent
    - parent_cancelled                 # cascade from parent
```

### Runtime contract

1. On thread start, the harness creates a heartbeat file at `paths.runtime_dir/{thread_id}.heartbeat`. The agent's tool-call wrapper touches it on every successful call.
2. A supervisor subprocess polls all heartbeats at `self.heartbeat.interval_seconds`. If any exceeds `silent_timeout_seconds`, the supervisor fires the stuck-detector chain.
3. Stuck detectors run in declared order on every poll interval. First match wins. The supervisor emits a structured diagnostic to the runtime_dir and triggers `on_self_stuck.action`.
4. For Big threads, a child-poller monitors each spawned child's heartbeat with its own timeout. Stuck children trigger `on_child_stuck.action`.
5. Escalations bubble up the thread tree toward the nearest ancestor whose schema can handle the handoff kind. If no ancestor can, it surfaces to the root Orchestrator, which always can handle by surfacing to the user.

### Thread-instance ID format

`{thread_type}-{YYYYMMDD}T{HHMMSS}Z-{content_hash_short}` where `content_hash_short` is the first 8 hex chars of SHA256 over canonical-JSON of thread inputs. UTC from day one. Example: `dev-20260417T143052Z-a3f8d21c`.

- **Prefix** → instantly identifiable in logs and filenames.
- **UTC timestamp** → sortable; future distributed-GA runs don't need migration.
- **Content hash** → deterministic; same thread type + same inputs = same ID. Free GA content-addressability.

Runtime layout per thread:
```
./.agentic/runtime/
  {thread_id}.heartbeat       # touched on every tool call
  {thread_id}.state.json      # current stage, retry counts, resumable state
  {thread_id}.log.jsonl       # stage transition events
  {thread_id}.children.json   # child IDs (Big threads only)
```

Parent-child addressing is **not** encoded in the ID — it lives in the separate `.children.json` and the `parent_thread_id` field of metrics events. Flat IDs let threads be re-parented and keep Windows paths short.

### Custom detector Python contract

```python
class StuckDetector(Protocol):
    def evaluate(self, state: ThreadState) -> StuckEvent | None: ...

# ThreadState (read-only, passed by supervisor on each poll):
#   tool_call_history, file_writes, retry_count,
#   heartbeat_age_seconds, elapsed_seconds, current_stage
#
# StuckEvent = { detector_name, rationale, evidence: dict }
```

Custom detectors run in-process with the supervisor. No sandboxing. Trust boundary: downstream users run what they install.

### Cancellation protocol (two-phase)

- **Phase 1 (soft):** Root receives cancel signal. Emits `cancel_requested` handoff to direct children. Each child stops issuing new tool calls, completes any fast in-flight call, recursively cascades if Big, emits `cancelled` handoff with last stage + reason + state snapshot, exits.
- **Phase 2 (hard):** If a child doesn't emit `cancelled` within `grace_period_seconds`, supervisor force-kills and emits a synthetic `force_killed` handoff on the child's behalf. Parent doesn't block on hung children.
- **Edge cases:**
  - Cancel during `user_review` checkpoint is a *reject*, not a cancel — returns to `pick_feature` without cascade.
  - Cancel during an in-flight LLM call: try SDK abort signal; fallback to discard-response. Token cost accepted.
  - Filesystem writes with side effects complete if they're already in flight. No rollback. Cancel is a stop, not an undo.

### Why this addresses the stated pain

User's recurring pain: agents hanging on bash calls, missing memory files, unexpected web results. The supervision primitive catches each pattern with a distinct detector (`bash_subprocess_timeout`, `expected_resource_missing`, `repeated_tool_failures`), each with declared remediation. No silent hang. No "I can't see the permission prompt" because headless agents don't prompt — they emit a spec_defect handoff that routes to the interactive root Orchestrator, which *can* prompt the user.

---

## 8. Harness enforcement of asymmetry

Carried from the prior proposal with one generalization (scoped FS proxy is no longer MCP-specific):

- **Mechanism:** scoped filesystem proxy per agent, parameterized by its permission block. Base Read/Write/Edit/Grep/Glob capabilities are only reachable through the scoped proxy.
- **Shell gating:** `run_shell` gated by `pre_authorized.shell_commands` with argv inspection (not output filtering).
- **Windows-portable:** explicitly rejects chroot / AppArmor / sandbox-exec / seccomp. Uses pure process-space path checking (`pathlib.PurePath.as_posix()` for glob matching only, not disk I/O). v2 adds Windows Job Objects for hard sandboxing.
- **Defense in depth:** passive `watchdog` file-watcher logs reads of denied paths as tripwire audit.

### 8.1 Tool Router + transport adapters

The harness is **not** an MCP server, nor an SDK wrapper. Its stable internal interface is the **Tool Router**:

```
Router.handle(ToolCall(capability, args, agent_id)) -> ToolResult
```

The router:
1. Resolves `capability` against the calling agent's permission block (default-deny).
2. If the capability is `spawn_thread`, routes to the internal spawner (never reaches a provider).
3. Otherwise dispatches to the capability's handler (scoped FS proxy, shell executor, web-fetch wrapper, etc.).
4. Emits `tool_called` / `tool_result` events (§15) and touches the calling agent's heartbeat (§7).

**Transport adapters** connect providers to the router. One adapter per provider family, selected automatically from `agents[].model`:

| `agents[].model` prefix | Adapter | Delivery |
|---|---|---|
| `claude-*` | `McpStdioAdapter` | Harness exposes an MCP server subprocess; the LLM's MCP binding points at it. Tool calls arrive as MCP requests; adapter forwards to `Router.handle`. |
| `gpt-*`, `o*-*` | `OpenAiSdkAdapter` | Harness drives the OpenAI SDK with `tool_choice`; each tool call is caught in-process via the SDK callback and handed to `Router.handle`. |
| `gemini-*` | `GeminiSdkAdapter` | Same pattern with Google's function-calling interface. |

No `transport:` config knob in v0.1. Adding a provider = writing one adapter class; the router and every capability handler are untouched.

**Why not pure MCP everywhere?** OpenAI and Gemini don't natively consume MCP — a shim per provider is required anyway. The router keeps shims thin and policy central. MCP subprocess lifecycle pain on Windows (a known regression point) stays contained in the Claude adapter rather than spreading.

**Why not pure SDK-wrap everywhere?** Throws away Claude Code's MCP ecosystem and muddies the L2 plugin story — plugins ship naturally as MCP server bundles, which slot in as another Claude-adapter MCP binding for free.

**Scoped FS proxy in this model:** for Claude, the proxy is an MCP server child process that enforces `filesystem.read/write` rules before forwarding to disk. For OpenAI/Gemini, it's an in-process handler reading the same permission block. Same policy source; different delivery. Dev/QA asymmetry is transport-independent.

**`__spawn` pseudo-capability:** an internal router handler with no `provider_bindings` dispatch. The router intercepts it before any adapter sees it. The `capabilities.spawn_thread.provider_bindings.*` entries in §4 exist so each provider's tool catalog can advertise the name — but invocation never leaves the router.

---

## 9. The three v0.1 threads

Already sketched inline in Section 4's config example. Recap with axis coordinates:

| Thread | Shape | Autonomy | Composition | Role |
|---|---|---|---|---|
| `dev_orchestrator` (root) | Graph | Bookended | Big-capable | Entry point. Interviews, picks work, spawns threads. |
| `dev` | Chained | Zero-touch | Big-capable (recursive) | Implements a feature with spec → dev → qa → validate cycles. Spawns sub-dev threads for multi-sub-feature work. |
| `research` | Chained | Bookended | Solo | Investigates a topic, produces a report. No code. |
| `audit` | Chained | Zero-touch | Solo | Reviews target against criteria, emits findings. |

Each has its supervision primitive. `dev` and root are Big-capable; `research` and `audit` are leaves.

---

## 10. Composition with prompt_lang

Unchanged in role. Carried from the prior proposal with the fixes already identified in the primitives review:

1. **Validates agent/validator prompt files.** All files referenced by `agents[].prompt_file` and `validators.*.prompt_file` pass through prompt_lang on load and in CI.
2. **Does NOT validate `agentic.config.yaml` itself.** That's JSON Schema against the sibling `agentic.config.schema.json`.
3. **`reference: true` survives for doc files only.** Agent prompts, validator prompts, and the config itself are never exempt. Foundational specs are exemplars.
4. **`directives.py` gets test coverage** for DELEGATE/DEFAULT/CHAIN/REQUIRE, even though the project itself no longer uses directive-based routing (downstream users may).
5. **File rules extended** for `*validators/*.md` and `*.agentic/agents/*.md`. CLAUDE.md rule requiring `<directives>` is dropped.
6. **Pre-1.0 fixes carried over:** Windows path handling via `pathlib.PurePath`, tiktoken required (no fallback), CHAIN regex accepts ASCII `->`, REQUIRE regex permits quoted paths with spaces.
7. **`reference: true` is rule-gated, not blanket.** Add `allow_reference: bool = False` field to `FileRule`. In `parser.py`, before the existing `reference: true` early-exit, match the file against `file_rules`; if the matching rule does not set `allow_reference: true` (or no rule matches), reject with an error listing allowed patterns. Default-deny. Agent/validator prompt rules (`.agentic/agents/*.md`, `.agentic/validators/*.md`) omit the flag; doc rules (`docs/**/*.md`, `**/README.md`) set it.
8. **Silent-drop bug in `config.py:254-261`.** `FileRule` is constructed without `skip_frontmatter` or `skip_required_tags`, so those YAML fields are silently dropped at runtime. Fix in the same patch as #7 (both touch `_parse_config`). Add a regression test that loads a YAML with `skip_frontmatter: true` and asserts the rule is honored.
9. **Drop `enforce_tag_order`.** Cosmetic (~46 LOC in `parser.py::_check_tag_order`). Tag order doesn't change what the LLM does; it's editorial. Removing it shrinks prompt_lang maintenance surface with zero behavioral loss. Post-fix prompt_lang target: ~400 LOC, not 600+.
10. **Cross-file config linter is NOT prompt_lang's job.** prompt_lang validates individual files. Existence checks for `agents[].prompt_file`, reference integrity between `capabilities`/`agents`/`threads`/`permissions`, and stage-graph well-formedness live in `agentic lint` (a sibling module shipped with the schema). See build step 1.

---

## 11. Accumulated design decisions

1. Single source of truth: `agentic.config.yaml`, LLM-agnostic, pointer files thin.
2. `reference: true` survives for doc files only.
3. Handoff at CWD root, overridable per-invocation.
4. Two validator prompts (spec + impl modes).
5. Information asymmetry is harness-enforced (scoped MCP FS proxy), not prompt-requested.
6. Task list is a sub-artifact of spec_doc; user reviews it before first dev pass.
7. Spec defect handoffs bypass retries, route to nearest Orchestrator ancestor.
8. Threads are described by 3 axes (Shape × Autonomy × Composition), not 7 categories.
9. Composition axis values are capabilities, not mandates.
10. Big = supervisor-style parent with recursive liveness checks.
11. Every project root = Big-capable Orchestrator thread.
12. Plugin format (L2) = agnostic bundle + Claude Code emitter + agnostic emitter.
13. GA target (L4) = harness + downstream projects indistinguishably.
14. Session control (L5) = start / list / kill peer Claude Code processes from inside a harness session; orthogonal to pipeline scaling, slotted at the end for staging convenience only.
15. Staging: L0 → L1 → L2 → L3 → L4 → L5. Linear ordering reflects priority, not dependency — L5 has no prerequisites among L1-L4 and could be picked up opportunistically if peer-session pain (e.g. hung sessions, cross-project orchestration) becomes a recurring issue.
16. v0.1 ships `dev_orchestrator`, `dev`, `research`, `audit` threads.

---

## 12. Resolved design decisions (Q&A round)

All eight L0 open questions have been worked through. Decisions integrated into the relevant sections above; summary here for quick reference.

1. **Shell pre-auth matcher** — structured allowlist per executable with `starts_with` / `equals` / `one_of` / `matches` / `allow_flags` / `forbidden_args` / `max_args` + regex escape hatch. Default-deny, first-match-wins. Pipes/redirects/chaining forbidden. See Section 6.
2. **YAML include** — post-load `$include` expansion. Stock YAML parser in any language; ~15 lines of expansion logic. Pure replacement (no deep merge in L0). See Section 4 Notes.
3. **Checkpoint vs interactive stage types** — kept distinct. `checkpoint` requires `surfaces[]` and `actions[]`, forbids `output_artifact`. `interactive` requires `output_artifact`, forbids `surfaces`/`actions`. JSON Schema enforces.
4. **Recursive Big semantics** — parent's `user_review` is sufficient; sub-threads skip theirs unless spec deviates materially from parent-approved scope. Mechanism: a `decompose_spawn` stage of type `spawn_each` in the `dev` thread iterates over a `subfeature_manifest` artifact produced by Spec Gen (see §4). Children are spawned with `spawn_args.sub_mode: true`, which makes them skip `user_review`; if a child's Spec Gen detects material deviation it emits a `user_review_required` handoff that routes to the nearest Orchestrator ancestor. Sub-mode `spec_validate` reads parent + sibling sub-specs as authority. Decomposition recommended by Spec Gen, approved by user at parent's `user_review`.
5. **Detector extensibility** — Python entry points for L0 (`type: python`); schema reserves `subprocess` / `endpoint` for future transports. Detectors run at poll interval, not on every tool call. See Section 7.
6. **Thread-instance IDs** — `{thread_type}-{YYYYMMDD}T{HHMMSS}Z-{content_hash_short}`. UTC, SHA256[:8] of canonical-JSON inputs. Flat (no hierarchy embedded). See Section 7.
7. **Cancel protocol** — two-phase: soft (30s grace, emit `cancelled` handoff, cascade) then hard (force-kill + synthetic handoff). Five trigger sources funnel to same protocol. See Section 7.
8. **Metrics schema** — `run.jsonl` (streaming events) + `summary.json` (post-hoc rollup). Self-only scope per thread. Tree aggregation is a scorer concern. See Section 15.

---

## 13. v0.1 definition of done

The L0 ships when all of these are true:

- [ ] `agentic.config.yaml` schema is documented in `agentic.config.schema.json` and validates the three example threads without custom overrides.
- [ ] Three thread prompts exist and validate under `prompt_lang` with the fixes carried over: `dev_orchestrator`, `dev`, `research`, `audit` (plus the seven agent prompts and two validator prompts they reference).
- [ ] Permission files for all eight agents exist and are harness-enforced via the scoped MCP FS proxy.
- [ ] Supervision primitive is wired end-to-end: heartbeats written on every tool call, poller detects `silent_timeout_seconds`, at least two stuck detectors (`bash_subprocess_timeout` and `expected_resource_missing`) are live.
- [ ] Root Orchestrator can spawn each of the three child threads, receive their completion/escalation handoffs, and resume `pick_feature`.
- [ ] `dev` thread, given a spec doc and task list, completes at least one real task end-to-end with Dev + QA asymmetry verified (QA cannot read `src/**`, Dev cannot read `tests/functional/**`).
- [ ] Handoff report is written at `paths.handoff` on every stage transition in a canonical shape.
- [x] Harness runs cleanly inside a Docker container with no hardcoded host paths (forward-compatibility for L3).
- [ ] `mutable_fields` and `fitness_emitters` sections are declared in the config even though L4 doesn't consume them yet (forward-compatibility for L4).
- [ ] Thread-instance IDs are generated per the Section 7 format and used as filename stems for heartbeat, state, log, and children files in `paths.runtime_dir`.
- [ ] `$include` expansion is implemented with cycle detection and relative-path resolution; at least one supervision and one permission reference exercise it end-to-end.
- [ ] Cancellation protocol ships both phases: soft cancel (30s grace, cascade, `cancelled` handoff) and hard cancel (force-kill, synthetic handoff). Verified by killing a stuck test thread.
- [ ] Metrics emission produces valid `run.jsonl` and `summary.json` per Section 15; both pass their sibling JSON Schemas.
- [ ] Structured shell pre-auth matcher exercises at least `executable`, `required_first_arg`, `allow_flags`, `max_args`, and the `regex` escape hatch in real permission files.
- [ ] Checkpoint and interactive stage types are distinguished in JSON Schema (required/forbidden fields per type), and the dev thread's `user_review` uses checkpoint while the orchestrator's `interview` uses interactive.
- [ ] At least one custom Python detector is wired as a smoke test, loaded via `entry_point` or `file_path` from a supervision file.

- [ ] A recursive `dev` run (parent `dev` spawns sub-`dev` threads via `decompose_spawn`) completes sequentially without deadlock; parent's `user_review` is the only user touchpoint; sub-children emit `user_review_required` only on material deviation.
- [ ] `agentic lint` passes on the example config with all L001-L030 checks enabled; an intentionally-broken fixture per error code triggers exactly that code.
- [ ] `agentic lint` runs on harness startup as a fail-fast gate before `root_thread` spawns; same binary used in L1 CI (shared code).
- [ ] Tool Router has unit coverage independent of any provider: mocked `ToolCall` events round-trip through permission checks, capability dispatch, and heartbeat emission.
- [ ] At least one transport adapter (Claude via MCP stdio) integration-tested end-to-end.

Stretch (nice-to-have for v0.1, not blocking):
- [ ] `research` and `audit` threads each complete one real run and produce a validator-PASS'd artifact.
- [ ] OpenAI or Gemini transport adapter integration-tested end-to-end.

---

## 14. Build order for v0.1

Suggested, not mandatory:

1. **Schema + lint stubs.** Draft `agentic.config.schema.json` validating the §4 worked example (including `spawn_each`, axis enums, stage-type discriminated unions). Simultaneously scaffold `agentic/lint/` with `Linter`/`LintCheck`/`LintError` skeleton and the first two checks (L001 path existence, L002 undefined-reference). Shape error codes now; they grow alongside features.
2. **Tool Router + one transport adapter.** Build the router (`handle(ToolCall) -> ToolResult`) with permission resolution, `spawn_thread` short-circuit, event emission. Implement `McpStdioAdapter` for Claude. Stub capability handlers with fakes. Unit-test the router without any provider.
3. **Supervision primitive standalone.** Heartbeat+poller loop and built-in stuck detectors, tested with fake "agents" (scripts that sleep/crash/loop). No real LLM.
4. **Scoped FS proxy (both delivery forms).** MCP subprocess for Claude; in-process handler for SDK adapters. Shared policy module reads `filesystem.read/write` from permission YAML. Windows path tests on day one.
5. **Agent prompts + prompt_lang fixes.** Write the nine prompts (7 agents + 2 validators). Apply all §10 fixes (six carried-over + `allow_reference` rule-gate + silent-drop bug + `enforce_tag_order` removal). Each new lint check lands alongside the feature it validates (L010 with stage definitions, L020 with spawn wiring, L021 with `spawn_each`).
6. **Single thread end-to-end.** `dev_orchestrator` → `dev` → one task working with Dev + QA asymmetry verified. Other threads stubbed.
7. **Round out threads.** Add `research`, `audit`, and the recursive `dev`-spawns-`dev` case via `decompose_spawn` / `sub_mode`.
8. **Pointer files + docs.** Last — thinnest deliverable, waits for the rest to stabilize.

---

## 15. Metrics schema

Two files per thread, both validated by sibling JSON Schemas (L1 CI concern): `run.jsonl` (streaming events) and `summary.json` (post-hoc rollup). Self-only scope — tree aggregation is a scorer concern, not a collection concern.

### `run.jsonl` event envelope

```json
{
  "ts": "2026-04-17T14:30:52.123Z",
  "thread_id": "dev-20260417T143052Z-a3f8d21c",
  "parent_thread_id": "dev_orchestrator-20260417T143000Z-b4ce91f0",
  "seq": 47,
  "event": "stage_completed",
  "data": { }
}
```

`seq` is monotonic per thread (dropped-event detection). `parent_thread_id` is `null` at the root.

### L0 event types (coarse-grained)

- **Lifecycle:** `thread_started`, `thread_completed`, `thread_cancelled`, `thread_escalated`, `thread_force_killed`
- **Stages:** `stage_entered`, `stage_completed`, `stage_failed`, `stage_retry`, `stage_exhausted`
- **Handoffs:** `handoff_emitted` (with `kind`: phase_complete | retry_exhausted | spec_defect)
- **Supervision:** `heartbeat_timeout`, `detector_fired` (detector name + evidence)
- **Children** (Big only): `child_spawned`, `child_completed`, `child_stuck`, `child_force_killed`
- **Validations:** `validation_pass`, `validation_fail` (validator name + criteria)

Fine-grained `tool_called` / `tool_result` events are gated behind a flag — off by default (keeps `run.jsonl` small), on for debugging or GA training runs.

### `summary.json` shape

```json
{
  "thread_id": "dev-20260417T143052Z-a3f8d21c",
  "parent_thread_id": "dev_orchestrator-...",
  "status": "complete",
  "started_at": "2026-04-17T14:30:52Z",
  "ended_at":   "2026-04-17T15:01:15Z",
  "duration_seconds": 1823.5,
  "tokens": {
    "input": 125400, "output": 18220,
    "cache_read": 89400, "cache_write": 12300,
    "total": 143620
  },
  "cost_usd": 2.34,
  "stages":       { "executed": 18, "retried": 3, "exhausted": 0 },
  "validations":  { "spec_mode": { "pass": 1, "fail": 1 },
                    "impl_mode": { "pass": 5, "fail": 2 } },
  "handoffs":     { "phase_complete": 18, "retry_exhausted": 0, "spec_defect": 0 },
  "supervision":  { "stuck_events": 0, "detector_fires": [], "force_kills": 0 },
  "tasks":        { "total": 7, "completed": 7, "failed": 0 },
  "escalations_to_user": 1,
  "children":     { "spawned": 2, "completed": 2, "cancelled": 0 }
}
```

`status` values: `complete` | `cancelled` | `budget_exceeded` | `force_killed` | `escalated`.

### Emission contract

- `run.jsonl` written line-by-line as events occur — survives crashes.
- `summary.json` written once at thread completion or cancel.
- Both validated against JSON Schema on emit: strict in debug mode, permissive in production. Telemetry never blocks execution.

### Deliberately not in L0

- **No `fitness_score` field** — that's L4's concern. Summary is raw data; the scorer computes fitness.
- **No tree aggregation** — each thread emits self-only. L4's scorer walks the tree's `.summary.json` files and aggregates however the fitness function demands.
- **Cost is best-effort** — `cost_usd` uses provider pricing at emit time. Authoritative billing: the provider's usage API.

Sibling schemas (ship with L1 CI): `metrics.run_event.schema.json` (envelope + discriminated union over event types), `metrics.summary.schema.json` (full summary shape).

---

## Summary

L0 ships a four-thread framework (`dev_orchestrator` root + `dev` + `research` + `audit`) on a config schema designed from day one to carry the weight of L1-L5. Threads are described by three orthogonal axes; composition values are capabilities, not mandates; supervision is recursive and addresses the user's stated "agents hang silently" pain directly. The scoped MCP FS proxy enforces information asymmetry between Dev and QA without relying on prompt-level politeness. Prompt_lang survives in role but with specific fixes carried over. Pre-1.0 versioning with no migration shims — the schema ships when it survives two real project bootstraps without edits. L1-L4 industrialize the pipeline-execution axis (CI, plugins, containers, self-improvement); L5 is the orthogonal session-control plane, slotted at the end of the linear staging by priority but not by dependency.
