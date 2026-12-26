# Awesome Agent Error Recovery Papers

This repository collects and organizes research papers, benchmarks, and empirical studies on **Error Recovery in Large Language Model-Based Agents**. As LLM agents move from single-turn text generation into long-horizon, stateful environments (including software repositories, web and desktop graphical interfaces, external tool and API workflows, and embodied environments), execution errors can propagate across steps, persist silently, or cause irreversible external side effects.

This repository accompanies our survey: **A Survey of Error Recovery in Large Language Model-Based Agents**.

We organize the literature across four core areas:

* **Failure Detection, Attribution, and Verification**: Runtime monitoring, offline failure attribution, and process supervision.
* **Error Recovery Mechanisms**: Self-correction and local repair, replanning/search/memory, state rollback and compensation, guardrails and safe fallback, and post-training for error recovery.
* **Benchmarks and Empirical Studies**: Offline failure traces, interactive environments, fault injection, and safety and reliability evaluation.
* **Related Surveys**: Neighboring surveys on agentic AI systems, LLM self-correction, feedback, trajectory analysis, program repair, agent harnesses, evaluation, and safety.

## Overview

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/Abolian2002/Awesome-Agent-Error-Recovery-Papers@f8e7f9f/assets/fig01_overview.png" alt="Overview of error recovery in LLM-based agents" width="100%">
</p>

*Overview of error recovery in LLM-based agents: (a) dual-path execution and four-stage recovery loop over the system state, (b) execution worlds and their reversibility boundaries, and (c) distinct evaluation dimensions across fault diagnosis, local repair, and end-to-end task success and safety.*

## Table of Contents

* [Failure Detection, Attribution, and Verification](#failure-detection-attribution-and-verification)
  * [Runtime Monitoring](#runtime-monitoring)
  * [Failure Attribution](#failure-attribution)
  * [Verification and Process Supervision](#verification-and-process-supervision)
* [Error Recovery Mechanisms](#error-recovery-mechanisms)
  * [Self-Correction and Local Repair](#self-correction-and-local-repair)
  * [Replanning, Search, and Memory](#replanning-search-and-memory)
  * [State Rollback and Compensation](#state-rollback-and-compensation)
  * [Guardrails and Safe Fallback](#guardrails-and-safe-fallback)
  * [Post-Training for Error Recovery](#post-training-for-error-recovery)
* [Benchmarks and Empirical Studies](#benchmarks-and-empirical-studies)
  * [Offline Failure Traces and Trajectory Audits](#offline-failure-traces-and-trajectory-audits)
  * [Interactive Environments and Domain Sandboxes](#interactive-environments-and-domain-sandboxes)
  * [Fault Injection and Noise Robustness](#fault-injection-and-noise-robustness)
  * [Safety and Reliability](#safety-and-reliability)
* [Related Surveys](#related-surveys)

---

## Failure Detection, Attribution, and Verification

### Runtime Monitoring

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.08 | [Real-Time Detection and Repair of LLM Agent Failures](https://arxiv.org/abs/2608.02464) | arXiv |
| 2026.05 | [Agent-ToM: Learning to Monitor Autonomous LLM Agents via Theory-of-Mind Reasoning](https://openreview.net/forum?id=V0AFOUpwqi) | NeurIPS 2026 |
| 2026.02 | [Wink: Recovering from Misbehaviors in Coding Agents](https://arxiv.org/abs/2602.17037) | AIware 2026 |
| 2026 | [RoboFailRing: Retrieval-Augmented and Language Grounding Failure Detection for VLM-enabled Robotic Manipulation](https://aclanthology.org/2026.acl-long.602/) | ACL 2026 |
| 2025.10 | [Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems](https://arxiv.org/abs/2510.26585) | ICLR 2026 |
| 2025.09 | [AgentGuard: Runtime Verification of AI Agents](https://arxiv.org/abs/2509.23864) | AgenticSE@ASE 2025 |
| 2025.08 | [Reliable Weak-to-Strong Monitoring of LLM Agents](https://openreview.net/forum?id=WV7xIboTDK) | ICLR 2026 |
| 2025.03 | [AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents](https://arxiv.org/abs/2503.18666) | ICSE 2026 |
| 2024.12 | [Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection](https://arxiv.org/abs/2412.04455) | CVPR 2025 |
| 2024.06 | [GuardAgent: Safeguard LLM Agents via Knowledge-Enabled Reasoning](https://arxiv.org/abs/2406.09187) | ICML 2025 |
| 2023.07 | [DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment](https://arxiv.org/abs/2307.00329) | IROS 2024 |

### Failure Attribution

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.09 | [EDGE: Error Dependency Graph-Guided Multi-Error Attribution in Multi-Agent LLM Systems](https://aclanthology.org/2026.findings-emnlp.387/) | EMNLP 2026 Findings |
| 2026.08 | [LongRCA Bench: Root-Cause Localization in Long-Horizon Agent Trajectories](https://arxiv.org/abs/2608.15242) | arXiv |
| 2026.08 | [GALA: Graph-Augmented LLM Agents for Root Cause Analysis and Incident Response in Microservices](https://arxiv.org/abs/2608.08968) | ASE 2026 |
| 2026.07 | [Tracing Agentic Failure from the Flow of Success](https://openreview.net/forum?id=dPFKov09YE) | NeurIPS 2026 |
| 2026.06 | [StepFinder: A Temporal Semantic Framework for Failure Attribution in Multi-Agent Systems](https://arxiv.org/abs/2606.03467) | KDD 2026 |
| 2026.05 | [VerifyMAS: Hypothesis Verification for Failure Attribution in LLM-based Multi-Agent Systems](https://arxiv.org/abs/2605.17467) | NeurIPS 2026 |
| 2026.04 | [Towards Self-Improving Error Diagnosis in Multi-Agent Systems](https://arxiv.org/abs/2604.17658) | ACL 2026 Findings |
| 2026.04 | [CodeTracer: Towards Traceable Agent States](https://arxiv.org/abs/2604.11641) | arXiv |
| 2026.02 | [AgentRx: Diagnosing AI Agent Failures from Execution Trajectories](https://arxiv.org/abs/2602.02475) | EMNLP 2026 Findings |
| 2026.02 | [AgentFixer: From Failure Detection to Fix Recommendations in LLM Agentic Systems](https://arxiv.org/abs/2603.29848) | AGENT@ICSE 2026 |
| 2026.02 | [From Flat Logs to Dependency Graphs: Hierarchical Failure Attribution for LLM Multi-Agent Systems](https://arxiv.org/abs/2602.23701) | IEEE TSE 2026 |
| 2026.01 | [When Agents Fail: A Comprehensive Study of Bugs in LLM Agents with Automated Labeling](https://arxiv.org/abs/2601.15232) | ISSRE 2026 |
| 2026.01 | [Agentic Memory Enhanced Recursive Reasoning for Root Cause Localization in Microservices](https://arxiv.org/abs/2601.02732) | ICSE 2026 |
| 2025.09 | [Where LLM Agents Fail and How They can Learn From Failures](https://arxiv.org/abs/2509.25370) | arXiv |
| 2025.09 | [CORRECT: COndensed eRror RECognition via Knowledge Transfer in Multi-Agent Systems](https://proceedings.mlr.press/v306/yu26x.html) | ICML 2026 |
| 2025.09 | [AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems?](https://arxiv.org/abs/2509.03312) | ICLR 2026 |
| 2025.08 | [Aegis: Taxonomy and Optimizations for Overcoming Agent-Environment Failures in LLM Agents](https://arxiv.org/abs/2508.19504) | arXiv |
| 2025.05 | [TRAIL: Trace Reasoning and Agentic Issue Localization](https://arxiv.org/abs/2505.08638) | arXiv |
| 2025.03 | [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) | NeurIPS 2025 |
| 2025.02 | [Flow-of-Action: SOP Enhanced LLM-Based Multi-Agent System for Root Cause Analysis](https://arxiv.org/abs/2502.08224) | WWW 2025 |
| 2023.10 | [RCAgent: Cloud Root Cause Analysis by Autonomous Agents with Tool-Augmented Large Language Models](https://arxiv.org/abs/2310.16340) | CIKM 2024 |
| 2023.06 | [REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction](https://arxiv.org/abs/2306.15724) | CoRL 2023 |

### Verification and Process Supervision

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.09 | [Locating Hidden Failures Makes Long-Horizon Agents More Reliable](https://arxiv.org/abs/2609.17930) | arXiv |
| 2026.07 | [KV-PRM: Efficient Process Reward Modeling via KV-Cache Transfer for Multi-Agent Test-Time Scaling](https://arxiv.org/abs/2607.09153) | NeurIPS 2026 |
| 2026.04 | [Efficient Process Reward Modeling via Contrastive Mutual Information](https://arxiv.org/abs/2604.10660) | ACL 2026 |
| 2026.02 | [Verified Critical Step Optimization for LLM Agents](https://arxiv.org/abs/2602.03412) | ACL 2026 Findings |
| 2026.01 | [WebArbiter: A Generative Reasoning Process Reward Model for Web Agents](https://openreview.net/forum?id=canA6Ef0RP) | ICLR 2026 |
| 2026 | [CoPRM: A Collaborative Process Reward Model for Guiding Search Agent Reasoning](https://aclanthology.org/2026.emnlp-main.65/) | EMNLP 2026 |
| 2025.11 | [AgentPRM: Process Reward Models for LLM Agents via Step-Wise Promise and Progress](https://arxiv.org/abs/2511.08325) | WWW 2026 |
| 2025.10 | [HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation](https://arxiv.org/abs/2510.07794) | ICLR 2026 |
| 2025.09 | [Agentic Reinforcement Learning with Implicit Step Rewards](https://arxiv.org/abs/2509.19199) | ICLR 2026 |
| 2024.10 | [Rewarding Progress: Scaling Automated Process Verifiers for LLM Reasoning](https://arxiv.org/abs/2410.08146) | ICLR 2025 |

## Error Recovery Mechanisms

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/Abolian2002/Awesome-Agent-Error-Recovery-Papers@6b524de/assets/fig03_mechanisms.png" alt="Comparison of error recovery mechanisms across intervention scopes" width="100%">
</p>

*Comparison of error recovery mechanisms across intervention scopes: around a frozen policy, inference-time interventions progress from (a) local context repair and (b) replanning, search, and memory to (c) state rollback and compensation and (d) pre-execution guardrails and safe fallback, while (e) post-training updates model weights through offline tuning and multi-turn online reinforcement learning.*

### Self-Correction and Local Repair

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.12 | [Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models](https://arxiv.org/abs/2612.33133) | Expert Systems with Applications 2026 |
| 2026.11 | [Same Error, Different Recovery: How Delivery Changes LLM Agent Behavior](https://arxiv.org/abs/2611.11581) | arXiv |
| 2026.04 | [From Guessing to Seeing: Enhancing LLM-Based Program Repair via Trace-Guided Multi-strategy Debate](https://arxiv.org/abs/2604.02647) | ASE 2026 |
| 2026.04 | [Empowering Autonomous Debugging Agents with Efficient Dynamic Analysis](https://arxiv.org/abs/2604.24212) | FSE 2026 |
| 2026.02 | [TraceCoder: A Trace-Driven Multi-Agent Framework for Automated Debugging of LLM-Generated Code](https://doi.org/10.1145/3744916.3773187) | ICSE 2026 |
| 2026.02 | [ReIn: Conversational Error Recovery with Reasoning Inception](https://arxiv.org/abs/2602.17022) | ICLR 2026 |
| 2025.09 | [Exploring and Mitigating Fawning Hallucinations in Large Language Models](https://arxiv.org/abs/2509.00869) | Neurocomputing 2026 |
| 2025.08 | [SHIELDA: Structured Handling of Exceptions in LLM-Driven Agentic Workflows](https://arxiv.org/abs/2508.07935) | arXiv |
| 2025.07 | [RePaCA: Leveraging Reasoning Large Language Models for Static Automated Patch Correctness Assessment](https://arxiv.org/abs/2507.22580) | Neurocomputing 2026 |
| 2025.01 | [ProgCo: Program Helps Self-Correction of Large Language Models](https://arxiv.org/abs/2501.01264) | ACL 2025 |
| 2024.12 | [Understanding the Dark Side of LLMs' Intrinsic Self-Correction](https://arxiv.org/abs/2412.14959) | ACL 2025 |
| 2024.10 | [AgentOccam: A Simple Yet Strong Baseline for LLM-Based Web Agents](https://arxiv.org/abs/2410.13825) | ICLR 2025 |
| 2024.08 | [Sycophancy in Vision-Language Models: A Systematic Analysis and an Inference-Time Mitigation Framework](https://arxiv.org/abs/2408.11261) | Neurocomputing 2026 |
| 2024.08 | [SpecRover: Code Intent Extraction via LLMs](https://arxiv.org/abs/2408.02232) | ICSE 2025 |
| 2024.07 | [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) | FSE 2025 |
| 2024.05 | [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) | NeurIPS 2024 |
| 2024.04 | [Small Language Models Need Strong Verifiers to Self-Correct Reasoning](https://arxiv.org/abs/2404.17140) | ACL 2024 Findings |
| 2024.04 | [AutoCodeRover: Autonomous Program Improvement](https://arxiv.org/abs/2404.05427) | ISSTA 2024 |
| 2024.03 | [RepairAgent: An Autonomous, LLM-Based Agent for Program Repair](https://arxiv.org/abs/2403.17134) | ICSE 2025 |
| 2024.03 | [QueryAgent: A Reliable and Efficient Reasoning Framework with Environmental Feedback-based Self-Correction](https://arxiv.org/abs/2403.11886) | ACL 2024 |
| 2024.02 | [Executable Code Actions Elicit Better LLM Agents](https://arxiv.org/abs/2402.01030) | ICML 2024 |
| 2023.10 | [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) | ICLR 2024 |
| 2023.06 | [Is Self-Repair a Silver Bullet for Code Generation?](https://arxiv.org/abs/2306.09896) | ICLR 2024 |
| 2023.05 | [CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing](https://arxiv.org/abs/2305.11738) | ICLR 2024 |
| 2023.04 | [Teaching Large Language Models to Self-Debug](https://arxiv.org/abs/2304.05128) | ICLR 2024 |
| 2023.03 | [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) | NeurIPS 2023 |
| 2022.07 | [CodeT: Code Generation with Generated Tests](https://arxiv.org/abs/2207.10397) | ICLR 2023 |

### Replanning, Search, and Memory

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.10 | [Verify–Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents](https://arxiv.org/abs/2610.41564) | arXiv |
| 2026.10 | [Sentry: Learning to Recover from LLM Agent Failures at Test Time](https://arxiv.org/abs/2610.02994) | arXiv |
| 2026.10 | [ASAD: Adaptive Software Agents for Debugging](https://arxiv.org/abs/2610.00629) | IEEE TSE 2026 |
| 2026.08 | [Diagnosis Before Recovery: Turning Agent Failures into Selective Self-Correction](https://arxiv.org/abs/2608.11772) | arXiv |
| 2026.08 | [Bench2Robust: Scenario-Controlled Recovery for Tool-Using Agents](https://arxiv.org/abs/2608.11977) | arXiv |
| 2026.04 | [Complete Cyclic Subtask Graphs for Tool-Using LLM Agents: Flexibility, Cost, and Bottlenecks in Long-Horizon Workflows](https://arxiv.org/abs/2604.22820) | TMLR 2026 |
| 2026.03 | [ToolTree: Efficient LLM Tool Planning via Dual-Feedback Monte Carlo Tree Search and Bidirectional Pruning](https://openreview.net/forum?id=Ef5O9gNNLE) | ICLR 2026 |
| 2026 | [Logic Tree: Topology-Aware Backtracking for DeepResearch Agents](https://aclanthology.org/2026.findings-emnlp.844/) | EMNLP 2026 Findings |
| 2026 | [CAR: Empowering Agents with Dynamic Tool Synthesis and Global Trajectory Rectification](https://aclanthology.org/2026.findings-acl.869/) | ACL 2026 Findings |
| 2025.12 | [Embodied Tree of Thoughts: Deliberate Manipulation Planning With Embodied World Model](https://arxiv.org/abs/2512.08188) | IEEE RA-L 2026 |
| 2025.12 | [DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems](https://arxiv.org/abs/2512.06749) | ICLR 2026 |
| 2025.07 | [Trae Agent: An LLM-based Agent for Software Engineering with Test-time Scaling](https://arxiv.org/abs/2507.23370) | arXiv |
| 2025.04 | [Leveraging Pre-Trained Large Language Models with Refined Prompting for Online Task and Motion Planning](https://arxiv.org/abs/2504.21596) | Neurocomputing 2026 |
| 2024.11 | [Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks](https://arxiv.org/abs/2411.04468) | arXiv |
| 2024.11 | [Is Your LLM Secretly a World Model of the Internet? Model-Based Planning for Web Agents](https://arxiv.org/abs/2411.06559) | TMLR 2025 |
| 2024.10 | [SWE-Search: Enhancing Software Agents with Monte Carlo Tree Search and Iterative Refinement](https://arxiv.org/abs/2410.20285) | ICLR 2025 |
| 2024.09 | [SAGE: Self-Evolving Agents with Reflective and Memory-Augmented Abilities](https://arxiv.org/abs/2409.00872) | Neurocomputing 2025 |
| 2024.08 | [WebPilot: A Versatile and Autonomous Multi-Agent System for Web Task Execution with Strategic Exploration](https://arxiv.org/abs/2408.15978) | AAAI 2025 |
| 2024.07 | [Tree Search for Language Model Agents](https://arxiv.org/abs/2407.01476) | TMLR 2025 |
| 2024.06 | [Trace is the Next AutoDiff: Generative Optimization with Rich Feedback, Execution Traces, and LLMs](https://arxiv.org/abs/2406.16218) | NeurIPS 2024 |
| 2024.02 | [TDAG: A Multi-Agent Framework Based on Dynamic Task Decomposition and Agent Generation](https://arxiv.org/abs/2402.10178) | Neural Networks 2025 |
| 2023.10 | [Thought Propagation: An Analogical Approach to Complex Reasoning with Large Language Models](https://arxiv.org/abs/2310.03965) | ICLR 2024 |
| 2023.10 | [Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models](https://arxiv.org/abs/2310.04406) | ICML 2024 |
| 2023.08 | [ExpeL: LLM Agents Are Experiential Learners](https://arxiv.org/abs/2308.10144) | AAAI 2024 |
| 2023.05 | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) | TMLR 2024 |
| 2023.03 | [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) | NeurIPS 2023 |
| 2022.10 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | ICLR 2023 |
| 2022.07 | [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://arxiv.org/abs/2207.05608) | CoRL 2022 |

### State Rollback and Compensation

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.09 | [Rollback the World, Keep the Reflection: Rollback-Induced Reflection for Long-Horizon LLM Agents](https://arxiv.org/abs/2609.18304) | arXiv |
| 2026.08 | [AgentRewind: Recoverable Execution for Long-Horizon LLM Agents](https://arxiv.org/abs/2608.14380) | arXiv |
| 2026.03 | [ACRFence: Preventing Semantic Rollback Attacks in Agent Checkpoint-Restore](https://arxiv.org/abs/2603.20625) | CoDAIM Workshop 2026 |
| 2026.02 | [AIR: Improving Agent Safety through Incident Response](https://arxiv.org/abs/2602.11749) | ICML 2026 |
| 2025.12 | [Automating Complex Document Workflows via Stepwise and Rollback-Enabled Operation Orchestration](https://arxiv.org/abs/2512.04445) | AAAI 2026 |
| 2025.03 | [SagaLLM: Context Management, Validation, and Transaction Guarantees for Multi-Agent LLM Planning](https://arxiv.org/abs/2503.11951) | VLDB 2025 |
| 2025.03 | [Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent](https://arxiv.org/abs/2503.02519) | EMNLP 2025 |

### Guardrails and Safe Fallback

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.07 | [To Answer or to Abstain: Mitigating Search-Agent Hallucinations via Abstention-Aware Reinforcement Learning](https://aclanthology.org/2026.emnlp-main.161/) | EMNLP 2026 |
| 2026.05 | [SkillScope: Toward Fine-Grained Least-Privilege Enforcement for Agent Skills](https://www.sigsac.org/ccs/CCS2026/program/accepted-papers.html) | CCS 2026 |
| 2026.03 | [AttriGuard: Defeating Indirect Prompt Injection in LLM Agents via Causal Attribution of Tool Invocations](https://www.usenix.org/conference/usenixsecurity26/presentation/he-yu) | USENIX Security 2026 |
| 2026.03 | [Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning](https://openreview.net/forum?id=IKVUB9Exuc) | ICLR 2026 |
| 2026.02 | [When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents](https://proceedings.mlr.press/v306/ning26c.html) | ICML 2026 |
| 2026.01 | [CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents](https://neurips.cc/virtual/2026/poster/155134) | NeurIPS 2026 |
| 2025.10 | [Abstain and Validate: A Dual-LLM Policy for Reducing Noise in Agentic Program Repair](https://arxiv.org/abs/2510.03217) | ICSE 2026 |
| 2025.07 | [WebGuard: Building a Generalizable Guardrail for Web Agents](https://arxiv.org/abs/2507.14293) | arXiv |
| 2025.05 | [Securing AI Agents with Information-Flow Control](https://arxiv.org/abs/2505.23643) | NeurIPS 2026 |
| 2025.05 | [LlamaFirewall: An open source guardrail system for building secure AI agents](https://arxiv.org/abs/2505.03574) | arXiv |
| 2025.04 | [SAGA: A Security Architecture for Governing AI Agentic Systems](https://www.ndss-symposium.org/ndss-paper/saga-a-security-architecture-for-governing-ai-agentic-systems/) | NDSS 2026 |
| 2025.04 | [Progent: Securing AI Agents with Privilege Control](https://arxiv.org/abs/2504.11703) | arXiv |
| 2025.03 | [ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning](https://arxiv.org/abs/2503.22738) | ICML 2025 |
| 2025.03 | [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) | IEEE SaTML 2026 |
| 2025.03 | [Safety Guardrails for LLM-Enabled Robots](https://arxiv.org/abs/2503.07885) | IEEE RA-L 2026 |
| 2024.09 | [SELP: Generating Safe and Efficient Task Plans for Robot Agents with Large Language Models](https://arxiv.org/abs/2409.19471) | ICRA 2025 |
| 2023.07 | [Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners](https://arxiv.org/abs/2307.01928) | CoRL 2023 |

### Post-Training for Error Recovery

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.06 | [Self-Evolving LLM Agents with In-Distribution Optimization](https://arxiv.org/abs/2606.07367) | ICML 2026 |
| 2026.01 | [Robust Tool Use via Fission-GRPO: Learning to Recover from Execution Errors](https://arxiv.org/abs/2601.15625) | ACL 2026 |
| 2026 | [Reinforcement Learning for Self-Improving Agent with Skill Library](https://aclanthology.org/2026.acl-long.69/) | ACL 2026 |
| 2025.09 | [Tree Search for LLM Agent Reinforcement Learning](https://openreview.net/forum?id=ZpQwAFhU13) | ICLR 2026 |
| 2025.09 | [PALADIN: Self-Correcting Language Model Agents to Cure Tool-Failure Cases](https://arxiv.org/abs/2509.25238) | ICLR 2026 |
| 2025.09 | [Failure Makes the Agent Stronger: Enhancing Accuracy through Structured Reflection for Reliable Tool Interactions](https://arxiv.org/abs/2509.18847) | ACL 2026 Findings |
| 2025.05 | [Self-Bootstrapping Automated Program Repair: Using LLMs to Generate and Evaluate Synthetic Training Data for Bug Repair](https://arxiv.org/abs/2505.07372) | Expert Systems with Applications 2026 |
| 2025.03 | [SEAlign: Alignment Training for Software Engineering Agent](https://doi.org/10.1145/3744916.3764563) | ICSE 2026 |
| 2024.12 | [Training Software Engineering Agents and Verifiers with SWE-Gym](https://arxiv.org/abs/2412.21139) | ICML 2025 |
| 2024.10 | [SuperCorrect: Advancing Small LLM Reasoning with Thought Template Distillation and Self-Correction](https://arxiv.org/abs/2410.09008) | ICLR 2025 |
| 2024.10 | [AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation](https://arxiv.org/abs/2410.00371) | ICLR 2025 |
| 2024.09 | [Training Language Models to Self-Correct via Reinforcement Learning](https://arxiv.org/abs/2409.12917) | ICLR 2025 |
| 2024.09 | [RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning](https://arxiv.org/abs/2409.14674) | ICRA 2025 |
| 2024.07 | [Recursive Introspection: Teaching Language Model Agents How to Self-Improve](https://arxiv.org/abs/2407.18219) | NeurIPS 2024 |
| 2024.06 | [ReST-MCTS*: LLM Self-Training via Process Reward Guided Tree Search](https://arxiv.org/abs/2406.03816) | NeurIPS 2024 |

## Benchmarks and Empirical Studies

### Offline Failure Traces and Trajectory Audits

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.08 | [AgentJudgeBench: A Multi-Difficulty Benchmark for Evaluating LLM Judges on Agentic Tool-Calling](https://aclanthology.org/2026.emnlp-main.659/) | EMNLP 2026 |
| 2026.04 | [Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems](https://arxiv.org/abs/2604.22708) | ACL 2026 |
| 2026.04 | [The Long-Horizon Task Mirage? Diagnosing Where and Why Agentic Systems Break](https://arxiv.org/abs/2604.11978) | arXiv |
| 2026.04 | [Aligning Agents via Planning: A Benchmark for Trajectory-Level Reward Modeling](https://arxiv.org/abs/2604.08178) | ACL 2026 |
| 2026.03 | [AgentProcessBench: Diagnosing Step-Level Process Quality in Tool-Using Agents](https://arxiv.org/abs/2603.14465) | KDD 2026 |
| 2026.02 | [What's in a Benchmark? The Case of SWE-Bench in Automated Program Repair](https://arxiv.org/abs/2602.04449) | ICSE 2026 |
| 2025.06 | [Understanding Software Engineering Agents: A Study of Thought-Action-Result Trajectories](https://arxiv.org/abs/2506.18824) | ASE 2025 |
| 2025.06 | [Understanding Automated Program Repair Agents Through the Lens of Traceability: An Empirical Study](https://arxiv.org/abs/2506.08311) | ISSTA 2026 |
| 2025.04 | [Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems](https://arxiv.org/abs/2505.00212) | ICML 2025 |
| 2025.03 | [Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios](https://arxiv.org/abs/2503.12374) | ICSE 2026 |

### Interactive Environments and Domain Sandboxes

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.10 | [ReplayRCA: Measuring Post-hoc Diagnosis and Live Oversight of Agent Failures by Counterfactual Replay](https://arxiv.org/abs/2610.41025) | arXiv |
| 2026.10 | [Lost in Recovery: Demystifying Recovery Behavior of Computer-Use Agents via Goal-Oriented Action Replay](https://arxiv.org/abs/2610.27954) | arXiv |
| 2026.10 | [CUA-Recovery: Benchmarking Error Recovery in Long-Horizon Computer-Use Agents](https://arxiv.org/abs/2610.27645) | arXiv |
| 2026.09 | [Learning How Much to Collaborate: Difficulty-Aware Topology Selection for Multi-Agent Code Generation](https://arxiv.org/abs/2609.13890) | Neurocomputing 2027 |
| 2026.06 | [To Run or Not to Run: Analyzing the Cost-Effectiveness of Code Execution in LLM-Based Program Repair](https://arxiv.org/abs/2606.26978) | ISSTA 2026 |
| 2026 | [ParaRecover: A Process-Level Benchmark for Error Localization and Recovery in Parallel Tool-Use Agents](https://aclanthology.org/2026.emnlp-main.975/) | EMNLP 2026 |
| 2025.11 | [LoCoBench-Agent: An Interactive Benchmark for LLM Agents in Long-Context Software Engineering](https://arxiv.org/abs/2511.13998) | arXiv |
| 2024.08 | [ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities](https://arxiv.org/abs/2408.04682) | NAACL 2025 Findings |
| 2024.07 | [AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents](https://arxiv.org/abs/2407.18901) | ACL 2024 |
| 2024.06 | [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) | ICLR 2025 |
| 2024.04 | [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) | NeurIPS 2024 |
| 2023.10 | [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) | ICLR 2024 |
| 2023.07 | [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) | ICLR 2024 |
| 2023.06 | [InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback](https://arxiv.org/abs/2306.14898) | NeurIPS 2023 |

### Fault Injection and Noise Robustness

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.10 | [Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance](https://arxiv.org/abs/2610.32555) | NeurIPS 2026 |
| 2026.10 | [RITE: Evaluating End-to-End Resilience to Silent Tool Errors in E-Commerce Agentic Systems](https://arxiv.org/abs/2610.27777) | arXiv |
| 2026.10 | [RATED: Reliability-Aware AI Agent Tool Retrieval via Execution Dynamics](https://arxiv.org/abs/2610.13889) | CIKM 2026 |
| 2026.08 | [AgentChaos: Chaos Engineering for Agent Systems via Programmatic Fault Injection](https://arxiv.org/abs/2608.06790) | ASE 2026 |
| 2026.07 | [ToolFailBench: Diagnosing Tool-Use Failures in LLM Agents](https://arxiv.org/abs/2607.04686) | ICML 2026 Workshop |
| 2026.06 | [When Tools Fail: Benchmarking Dynamic Replanning and Anomaly Recovery in LLM Agents](https://arxiv.org/abs/2606.05806) | arXiv |
| 2026.05 | [SREGym: A Live Benchmark for AI SRE Agents with High-Fidelity Failure Scenarios](https://openreview.net/forum?id=A5bNdaH8CI) | NeurIPS 2026 |
| 2026.04 | [Tool Retrieval Bridge: Aligning Vague Instructions with Retriever Preferences via Bridge Model](https://arxiv.org/abs/2604.07816) | Neural Networks 2026 |
| 2026.02 | [AgentNoiseBench: Benchmarking Robustness of Tool-Using LLM Agents Under Noisy Condition](https://proceedings.mlr.press/v306/wang26ab.html) | ICML 2026 |

### Safety and Reliability

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.10 | [Compound AI System Reliability: A Failure Taxonomy and Resilience Pattern Catalog from 150 Production Incidents](https://arxiv.org/abs/2610.02503) | ICML 2026 Workshop |
| 2026.05 | [What Breaks When LLMs Code? Characterizing Operational Safety Failures of Agentic Code Assistants](https://doi.org/10.1145/3832783.3834393) | ASE 2026 |
| 2026.05 | [LITMUS: Benchmarking Behavioral Jailbreaks of LLM Agents in Real OS Environments](https://arxiv.org/abs/2605.10779) | NeurIPS 2026 |
| 2026.05 | [AgentCollabBench: Diagnosing When Good Agents Make Bad Collaborators](https://openreview.net/forum?id=P9qqypDzuC) | NeurIPS 2026 |
| 2026.04 | [TraceSafe: A Systematic Assessment of LLM Guardrails on Multi-Step Tool-Calling Trajectories](https://arxiv.org/abs/2604.07223) | COLM 2026 |
| 2026.02 | [Towards a Science of AI Agent Reliability](https://proceedings.mlr.press/v306/rabanser26a.html) | ICML 2026 |
| 2025.06 | [IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks](https://arxiv.org/abs/2506.16402) | AAAI 2026 |
| 2024.10 | [ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents](https://arxiv.org/abs/2410.06703) | ICLR 2026 |
| 2024.06 | [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) | NeurIPS 2024 |
| 2024.01 | [R-Judge: Benchmarking Safety Risk Awareness for LLM Agents](https://arxiv.org/abs/2401.10019) | EMNLP 2024 Findings |
| 2023.09 | [Identifying the Risks of LM Agents with an LM-Emulated Sandbox](https://arxiv.org/abs/2309.15817) | ICLR 2024 |

## Related Surveys

| Time | Paper Title | Venue |
| :--- | :--- | :--- |
| 2026.10 | [Agentic AI Systems: A Systematic Survey of Multi-Agent Architectures, Cognitive Foundations, Interaction, Explainability, Security, and Performance Evaluation](https://doi.org/10.1016/j.neucom.2026.134049) | Neurocomputing 2026 |
| 2026.06 | [Toward Safe LLM Agents: A Survey of Specification, Verification, and Enforcement](https://arxiv.org/abs/2608.14590) | arXiv |
| 2026.06 | [From Question Answering to Task Completion: A Survey on Agent System and Harness Design](https://arxiv.org/abs/2606.20683) | arXiv |
| 2026 | [A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](https://portal.fis.tum.de/en/publications/a-survey-for-llm-agent-trajectory-analysis-from-failure-attributi/) | IEEE TSE 2026 |
| 2025.08 | [A Survey on the Feedback Mechanism of LLM-based AI Agents](https://www.ijcai.org/proceedings/2025/1175) | IJCAI 2025 |
| 2025.06 | [A Survey of LLM-Based Software Repair: Taxonomies, Design Paradigms, and Applications](https://arxiv.org/abs/2506.23749) | ACM TOSEM 2026 |
| 2025.03 | [A Survey on Evaluation of LLM-based Agents](https://arxiv.org/abs/2503.16416) | ACL 2026 Findings |
| 2024.06 | [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs](https://arxiv.org/abs/2406.01297) | ACL 2024 |

---

Feel free to open an issue or PR to add new papers and benchmarks!
