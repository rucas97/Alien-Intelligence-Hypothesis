# Research Questions and Candidate Tests

These are research directions, not established predictions. Refine and preregister operational definitions before experimentation.

## RQ1 — Complexity versus developmental factors
**Question:** Do interaction, feedback, memory, and adaptation explain capability differences beyond model scale and training exposure?

**Candidate design:** Compare systems with matched or controlled architectures and training budgets, varying persistent memory, interactive feedback, and adaptive updates.

**Measures:** Out-of-distribution generalization, sample efficiency, recovery from unexpected changes, transfer, and robustness.

## RQ2 — Interactive development without architectural rewriting
**Question:** Can interaction develop general adaptive capabilities while core architecture remains fixed?

**Candidate design:** Longitudinal evaluation of a fixed-architecture system across increasingly unfamiliar environments, controlling memory and feedback.

## RQ3 — Metacognitive reliability
**Question:** Can a system estimate its uncertainty and limitations in unfamiliar domains?

**Candidate design:** Require performance predictions before outcomes; compare confidence with actual accuracy across familiar and unfamiliar tasks.

**Measures:** Calibration, discrimination between solvable and unsolvable tasks, appropriate abstention, and transfer.

## RQ4 — Limitation recognition before self-modification
**Question:** Can a system identify an independently verified limitation and propose an effective intervention without being given the answer?

**Measures:** Diagnostic accuracy, causal correctness, intervention utility, and robustness to misleading feedback.

## RQ5 — Self-modification
**Question:** Under what conditions can a system safely and reproducibly modify learning mechanisms or architecture?

**Candidate design:** Sandboxed modifications, immutable baselines, versioned changes, rollback, independent tests, and human oversight.

## RQ6 — Does identity matter?
**Question:** Are persistent individual-identity representations necessary for adaptive intelligence or metacognitive performance?

**Candidate design:** Compare systems with and without persistent identity representations while controlling memory, task access, and feedback.

## RQ6a — What kind of novelty can a system handle without learning?

**Question:** Can a system solve novel instances, distribution shifts, out-of-domain tasks, or problems involving variables and rules outside its original scope using only capabilities already acquired?

**Candidate approach:** Construct evaluation sets that separately vary input novelty, distribution shift, task domain, variable representation, and governing rules. Record what information is available to the system and whether it can form or acquire a usable representation of new variables during the test.

**Interpretive caution:** Success on a new instance is not equivalent to transfer across domains. Solving an out-of-scope problem with existing capabilities does not by itself demonstrate learning during operation.

## RQ7 — Is ongoing learning necessary for intelligence?

**Question:** Should a system that demonstrates high task competence but cannot learn from its operational experience be classified as minimally intelligent, narrowly competent, or not intelligent?

**Candidate approach:** Compare fixed-competence systems with systems that can learn from controlled experience, while measuring task breadth, transfer, adaptation, and retention. Develop explicit criteria for distinguishing task competence from learning-based intelligence.

**Open issue:** This is partly a conceptual and measurement question. A study can characterize capabilities, but the boundary used to label them “intelligence” must be justified rather than assumed.

## RQ8 — Learning with weak generalization

**Question:** When does a system that learns reliably within familiar conditions but generalizes poorly qualify as intelligent, and what mechanisms allow its limitations to be overcome?

**Candidate approach:** Measure within-distribution learning separately from transfer to held-out tasks and changed environments. Test whether additional interaction, varied feedback, memory, or adaptation improves transfer under controlled conditions.

**Caution:** The possibility that poor generalization can be improved is a research proposition, not a guaranteed outcome.

## Candidate falsification and revision conditions

AIH should be narrowed if developmental factors do not produce measurable effects in controlled comparisons; metacognition cannot be distinguished from prompt-following or confidence heuristics; results depend on contamination or scaffolding; or the “alien intelligence” category adds no explanatory value.

A hypothesis that cannot specify what evidence would count against it is not sufficiently testable.


## RQ9 — Recognition and independent method development without durable retention
**Question:** Can a system recognize that its existing knowledge or methods are insufficient, independently develop a new method to understand an unfamiliar problem, and apply that method effectively without retaining it after the task?

**Candidate design:** Present problems with genuinely novel variables or relationships through an observable interface. Establish the system's available methods in advance; test whether it diagnoses a real limitation, constructs a method not directly retrieved or prescribed, and uses it to produce independently verifiable progress. Include controls for scripted uncertainty statements, retrieval, routine tool selection, and human scaffolding.

**Measures:** Accuracy of limitation recognition, novelty and appropriateness of the developed method, quality of its application, and success relative to preregistered criteria. Test durable retention separately rather than making it a prerequisite for passing this capability test.

**Interpretive caution:** A single successful episode can demonstrate recognition-led method development without demonstrating persistent learning, broad generalization, or stable cross-session capability. Temporary working state needed during the task is distinct from durable memory.
