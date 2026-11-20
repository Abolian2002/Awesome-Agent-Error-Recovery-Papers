# Focused supplemental evidence checks

Check date: 12 November 2026.

This note documents one focused inspection of CodeTracer's replay discussion and a reuse of RITE State Checker evidence already recorded in the existing dossier. It is not a seventeenth comprehensive full-text audit. The manuscript's existing count of **16 detailed full-text audits remains unchanged**. No experiments, author repositories, or model calls were executed, and no new literature search was conducted for these checks. No other manuscript, evidence, or figure files were modified.

Page numbers below are one-based physical pages in the saved PDFs, including front matter, rather than publisher pagination.

## 1. CodeTracer: diagnosis-guided reflective replay

- **Saved source:** `/Users/scm/code/agent review/专题文献/02-错误恢复与评测证据/02-失败诊断与运行时验证/2026_CodeTracer.pdf`
- **Title:** *CodeTracer: Towards Traceable Agent States*.
- **Bibkey:** `recovery2026CodeTracer`.
- **Saved-version identity inspected:** the title page identifies arXiv:2604.11641v3, 15 April 2026; the file contains 23 physical pages.
- **Decisive location:** physical PDF **p. 9**, Section 4.3, paragraph “Reflective replay,” and Figure 6 with its caption.

### What was actually inspected

The initial PDF-rendering read failed because the required renderer was unavailable. A read-only macOS PDFKit extraction then returned text from physical pages 1–9. The title-page identity and the extracted Section 4.3 passage on physical pp. 8–9 were examined, with the replay assertion checked directly against the paragraph and caption on p. 9. No figure-bar values were visually verified or transcribed, and the remainder of the PDF was not reviewed for this supplemental check. This was neither a comprehensive methodological audit nor independent replication.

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

## 2. RITE: recognition and refetch do not guarantee final-answer recovery

- **Existing dossier actually read:** `/Users/scm/code/agent review/错误恢复综述初稿/evidence/recent_evidence.md`, Section 7, “RITE,” particularly the “State Checker” paragraph and the adjacent endpoint, verification-path, and budget limitations.
- **Saved underlying source recorded by that dossier:** `/Users/scm/code/agent review/专题文献/02-错误恢复与评测证据/03-评测基准与实证/2026_RITE.pdf`.
- **Bibkey:** `recovery2026RITE`.
- **Saved-version identity recorded by the dossier:** arXiv:2610.27777v1, 20 October 2026, 24 physical pages.
- **State Checker page references recorded by the dossier:** physical PDF **pp. 9 and 18**.
- **Related interpretation references recorded by the dossier:** clean re-query path and recoverability assumptions on physical pp. 6, 17, and 24; endpoints on pp. 4, 7–8, and 17–18; result-judge validation on pp. 19–20.

### What was actually inspected

This supplemental check read the existing RITE entry in `recent_evidence.md`. It did **not** reopen or independently inspect the RITE PDF. The RITE statements and physical-page references below are inherited from that earlier dossier's full-text check. They must not be described as an additional direct PDF verification or a new comprehensive audit.

### Precise supported claim

The dossier records that the State Checker prompts a model to assess a tool result's trustworthiness and decide whether to verify it. Three models rerun **81 selected slots**, rather than the entire benchmark. Recognition and producer-refetch gains exceed final Result Success Rate (RSR) gains; one evaluated model shows no RSR gain despite increased noticing. This supports a separation between identifying or investigating corrupted evidence and producing a successful final answer. It does not establish that the State Checker generally solves silent-error recovery.

The dossier also records that RITE's “Noticed” metric requires explicit recognition **and a related remedial action**, so it is not pure detection recall. RSR is a model-judged final-answer outcome, not transaction execution or deterministic restoration of application state.

### Budget and interpretation caveats

- The State Checker comparison covers selected slots and three models; it should not be represented as a full-benchmark intervention evaluation across all ten models.
- The dossier records temperature 0 and a 25-step budget for benchmark condition runs. This focused supplement does not independently establish whether every State Checker auxiliary computation is included in a matched total resource budget.
- The evaluated corruptions are single-site and recoverable by design through an unpolluted re-query route. Recorded tool responses are replayed, with live read-only fallback for valid calls outside or exhausting the replay snapshot. Persistent or correlated corruption is outside this evidence.
- The dossier records 76% blinded human-majority agreement for the result judge on a sampled validation set, a separate quantity from RSR. The final outcome remains judge-dependent.

### Manuscript-ready wording and citation

> RITE's selected State Checker experiment further separates evidence acquisition from final recovery: increased recognition and producer refetching do not consistently translate into improved final-answer success, with one evaluated model showing no RSR gain despite increased noticing. This result is conditional on selected slots, a clean re-query route, and a model-judged final-answer endpoint.

Citation supported by the existing dossier:

```tex
\citep[stored PDF, pp.~9, 18]{recovery2026RITE}
```

## Status of the evidence record

CodeTracer p. 9 is a focused supplemental source check; RITE State Checker evidence is reused from an existing audited-study dossier. Neither changes the 16-study comprehensive audit count. The two checks support a bounded synthesis: obtaining or presenting useful evidence and converting that evidence into a successful intervention are separate evaluation targets, and matching an acting budget alone does not establish matching of total recovery cost.
