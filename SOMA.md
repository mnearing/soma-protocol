# SOMA: Stateless Orchestration with Memory Architecture
## A Protocol for Human-AI Collaborative Building with Multiple Agents
**Author:** Michael Nearing
**Affiliation:** Aniseb (aniseb.com)
**Date:** March 2026

---

## Abstract

The most powerful AI tools available today are fundamentally stateless,
yet the work they're asked to do is fundamentally stateful. We call this
the **Statefulness Paradox**: every AI conversation starts from zero, but
the software products, business strategies, and creative projects these
conversations contribute to evolve across days, weeks, and months of
iterative effort. When a human works with multiple AI agents in parallel,
this paradox becomes a critical engineering problem: how do you maintain
continuity, prevent conflicts, enforce boundaries, and recover from
failures across agents that remember nothing?

This paper introduces SOMA (Stateless Orchestration with Memory
Architecture), a six-layer protocol for human-AI collaborative building
with multiple agents. SOMA was developed empirically during the
construction of a production-intent SaaS platform (Kai, by Aniseb) built
by a solo founder working with two AI instances simultaneously: a
strategic advisor and a technical builder.

SOMA defines six layers: Identity, Memory, Ownership, Coordination,
Lifecycle, and Safety. Each layer addresses a distinct class of failure
mode observed during development — including silent regressions, role
confusion, memory loss, file conflicts, context exhaustion, and scope
drift. The protocol comprises 21 operational rules derived from
documented process failures and discoveries, classified as essential
(required for SOMA to function) or recommended (improve the experience).

SOMA is not a theoretical model. It is a working protocol, developed and
tested during the construction of a production-intent platform that
reached functional completion in a single build day. This paper presents
the framework, the evidence, and the operational rules that any builder
can adopt immediately.

---

## 1. Introduction

### 1.1 The Statefulness Paradox

Every major large language model operates statelessly. A conversation
with Claude, GPT, or Gemini begins with no memory of prior interactions.
Context windows provide the illusion of continuity within a session, but
between sessions, the slate is wiped clean.

The pattern of bridging stateless compute with stateful storage is
well-established in computer science. HTTP is stateless; databases
provide state. Serverless functions are stateless; external stores
provide persistence. But the statefulness problem for human-AI
collaboration is meaningfully different in three ways:

1. **The state includes identity.** An AI agent doesn't just forget
   data between sessions — it forgets *who it is*. A builder agent
   that spent three hours writing production code has no memory of
   being a builder when the next session starts. Its role, scope, and
   constraints must be re-established from scratch.

2. **The state spans multiple agents with no purpose-built coordination
   infrastructure.** When two AI agents operate in different tools —
   or even different products from the same vendor — there is no
   purpose-built coordination infrastructure between them. No shared
   database, no message queue, no inter-agent API. The common ground
   is the human and the local file system. SOMA formalizes the file
   system as the coordination layer that these tools lack.

3. **The state includes coordination history.** It's not enough to know
   what was decided — you need to know which agent decided it, when,
   and whether the other agent has been informed. The provenance of
   decisions matters as much as the decisions themselves.

These three dimensions — identity persistence, infrastructure-free
multi-agent coherence, and coordination provenance — are not addressed
by traditional state management approaches. They require a purpose-built
protocol.

This need is intensified by the pace of change in AI tooling. Models
iterate monthly. Tools launch and deprecate. A practitioner may use one
AI tool for personal projects and a different one at work, or switch
tools entirely when something better arrives. Any viable orchestration
protocol must be **tool-agnostic** — defined in terms of roles, files,
and processes rather than specific platforms.

### 1.2 Failure Modes

Without a protocol, the following failure modes emerge. Every one was
observed during a single day of building with two AI agents:

**Memory loss.** Decisions made in one session are forgotten in the next.

**File conflicts.** Multiple agents write to the same file, causing
silent overwrites.

**Role confusion.** An agent assumes the wrong identity based on
ambiguous context, producing plausible but wrong-purpose outputs.

**Silent regressions.** A change makes the system worse with no error,
no warning, and no visible symptom. A 21-lesson file overwritten with a
19-lesson version loses content invisibly. Silent regressions are among
the most dangerous failure modes because they may not be detected for
days.

**Context exhaustion.** Platform limits are hit mid-task with no planned
transition, forcing unplanned session switches.

**Scope drift.** Without explicit thread tracking, sessions wander from
their objective, losing sight of all other open work.

**The Persistence Illusion.** AI session output exists only in a
transient session buffer. Output visible on screen appears captured but
ceases to exist when the session closes. The work was done. The human
saw it. But it was never persisted. This illusion — that visible means
saved — is the mechanism by which completed work is lost.

**Catastrophic data loss.** No version control, no backups, no recovery
path. A single bad overwrite destroys work permanently.

These are the failure modes observed during this implementation. The
authors expect additional modes to surface as SOMA is applied to diverse
project types, team structures, and platforms.

### 1.3 Context

SOMA was developed during the construction of Kai, a personal AI
assistant platform, by a solo founder (the author) working with:
- **Claude Chat (Opus model)** — strategic advisor
- **Claude Cowork (Sonnet model)** — technical builder

In a single build day, three builder sessions and two advisor sessions
produced a product that reached functional completion pending
infrastructure provisioning and end-to-end test execution: onboarding
wizard, full backend (auth, payments, AI integration, messaging, task
management, scheduling), dashboard, email delivery, deployment
configuration, and 111 passing tests. Along the way, 21 process failures
and discoveries were documented in real time, each producing an
operational rule.

### 1.4 Contribution

1. **The Statefulness Paradox** — a named formulation of the central
   challenge in multi-session, multi-agent AI collaboration
2. **The Persistence Illusion** — a named failure mechanism where
   visible session output is mistaken for persisted state
3. **SOMA** — a six-layer protocol with 21 operational rules addressing
   these challenges
4. **A reference implementation** with evidence from a build
   demonstrating the framework addresses observed failure modes

Like early protocol specifications (e.g., RFC 675 describing TCP), SOMA
is specified based on implementation experience and refined through
observed behavior. Unlike RFC 675, which drew on multi-year, multi-site
ARPANET experiments, SOMA's evidence base is a single intensive build by
a single practitioner. Broader validation through adoption and
replication is the intended path to maturity — and is actively
encouraged.

### 1.5 Where SOMA Operates

SOMA operates at a layer below project management. Scrum decides what to
build this sprint. Kanban visualizes work in progress. SOMA ensures the
AI agents doing the building can maintain coherence across sessions. The
two are complementary, not competing.

SOMA is also not an agent execution framework. CrewAI, LangGraph,
AutoGen, and the Claude Agent SDK address what agents can do *within* a
session. SOMA addresses what happens *between* sessions and *across*
agents: how state persists, how identity is maintained, how coordination
occurs, and how failures are recovered.

---

## 2. Related Work

### 2.1 Multi-Agent Systems

Classical MAS research (Wooldridge, Jennings, et al.) addresses agent
communication languages and coordination protocols. This work assumes
autonomous agents communicating via formal protocols — not the
human-in-the-loop, commercial-AI-tool reality of 2026.

### 2.2 LLM Agent Frameworks

| Framework | Focus | Scope |
|-----------|-------|-------|
| CrewAI | Multi-agent role-playing and task delegation | Single task execution |
| LangGraph | Stateful agent workflows as graphs | Workflow state within a defined graph |
| AutoGen | Multi-agent conversation | Agent-to-agent dialogue |
| Claude Agent SDK | Agentic tool use and planning | Single agent with tools |
| **SOMA** | **Human-AI orchestration** | **Project-level state across ad-hoc sessions** |

LangGraph checkpoints *workflow state* within a defined execution graph.
SOMA manages *project state* across ad-hoc sessions where the workflow
is not predefined. These are different kinds of state at different
scopes. The frameworks are complementary.

### 2.3 Agent Design Principles

Principles such as "one agent, one job," "agents get their own world,"
and "program memory explicitly" informed SOMA's design. SOMA
operationalizes these into a protocol with defined layers, rules, and
enforcement — moving from guidelines to engineering discipline.

### 2.4 The Gap

As of March 2026, the authors are unaware of any published framework
addressing the operational reality of a human working with multiple
commercial AI tools across days and weeks on a stateful project. SOMA
fills this gap with a tool-agnostic protocol whose six layers depend on
no specific AI platform.

---

## 3. The SOMA Model

SOMA consists of six layers. The design principle is **one layer per
failure mode class**: Identity addresses role confusion, Memory addresses
state loss, Ownership addresses file conflicts, Coordination addresses
inter-agent miscommunication, Lifecycle addresses session management
failures (including the Persistence Illusion), and Safety addresses data
loss and drift.

The layers are mutually reinforcing — a failure at one layer can
sometimes be caught by another. Safety (Layer 6) provides the broadest
backstop, catching Ownership and Coordination failures through version
control and auditing. Identity failures (Layer 1) can only be caught by
the human. No layer is fully redundant with any other.

Each layer's evidence references specific rules from the operational
rule set enumerated in Section 4.2.

```
┌─────────────────────────────────────┐
│  Layer 6: SAFETY                    │
│  Version control, backups, audits   │
├─────────────────────────────────────┤
│  Layer 5: LIFECYCLE                 │
│  Session start, monitor, end, reset │
├─────────────────────────────────────┤
│  Layer 4: COORDINATION              │
│  Handoffs, decision flow, protocols │
├─────────────────────────────────────┤
│  Layer 3: OWNERSHIP                 │
│  File rules, naming, boundaries     │
├─────────────────────────────────────┤
│  Layer 2: MEMORY                    │
│  Persistent state across sessions   │
├─────────────────────────────────────┤
│  Layer 1: IDENTITY                  │
│  Roles, capabilities, boundaries    │
└─────────────────────────────────────┘
```

### 3.1 Layer 1 — Identity

**Problem:** AI agents have no persistent identity. They infer role from
context. Ambiguous context produces subtly wrong outputs.

**Essential rules:**
- Each agent has a defined role, scope, and hard limits
- The opening prompt explicitly establishes the agent's role
- Role confusion is corrected immediately in plain language

**Recommended rules:**
- Each agent has a dedicated identity state file
  (`IDENTITY_[AGENT].md`) — making identity portable and inspectable.
  The human creates this file (or the advisor drafts and the human
  reviews); it is updated only when the role definition changes.
- Strategic decisions go to the advisor; execution to the builder

**Evidence:** The advisor loaded builder instructions and identified
itself as the builder. The human corrected it in the first exchange.
Without correction, the session would have produced wrong-type output
for its entire duration (Rule 2). The identity state file is a
preventive measure motivated by, but not yet validated by, this
observation.

### 3.2 Layer 2 — Memory

**Problem:** The file system is the only persistent memory. Not all files
function as memory — the distinction between documentation and
configuration determines whether agents inherit lessons.

**Essential rules:**
- The file system is the persistent memory for all agents
- Standing directives must be loaded into active context at session start
- Memory is organized in five layers: active context, working folder,
  version history (git), remote repository, network backup

**Recommended rules:**
- Write significant decisions to files promptly — human discipline
  supported by agent checkpoint prompts
- Historical records live on disk but are not loaded automatically

**Tension:** As standing directives accumulate, loading all into active
context may crowd the context window. Keep active context lean:
summaries in context, full docs on disk. Consolidate periodically.

**Evidence:** Operational rules saved to disk but not to active context
were not inherited by subsequent sessions (Rule 4). A lost session
output was reconstructed from two backup memory layers in 10 minutes
(Rule 5), directly validating the multiple-memory-layer design.

### 3.3 Layer 3 — Ownership

**Problem:** Multiple agents producing files leads to silent overwrites
and version confusion without clear ownership.

**Essential rules:**
- Every AI-produced file includes agent name and date in the filename
- Two agents never write to the same file
- Agents produce complete files — no partial inserts for human merging

**Recommended rules:**
- Journal entries have distinct filenames per agent
- Git covers same-day version granularity — date in filename suffices

**Evidence:** Both agents wrote to the same instructions file, creating
confusion (Rule 7). The advisor later updated the builder's file
directly; the human caught the violation and the handoff file pattern
was established (Rule 11). These directly validate the ownership rules.

### 3.4 Layer 4 — Coordination

**Problem:** Agents in separate tool environments have no built-in
communication channel. Even where direct agent-to-agent communication is
technically possible, SOMA routes coordination through the file system
by design — files are inspectable, version-controlled, and persist
across sessions. The human serves as both decision-maker (by design) and
message carrier (a current limitation that automation may reduce).

**Essential rules:**
- Agents communicate through handoff files, not writes to each other's
  files
- Handoff files are dated, attributed, read once, absorbed, archived
- The human is always the decision-maker; agents recommend

**Recommended rules:**
- Step-by-step execution with verification beats batch instructions

**Networking-inspired concepts.** SOMA's coordination model is a
shared-medium pattern — agents post to and read from a common file
system — rather than point-to-point messaging. Three concepts inform the
design: message ordering (process handoffs by date), dead letter
handling (unread handoffs flagged in audit), and the principle of
confirmed receipt (archival of a handoff signals the cycle is complete,
though confirmation is visible to the human and audit process rather
than returned to the sender).

**Evidence:** Direct update of the builder's files was caught and
replaced with a handoff file pattern (Rule 11). Batch instructions
consistently missed steps; sequential execution was reliable (Rule 12).
The preference for file-based coordination over direct agent
communication is a design principle informed by the properties of files
(inspectable, versioned, persistent) rather than a tested comparison.
The networking-inspired concepts are design heuristics not yet exercised
in practice.

### 3.5 Layer 5 — Lifecycle

**Problem:** Without session protocols, sessions start stale, run past
limits, and end with unsaved work — including the Persistence Illusion,
where output visible on screen is mistaken for persisted state.

**Essential rules:**
- Every session begins with a checklist
- Session outputs saved to disk BEFORE closing
- Platform limits tracked with safety margins — triggers at
  (limit − margin)

**Recommended rules:**
- Mid-session monitoring with warnings at thresholds
- Defined end protocol: updated instructions, state files, journals
- Open thread tracker reviewed at session start and end

**Session state machine:**

```
  PreSession → Active ⇄ Monitoring → EndProtocol → PostSession
                                         ↓ (fail)
                                      Recovery
```

Recovery uses backup memory layers (Layer 2). Re-entry guards allow
multiple sessions per work period.

**Evidence:** Upload limit hit mid-session forced an unplanned switch
(Rule 17). Session output was lost to the Persistence Illusion — output
visible on screen, human believed it was captured, session closed, output
ceased to exist. The output was reconstructed from backup memory layers
(Rule 5), validating both the end protocol rules and the
multiple-memory-layer design.

### 3.6 Layer 6 — Safety

**Problem:** Full-file overwrites mean every update replaces the previous
version permanently without version control.

**Essential rules:**
- Version control initialized before the first AI-produced file
- At least three backup layers maintained
- All files verified against current state when switching chats

**Recommended rules:**
- Commit at natural pauses; automated periodic commits as backstop
- System audit after every major build phase
- Regenerable artifacts excluded from all backups

**Evidence:** A document went through 5 unversioned overwrites (Rule 19).
Audit found 4 misplaced duplicates and stale project files (Rule 21).
Chat switch nearly caused 3 silent regressions (Rule 20). These directly
validate the version control, audit, and verification rules. The commit
frequency rule is preventive — motivated by the observation that the
unprotected window between commits existed throughout the build.

---

## 4. Implementation

### 4.1 Reference Implementation

Developed and tested with Claude Chat (Opus) as advisor, Claude Cowork
(Sonnet) as builder, local file system for memory and coordination,
Git + GitHub for versioning and remote backup, and Windows Task
Scheduler for network backup.

**Platform-specific note.** Active context (Layer 2) is implemented via
Claude Projects. Other platforms may use GPT's Custom Instructions,
Gemini's Gems, or manual document pasting. Platforms without native
project file mechanisms require manual context loading at every session
start, substantially increasing operational burden and potentially
reducing consistent protocol adherence.

**Identity template** (stored in `IDENTITY_[AGENT].md`):

```
# Identity — [Agent Name]
Role: [One sentence]
Scope: [Responsibilities]
Not in scope: [Boundaries]
Governing documents: [Standards files]
Escalation: [Uncertainty handling]
Model: [AI model]
Tool: [Platform/interface]
```

### 4.2 Rules Summary

21 rules organized by layer, classified Essential (E) or Recommended (R).
Essential rules first within each layer.

**Layer 1 — Identity**

| # | Rule | Class |
|---|------|-------|
| 1 | Separate roles — advisor thinks, builder executes | E |
| 2 | Correct role confusion immediately | E |

**Layer 2 — Memory**

| # | Rule | Class |
|---|------|-------|
| 3 | Files are memory — write decisions promptly | E |
| 4 | Standing directives in active context | E |
| 5 | Multiple memory layers — redundancy by design | E |
| 6 | Plan folder structure before session one | R |

**Layer 3 — Ownership**

| # | Rule | Class |
|---|------|-------|
| 7 | One file per AI — named, dated, never shared | E |
| 8 | Full files only — no partial inserts | E |
| 9 | Separate journal files per agent | R |
| 10 | Company docs above product docs | R |

**Layer 4 — Coordination**

| # | Rule | Class |
|---|------|-------|
| 11 | Handoff files — never write to another's files | E |
| 12 | One action, one verification | R |
| 13 | Specify shell and permissions for commands | R |
| 14 | Screenshots are first-class input | R |

**Layer 5 — Lifecycle**

| # | Rule | Class |
|---|------|-------|
| 15 | Always set working folder | E |
| 16 | Update files before new agent session | E |
| 17 | Know platform limits — plan proactively | E |
| 18 | Parallel windows, not tabs | R |

**Layer 6 — Safety**

| # | Rule | Class |
|---|------|-------|
| 19 | Version control after every natural pause | E |
| 20 | Verify on chat switch — diff before overwriting | E |
| 21 | Audit after every major phase | R |

**12 Essential, 9 Recommended.**

**If you follow only 5:** Rules 2, 3, 7, 19, 20 — preventing role
confusion, memory loss, silent overwrites, unrecoverable data loss,
and silent regressions.

### 4.3 File Ownership Model

**Direct write:** Builder writes to its working folder within defined
scope. **Produce and place:** Advisor produces content; human reviews
and saves to disk. Each file has exactly one owning agent. The human
writes anywhere — they are the orchestrator.

### 4.4 File System Layout

```
project-root/                          ← Git repository
├── _Company/                          ← Company docs (advisor owns)
├── Product/                           ← Builder's working directory
│   ├── IDENTITY_ADVISOR.md
│   ├── IDENTITY_BUILDER.md
│   ├── _Brain.md
│   ├── _SESSION_LOG.md
│   ├── _INSTRUCTIONS_[AGENT]_[DATE].md
│   ├── HANDOFF_[AGENT]_[DATE].md
│   ├── OPEN_THREADS.md
│   ├── code/  docs/  deploy/  tests/
└── .gitignore
```

---

## 5. Evaluation and Limitations

### Results

| Metric | Before SOMA | After SOMA |
|--------|-------------|------------|
| Files lost | 1 | 0 |
| Silent regressions | 3 (near-miss) | 0 |
| Misplaced duplicates | 4 | 0 |
| Stale files served | Multiple | 0 |
| Lost file recovery time | 10 min | N/A |
| Session start time | ~10 min | ~2 min |
| Version control commits | 0 | 10+ |
| Backup layers | 1 | 4 |

### Limitations

- One human, two agents, one project. Multi-human untested.
- One AI platform. Cross-platform portability expected but unverified.
  Active context mechanism (Claude Projects) is a significant
  platform-specific dependency — platforms without an equivalent
  require manual context loading, increasing operational burden.
- Some lifecycle steps remain manual (project file uploads).
- ~20% metadata overhead. Unnecessary for single-session tasks.
- Failure modes derived from one build. Completeness not claimed;
  formal FMEA is future work.
- Pre-launch build. Production validation ongoing.
- Some rules are preventive — motivated by observed patterns but not
  yet validated by the specific failure they're designed to prevent.

---

## 6. Discussion

### 6.1 The Statefulness Paradox and the Persistence Illusion

SOMA identifies two named concepts that underlie the failure modes in
human-AI collaborative building:

The **Statefulness Paradox** describes the fundamental tension: AI agents
are stateless, but the work is stateful. This is the *between-sessions*
problem — how do you maintain continuity when every session starts from
zero?

The **Persistence Illusion** describes a failure mechanism *within* a
session's end: output visible on screen appears to be captured, but
exists only in a transient session buffer. The work was done. The human
saw it. But it was never persisted. These two concepts are complementary
— one addresses the gap between sessions, the other addresses the trap
at a session's boundary.

### 6.2 The File System as Message Bus

SOMA's use of the file system is deliberately primitive: no middleware,
no message queue, no API. This is a feature — files are inspectable,
version-controlled, survive session endings, and are the lowest common
denominator across all AI tools.

**The role of Markdown.** SOMA requires Markdown for *protocol files*
(instructions, handoffs, identity files, logs). Markdown is
human-readable, AI-parseable, diffs cleanly in git, and has no
proprietary lock-in. Product files (source code, configuration) follow
ownership rules but need not be Markdown. If protocol files used binary
formats, the file-as-memory architecture would break.

### 6.3 Metadata Overhead

Protocol files totaled ~200KB alongside ~900KB of product. This overhead
is constant while the product grows. The alternative is the failure
modes of Section 1.2.

### 6.4 Human as Orchestrator

The human routes decisions, reviews outputs, manages the file system,
and maintains system integrity. SOMA minimizes this burden through
automation (scheduled backups, auto-commits), checklists, and proactive
agent warnings. The human's attention stays on decisions.

---

## 7. Future Work

- **Agent trust levels.** Graduated autonomy — from human-in-the-loop
  to notification-only to autonomous — by decision category and risk.
- **Multi-human orchestration.** Teams with shared AI agents.
- **Cross-platform validation.** GPT, Gemini, open-source ecosystems.
- **Automated lifecycle management.** Programmatic session monitoring.
- **SOMA compliance tooling.** Automated protocol adherence checks.
- **Formal failure analysis.** FMEA across diverse project types.
- **Persistence Illusion mitigation.** Platform-level auto-export or
  mandatory save gates before session close.
- **Validation of preventive rules.** Production experience to test
  rules that are currently anticipatory.

---

## 8. Conclusion

SOMA is a protocol for human-AI collaborative building with multiple
agents. Its six layers — Identity, Memory, Ownership, Coordination,
Lifecycle, and Safety — address the failure modes that emerge when a
human orchestrates stateless AI agents on a stateful project.

The protocol identifies two fundamental challenges. The Statefulness
Paradox — AI agents are stateless, but the work is stateful — drives the
need for externalized state management through the file system. The
Persistence Illusion — visible output mistaken for persisted state —
drives the need for explicit session end protocols and multiple memory
layers.

The protocol requires only a file system, version control, and a text
editor. It works with any AI platform supporting multi-turn
conversations. It is designed to scale from a solo practitioner to a
team, though multi-human orchestration awaits validation.

SOMA is a first-generation protocol. Some rules are validated by
observed failures; others are preventive measures awaiting production
experience. The framework will evolve as it is applied to more projects,
more team configurations, and more platforms. The Statefulness Paradox
and the Persistence Illusion, however, are not going away. As AI agents
grow more capable and multi-agent workflows become common, orchestration
protocols will become essential infrastructure. SOMA is a step toward
the engineering discipline this new mode of working demands.

---

## Appendix: SOMA Layer Reference Card

```
LAYER 1 — IDENTITY (Rules 1-2)
  State file: IDENTITY_[AGENT].md
  Verify: Opening prompt establishes role
  Failure: Role confusion → wrong output type

LAYER 2 — MEMORY (Rules 3-6)
  Stores: Active → Working → Git → Remote → Backup
  Format: Markdown for protocol files
  Rule: Not in a file = doesn't exist next session

LAYER 3 — OWNERSHIP (Rules 7-10)
  Format: FILENAME_[AGENT]_[DATE].md
  Rule: One writing agent per file
  Modes: Direct write (builder) / Produce-and-place (advisor)

LAYER 4 — COORDINATION (Rules 11-14)
  Medium: Handoff files
  Pattern: Write → Read+absorb → Archive confirms completion
  Rule: Never write to another agent's files

LAYER 5 — LIFECYCLE (Rules 15-18)
  States: PreSession → Active ⇄ Monitoring → EndProtocol →
          PostSession (or Recovery)
  Guards: Triggers at (limit − margin)

LAYER 6 — SAFETY (Rules 19-21)
  Layers: Git → Remote → Network backup
  Rule: Verify all files on chat switch
```

---

## Acknowledgments

SOMA was developed using Claude (Anthropic) as both the AI platform
under study and the primary tool used in drafting this work. The
framework emerged from failures encountered while building Kai, a
personal AI assistant platform, and was documented in real time.

The agent design principles referenced in Section 2.3 were foundational
to SOMA's development. The author also acknowledges the AI practitioners
and commentators whose daily work at the frontier informed the urgency
of this publication.

---

## How to Cite

Nearing, M. (2026). SOMA: Stateless Orchestration with Memory
Architecture — A Protocol for Human-AI Collaborative Building with
Multiple Agents. Aniseb Technical Report.
