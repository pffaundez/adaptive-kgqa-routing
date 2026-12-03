# DICE · Adaptive KGQA Routing

DICE studies whether complementary Knowledge Graph Question Answering (KGQA) workflows can improve answer quality at a practical inference cost. The immediate experiment measures oracle headroom on a controlled Freebase workflow portfolio.

## Motivation and routing decision

[RouterKGQA](https://aclanthology.org/2026.aacl-long.87/) predicts a main reasoning path and constraints with a specialized model. It checks the main path for reachability in the graph and invokes a general model for path repair when the check fails. Answer filtering runs after this decision. Appendix H documents reachable paths that yield incorrect answers and errors in applying constraints.

The proposed reachability-aware evaluation starts from the same initial path and deterministic reachability check. Unreachable paths follow the reference repair branch. Reachable paths enter the proposed adaptive decision: keep the reference answer or escalate to an alternative workflow. The decision can use the question, initial path, constraints and available graph evidence. Gold answers and the outputs of unexecuted alternatives are reserved for offline supervision and evaluation.

A binary gate paired with a fixed fallback chosen on validation is the first learned baseline. A question–path verifier can score the risk of answer error. Direct selection among alternatives or a second-stage selector can be evaluated if the portfolio oracle shows additional headroom over the single-fallback oracle. The verifier architecture and model size remain open. The original pre-execution policy is a separate comparison that selects a workflow before generating the initial path, using only information available at that earlier decision point.

## Phase A0 · Oracle headroom

The planned pilot uses 600 training questions, with 200 each from WebQuestionsSP, ComplexWebQuestions and GrailQA, and four candidate workflows:

| Workflow | Reasoning strategy |
| --- | --- |
| W1 | Direct execution |
| W2 | Graph-constrained reasoning |
| W3 | Compositional logical-form execution |
| W4 | Bounded execution-informed verification and repair |

The controlled portfolio shares a Freebase snapshot, automatic entity-linking inputs, a frozen Qwen2.5-14B-Instruct backbone and a common logical-form executor. Audit the Freebase snapshot and entity-linking coverage before collecting outcomes. Report the datasets separately and group ComplexWebQuestions examples by source seed when splitting. Cross-KG evaluation is deferred.

Run each portfolio workflow on each selected question to build the **workflow performance matrix**. Record answer quality, total input and output tokens across all calls, and execution status for each run. Record initial reachability once per question under the reference pipeline and keep that assignment fixed across comparisons.

- **Portfolio headroom:** compare retrospective quality, cost-adjusted utility and budget-constrained oracles against the best fixed workflow. Report workflow disagreement and exclusive wins.
- **Reachable questions:** compare the reference answer against an oracle that can keep it or escalate to one fixed fallback, then against an oracle that can choose across the portfolio. The first gap estimates selective-escalation headroom. The second isolates the additional value of choosing among alternatives.
- **Unreachable questions:** report repair performance and any alternative-workflow headroom as a diagnostic. In the proposed adaptive policy, these questions still use the reference repair branch.
- **All questions:** report the gain of the reachable-only intervention over the reachability-only reference, including initial execution, verification and any additional workflow cost. A separate unrestricted portfolio oracle measures complementarity across the whole sample.

## Metrics

- **Answer quality:** score executed answer sets against gold using Answer F1, alongside each dataset's official metric where applicable. Answer-set agreement is evidence about the result on this graph snapshot. Logical-form or constraint annotations can support a separate semantic audit when available.
- **Verifier diagnostics:** on reachable questions, treat Answer F1 below 1 as the positive class for answer-set error. Report precision–recall AUC and error recall at the chosen escalation rate, alongside false escalations. Calibrate thresholds on validation data. Detecting an error and finding a better fallback are distinct outcomes.
- **End-to-end:** report final Answer F1, escalation rate, total tokens and latency, the quality–cost frontier, and paired bootstrap intervals for gains over the reference. Charge initial work once and include the actual cost of verification and any extra execution. Use held-out outcomes retrospectively to compute oracle gaps.

## Status

The repository contains the research scaffold and protocol. Phase A0 is the current documented milestone. This repository does not yet include pilot outcomes or a trained adaptive verifier.

See the [original pre-execution protocol](docs/experimental-design.md) and the [pilot decisions](https://github.com/pffaundez/adaptive-kgqa-routing/blob/51e76952d524fa62dc90334dc5cbc7c17b42f8be/docs/decisions.md) for additional detail.
