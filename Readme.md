# Project 4 Reverse Engineering Report: Helios

*   **Project Name:** Helios
*   **Repository:** (#https://github.com/snoglobe/helios)
*   **Project Category:** Autonomous ML Research Agent / Experiment Orchestration
*   **Deadline:** April 3rd, 2026

## 1. Project Overview and Key Components

### Repository Analysis Summary

Helios is an autonomous machine learning research agent designed to support long-running experimentation workflows in machine learning research and engineering. Unlike a conventional assistant that only answers isolated prompts, Helios is structured as a persistent agent capable of planning experiments, launching commands, monitoring progress, storing findings, comparing results, and continuing work across long sessions. The repository reflects this broader goal by integrating orchestration logic, memory persistence, metrics tracking, scheduling, trigger evaluation, and local/remote execution tooling into a single system.

At a high level, Helios can be understood as a coordination layer between an LLM-based reasoning loop and the practical realities of ML experimentation. In typical ML workflows, researchers must repeatedly run scripts, inspect logs, compare metrics, write down what worked, remember what failed, and resume work after interruptions. Helios attempts to systematize all of that. The codebase shows that the system is designed not only to generate text, but to maintain continuity, preserve structured state, and operate as an ongoing research process.

From a reverse-engineering perspective, the repository revolves around several major architectural subsystems:

- **Core orchestration layer** — responsible for managing model turns, tool invocation, session progression, and the boundaries at which checkpointing may safely occur.
- **Persistent memory system** — stores structured long-term state such as goals, observations, best results, hypotheses, sources, and experiment context, making these artifacts durable across context resets and process restarts.
- **Checkpoint and context-gating system** — determines when conversation state should be summarized and archived, then rebuilds a compact continuation briefing from durable memory.
- **Metrics and observability layer** — parses metrics from stdout and log streams, stores them over time, and makes them available for dashboards, comparisons, and analysis.
- **Trigger and scheduling subsystem** — evaluates wake conditions such as timers, process exits, user messages, metric thresholds, and file/resource conditions.
- **Execution and machine tooling** — provides structured access to shell execution, background processes, file operations, machine coordination, and experiment lifecycle support.

These architectural areas reveal that Helios is designed around a few consistent engineering priorities: **durability**, **continuity**, **structured experimentation**, **low-friction observability**, and **autonomous iteration**.

### Key Components and Important Files

The following files and directories are especially important for understanding how Helios works internally:

- `helios/src/core/orchestrator.ts`  
  Controls the high-level agent loop. This file is central for understanding how Helios sequences model turns, decides when checkpointing should occur, and resets provider history while continuing the session.

- `helios/src/memory/context-gate.ts`  
  Handles checkpoint-related memory behavior. It saves checkpoint gists, persists active tasks, builds briefings from memory, and helps bridge archived context into a new active session state.

- `helios/src/memory/memory-store.ts`  
  Implements persistent structured memory storage. This is one of the most important files for understanding why Helios can survive resets and resume with durable knowledge rather than relying only on chat history.

- `helios/src/metrics/parser.ts`  
  Defines how Helios extracts metrics from ordinary stdout/log output. This file is central to the system’s non-invasive observability model.

- `helios/src/metrics/analyzer.ts`  
  Supports higher-level interpretation of stored metric series. This matters because Helios is not only collecting raw numbers but also turning them into experiment-relevant summaries.

- `helios/src/tools/compare-runs.ts`  
  Implements structured comparison between runs using stored metrics. This helps explain how Helios supports regression-style reasoning over experiments.

- `helios/src/scheduler/triggers/types.ts`  
  Defines the trigger abstractions used by the sleep/wake system. This file shows how Helios models timer, process, metric, file, resource, and message triggers under a composable interface.

- `helios/src/scheduler/trigger-scheduler.ts`  
  Contains the scheduling logic that evaluates trigger expressions and wakes suspended work when conditions are met.

- `helios/src/scheduler/state-store.ts`  
  Persists trigger-related scheduler state to disk. This file is important for understanding how sleep and wake behavior survives beyond a single in-memory runtime.

- `helios/src/init.ts`  
  Encodes critical behavioral expectations for the agent, especially around memory use, persistence discipline, and autonomous experiment management.

- `helios/README.md`  
  Documents the intended workflows, concepts, and user-facing features of the system. It is useful for connecting implementation details back to explicit design intent.

### Architectural Interpretation

Taken together, these components indicate that Helios is not a thin shell around command execution or a simple chatbot with tools. It is better understood as a persistent research workflow engine driven by an LLM, where the model is only one part of a larger architecture. The surrounding systems for memory, metrics, checkpointing, and scheduling are what allow the agent to function reliably over time.

One of the most important architectural observations is that Helios separates **transient conversational context** from **durable research state**. This is crucial because long-running ML research does not fit neatly inside a single context window. By storing structured information externally, Helios avoids treating the model’s short-term chat history as the only source of truth.

Another important observation is that Helios emphasizes **practical compatibility** with existing research workflows. Instead of forcing every experiment script to adopt a custom SDK, the system reads ordinary output, stores structured observations, and keeps the orchestration logic outside the training code itself. This lowers integration cost while still enabling autonomous monitoring and iteration.

## 2. Deep Reasoning Questions & Analysis

The following 10 linked Markdown files contain the detailed reverse-engineering analysis of major Helios design choices and architectural behaviors:

1. [Q1 — Why does Helios use filesystem checkpointing for agent state instead of in-memory snapshots?](./Q01.md)
2. [Q2 — Why does Helios use composable sleep triggers instead of hard-coded timing logic?](./Q02.md)
3. [Q3 — How does Helios support metric parsing and observability without invasive instrumentation?](./Q03.md)
4. [Q4 — Why does Helios checkpoint at explicit orchestrator boundaries instead of arbitrary code points?](./Q04.md)
5. [Q5 — Why does Helios separate durable state checkpointing from conversational control flow?](./Q05.md)
6. [Q6 — How does Helios enable regression-style experiment comparison using parsed metrics?](./Q06.md)
7. [Q7 — Why does Helios use composable triggers rather than a purely event-driven design?](./Q07.md)
8. [Q8 — How does Helios support checkpoint recovery and migration across hosts?](./Q08.md)
9. [Q9 — Why does Helios parse output instead of requiring explicit metric reporting APIs?](./Q09.md)
10. [Q10 — Why does Helios combine explicit checkpoint boundaries with developer-managed memory writes?](./Q10.md)

### What These Questions Cover

Collectively, these 10 questions are not random implementation details. They are designed to expose the deeper reasoning behind Helios’s architecture. They focus on:

- how state is persisted and recovered
- how autonomous execution survives context limitations
- how experiment observability is implemented with low friction
- how runs are monitored and compared over time
- how wake-up logic is expressed for asynchronous ML workflows
- how the system balances automation with explicit developer-controlled memory discipline

Each linked question file includes a structured analysis containing:

- a project-style framing of the question
- a repository-analysis summary
- an expanded explanation of the design decision
- source-backed technical discussion
- architectural reasoning
- practical design implications
- trade-offs and limitations
- example scenarios
- source files referenced
- final findings and conclusion

### Why These Questions Matter

These questions matter because they reveal that the value of Helios does not come from any single feature in isolation. Instead, the system’s usefulness emerges from the interaction of several design decisions:

- persistent state makes long-horizon autonomy feasible
- explicit checkpoint boundaries keep recovery coherent
- parsed metrics make experiment tracking usable without invasive code changes
- run comparison turns logged data into actionable experiment insight
- composable triggers make asynchronous orchestration practical
- structured memory transforms ephemeral conversation into durable research knowledge

In other words, the deep reasoning questions collectively explain *why Helios works as a research agent rather than merely what files exist in the repository*.

## 3. Findings and Conclusion

The reverse-engineering analysis indicates that Helios is built around a coherent and deliberate architecture for autonomous ML research rather than ad hoc tool wrapping. Across the repository and across the 10 design questions, the same high-level philosophy appears repeatedly: long-running experimentation requires durable state, structured memory, explicit control boundaries, operational observability, and flexible scheduling.

A major finding is that **durability is foundational** to the system. Helios assumes that important research state must outlive any individual provider history window or process lifetime. This is why persistent memory, checkpoint state, and structured storage are treated as core infrastructure rather than optional add-ons. In practice, this means the system can recover from context resets, crashes, and long sessions more reliably than a chat-only design.

A second key finding is that **Helios separates memory from conversation**. The repository clearly distinguishes between what the model is currently discussing and what the agent must permanently remember. This separation is essential for autonomous workflows, because conversational context is expensive, temporary, and vulnerable to truncation, while experiment knowledge must remain stable and queryable over time.

A third finding is that **Helios favors low-friction observability and practical workflow integration**. Instead of requiring users to restructure training code around a new metrics SDK, the system parses output and builds structured metrics from existing logging behavior. This suggests an architectural priority on adoption and interoperability rather than forcing rigid framework-specific integration.

A fourth finding is that **the system is intentionally designed for asynchronous, real-world experimentation**. The trigger subsystem, background execution model, and run-comparison utilities all point to a repository that expects long-lived jobs, uncertain completion times, and iterative evaluation loops. The architecture therefore reflects the realities of research operations rather than an idealized synchronous workflow.

Finally, the analysis shows that **Helios treats knowledge management as part of experimentation itself**. Best results, observations, hypotheses, and sources are meant to be stored as structured artifacts. This indicates that the repository views experiment memory not as secondary documentation, but as a first-class operational requirement for autonomous research.

Overall, Helios can be understood as a research automation platform that integrates orchestration, persistence, observability, execution control, and recovery into one agent-centered architecture. The linked 10-question analyses provide detailed evidence for the specific design decisions that support this view. Taken together, the repository demonstrates that Helios is engineered not simply to generate responses, but to persist knowledge, coordinate work, monitor progress, and continue meaningful experimentation over time.

---
