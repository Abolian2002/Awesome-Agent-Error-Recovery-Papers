# Awesome Agent Error Recovery Papers

[![Corpus](https://img.shields.io/badge/Verified_Full--Text_Corpus-142_Papers_(4%2C038_Pages)-174D7A)](./evidence/corpus_142.json)
[![Page-Level Audits](https://img.shields.io/badge/Page--Level_Audits-16_Focal_Studies-2E6B4E)](./evidence/key_claims.csv)
[![BibTeX](https://img.shields.io/badge/BibTeX-143_Entries_(Zero_Warnings)-6B4C9A)](./references.bib)
[![Survey PDF](https://img.shields.io/badge/Survey_PDF-26_Pages-B83A2D)](./recovery_survey_draft.pdf)

This repository collects, organizes, and audits research papers on **Error Recovery in Large Language Model (LLM) Agents**, accompanying our structured survey: **[Error Recovery in Large Language Model Agents: Mechanisms, Feedback, and Evaluation Evidence](./recovery_survey_draft.pdf)** (Evidence cutoff: **12 November 2026**).

Unlike static single-turn text generation, LLM agents operating over extended sequences of reasoning, tool invocations, and stateful environment updates frequently encounter runtime deviations—ranging from schema errors, reasoning loops, and tool outages to unflagged silent semantic corruption and irreversible external side effects. Crucially, **detecting or localizing an anomaly does not prove that an intervention repairs the task or respects operational constraints**.

We organize the literature around a **state-aware six-stage recovery loop** (*Detection → Diagnosis → Intervention Selection → Intervention Execution → Continuation → Verification*) coupled with experience retention over the five-tuple state $s_t = (w_t, c_t, h_t, m_t, b_t)$, and enforce a strict separation between three evaluation endpoints and one experimental design:
- **D (Diagnostic Attribution)**: Localizing the earliest critical failure step, responsible agent, or violated precondition without mutating execution state $s_t$.
- **L (Local Behavioral Repair)**: Halting an undesirable behavioral loop within a bounded observation window or revising an isolated static output/patch.
- **T (Task Completion)**: Resuming a fault-exposed episode to satisfy both terminal task predicates $G(w_T, h_T)$ and trajectory-wide safety/policy invariants $K(\rho)$ within remaining budget $b_t$.
- **C (Controlled Recovery Benefit)**: Forking identical failed checkpoints $(w_t, c_t, h_t, b_t)$ across matched continuation arms under an oracle isolation wall to measure net causal rescue ($\Delta \mathrm{SR}$, separating $n_{0\to 1}$ rescue from $n_{1\to 0}$ collateral harm).

<p align="center">
  <img src="./assets/fig01_architecture.png" width="96%" alt="Architecture of Agent Error Recovery"/>
</p>

---

## 🔍 Repository Scope & Verification Standards

Every entry in this repository is backed by full-text PDF verification and page-level metadata archived in [`evidence/`](./evidence/):
- **142 Verified Open-Full-Text Papers** (4,038 audited PDF pages, 142 unique SHA-256 checksums, zero fabricated entries, zero unverified scrape dumps), plus 1 structural reference survey (`xi2026searchagentsurvey`, [A Survey of Large Language Model-Based Search Agents](https://github.com/YunjiaXi/Awesome-Search-Agent-Papers), ACL 2026) = **143 BibTeX entries** in [`references.bib`](./references.bib).
- **58 Recent Releases** first publicly released within the one-year window `2025-11-12` to `2026-11-12` (52 primary empirical studies and 6 surveys, tracked by initial public release date rather than revision year).
- **16 Page-Level Audited Focal Studies** (+ 1 supplemental reflective-replay budget audit on **CodeTracer**), verifying exact intervention objects, oracle/gold-answer visibility, denominator definitions, snapshot exclusions, and full-cycle token budgets ([`evidence/key_claims.csv`](./evidence/key_claims.csv), [`evidence/foundational_evidence.md`](./evidence/foundational_evidence.md), [`evidence/recent_evidence.md`](./evidence/recent_evidence.md), [`evidence/supplementary_checks.md`](./evidence/supplementary_checks.md)).

<p align="center">
  <img src="./assets/fig03_taxonomy_timeline.png" width="96%" alt="Hierarchical Corpus Taxonomy and Annual Evolution"/>
</p>

---

## 📑 Table of Contents

- [Framework & Core Visual Syntheses](#-framework--core-visual-syntheses)
- [Page-Level Audited Focal Studies (16 Core + 1 Supplemental)](#-page-level-audited-focal-studies-16-core--1-supplemental)
- [1. Recovery Mechanisms & Feedback Loops (42 Papers)](#1-recovery-mechanisms--feedback-loops-42-papers)
  - [1.1 Runtime Supervision, Selective Escalation, Error Delivery & Intervention Replay](#11-runtime-supervision-selective-escalation-error-delivery--intervention-replay)
  - [1.2 State Checkpointing, Workspace Restoration & Rollback-Consistent Memory](#12-state-checkpointing-workspace-restoration--rollback-consistent-memory)
  - [1.3 Dynamic Replanning, Tree Search & World-Model Lookahead](#13-dynamic-replanning-tree-search--world-model-lookahead)
  - [1.4 Training-Time Self-Correction & Error-Injected Policy Optimization (SFT & RL)](#14-training-time-self-correction--error-injected-policy-optimization-sft--rl)
  - [1.5 Foundational Retry, Verbal Reflection, Skill Libraries & Experience Transfer](#15-foundational-retry-verbal-reflection-skill-libraries--experience-transfer)
- [2. Failure Diagnosis, Runtime Attribution & Process Verification (28 Papers)](#2-failure-diagnosis-runtime-attribution--process-verification-28-papers)
  - [2.1 Multi-Agent & Long-Horizon Failure Attribution and Trace Diagnosis](#21-multi-agent--long-horizon-failure-attribution-and-trace-diagnosis)
  - [2.2 Cloud & Microservice SRE Root-Cause Localization Agents](#22-cloud--microservice-sre-root-cause-localization-agents)
  - [2.3 Process Reward Models (PRMs) & Step-Level Credit Assignment](#23-process-reward-models-prms--step-level-credit-assignment)
- [3. Self-Correction Theoretical Limits & Automated Program Repair Agents (18 Papers)](#3-self-correction-theoretical-limits--automated-program-repair-agents-18-papers)
  - [3.1 Automated Program Repair (APR) Agents, Execution Cost & Patch Validation](#31-automated-program-repair-apr-agents-execution-cost--patch-validation)
  - [3.2 Theoretical & Mechanistic Limits of Intrinsic Self-Correction](#32-theoretical--mechanistic-limits-of-intrinsic-self-correction)
- [4. Transactional Sagas, Rollback Fences & Runtime Safety Guardrails (13 Papers)](#4-transactional-sagas-rollback-fences--runtime-safety-guardrails-13-papers)
  - [4.1 Runtime Policy Enforcement, Capability Isolation & Information-Flow Control](#41-runtime-policy-enforcement-capability-isolation--information-flow-control)
  - [4.2 Transactional Compensation (Sagas), Idempotence Fences & Incident Response](#42-transactional-compensation-sagas-idempotence-fences--incident-response)
- [5. Benchmarks, Controlled Fault Injection & Empirical Failure Studies (29 Papers)](#5-benchmarks-controlled-fault-injection--empirical-failure-studies-29-papers)
  - [5.1 Controlled Fault Injection, Silent Corruption & Protocol Chaos Suites](#51-controlled-fault-injection-silent-corruption--protocol-chaos-suites)
  - [5.2 Process Quality, Horizon Scaling & Empirical Failure Studies](#52-process-quality-horizon-scaling--empirical-failure-studies)
  - [5.3 Safety, Policy Compliance & Behavioral Risk Benchmarks](#53-safety-policy-compliance--behavioral-risk-benchmarks)
  - [5.4 Interactive Stateful Environments & Long-Context Agent Benchmarks](#54-interactive-stateful-environments--long-context-agent-benchmarks)
- [6. Related & Neighboring Agent Surveys (12 + 1 Papers)](#6-related--neighboring-agent-surveys-12--1-papers)
- [7. Minimum Reporting Checklist for Agent Recovery Experiments](#7-minimum-reporting-checklist-for-agent-recovery-experiments)
- [Repository Structure & Citation](#-repository-structure--citation)

---

## 🧭 Framework & Core Visual Syntheses

### 1. Stratified State-Consistency Boundary & Non-Transactional External Effects
Prompt-level reflection ($\mathcal{A}_h$) cannot undo external world mutations ($w_t$). Restoring $w_t$ requires tracked workspace snapshots (**AgentRewind**), transition-consistent GUI replay (**RETRACE / Lost in Recovery**), or reverse compensating transactions $\mathrm{Op}^{-1}$ (**SagaLLM**). After rollback, persistent memory $m_t$ must purge invalidated branch-local state assertions while retaining conditioned failure lessons (**Rollback-Induced Reflection**), and tool boundaries must enforce replay-versus-fork idempotence fences (**ACRFence**) against non-deterministic duplicate side effects.

<p align="center">
  <img src="./assets/fig02_state_boundary.png" width="92%" alt="Stratified State-Consistency Boundary"/>
</p>

### 2. Six-Stage Recovery Contract & Closed-Loop Control Topologies
Real systems instantiate recovery across four dominant control topologies: **(Q1)** Stateless intrinsic retry & verbal reflection; **(Q2)** Tree search & world-model lookahead; **(Q3)** Decoupled diagnostic supervision & online steering; and **(Q4)** Transactional rollback & runtime policy guardrails.

<p align="center">
  <img src="./assets/fig04_control_modes.png" width="92%" alt="Six-Stage Recovery Loop and Control Topologies"/>
</p>

### 3. Protocol C: Shared-State Forked Continuation Pipeline
To separate genuine recovery from extra compute, resampling, or oracle leakage, **Protocol C** freezes failed checkpoints $\mathcal{P}_{\mathrm{fail}}$ at fault onset and forks matched continuation arms—plain continuation/placebo replay ($Y_i^0$), diagnosis-only without rollback, and full recovery ($Y_i^u$)—under an oracle isolation wall while charging all monitoring, diagnostic, and verification tokens against the episode budget.

<p align="center">
  <img src="./assets/fig05_protocol_c.png" width="92%" alt="Protocol C Shared-State Forked Continuation Pipeline"/>
</p>

---

## 🔬 Page-Level Audited Focal Studies (16 Core + 1 Supplemental)

All tables in this repository are ordered **newest-first** by initial public release date (`YYYY.MM`). Full audit dossiers with one-based physical PDF page citations reside in [`evidence/recent_evidence.md`](./evidence/recent_evidence.md), [`evidence/foundational_evidence.md`](./evidence/foundational_evidence.md), [`evidence/supplementary_checks.md`](./evidence/supplementary_checks.md), and [`evidence/key_claims.csv`](./evidence/key_claims.csv).

| Time | Study | Changed Object & Runtime Feedback | Evaluated Endpoint & Design | Audited Interpretation Boundary (Physical PDF Pages) |
| :--- | :--- | :--- | :--- | :--- |
| 2026.10 | **[VBL](https://arxiv.org/abs/2610.41564)** | Bounded goal-stack `PUSH`/`POP`/retry/`BACKTRACKTO` under dual-horizon verify | **T** with within-episode precondition recovery (+22.1 pp AppWorld) | Backtracking revises controller planning stack $c_t$ in forward-only worlds while leaving already executed physical environment mutations intact (pp. 2–7). |
| 2026.10 | **[ReplayRCA](https://arxiv.org/abs/2610.41025)** | Single-step action replacement via deterministic OpsWorld snapshot restore | **D**/**T** (autopsy vs. live oversight) against **C** random-step placebo | Subtracts 27.7% random-placebo fix rate; reveals a $-14.5$-pt drop ($+45.2 \to +30.6, p=0.002$) from post-hoc autopsy to live oversight due to premature passive-read nudges (pp. 1–10). |
| 2026.10 | **[RITE](https://arxiv.org/abs/2610.27777)** | Continuation after matched clean, explicit-error, and silent-error prefixes | **L** (`Noticed`/refetch), **T** (judge RSR); **C** arms | Silent errors halve RSR; State Checker (81 slots, 3 models) boosts noticing/refetch without consistent RSR gain; single-site recoverable fault; GLM-5 judge has 76% human agreement ($\kappa=0.318$, pp. 6, 9, 17–20). |
| 2026.10 | **[Sentry](https://arxiv.org/abs/2610.02994)** | Schema hard repair, 5-cycle soft repair guidance, delayed-verification playbook | **L** (10-cycle check), benchmark **T**, and 200-pair **C** fork | 81.7% local resolution is not task completion; on 200 forked checkpoints, 10-cycle **L** rises 33.5%→60.5% and final scores win 74 vs. 25 (101 ties) at $1.54\times$ tokens (pp. 3–9, 15–22, 25–26). |
| 2026.09 | **[RIR](https://arxiv.org/abs/2609.18304)** | Adaptive review timing, coarse-to-fine restore point, rollback-consistent memory | **T** and component ablations across ALFWorld/SciWorld/GAIA | Separates milestone lessons from undone branch facts; reports aggregate task gains rather than paired failed-endpoint rescue; archived 12-page PDF omits its referenced appendix (pp. 3–12). |
| 2026.08 | **[AgentRewind](https://arxiv.org/abs/2608.14380)** | Aligned context & tracked workspace snapshot + distilled rewind memory | **T** and **C** (forked from 50 failed `Continue` endpoints) | Lifts failed-endpoint recovery 8.0%→30.0%; no fixed total-token/wall-clock cap; excludes root `.git`, `.env`, secrets, and remote side effects (pp. 3–7, 11–12, 15–17). |
| 2026.08 | **[RealTimeDetectionRepair](https://arxiv.org/abs/2608.02464)** | ESN+CUSUM telemetry alarm + deterministic grounding check + prefix rerun | **D** (alarm/check) and **T** on check-triggered live reruns | Rolling back to last fact-gathering step lifts success 52%→73% ($p=0.0005$ vs. 16% resampling) on triggered subset; cross-model organic AUROC drops to 0.527 (pp. 1, 3–4, 11). |
| 2026.06 | **[ToolMaze](https://arxiv.org/abs/2606.05806)** | Continuation under $2\times 2$ explicit/silent $\times$ transient/permanent DAG faults | **L** (exposure-conditioned PRR) and **T** (TSR) | Implicit faults cut PRR by 37.15%; PRR conditions on fault exposure and counts graceful termination on permanent outages as recovery (pp. 1–10). |
| 2026.04 | **[CodeTracer](https://arxiv.org/abs/2604.11641)** *(Supp. Check)* | Hierarchical trace-tree failure onset evidence; prefix hint replay | **D** (step P/R/F1) and **T** under matched acting budget | Reflective replay matches original acting iteration/token allowance while charging 5.2k–8.4k mean diagnostic tokens externally (p. 9, §4.3 & Fig. 6). |
| 2026.02 | **[Wink](https://arxiv.org/abs/2602.17037)** | Live context via async `DO/DONT` guidance from trace classifier | **L** (15-step behavioral cessation); live A/B process metrics | 90.93% single- and 79.07% multi-intervention rates measure 15-step behavioral cessation (**L**), not acceptance-tested software issue resolution (**T**); internal IDE traffic (pp. 2–8). |
| 2026.02 | **[AgentRx](https://arxiv.org/abs/2602.02475)** | Synthesized relational constraints & violation logs over recorded traces | **D** against human critical-step and category labels | Purely offline diagnostic attribution over 170 failed traces; does not execute a repair-and-resume continuation loop (pp. 5–6, 8–10). |
| 2025.12 | **[DoVer](https://arxiv.org/abs/2512.06749)** | Orchestrator message/plan edit at re-plan checkpoint + rerun | **D** validation and trial-level **T**; checkpoint reruns | Diagnostic and intervention-generation prompts expose ground-truth answers; rates use intervened trial-run denominators (3 repeats/hypothesis) with 57.6%–66.7% inconclusive runs (pp. 5–11, 19, 23–26). |
| 2025.09 | **[AgentDebug](https://arxiv.org/abs/2509.25370)** | Earliest critical-step feedback + re-rollout from $s_{t^*}$ | **D** (step/module) and **T** after targeted feedback | Stored Algorithm 1 (single-prompt detection) and §3.2 prose (step-by-step counterfactual rollouts) diverge; Table 1 (45.0%/24.3%) vs. §4 prose (50.0%/42.5%) require reconciliation (pp. 5–8). |
| 2023.10 | **[LATS](https://arxiv.org/abs/2310.04406)** | MCTS search branches, value estimates, and reflection context | **T** after executable tree search | Assumes cheap environment state cloning/reset across tree nodes, high sampling budgets, and task-specific correctness signals (pp. 3–9, 14–16). |
| 2023.08 | **[ExpeL](https://arxiv.org/abs/2308.10144)** | Cross-task textual insights + retrieved demos; supp. ALFWorld checkpoint retries | Main **T** (1-attempt transfer); supp. retry **T** | Main evaluation is single-attempt transfer after offline training; preliminary R0→R3 retry recovery is supplementary and limited to ALFWorld (pp. 4, 6, 8–10, 14–15). |
| 2023.05 | **[CRITIC](https://arxiv.org/abs/2305.11738)** | Static answer/program revision via search, Python interpreter, or Perspective API | **T** on output artifacts; ordinary vs. `CRITIC*` oracle | Output revision is not stateful environment recovery; ordinary and oracle-stopped (`CRITIC*`) settings must remain separate (pp. 4–9, 21, 24–26). |
| 2023.03 | **[Reflexion](https://arxiv.org/abs/2303.11366)** | Next trial + episodic verbal memory $m_t$; env. score, exact-match answer bit, or compiler/self-tests | **T** across reset-and-retry trials; coding pass@1 | Requires resettable trials and cumulative multi-trial budgets; HotPotQA uses binary answer-correctness signal; MBPP Python degrades under fallible self-tests (pp. 4–9, 12–13). |

---

## 1. Recovery Mechanisms & Feedback Loops (42 Papers)

### 1.1 Runtime Supervision, Selective Escalation, Error Delivery & Intervention Replay

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.11 | **SameErrorDifferentRecovery** | [Same Error, Different Recovery: How Delivery Changes LLM Agent Behavior](https://arxiv.org/abs/2611.11581) | arXiv |
| 2026.10 | **Sentry** | [Sentry: Learning to Recover from LLM Agent Failures at Test Time](https://arxiv.org/abs/2610.02994) | arXiv |
| 2026.08 | **RetrySwitchAbstain** | [Bench2Robust: Scenario-Controlled Recovery for Tool-Using Agents](https://arxiv.org/abs/2608.11977) | arXiv |
| 2026.08 | **DARC** | [Diagnosis Before Recovery: Turning Agent Failures into Selective Self-Correction](https://arxiv.org/abs/2608.11772) | arXiv |
| 2026.08 | **RealTimeDetectionRepair** | [Real-Time Detection and Repair of LLM Agent Failures](https://arxiv.org/abs/2608.02464) | arXiv |
| 2026.02 | **Wink** | [Wink: Recovering from Misbehaviors in Coding Agents](https://arxiv.org/abs/2602.17037) | AIware 2026 |
| 2026.02 | **ReIn** | [ReIn: Conversational Error Recovery with Reasoning Inception](https://arxiv.org/abs/2602.17022) | ICLR 2026 |
| 2025.12 | **DoVer** | [DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems](https://arxiv.org/abs/2512.06749) | ICLR 2026 |
| 2025.10 | **SupervisorAgent** | [Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems](https://arxiv.org/abs/2510.26585) | ICLR 2026 |
| 2025.09 | **AgentDebug** | [Where LLM Agents Fail and How They can Learn From Failures](https://arxiv.org/abs/2509.25370) | ICML 2026 Workshop (author-listed) |
| 2025.08 | **SHIELDA** | [SHIELDA: Structured Handling of Exceptions in LLM-Driven Agentic Workflows](https://arxiv.org/abs/2508.07935) | arXiv |
| 2025.03 | **StepwiseRollback** | [Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent](https://arxiv.org/abs/2503.02519) | EMNLP 2025 |

### 1.2 State Checkpointing, Workspace Restoration & Rollback-Consistent Memory

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.10 | **LostInRecovery** | [Lost in Recovery: Demystifying Recovery Behavior of Computer-Use Agents via Goal-Oriented Action Replay](https://arxiv.org/abs/2610.27954) | arXiv |
| 2026.09 | **RollbackInducedReflection** | [Rollback the World, Keep the Reflection: Rollback-Induced Reflection for Long-Horizon LLM Agents](https://arxiv.org/abs/2609.18304) | arXiv |
| 2026.08 | **AgentRewind** | [AgentRewind: Recoverable Execution for Long-Horizon LLM Agents](https://arxiv.org/abs/2608.14380) | arXiv |
| 2025.12 | **RollbackDocWorkflow** | [Automating Complex Document Workflows via Stepwise and Rollback-Enabled Operation Orchestration](https://arxiv.org/abs/2512.04445) | AAAI 2026 |

### 1.3 Dynamic Replanning, Tree Search & World-Model Lookahead

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.10 | **VerifyBacktrackLoop** | [Verify–Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents](https://arxiv.org/abs/2610.41564) | arXiv |
| 2026.04 | **CyclicSubtaskGraphs** | [Complete Cyclic Subtask Graphs for Tool-Using LLM Agents: Flexibility, Cost, and Bottlenecks in Long-Horizon Workflows](https://arxiv.org/abs/2604.22820) | TMLR 2026 |
| 2024.11 | **WebDreamer** | [Is Your LLM Secretly a World Model of the Internet? Model-Based Planning for Web Agents](https://arxiv.org/abs/2411.06559) | TMLR 2025 |
| 2024.11 | **Magentic-One** | [Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks](https://arxiv.org/abs/2411.04468) | arXiv |
| 2024.10 | **AgentOccam** | [AgentOccam: A Simple Yet Strong Baseline for LLM-Based Web Agents](https://arxiv.org/abs/2410.13825) | ICLR 2025 |
| 2024.08 | **WebPilot** | [WebPilot: A Versatile and Autonomous Multi-Agent System for Web Task Execution with Strategic Exploration](https://arxiv.org/abs/2408.15978) | AAAI 2025 |
| 2024.07 | **TreeSearchAgents** | [Tree Search for Language Model Agents](https://arxiv.org/abs/2407.01476) | TMLR 2025 |
| 2024.06 | **ReST-MCTSStar** | [ReST-MCTS*: LLM Self-Training via Process Reward Guided Tree Search](https://arxiv.org/abs/2406.03816) | NeurIPS 2024 |
| 2023.10 | **LATS** | [Language Agent Tree Search Unifies Reasoning Acting and Planning in Language Models](https://arxiv.org/abs/2310.04406) | ICML 2024 |

### 1.4 Training-Time Self-Correction & Error-Injected Policy Optimization (SFT & RL)

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.06 | **SelfEvolvingInDist** | [Self-evolving LLM agents with in-distribution Optimization](https://arxiv.org/abs/2606.07367) | ICML 2026 |
| 2026.01 | **Fission-GRPO** | [Robust Tool Use via Fission-GRPO: Learning to Recover from Execution Errors](https://arxiv.org/abs/2601.15625) | ACL 2026 |
| 2025.09 | **PALADIN** | [PALADIN: Self-Correcting Language Model Agents to Cure Tool-Failure Cases](https://arxiv.org/abs/2509.25238) | ICLR 2026 |
| 2025.09 | **FailureMakesAgentStronger** | [Failure Makes the Agent Stronger: Enhancing Accuracy through Structured Reflection for Reliable Tool Interactions](https://arxiv.org/abs/2509.18847) | ACL 2026 |
| 2024.09 | **SCoRe** | [Training Language Models to Self-Correct via Reinforcement Learning](https://arxiv.org/abs/2409.12917) | arXiv |
| 2024.07 | **RISE** | [Recursive Introspection: Teaching Language Model Agents How to Self-Improve](https://arxiv.org/abs/2407.18219) | arXiv |

### 1.5 Foundational Retry, Verbal Reflection, Skill Libraries & Experience Transfer

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2024.06 | **Trace-OptoPrime** | [Trace is the Next AutoDiff: Generative Optimization with Rich Feedback, Execution Traces, and LLMs](https://arxiv.org/abs/2406.16218) | arXiv |
| 2024.03 | **QueryAgent** | [QueryAgent: A Reliable and Efficient Reasoning Framework with Environmental Feedback-based Self-Correction](https://arxiv.org/abs/2403.11886) | ACL 2024 |
| 2024.02 | **CodeAct** | [Executable Code Actions Elicit Better LLM Agents](https://arxiv.org/abs/2402.01030) | ICML 2024 |
| 2023.10 | **ThoughtPropagation** | [Thought Propagation: An Analogical Approach to Complex Reasoning with Large Language Models](https://arxiv.org/abs/2310.03965) | ICLR 2024 |
| 2023.08 | **ExpeL** | [ExpeL: LLM Agents Are Experiential Learners](https://arxiv.org/abs/2308.10144) | AAAI 2024 |
| 2023.05 | **Voyager** | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) | TMLR 2024 |
| 2023.05 | **CRITIC** | [CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing](https://arxiv.org/abs/2305.11738) | ICLR 2024 |
| 2023.04 | **SelfDebugging** | [Teaching Large Language Models to Self-Debug](https://arxiv.org/abs/2304.05128) | ICLR 2024 |
| 2023.03 | **SelfRefine** | [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) | NeurIPS 2023 |
| 2023.03 | **Reflexion** | [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) | NeurIPS 2023 |
| 2022.10 | **ReAct** | [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | ICLR 2023 |

---

## 2. Failure Diagnosis, Runtime Attribution & Process Verification (28 Papers)

### 2.1 Multi-Agent & Long-Horizon Failure Attribution and Trace Diagnosis

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.10 | **ReplayRCA** | [ReplayRCA: Measuring Post-hoc Diagnosis and Live Oversight of Agent Failures by Counterfactual Replay](https://arxiv.org/abs/2610.41025) | arXiv |
| 2026.09 | **Traverse** | [Locating Hidden Failures Makes Long-Horizon Agents More Reliable](https://arxiv.org/abs/2609.17930) | arXiv |
| 2026.08 | **LongRCABench** | [LongRCA Bench: Root-Cause Localization in Long-Horizon Agent Trajectories](https://arxiv.org/abs/2608.15242) | arXiv |
| 2026.06 | **StepFinder** | [StepFinder: A Temporal Semantic Framework for Failure Attribution in Multi-Agent Systems](https://arxiv.org/abs/2606.03467) | KDD 2026 |
| 2026.05 | **VerifyMAS** | [VerifyMAS: Hypothesis Verification for Failure Attribution in LLM-based Multi-Agent Systems](https://arxiv.org/abs/2605.17467) | NeurIPS 2026 |
| 2026.04 | **TraceElephant** | [Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems](https://arxiv.org/abs/2604.22708) | ACL 2026 |
| 2026.04 | **SelfImprovingErrorDiag** | [Towards Self-Improving Error Diagnosis in Multi-Agent Systems](https://arxiv.org/abs/2604.17658) | ACL 2026 Findings |
| 2026.04 | **CodeTracer** | [CodeTracer: Towards Traceable Agent States](https://arxiv.org/abs/2604.11641) | arXiv |
| 2026.02 | **AgentFixer** | [AgentFixer: From Failure Detection to Fix Recommendations in LLM Agentic Systems](https://arxiv.org/abs/2603.29848) | arXiv |
| 2026.02 | **AgentRx** | [AgentRx: Diagnosing AI Agent Failures from Execution Trajectories](https://arxiv.org/abs/2602.02475) | EMNLP 2026 Findings |
| 2025.09 | **AGENTRACER** | [AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems?](https://arxiv.org/abs/2509.03312) | arXiv |
| 2025.08 | **AegisEnvironmentFailures** | [Aegis: Taxonomy and Optimizations for Overcoming Agent-Environment Failures in LLM Agents](https://arxiv.org/abs/2508.19504) | arXiv |
| 2025.08 | **ExploringAgentFailures** | [Exploring Autonomous Agents: A Closer Look at Why They Fail When Completing Tasks](https://arxiv.org/abs/2508.13143) | ASE 2025 NIER |
| 2025.05 | **TRAIL** | [TRAIL: Trace Reasoning and Agentic Issue Localization](https://arxiv.org/abs/2505.08638) | arXiv |
| 2025.04 | **WhoWhen** | [Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems](https://arxiv.org/abs/2505.00212) | ICML 2025 |
| 2025.03 | **MAST** | [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) | NeurIPS 2025 (D&B) |

### 2.2 Cloud & Microservice SRE Root-Cause Localization Agents

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.08 | **GALA** | [GALA: Graph-Augmented LLM Agents for Root Cause Analysis and Incident Response in Microservices](https://arxiv.org/abs/2608.08968) | ASE 2026 |
| 2026.01 | **AgenticMemoryRCA** | [Agentic Memory Enhanced Recursive Reasoning for Root Cause Localization in Microservices](https://arxiv.org/abs/2601.02732) | ICSE-SEIP 2026 |
| 2025.02 | **FlowOfAction** | [Flow-of-Action: SOP Enhanced LLM-Based Multi-Agent System for Root Cause Analysis](https://arxiv.org/abs/2502.08224) | WWW 2025 Industry |
| 2023.10 | **RCAgent** | [RCAgent: Cloud Root Cause Analysis by Autonomous Agents with Tool-Augmented Large Language Models](https://arxiv.org/abs/2310.16340) | CIKM 2024 |

### 2.3 Process Reward Models (PRMs) & Step-Level Credit Assignment

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.07 | **KV-PRM** | [KV-PRM: Efficient Process Reward Modeling via KV-Cache Transfer for Multi-Agent Test-Time Scaling](https://arxiv.org/abs/2607.09153) | NeurIPS 2026 |
| 2026.04 | **ContrastiveMIPRM** | [Efficient Process Reward Modeling via Contrastive Mutual Information](https://arxiv.org/abs/2604.10660) | ACL 2026 |
| 2026.04 | **AligningAgentsViaPlanning** | [Aligning Agents via Planning: A Benchmark for Trajectory-Level Reward Modeling](https://arxiv.org/abs/2604.08178) | ACL 2026 |
| 2026.02 | **CSO** | [Verified Critical Step Optimization for LLM Agents](https://arxiv.org/abs/2602.03412) | ACL 2026 Findings |
| 2025.11 | **AgentPRM** | [AgentPRM: Process Reward Models for LLM Agents via Step-Wise Promise and Progress](https://arxiv.org/abs/2511.08325) | arXiv |
| 2025.10 | **HiPRAG** | [HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation](https://arxiv.org/abs/2510.07794) | ICLR 2026 |
| 2025.09 | **iStar** | [Agentic Reinforcement Learning with Implicit Step Rewards](https://arxiv.org/abs/2509.19199) | arXiv |
| 2024.10 | **PAVs** | [Rewarding Progress: Scaling Automated Process Verifiers for LLM Reasoning](https://arxiv.org/abs/2410.08146) | arXiv |

---

## 3. Self-Correction Theoretical Limits & Automated Program Repair Agents (18 Papers)

### 3.1 Automated Program Repair (APR) Agents, Execution Cost & Patch Validation

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.06 | **ToRunOrNotToRunAPR** | [To Run or Not to Run: Analyzing the Cost-Effectiveness of Code Execution in LLM-Based Program Repair](https://arxiv.org/abs/2606.26978) | ISSTA 2026 |
| 2026.04 | **DynamicAnalysisDebuggingAgents** | [Empowering Autonomous Debugging Agents with Efficient Dynamic Analysis](https://arxiv.org/abs/2604.24212) | FSE 2026 |
| 2026.04 | **TraceGuidedProgramRepair** | [From Guessing to Seeing: Enhancing LLM-Based Program Repair via Trace-Guided Multi-strategy Debate](https://arxiv.org/abs/2604.02647) | ASE 2026 |
| 2025.10 | **AbstainValidateAPR** | [Abstain and Validate: A Dual-LLM Policy for Reducing Noise in Agentic Program Repair](https://arxiv.org/abs/2510.03217) | ICSE-SEIP 2026 |
| 2025.07 | **TraeAgent** | [Trae Agent: An LLM-based Agent for Software Engineering with Test-time Scaling](https://arxiv.org/abs/2507.23370) | arXiv |
| 2024.12 | **SWE-Gym** | [Training Software Engineering Agents and Verifiers with SWE-Gym](https://arxiv.org/abs/2412.21139) | ICML 2025 |
| 2024.10 | **SWE-Search** | [SWE-Search: Enhancing Software Agents with Monte Carlo Tree Search and Iterative Refinement](https://arxiv.org/abs/2410.20285) | ICLR 2025 |
| 2024.08 | **SpecRover** | [SpecRover: Code Intent Extraction via LLMs](https://arxiv.org/abs/2408.02232) | ICSE 2025 |
| 2024.07 | **Agentless** | [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) | arXiv |
| 2024.04 | **AutoCodeRover** | [AutoCodeRover: Autonomous Program Improvement](https://arxiv.org/abs/2404.05427) | ISSTA 2024 |
| 2024.03 | **RepairAgent** | [RepairAgent: An Autonomous, LLM-Based Agent for Program Repair](https://arxiv.org/abs/2403.17134) | arXiv |
| 2022.07 | **CodeT** | [CodeT: Code Generation with Generated Tests](https://arxiv.org/abs/2207.10397) | ICLR 2023 |

### 3.2 Theoretical & Mechanistic Limits of Intrinsic Self-Correction

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2025.01 | **ProgCo** | [ProgCo: Program Helps Self-Correction of Large Language Models](https://arxiv.org/abs/2501.01264) | ACL 2025 |
| 2024.12 | **DarkSideSelfCorrection** | [Understanding the Dark Side of LLMs' Intrinsic Self-Correction](https://arxiv.org/abs/2412.14959) | arXiv |
| 2024.10 | **SuperCorrect** | [SuperCorrect: Advancing Small LLM Reasoning with Thought Template Distillation and Self-Correction](https://arxiv.org/abs/2410.09008) | ICLR 2025 |
| 2024.04 | **SLMsNeedStrongVerifiers** | [Small Language Models Need Strong Verifiers to Self-Correct Reasoning](https://arxiv.org/abs/2404.17140) | ACL 2024 Findings |
| 2023.10 | **LLMsCannotSelfCorrect** | [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) | ICLR 2024 |
| 2023.06 | **IsSelfRepairSilverBullet** | [Is Self-Repair a Silver Bullet for Code Generation?](https://arxiv.org/abs/2306.09896) | ICLR 2024 |

---

## 4. Transactional Sagas, Rollback Fences & Runtime Safety Guardrails (13 Papers)

### 4.1 Runtime Policy Enforcement, Capability Isolation & Information-Flow Control

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.04 | **TraceSafe** | [TraceSafe: A Systematic Assessment of LLM Guardrails on Multi-Step Tool-Calling Trajectories](https://arxiv.org/abs/2604.07223) | COLM 2026 |
| 2025.09 | **AgentGuardRV** | [AgentGuard: Runtime Verification of AI Agents](https://arxiv.org/abs/2509.23864) | ASE 2025 Workshop |
| 2025.07 | **WebGuard** | [WebGuard: Building a Generalizable Guardrail for Web Agents](https://arxiv.org/abs/2507.14293) | arXiv |
| 2025.05 | **Fides** | [Securing AI Agents with Information-Flow Control](https://arxiv.org/abs/2505.23643) | arXiv |
| 2025.05 | **LlamaFirewall** | [LlamaFirewall: An open source guardrail system for building secure AI agents](https://arxiv.org/abs/2505.03574) | arXiv |
| 2025.04 | **Progent** | [Progent: Securing AI Agents with Privilege Control](https://arxiv.org/abs/2504.11703) | arXiv |
| 2025.03 | **ShieldAgent** | [ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning](https://arxiv.org/abs/2503.22738) | arXiv |
| 2025.03 | **CaMeL** | [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) | arXiv |
| 2025.03 | **AgentSpec** | [AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents](https://arxiv.org/abs/2503.18666) | ICSE 2026 |
| 2024.06 | **GuardAgent** | [GuardAgent: Safeguard LLM Agents via Knowledge-Enabled Reasoning](https://arxiv.org/abs/2406.09187) | ICML 2025 |

### 4.2 Transactional Compensation (Sagas), Idempotence Fences & Incident Response

| Time | Method / System | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.03 | **ACRFence** | [ACRFence: Preventing Semantic Rollback Attacks in Agent Checkpoint-Restore](https://arxiv.org/abs/2603.20625) | CoDAIM Workshop 2026 |
| 2026.02 | **AIR-IncidentResponse** | [AIR: Improving Agent Safety through Incident Response](https://arxiv.org/abs/2602.11749) | ICML 2026 |
| 2025.03 | **SagaLLM** | [SagaLLM: Context Management, Validation, and Transaction Guarantees for Multi-Agent LLM Planning](https://arxiv.org/abs/2503.11951) | arXiv |

---

## 5. Benchmarks, Controlled Fault Injection & Empirical Failure Studies (29 Papers)

### 5.1 Controlled Fault Injection, Silent Corruption & Protocol Chaos Suites

| Time | Benchmark / Suite | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.10 | **MCPFaults** | [Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance](https://arxiv.org/abs/2610.32555) | NeurIPS 2026 |
| 2026.10 | **RITE** | [RITE: Evaluating End-to-End Resilience to Silent Tool Errors in E-Commerce Agentic Systems](https://arxiv.org/abs/2610.27777) | arXiv |
| 2026.10 | **CUA-Recovery** | [CUA-Recovery: Benchmarking Error Recovery in Long-Horizon Computer-Use Agents](https://arxiv.org/abs/2610.27645) | arXiv |
| 2026.10 | **RATED** | [RATED: Reliability-Aware AI Agent Tool Retrieval via Execution Dynamics](https://arxiv.org/abs/2610.13889) | CIKM 2026 |
| 2026.08 | **AgentChaos** | [AgentChaos: Chaos Engineering for Agent Systems via Programmatic Fault Injection](https://arxiv.org/abs/2608.06790) | ASE 2026 |
| 2026.07 | **ToolFailBench** | [ToolFailBench: Diagnosing Tool-Use Failures in LLM Agents](https://arxiv.org/abs/2607.04686) | ICML 2026 Workshop |
| 2026.06 | **ToolMaze** | [When Tools Fail: Benchmarking Dynamic Replanning and Anomaly Recovery in LLM Agents](https://arxiv.org/abs/2606.05806) | arXiv |

### 5.2 Process Quality, Horizon Scaling & Empirical Failure Studies

| Time | Benchmark / Study | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.10 | **CompoundAIReliability** | [Compound AI System Reliability: A Failure Taxonomy and Resilience Pattern Catalog from 150 Production Incidents](https://arxiv.org/abs/2610.02503) | ICML 2026 Workshop |
| 2026.04 | **HORIZON** | [The Long-Horizon Task Mirage? Diagnosing Where and Why Agentic Systems Break](https://arxiv.org/abs/2604.11978) | arXiv |
| 2026.03 | **AgentProcessBench** | [AgentProcessBench: Diagnosing Step-Level Process Quality in Tool-Using Agents](https://arxiv.org/abs/2603.14465) | KDD 2026 (author-listed) |
| 2026.02 | **SWEBenchInAPR** | [What's in a Benchmark? The Case of SWE-Bench in Automated Program Repair](https://arxiv.org/abs/2602.04449) | ICSE-SEIP 2026 |
| 2026.01 | **WhenAgentsFail** | [When Agents Fail: A Comprehensive Study of Bugs in LLM Agents with Automated Labeling](https://arxiv.org/abs/2601.15232) | ISSRE 2026 |
| 2025.06 | **SWETrajectoryStudy** | [Understanding Software Engineering Agents: A Study of Thought-Action-Result Trajectories](https://arxiv.org/abs/2506.18824) | ASE 2025 |
| 2025.06 | **APRTraceability** | [Understanding Automated Program Repair Agents Through the Lens of Traceability: An Empirical Study](https://arxiv.org/abs/2506.08311) | ISSTA 2026 |
| 2025.03 | **BeyondFinalCode** | [Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios](https://arxiv.org/abs/2503.12374) | ICSE 2026 |

### 5.3 Safety, Policy Compliance & Behavioral Risk Benchmarks

| Time | Benchmark / Suite | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.05 | **LITMUS** | [LITMUS: Benchmarking Behavioral Jailbreaks of LLM Agents in Real OS Environments](https://arxiv.org/abs/2605.10779) | NeurIPS 2026 Oral |
| 2024.10 | **ST-WebAgentBench** | [ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents](https://arxiv.org/abs/2410.06703) | ICLR 2026 |
| 2024.06 | **AgentDojo** | [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) | NeurIPS 2024 |
| 2024.01 | **R-Judge** | [R-Judge: Benchmarking Safety Risk Awareness for LLM Agents](https://arxiv.org/abs/2401.10019) | EMNLP 2024 Findings |
| 2023.09 | **ToolEmu** | [Identifying the Risks of LM Agents with an LM-Emulated Sandbox](https://arxiv.org/abs/2309.15817) | ICLR 2024 |

### 5.4 Interactive Stateful Environments & Long-Context Agent Benchmarks

| Time | Benchmark / Environment | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2025.11 | **LoCoBench-Agent** | [LoCoBench-Agent: An Interactive Benchmark for LLM Agents in Long-Context Software Engineering](https://arxiv.org/abs/2511.13998) | arXiv |
| 2024.08 | **ToolSandbox** | [ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities](https://arxiv.org/abs/2408.04682) | arXiv |
| 2024.07 | **AppWorld** | [AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents](https://arxiv.org/abs/2407.18901) | ACL 2024 |
| 2024.06 | **τ-bench** | [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) | ICLR 2025 |
| 2024.05 | **SWE-agent** | [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) | NeurIPS 2024 |
| 2024.04 | **OSWorld** | [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) | NeurIPS 2024 |
| 2023.10 | **SWE-bench** | [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) | ICLR 2024 |
| 2023.07 | **WebArena** | [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) | ICLR 2024 |
| 2023.06 | **InterCode** | [InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback](https://arxiv.org/abs/2306.14898) | NeurIPS 2023 (D&B) |

---

## 6. Related & Neighboring Agent Surveys (12 + 1 Papers)

| Time | Survey | Paper Title | Venue |
| :--- | :--- | :--- | :--- |
| 2026.06 | **SafeAgentSurvey** | [Toward Safe LLM Agents: A Survey of Specification, Verification, and Enforcement](https://arxiv.org/abs/2608.14590) | arXiv |
| 2026.06 | **HarnessSurvey** | [From Question Answering to Task Completion: A Survey on Agent System and Harness Design](https://arxiv.org/abs/2606.20683) | arXiv |
| 2026.05 | **StorageToExperienceMemorySurvey** | [From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms](https://arxiv.org/abs/2605.06716) | ACL 2026 Findings |
| 2026.04 | **MemorySecuritySurvey** | [A Survey on Long-Term Memory Security in LLM Agents: Attacks, Defenses, and Governance Across the Memory Lifecycle](https://arxiv.org/abs/2604.16548) | EMNLP 2026 |
| 2026.01 | **AgentMemorySecondHalfSurvey** | [A Survey of Agent Memory in the Second Half: Towards Self-Evolving and Long-Horizon Agents](https://arxiv.org/abs/2602.06052) | TMLR 2026 (Survey) |
| 2026 | **TrajectoryAnalysisSurvey** | [A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](https://portal.fis.tum.de/en/publications/a-survey-for-llm-agent-trajectory-analysis-from-failure-attributi/) | IEEE TSE 2026 (Accepted) |
| 2025.08 | **FeedbackMechanismSurvey** | [A Survey on the Feedback Mechanism of LLM-based AI Agents](https://www.ijcai.org/proceedings/2025/1175) | IJCAI 2025 Survey |
| 2025.07 | **SelfEvolvingAgentsSurvey** | [A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence](https://arxiv.org/abs/2507.21046) | TMLR 2026 |
| 2025.06 | **LLMProgramRepairSurvey** | [A Survey of LLM-based Automated Program Repair: Taxonomies, Design Paradigms, and Applications](https://arxiv.org/abs/2506.23749) | arXiv |
| 2025.03 | **AgentEvaluationSurvey** | [A Survey on Evaluation of LLM-based Agents](https://arxiv.org/abs/2503.16416) | ACL 2026 Findings |
| 2024.09 | **SEAgentsSurvey** | [Large Language Model-Based Agents for Software Engineering: A Survey](https://arxiv.org/abs/2409.02977) | ACM TOSEM |
| 2024.06 | **CriticalSelfCorrectionSurvey** | [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs](https://arxiv.org/abs/2406.01297) | TACL 2024 |

- **Structural Reference Template**: [A Survey of Large Language Model-Based Search Agents](https://aclanthology.org/2026.acl-long.415/) (*Xi et al., ACL 2026*; companion repo: [YunjiaXi/Awesome-Search-Agent-Papers](https://github.com/YunjiaXi/Awesome-Search-Agent-Papers)), cited in our bibliography (`xi2026searchagentsurvey`) as an external structural exemplar.

---

## 7. Minimum Reporting Checklist for Agent Recovery Experiments

To make recovery claims auditable and prevent denominator inflation, oracle leakage, or uncounted diagnostic compute, we recommend disclosing eight dimensions in every agent recovery study (Section 8 of the survey):

| Reporting Dimension | Required Disclosures |
| :--- | :--- |
| **1. Failure Population ($\mathcal{P}_{\mathrm{fail}}$)** | Checkpoint selection rule; natural organic failures vs. injected chaos/protocol faults; scheduled, exposed, and detected denominators; healthy control trajectories ($n_{1\to 0}$). |
| **2. Runtime Information ($\mathcal{F}$)** | Per-role visibility across actor, detector, diagnoser, repairer, memory writer, and evaluator; explicit disclosure of gold-answer, reward, or hidden test-suite access. |
| **3. Intervention ($\mathcal{A}$)** | Altered state layer (next action, plan stack $c_t$, dialogue context $h_t$, persistent memory $m_t$, tracked workspace, or external world $w_t$); retry caps, tool switching, and abstention policies. |
| **4. State Boundary** | Restoration manifest (tracked, volatile, and excluded paths such as `.git`, `.env`, secrets); replay-or-fork idempotence checks; external side effects, Saga compensation, and concurrency. |
| **5. Verification Endpoint** | Strict separation of **D** (diagnosis), **L** (local behavioral repair), **T** (terminal task completion $G$), and trajectory safety constraints $K(\rho)$; held-out verifiers/PRMs; judge human agreement ($\kappa$). |
| **6. Full-Cycle Resources ($b_t$)** | Remaining vs. cumulative episode tokens (charging detector, diagnoser, and verifier calls inside total recovery budget), tool invocations, wall-clock latency, storage, and human escalations. |
| **7. Causal Controls (C)** | Matched shared-state continuation baselines ($Y_i^0$), random-step placebos, component ablations, paired tasks, repeated seeds, workflow-clustered confidence intervals, and collateral harm rates ($n_{1\to 0}$). |
| **8. Artifacts & Versions** | Exact model and harness versions, prompts, fault-injection schedules, execution traces, verifier rubrics, memory update policy (frozen vs. test-time mutable), and any omitted appendices. |

---

## 📂 Repository Structure & Citation

```text
.
├── README.md                         # Master taxonomy, newest-first audited tables, and reporting checklist
├── recovery_survey_draft.pdf         # Full 26-page survey PDF (main text pp. 1-11, refs pp. 12-16, appendices pp. 17-26)
├── references.bib                    # Normalized BibTeX database (143 entries: 142 corpus + 1 structural template)
├── assets/                           # High-resolution PNG/PDF/SVG figures (Figures 1-5)
│   ├── fig01_architecture.png
│   ├── fig02_state_boundary.png
│   ├── fig03_taxonomy_timeline.png
│   ├── fig04_control_modes.png
│   └── fig05_protocol_c.png
└── evidence/                         # Verifiable metadata and page-level audit dossiers
    ├── corpus_142.json               # Full metadata, SHA-256 hashes, venues, and mechanisms for all 142 papers
    ├── key_claims.csv                # Audited claims, physical PDF page numbers, and qualifications
    ├── foundational_evidence.md      # Page-level audit of 8 foundational recovery & feedback papers
    ├── recent_evidence.md            # Page-level audit of 8 recent recovery, rollback & fault-injection papers
    └── supplementary_checks.md       # Focused audit of CodeTracer reflective-replay budget & RITE State Checker
```

If you find this repository or our survey useful in your research, please consider citing:

```bibtex
@article{error_recovery_llm_agents_survey_2026,
  title   = {Error Recovery in Large Language Model Agents: Mechanisms, Feedback, and Evaluation Evidence},
  author  = {Structured Literature Survey},
  year    = {2026},
  note    = {Curated 142-paper open-full-text corpus and 16 page-level empirical audits; evidence cutoff 12 November 2026}
}
```

Feel free to open an issue or pull request to suggest new agent error recovery papers, fault-injection benchmarks, or verification protocols!
