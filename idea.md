# Multi-Level Kernel Debugging Orchestrator --- Design Summary

## 1. Project goal

Build a Python-based orchestration system that uses CLI coding agents
such as Claude Code, Codex CLI, or other Linux-compatible harnesses to
investigate software/kernel issues and produce evidence-backed fix
proposals.

The Python application is the **control plane**. CLI coding agents are
replaceable reasoning and execution workers.

The system should support this workflow:

1.  Accept an issue description, logs, crash dumps, and repository
    location.
2.  Triage the issue and identify likely subsystems.
3.  Browse source code and trace relevant execution paths.
4.  Retrieve architectural, historical, and runtime context.
5.  Form and challenge root-cause hypotheses.
6.  Propose a source-grounded fix.
7.  Review the proposed patch and produce a validation plan.
8.  Optionally apply and test changes in an isolated environment.

The initial system should operate primarily in read-only mode. Patch
application and command execution should be explicitly controlled.

------------------------------------------------------------------------

## 2. Core architectural principles

-   **Python owns the workflow:** orchestration, state, routing, policy,
    scheduling, persistence, and observability.
-   **CLI agents own reasoning:** Claude Code, Codex CLI, or another
    supported coding-agent harness performs assigned investigations.
-   **Tools own deterministic operations:** parsing, indexing, Git
    inspection, searches, builds, and tests should use deterministic
    tools where practical.
-   **Knowledge banks own curated repository knowledge:** architecture,
    lifecycle, invariants, concurrency rules, and subsystem
    documentation.
-   **Repository Intelligence owns code understanding:** it provides
    reusable, source-linked knowledge to all workers.
-   **Git worktrees provide isolation:** separate investigations and
    patch attempts should not corrupt the user's working tree.
-   **Evidence must be traceable:** every important claim should point
    to logs, source locations, commits, or documented knowledge.
-   **Agents communicate through contracts:** pass structured artifacts,
    not entire conversational transcripts.

Avoid making every component an LLM agent. Use LLMs for interpretation,
synthesis, and reasoning; use ordinary Python and established tools for
deterministic work.

------------------------------------------------------------------------

## 3. High-level architecture

``` text
                         User / Issue Input
                                |
                                v
                    +-----------------------+
                    | Python Master         |
                    | Orchestrator          |
                    |                       |
                    | State / Routing       |
                    | Workflow / Policies   |
                    | Session / Event Logs  |
                    +-----------------------+
                                |
             +------------------+------------------+
             |                  |                  |
             v                  v                  v
      +-------------+    +--------------+   +--------------+
      | Triage      |    | Code Browser |   | Fix Engineer |
      | Worker      |    | Worker       |   | Worker       |
      +-------------+    +--------------+   +--------------+
             |                  |                  |
             +------------------+------------------+
                                |
                                v
                    +-----------------------+
                    | CLI Harness Adapters  |
                    | Claude Code / Codex   |
                    | Process / Session     |
                    | Output / Permission   |
                    +-----------------------+
                                |
                                v
                    +-----------------------+
                    | Repository            |
                    | Intelligence API      |
                    |                       |
                    | Source / Graph        |
                    | Knowledge / Git       |
                    | Runtime Evidence      |
                    +-----------------------+
                                |
                                v
                    +-----------------------+
                    | Artifacts / Validation|
                    | Reports / Patches     |
                    | Build / Tests         |
                    +-----------------------+
```

### 3.1 Hierarchical orchestration

The master orchestrator coordinates top-level workflows. Domain
orchestrators handle subsystem-specific investigations.

Example:

``` text
Master Orchestrator
├── Triage Orchestrator
├── Code Understanding Orchestrator
│   ├── PCIe Domain Orchestrator
│   │   ├── Link Management Worker
│   │   ├── Configuration Space Worker
│   │   └── Endpoint Worker
│   ├── DMA Domain Orchestrator
│   │   ├── DMA Engine Worker
│   │   ├── DMA Mapping Worker
│   │   └── Completion / IRQ Worker
│   └── MHI Domain Orchestrator
└── Fix Orchestrator
    ├── Root Cause Analyst
    ├── Patch Generator
    ├── Independent Patch Reviewer
    └── Test Planner
```

Not every box must be a separate CLI process. A domain orchestrator may
be deterministic Python code that schedules a small number of CLI
workers and tools.

Agents should not directly invoke one another. They return structured
results to the orchestrator, which decides the next step.

------------------------------------------------------------------------

## 4. Main workflow

Example issue:

``` text
PCIe DMA transfer timeout.
DMA descriptor submitted.
No completion IRQ.
PCIe link transitioned to L1.
```

Proposed workflow:

``` text
Issue + Logs
     |
     v
Triage
     |
     +--> Parse and normalize logs
     +--> Identify symptoms and affected components
     +--> Classify likely subsystems
     +--> Generate competing hypotheses
     |
     v
Domain Router
     |
     +--> PCIe investigation
     +--> DMA investigation
     +--> IRQ investigation
     |
     v
Code Browser
     |
     +--> Find relevant symbols
     +--> Trace callers and callees
     +--> Find field reads/writes
     +--> Retrieve lifecycle and concurrency knowledge
     +--> Inspect Git history
     |
     v
Evidence Aggregator
     |
     v
Root Cause Analysis
     |
     +--> Hypothesis supported?
     |        |
     |        +--> No: request more evidence / revisit triage
     |        |
     |        +--> Yes
     v
Fix Engineer
     |
     +--> Generate candidate fix
     +--> Identify affected files and invariants
     +--> Explain trade-offs
     |
     v
Independent Review
     |
     +--> Challenge assumptions
     +--> Check scope and regressions
     +--> Identify missing tests
     |
     v
Build / Static Analysis / Tests
     |
     v
Final Evidence-Backed Report
```

The workflow must support feedback loops. A code investigation can
invalidate the initial triage hypothesis. The orchestrator should then
revisit triage or route the issue to another domain rather than forcing
a patch.

------------------------------------------------------------------------

## 5. Python project structure

A possible initial repository layout:

``` text
debug-orchestrator/
├── pyproject.toml
├── config.yaml
├── main.py
│
├── core/
│   ├── orchestrator.py
│   ├── workflow_engine.py
│   ├── task_router.py
│   ├── execution_manager.py
│   ├── state_manager.py
│   ├── policy_engine.py
│   └── event_logger.py
│
├── harness/
│   ├── base.py
│   ├── claude_code.py
│   ├── codex.py
│   ├── registry.py
│   ├── process_manager.py
│   └── response_parser.py
│
├── workers/
│   ├── triage/
│   │   ├── worker.py
│   │   └── prompts/
│   ├── code_browser/
│   │   ├── worker.py
│   │   └── prompts/
│   ├── domain/
│   │   ├── pcie.py
│   │   ├── dma.py
│   │   └── mhi.py
│   └── fix_engineer/
│       ├── worker.py
│       └── prompts/
│
├── repository_intelligence/
│   ├── indexer/
│   ├── source_index/
│   ├── graph/
│   ├── history/
│   ├── runtime/
│   ├── knowledge/
│   ├── retrieval/
│   ├── context_builder.py
│   └── mcp_server.py
│
├── tools/
│   ├── git.py
│   ├── logs.py
│   ├── source_search.py
│   ├── build.py
│   └── tests.py
│
├── schemas/
│   ├── task.py
│   ├── agent_result.py
│   ├── evidence.py
│   ├── hypothesis.py
│   ├── investigation.py
│   └── patch.py
│
├── sessions/
├── artifacts/
└── tests/
```

The repository intelligence system should ideally be independently
usable as a Python package and MCP server, separate from the debugging
orchestrator.

------------------------------------------------------------------------

## 6. CLI harness abstraction

The orchestrator should support multiple coding-agent CLIs through
adapters behind a common interface.

Responsibilities of a harness adapter:

-   Construct provider-specific CLI arguments.
-   Set the working directory and environment.
-   Configure permissions and sandbox mode.
-   Start and supervise processes.
-   Handle timeouts, cancellation, and exit codes.
-   Capture standard output and standard error.
-   Parse structured output and streaming events.
-   Preserve or resume provider sessions when supported.
-   Normalize results into the orchestrator's schema.

Conceptual interface:

``` python
from abc import ABC, abstractmethod
from dataclasses import dataclass


@dataclass
class AgentResponse:
    success: bool
    output: str
    session_id: str | None = None
    metadata: dict | None = None


class BaseHarness(ABC):

    @abstractmethod
    def execute(
        self,
        prompt: str,
        repository: str,
        read_only: bool = True,
    ) -> AgentResponse:
        ...
```

Claude Code and Codex have different CLI arguments, output formats,
session semantics, and permission models. Keep those differences inside
their adapters. Treat example command invocations as version-dependent
and verify them against the installed CLI's current help and
documentation.

Do not assume that a read-only prompt makes a process read-only. Enforce
permissions through the harness, OS sandboxing, filesystem boundaries,
and tool policy.

------------------------------------------------------------------------

## 7. Agent contracts and shared state

Avoid passing the complete transcript from one worker to another. Use
explicit schemas and artifacts.

A shared investigation state may contain:

``` python
from dataclasses import dataclass, field
from typing import Any


@dataclass
class DebugState:
    issue: str
    repository: str
    source_revision: str
    logs: list[str] = field(default_factory=list)

    subsystem_candidates: list[str] = field(default_factory=list)
    hypotheses: list[dict[str, Any]] = field(default_factory=list)
    evidence: list[dict[str, Any]] = field(default_factory=list)

    relevant_symbols: list[dict[str, Any]] = field(default_factory=list)
    candidate_fixes: list[dict[str, Any]] = field(default_factory=list)

    status: str = "initialized"
    iteration: int = 0
    metadata: dict[str, Any] = field(default_factory=dict)
```

Example triage result:

``` json
{
  "status": "triaged",
  "subsystems": ["pcie", "dma", "irq"],
  "symptoms": [
    "DMA descriptor submitted",
    "Completion interrupt not observed",
    "PCIe link transitioned to L1"
  ],
  "hypotheses": [
    {
      "id": "H1",
      "description": "DMA completion handling may be affected by a link transition",
      "confidence": "medium",
      "supporting_evidence": ["log:event-42"],
      "contradicting_evidence": []
    }
  ],
  "required_investigations": [
    "Inspect DMA completion handling",
    "Inspect PCIe power-management interaction",
    "Inspect interrupt delivery"
  ]
}
```

Confidence values should be treated as prioritization hints, not
calibrated probabilities unless the system has been evaluated and
calibrated.

Every claim should distinguish observed facts, inferred conclusions, and
unresolved questions.

------------------------------------------------------------------------

## 8. Repository Intelligence System

This is the code and knowledge layer. It should be independent of the
choice of coding-agent CLI.

It should answer questions such as:

-   Where is a function implemented?
-   Who calls it?
-   What does it call?
-   Which structures and fields does it access?
-   Which functions read or write a particular field?
-   What synchronization mechanisms protect the operation?
-   What is the subsystem lifecycle?
-   What changed in the function recently?
-   Which runtime events and stack traces relate to it?
-   What invariants could a proposed fix violate?

### 8.1 Five knowledge sources

#### A. Source intelligence

Build a structured source index, not just text chunks.

Index at least:

-   Files and paths.
-   Functions and line ranges.
-   Structures and unions.
-   Enums, typedefs, macros, and globals.
-   Function calls and references.
-   Includes and declarations.
-   Structure-field reads and writes where extractable.
-   Repository revision and configuration metadata.

Potential tools:

-   Universal Ctags: fast symbol indexing and navigation.
-   Tree-sitter: syntax-aware parsing and incremental updates.
-   Clang AST: deeper semantic information, types, declarations, and
    references where the kernel build/configuration permits it.

A practical first implementation is Ctags + Tree-sitter, adding
Clang-based semantic indexing for areas that need deeper analysis.

#### B. Code relationship graph

Represent source relationships as typed edges.

Potential relationships:

-   `CALLS`
-   `CALLED_BY`
-   `DECLARES`
-   `REFERENCES`
-   `READS_FIELD`
-   `WRITES_FIELD`
-   `INCLUDES`
-   `IMPLEMENTS`
-   `PROTECTED_BY`
-   `DEPENDS_ON`
-   `MODIFIED_BY`

Example:

``` text
foo_dma_submit()
    ├── calls --> foo_dma_prepare()
    ├── accesses --> struct foo_dev
    ├── writes --> DMA_CTRL
    └── protected_by --> dev->lock

foo_dma_irq_handler()
    ├── reads --> DMA_CTRL
    └── updates --> completion

foo_dma_wait()
    └── depends_on --> completion
```

Track provenance and confidence for every edge. Function calls and field
references may be extracted statically; lock protection, execution
context, and hardware semantics require deeper analysis or validated
annotations.

Start with SQLite tables and Python graph traversal. A dedicated graph
database is not necessary for the first version.

#### C. Architectural knowledge

Retain subsystem memory banks, but treat them as curated architectural
knowledge rather than generated summaries alone.

Suggested structure:

``` text
knowledge/
├── repository/
│   ├── overview.md
│   ├── build_system.md
│   └── subsystem_map.md
│
├── subsystems/
│   ├── pcie/
│   │   ├── architecture.md
│   │   ├── data_flow.md
│   │   ├── invariants.md
│   │   ├── lifecycle.md
│   │   ├── concurrency.md
│   │   ├── error_handling.md
│   │   └── known_issues.md
│   ├── dma/
│   ├── mhi/
│   ├── irq/
│   └── power_management/
│
└── cross_subsystem/
    ├── pcie_dma.md
    ├── pcie_mhi.md
    └── dma_irq.md
```

Important knowledge categories:

-   Architecture: components and responsibilities.
-   Data flow: how requests move through the subsystem.
-   Lifecycle: initialization, operation, suspend, resume, and teardown.
-   Invariants: properties that must remain true.
-   Concurrency: locks, execution contexts, synchronization, and
    ownership.
-   Error handling: recovery and failure paths.
-   Cross-subsystem interactions: dependencies and shared state.

Any documented invariant should include its evidence or validation
status. Do not present illustrative or LLM-generated statements as
verified facts.

#### D. Git and change intelligence

Index:

-   Commit history per file and symbol.
-   Blame information.
-   Function-level history where available.
-   Related multi-file changes.
-   Reverts and follow-up fixes.
-   Regression-introducing changes.
-   Upstream patches and backports.

Useful Git operations include `git log`, `git blame`, `git log -L`,
`git show`, and `git bisect`.

This helps answer why code exists in its current form and whether a
recent change altered an assumption.

#### E. Runtime intelligence

Normalize logs, traces, and crash information into events while
preserving the original evidence.

Example:

``` json
{
  "timestamp": "12:30:01.123",
  "cpu": 2,
  "component": "dma",
  "event": "descriptor_submitted",
  "device": "0000:01:00.0",
  "source_log_id": "log-42"
}
```

Connect runtime events to:

-   Source symbols and stack traces.
-   CPU and execution context.
-   IRQ numbers.
-   Device instances.
-   Register names and values.
-   DMA descriptors and mappings.
-   PCIe link states.
-   Kernel configuration and build revision.

------------------------------------------------------------------------

## 9. Retrieval and context assembly

Do not use a single retrieval strategy. Use a query planner that chooses
retrieval methods based on the investigation question.

  Question                         Retrieval method
  -------------------------------- ----------------------------------
  Find a function                  Exact symbol search
  Find conceptually similar code   Semantic search
  Who calls this function?         Reverse call graph
  What does it call?               Forward call graph
  Who accesses a field?            Field-reference index
  What protects an operation?      Lock and data-flow analysis
  What happens during suspend?     Lifecycle knowledge + call graph
  What changed recently?           Git history
  Where did the crash originate?   Stack trace + source mapping

A dedicated `ContextBuilder` should assemble a compact, source-linked
package for each worker.

Example investigation package:

``` text
Issue:
  DMA timeout during PCIe L1 transition

Runtime evidence:
  - Descriptor submitted
  - Completion interrupt not observed
  - Link-state transition observed

Source evidence:
  - DMA submission implementation
  - DMA completion handler
  - Link-state transition handler
  - Relevant callers and callees

Relationship evidence:
  - Shared state between submission and completion
  - Relevant field accesses
  - Synchronization paths

Architectural knowledge:
  - DMA lifecycle
  - PCIe power-management lifecycle
  - Relevant concurrency invariants

Historical evidence:
  - Recent changes to affected symbols
  - Related regression fixes

Open questions:
  - Was the descriptor completed by hardware?
  - Was the interrupt generated?
  - Was the interrupt delivered and handled?
```

The ContextBuilder should enforce a token budget, prioritize evidence,
and preserve exact file paths, line ranges, commit SHAs, and source
revisions.

The LLM should receive enough context to reason, but should be able to
request additional evidence through tools.

------------------------------------------------------------------------

## 10. Storage and technology choices

Avoid introducing too many databases at the beginning.

  Component            Initial technology         Purpose
  -------------------- -------------------------- -------------------------------
  Source parser        Tree-sitter                Syntax and code structure
  Symbol index         SQLite                     Functions, structures, macros
  Full-text search     SQLite FTS5                Exact and textual search
  Relationship graph   SQLite tables              Calls and dependencies
  Semantic index       Optional FAISS or Qdrant   Conceptual retrieval
  Knowledge banks      Markdown + YAML            Curated architecture
  History              Git                        Change intelligence
  Runtime events       SQLite                     Logs and crash evidence
  API                  Python + MCP               Agent access

These are replaceable choices, not mandatory dependencies. Start with
SQLite and add a vector database only when retrieval quality requires
it.

Every index should be tied to a repository revision:

``` json
{
  "repository": "linux",
  "branch": "vendor/kernel",
  "commit": "abc123...",
  "parser_version": "1.0",
  "indexed_at": "2026-12-06",
  "subsystems": ["pcie", "dma", "mhi"]
}
```

Do not silently combine source indexes from different revisions.

------------------------------------------------------------------------

## 11. MCP interface for coding agents

Expose Repository Intelligence through a Python API and MCP server.

Suggested tools:

  Tool                            Purpose
  ------------------------------- --------------------------------------------
  `search_symbols`                Find functions, structures, and macros
  `get_symbol`                    Return implementation with line ranges
  `get_callers`                   Find callers of a function
  `get_callees`                   Find functions called by a function
  `get_field_accesses`            Find reads and writes of a structure field
  `get_dependencies`              Retrieve connected symbols and subsystems
  `search_knowledge`              Search architecture and invariants
  `get_git_history`               Retrieve historical changes
  `get_runtime_context`           Retrieve related logs and stack traces
  `build_investigation_context`   Assemble evidence for an issue

Return source excerpts, revision identifiers, provenance, and line
ranges---not just summaries.

Both Claude Code and Codex should use the same repository knowledge
interface.

------------------------------------------------------------------------

## 12. Fix proposal and validation requirements

The fix engineer should not generate a patch merely because a symptom
appears correlated with a source function.

A fix proposal should contain:

1.  Problem statement.
2.  Root-cause hypothesis.
3.  Supporting evidence.
4.  Contradicting evidence and unresolved questions.
5.  Relevant source symbols and execution paths.
6.  Affected invariants and subsystem interactions.
7.  Candidate fix and alternatives.
8.  Expected behavior change.
9.  Regression risks.
10. Test and validation plan.

The patch reviewer should be independent of the patch generator and
explicitly challenge its assumptions.

Validation may include:

-   Build against the relevant kernel configuration.
-   Compiler warnings.
-   Sparse and relevant static analysis.
-   Unit or subsystem tests where available.
-   Targeted reproducer.
-   Regression tests.
-   Manual review of concurrency, lifecycle, and error paths.

Run builds and tests in an isolated worktree or container. Do not allow
unrestricted shell execution or modifications to the user's working
tree.

------------------------------------------------------------------------

## 13. Implementation roadmap

### Phase 1 --- Orchestration foundation

-   Shared state and schemas.
-   Agent interface.
-   Master orchestrator.
-   CLI harness abstraction.
-   Deterministic routing.
-   Execution tracing and session persistence.

**Deliverable:** A working triage → code browser → fix workflow using
one CLI harness.

### Phase 2 --- Repository indexing

-   Tree-sitter and Ctags integration.
-   File and symbol index.
-   SQLite storage.
-   Source revision tracking.
-   Exact symbol retrieval.

**Deliverable:** Reliable source navigation.

### Phase 3 --- Relationship intelligence

-   Call graph.
-   Include graph.
-   Symbol references.
-   Structure-field access index.
-   Graph traversal API.

**Deliverable:** Cross-file execution and dependency exploration.

### Phase 4 --- Knowledge banks and Git intelligence

-   Subsystem knowledge structure.
-   Lifecycle and invariant documentation.
-   Cross-subsystem relationships.
-   Incremental updates using Git history.
-   Provenance and staleness checks.

**Deliverable:** Repository-aware architectural context.

### Phase 5 --- Runtime triage and context building

-   Log normalization.
-   Stack trace mapping.
-   Event correlation.
-   Hybrid retrieval.
-   ContextBuilder and token budgeting.

**Deliverable:** Evidence-backed investigation packages.

### Phase 6 --- Fix engineering and validation

-   Root-cause analysis.
-   Candidate fix generation.
-   Independent review.
-   Patch generation.
-   Build and test integration.
-   Evaluation against historical issues.

**Deliverable:** Reviewable, source-grounded patch proposals.

------------------------------------------------------------------------

## 14. Evaluation strategy

Measure the repository intelligence and debugging workflow independently
of the underlying LLM.

Possible evaluation metrics:

  Area                   Metric
  ---------------------- ---------------------------------------------
  Symbol search          Correct symbol retrieval rate
  Source retrieval       Correct implementation and line range
  Call graph             Precision and recall on known relationships
  Dependency retrieval   Relevant dependency coverage
  Knowledge retrieval    Correct subsystem documentation retrieved
  Git intelligence       Relevant change identified
  Triage                 Correct subsystem identification
  Root cause             Evidence-supported root-cause accuracy
  Fix proposal           Patch correctness and regression rate
  Validation             Reproduction and test success

Create a benchmark from previously solved issues. Store the original
issue, source revision, relevant logs, root cause, fix commit, and
expected evidence.

Replay the same cases against different CLI agents, prompts, retrieval
strategies, and index versions.

A replayable execution trace is especially valuable because it allows
you to compare models and architecture changes on exactly the same
issue.

------------------------------------------------------------------------

## 15. Key architectural decisions

  Decision                Recommendation
  ----------------------- ---------------------------------------------
  Orchestrator language   Python
  Reasoning engine        Replaceable CLI coding agents
  Agent communication     Structured contracts and artifacts
  Agent-to-agent calls    Through master/domain orchestrators
  Repository knowledge    Independent Repository Intelligence package
  Source navigation       Ctags + Tree-sitter initially
  Deeper C semantics      Clang AST where practical
  Relationship storage    SQLite initially
  Semantic search         Optional, complementary
  Architectural memory    Versioned Markdown/YAML banks
  Runtime evidence        Normalized events + original logs
  Agent integration       MCP + Python API
  Patch execution         Isolated Git worktree
  Initial permissions     Read-only

## 16. Final design direction

The project should consist of two independently testable systems:

### A. Repository Intelligence

Understands a repository, indexes its source, builds code relationships,
maintains architectural knowledge, tracks Git history, and exposes all
of this through an API/MCP interface.

It should be reusable for: - Debugging. - Code review. - Vulnerability
analysis. - Architecture exploration. - Developer onboarding. - Impact
analysis.

### B. Debug Orchestrator

Understands reported issues, coordinates specialized investigations,
queries Repository Intelligence, accumulates evidence, generates
root-cause hypotheses, and produces fix proposals.

The final separation is:

``` text
Python Orchestrator
    |
    +-- Controls workflow
    |
    +-- Invokes CLI agents
    |
    +-- Maintains investigation state
    |
    +-- Calls Repository Intelligence
              |
              +-- Source Index
              +-- Relationship Graph
              +-- Architectural Knowledge
              +-- Git History
              +-- Runtime Evidence
              |
              +-- Context Builder
    |
    +-- Coordinates Fix Engineering
    |
    +-- Validates and reports
```

**Highest-priority first milestone:** implement the symbol index,
relationship graph, and source provenance. These provide the foundation
for reliable browsing and source-grounded fix proposals. Build the
orchestrator and CLI adapter around that foundation, then progressively
add architectural knowledge, runtime correlation, and patch engineering.
