# Focused supplemental evidence checks

Check date: 12 November 2026.

This note documents two focused supplemental checks: (1) a reuse of **RITE** State Checker evidence recorded in [`./recent_evidence.md`](./recent_evidence.md), and (2) a focused inspection of **CodeTracer**'s reflective-replay budget accounting. It is not a seventeenth comprehensive full-text audit; the survey's count of **16 detailed full-text audits remains unchanged**.

Page numbers below are one-based physical pages in the archived open-access PDFs, including front matter, rather than publisher pagination.

| Time | Study | Bibkey | Archived Version & Pages | Checked Location | Key Audit Finding |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026.10 | **[RITE](https://arxiv.org/abs/2610.27777)** | `recovery2026RITE` | [arXiv:2610.27777v1](https://arxiv.org/pdf/2610.27777v1) (2026-10-20, 24 pp.) | Physical PDF pp. 9, 18 (State Checker); pp. 19–20 (Judge) | State Checker (81 selected slots, 3 models) boosts recognition and producer refetching more than Result Success Rate (RSR), with one model showing zero RSR gain. |
| 2026.04 | **[CodeTracer](https://arxiv.org/abs/2604.11641)** | `recovery2026CodeTracer` | [arXiv:2604.11641v3](https://arxiv.org/pdf/2604.11641v3) (2026-04-15, 23 pp.) | Physical PDF p. 9, Section 4.3 & Figure 6 | Reflective replay matches the original acting iteration/token allowance while charging 5.2k–8.4k mean diagnostic tokens outside the replay budget. |

## 1. RITE: recognition and refetch do not guarantee final-answer recovery

- **Companion dossier reference:** [`./recent_evidence.md`](./recent_evidence.md), Section 2 (“RITE”), particularly the “State Checker” paragraph and the adjacent endpoint, verification-path, and budget limitations.
- **Archived PDF source:** [https://arxiv.org/pdf/2610.27777v1](https://arxiv.org/pdf/2610.27777v1) ([arXiv:2610.27777](https://arxiv.org/abs/2610.27777)).
- **Bibkey:** `recovery2026RITE`.
- **Archived version identity:** `arXiv:2610.27777v1`, first public release 20 October 2026, 24 physical pages.
- **State Checker page references:** physical PDF **pp. 9 and 18**.
- **Related interpretation references:** clean re-query path and recoverability assumptions on physical pp. 6, 17, and 24; endpoints on pp. 4, 7–8, and 17–18; result-judge validation on pp. 19–20.

### Precise supported claim

The dossier records that the State Checker prompts a model to assess a tool result's trustworthiness and decide whether to verify it. Three models rerun **81 selected slots**, rather than the entire benchmark. Recognition and producer-refetch gains exceed final Result Success Rate (RSR) gains; one evaluated model shows no RSR gain despite increased noticing. This supports a separation between identifying or investigating corrupted evidence and producing a successful final answer. It does not establish that the State Checker generally solves silent-error recovery.

The dossier also records that RITE's “Noticed” metric requires explicit recognition **and a related remedial action**, so it is not pure detection recall. RSR is a model-judged final-answer outcome, not transaction execution or deterministic restoration of application state.

### Budget and interpretation caveats

- The State Checker comparison covers selected slots and three models; it should not be represented as a full-benchmark intervention evaluation across all ten models.
- The dossier records temperature 0 and a 25-step budget for benchmark condition runs. This focused supplement does not independently establish whether every State Checker auxiliary computation is included in a matched total resource budget.
- The evaluated corruptions are single-site and recoverable by design through an unpolluted re-query route. Recorded tool responses are replayed, with live read-only fallback for valid calls outside or exhausting the replay snapshot. Persistent or correlated corruption is outside this evidence.
- The dossier records 76% blinded human-majority agreement ($\kappa = 0.318$) for the result judge on a sampled validation set, a separate quantity from RSR. The final outcome remains judge-dependent.

### Manuscript-ready wording and citation

> RITE's selected State Checker experiment further separates evidence acquisition from final recovery: increased recognition and producer refetching do not consistently translate into improved final-answer success, with one evaluated model showing no RSR gain despite increased noticing. This result is conditional on selected slots, a clean re-query route, and a model-judged final-answer endpoint.

Citation supported by the dossier:

```tex
\citep[stored PDF, pp.~9, 18]{recovery2026RITE}
```

## 2. CodeTracer: diagnosis-guided reflective replay

- **Archived PDF source:** [https://arxiv.org/pdf/2604.11641v3](https://arxiv.org/pdf/2604.11641v3) ([arXiv:2604.11641](https://arxiv.org/abs/2604.11641)).
- **Title:** *CodeTracer: Towards Traceable Agent States*.
- **Bibkey:** `recovery2026CodeTracer`.
- **Archived version identity:** `arXiv:2604.11641v3` (first public release 13 April 2026; v3 dated 15 April 2026; 23 physical pages).
- **Decisive location:** physical PDF **p. 9**, Section 4.3, paragraph “Reflective replay,” and Figure 6 with its caption.

### Direct support on physical p. 9

The paragraph states that, on originally failed runs, “the same backbone is reinvoked under matched budget with the diagnosis injected as a prefix hint.” It reports that replay improves Pass@1 across the backbones evaluated in Figure 6.

The budget statement is explicit: “these tokens are counted outside the replay budget so that the replayed run receives exactly the same iteration and token budget as the original.” The preceding sentence reports mean diagnosis costs of 8.4k tokens for Claude-sonnet-4, 5.2k for GPT-5, and 7.1k for DeepSeek-V3.2. These are paper-reported diagnostic costs, not independently measured costs.

### Precise supported claim and budget caveat

CodeTracer reports task-performance improvements after localized diagnostic evidence is supplied as a prefix hint to a reinvoked agent on originally failed coding runs. The acting replay receives the original iteration and token allowance, while diagnosis adds computation outside that allowance. The checked passage therefore supports diagnosis-conditioned reexecution with a matched acting budget; it does **not** establish a matched total recovery budget.

This focused check does not establish the replay population denominator, a separate equally resourced no-diagnosis rerun control, restoration of a shared intermediate workspace state, arbitrary external-state rollback, or a causal effect attributable solely to diagnostic accuracy. No such stronger interpretation should be inferred from the term “replay” or from the Figure 6 caption.

### Manuscript-ready wording and exact citation

> CodeTracer also reports reflective replay on originally failed coding runs: localized diagnostic evidence is injected as a prefix hint before reinvoking the same backbone. The acting run receives the original iteration and token allowance, but diagnostic tokens are counted outside that replay budget. Its reported task gains therefore provide additional evidence for diagnosis-conditioned reexecution, while illustrating why a matched acting budget is not a matched total recovery budget.

LaTeX citation to append to that passage:

```tex
\citep[stored PDF, p.~9, Section~4.3 and Figure~6]{recovery2026CodeTracer}
```

## Status of the evidence record

RITE State Checker evidence is reused from [`./recent_evidence.md`](./recent_evidence.md); CodeTracer p. 9 is a focused supplemental source check. Neither changes the 16-study comprehensive audit count. The two checks support a bounded synthesis: obtaining or presenting useful evidence and converting that evidence into a successful intervention are separate evaluation targets, and matching an acting budget alone does not establish matching of total recovery cost.
