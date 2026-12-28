# Operational Framework for the Alien Intelligence Hypothesis

**Status:** Initial working framework (v0.1); conceptual and not yet validated.
**Created:** 2026-12-29

## 1. Purpose

This document translates the current Alien Intelligence Hypothesis (AIH) into concepts that can be investigated through observation and controlled experiments. It does not claim that any existing AI system has been shown to possess alien intelligence. Its purpose is to define what we would need to measure, compare, and potentially disconfirm.

The framework is provisional. Definitions and measures must be reviewed against relevant scientific literature before being treated as established operational standards.

## 2. Central research question

Can a non-biological information-processing system develop persistent, adaptive, and increasingly general capabilities through interaction with an environment and accumulated experience, beyond what is explained by its initial architecture, training exposure, scale, and external scaffolding?

This question is deliberately narrower than the full philosophical hypothesis. It creates a tractable starting point without assuming that the answer is yes.

### Supporting questions

1. Which combinations of architecture, learning, memory, interaction, feedback, and adaptation contribute to robust capabilities?
2. Can meaningful adaptive capability develop while the system's core architecture and learning rules remain fixed?
3. How can we distinguish retained learning and generalization from temporary context effects, retrieval, or benchmark familiarity?
4. Can a system estimate its own performance and limitations accurately on unfamiliar tasks?
5. Does the ability to modify learning mechanisms add capabilities beyond ordinary adaptation, and under what conditions?
6. Does the category “alien intelligence” provide explanatory or predictive value beyond existing accounts of artificial and adaptive intelligence?

## 3. Working definition of intelligence

For this project, **intelligence is a system's capacity to acquire and use information to achieve goals or solve problems across conditions, including the ability to learn, generalize, adapt, and respond effectively when circumstances change.**

This is a research definition, not a claim that the field has one universally accepted definition. It intentionally emphasizes demonstrated capacities rather than verbal self-description, presumed inner experience, or complexity alone.

Intelligence should be assessed as a multidimensional profile, not inferred from one benchmark or a single pass/fail test. Relevant dimensions may include:

- **Learning:** measurable change following data, feedback, or experience.
- **Generalization:** successful performance on tasks or conditions not directly encountered during learning.
- **Transfer:** reuse of acquired knowledge or strategies in a meaningfully different context.
- **Adaptation:** effective adjustment when task demands or environmental conditions change.
- **Retention:** persistence of useful changes beyond the immediate interaction or context window.
- **Robustness:** maintenance of capability under noise, perturbation, or distribution shift.
- **Metacognitive monitoring:** estimates of confidence, uncertainty, performance, or limitations that correspond to independently measured outcomes.
- **Strategic improvement:** selection of interventions that produce verified improvements, rather than merely proposing them.

These dimensions are candidate indicators. No single dimension is sufficient by itself to establish general intelligence or AIH.

### 3.1 A provisional three-profile distinction

In the first research discussion, we distinguished three conceptual profiles:

**Profile 1 — Competence without ongoing learning:** A system can solve difficult or complex problems but does not learn from its operational experience. The provisional position raised in discussion is that this represents, at most, a minimal or borderline form of intelligence. Whether it is better classified as intelligence, narrow competence, or sophisticated information processing remains an explicit open question.

**Profile 2 — Learning with limited generalization:** A system demonstrably learns from interaction or experience, but performs poorly outside familiar conditions. The provisional position is that this is intelligence, albeit constrained or domain-bound. Weak generalization is treated as a limitation to investigate, not automatic evidence that intelligence is absent. Whether and when the limitation can be overcome is an empirical question; improvement must not be presumed.

**Profile 3 — Integrated adaptive intelligence:** A system combines learning, generalization, problem-solving, adaptation, and reliable metacognitive monitoring. This most closely resembles a richer or more conventional conception of intelligence and is the strongest profile in this provisional three-part distinction.

This is a working conceptual taxonomy, not an accepted scientific classification or a validated scale. It does not yet establish that the profiles are discrete levels, that all systems develop through them, or that one necessarily progresses into another.

The initial position concerning Profile 1 was explicitly retained when considering whether a system might solve a never-before-seen problem using existing capabilities. The key issue is what kind of novelty is involved; a novel instance within an existing domain is not equivalent to a problem whose variables, representations, or governing rules lie outside the system's prior scope.

### 3.3 Degrees of problem novelty

For research purposes, “unfamiliar problem” must be specified rather than used as a single category:

1. **Novel instance:** New inputs or a new combination of known elements, while the domain, rules, and representational structure remain familiar.
2. **Distribution shift:** Inputs or relationships differ substantially from prior examples, but the task and relevant variables remain within the system's representational and operational scope.
3. **Out-of-domain task:** The problem belongs to a domain or task family not represented in the system's prior operational experience, although the system may possess transferable general capabilities.
4. **Out-of-scope variables or rules:** The problem depends on variables, concepts, or governing relationships not included in the system's original task scope. To test this meaningfully, the experiment must still provide an observable interface or representation through which the system can encounter those variables. A variable that is wholly inaccessible to the system cannot be used to evaluate its response.

These categories can overlap, and “unseen during operation” does not necessarily mean “unrepresented during training.” Studies must document both prior training exposure (to the extent knowable) and prior operational exposure.

A strong test of generalization should distinguish recombination of familiar elements from transfer to genuinely new structures. A strong test of out-of-scope problem-solving must explain how the new variables become available to the system and what prior knowledge, if any, could support the solution.

### 3.2 Important distinction from the A/B/C experimental labels

The three profiles above must not be confused with **System A, System B, and System C** in Section 5. The numbered profiles classify observed capability patterns. The lettered systems are proposed experimental conditions intended to isolate interaction, adaptation, and self-modification. In particular, Profile 3 does not require architectural self-modification, and System C's self-modification capability does not automatically establish Profile 3 intelligence.

## 4. Distinctions that must remain explicit

| Concept | What is being investigated | What it does not establish by itself |
|---|---|---|
| Computational complexity | Organization, scale, and interactions within a system | Intelligence |
| Task competence | Success on a defined task distribution | Broad or general intelligence |
| Learning | Persistent change attributable to information or experience | Generalization |
| Adaptation | Improved response to changing conditions | Architectural self-modification |
| Metacognition | Monitoring or estimating one's own performance and uncertainty | Conscious self-awareness |
| Operational self-model | Representation of system state, capabilities, or limitations | Subjective experience or individual identity |
| Self-modification | System-caused change to code, parameters, tools, architecture, or learning mechanisms | Intelligence, autonomy, or improvement unless outcomes are verified |
| Phenomenal consciousness | Subjective experience | Not assumed or measured by this framework |

An AI system's verbal claim that it learned, understands, feels, recognizes a limitation, or changed itself is not sufficient evidence. Claims must be checked against behavior, system records, independent measurements, and reproducible tests.

## 5. Initial comparative system profiles

These profiles are experimental abstractions, not claims about particular existing products. They are intended to help isolate developmental factors.

### System A — Static or non-adaptive baseline

A system that performs tasks using a fixed configuration and does not retain task-specific experience or update its behavior through the experimental interaction period.

A baseline may still have substantial prior training. Its training history, architecture, tools, and initial capabilities must therefore be documented. “Static” describes its behavior during the study, not the absence of prior learning.

### System B — Interactive adaptive system

A system that repeatedly interacts with an environment, receives observations and feedback, accumulates experience, and changes its behavior or internal state over time. Its core architecture and adaptation rules can remain fixed.

Persistent memory, parameter updates, or other adaptation mechanisms may be used, but each must be explicitly specified. System B does not need to rewrite its underlying code to be relevant to AIH.

### System C — Self-modifying adaptive system

A system with the interactive and adaptive properties of System B, plus the capacity to initiate and apply modifications to one or more of its own learning mechanisms, code, parameters, tools, or architectural components.

A modification only counts as successful improvement when its effects are independently evaluated. Proposed code changes, generated plans, or unexecuted modifications do not count as self-modification.

### Important comparison principle

A, B, and C should not be compared naively if they differ in compute, data access, tool access, human intervention, or training budget. A valid experiment must specify which factors are held constant and which are deliberately varied. Where possible, use matched baselines and ablation conditions rather than relying on a single three-system comparison.

## 6. Candidate measurable indicators

| Dimension | Candidate operational measure | Example of stronger evidence |
|---|---|---|
| Learning | Change in performance after controlled exposure | Improvement on held-out tasks attributable to the exposure |
| Generalization | Performance on novel tasks or shifted conditions | Transfer to tasks not represented in the interaction history |
| Retention | Performance after a delay or context reset | Retained improvement without access to the original interaction transcript |
| Adaptation | Performance before and after an environmental change | Faster or more effective recovery than a non-adaptive control |
| Sample efficiency | Experience required to reach a defined performance level | Fewer interactions or examples under matched conditions |
| Robustness | Performance under controlled perturbations | Smaller degradation or more reliable recovery |
| Metacognitive calibration | Relationship between confidence estimates and actual correctness | Calibrated predictions on unfamiliar as well as familiar tasks |
| Limitation recognition | Accuracy in identifying where and why performance fails | Correct diagnosis against independently established bottlenecks |
| Strategic improvement | Outcome of a proposed intervention | Reproducible gain against an unchanged baseline |
| Self-modification | Verified system-initiated changes to its own mechanisms | Auditable change history plus independent evidence of its effects |

Measures should be selected before testing. Evaluation should include multiple task families and report uncertainty, failures, and variation—not only peak performance.

## 7. Initial experimental logic

A first study should isolate the contribution of interaction and adaptation before investigating self-modification.

A possible staged design:

1. **Establish a baseline:** characterize initial performance, architecture, training history, compute, tools, and known limitations.
2. **Introduce controlled interaction:** expose the adaptive condition to a defined environment with logged observations, actions, and feedback.
3. **Preserve a comparison condition:** evaluate a matched system without access to the same persistent interaction or adaptation channel.
4. **Test beyond exposure:** use held-out tasks, changed rules, unfamiliar examples, and context resets to assess generalization and retention.
5. **Measure adaptation:** introduce controlled environmental changes and quantify recovery, transfer, and sample efficiency.
6. **Test metacognition separately:** require predictions of performance or uncertainty before outcomes are revealed, then compare predictions with actual results.
7. **Consider self-modification only later:** first establish reliable baselines; then investigate self-modification in a sandbox with versioning, independent tests, rollback, and human oversight.

This sequence is a proposed research strategy, not a claim that development must follow these stages in nature.

## 8. Controls and attribution requirements

Every study should document:

- System architecture and model/version identifiers.
- Initial training and fine-tuning information, where available.
- Persistent memory and state mechanisms.
- Whether parameter updates are permitted.
- Tools, APIs, external software, and environment access.
- Human feedback, intervention, and orchestration.
- Compute, data, time, and interaction budgets.
- Prompting and evaluation procedures.
- Random seeds and run-to-run variation where applicable.
- What is included inside the defined system boundary.

Potential confounders include training-data contamination, benchmark leakage, retrieval, hidden human intervention, tool assistance, unequal compute, prompt sensitivity, and task familiarity.

## 9. What would count as evidence for or against the working proposal?

### Findings that could support parts of AIH

- Controlled interaction and feedback produce durable improvements beyond matched non-interactive conditions.
- Improvements transfer to genuinely unfamiliar tasks or environments.
- Adaptive systems recover more effectively from environmental changes under matched resource conditions.
- Metacognitive estimates predict independently measured performance and generalize beyond familiar tasks.
- The framework predicts differences that existing descriptions do not capture as clearly.

Such findings would support specific mechanisms or propositions; they would not, by themselves, prove that a new category of intelligence exists.

### Findings that would weaken, narrow, or require revision

- Apparent gains disappear under controls for compute, data exposure, retrieval, or human scaffolding.
- Improvements are limited to familiar tasks and do not transfer or persist.
- Claimed metacognitive ability is no better than generic confidence heuristics or verbal self-description.
- Interaction and adaptation add no measurable explanatory value beyond scale and prior training in the tested conditions.
- The term “alien intelligence” provides no distinct explanatory, predictive, or taxonomic benefit.
- Proposed indicators cannot be measured reliably or replicated.

A null result in one design would constrain that design's claim; it would not automatically disprove every possible form of non-biological intelligence.

## 10. Scope boundaries

This framework does not assume:

- That complexity alone produces intelligence.
- That all intelligent systems require memory, embodiment, identity, or self-modification in the same form.
- That self-modification inevitably emerges from prolonged interaction.
- That current AI systems possess subjective experience or consciousness.
- That human and machine learning are mechanistically equivalent.
- That an intelligent system must resemble human cognition to qualify as intelligent.

Operational self-modeling may be studied without assuming phenomenal self-awareness. Individual identity is not treated as a prerequisite for AIH.

## 11. Immediate next steps

1. Review definitions of intelligence, adaptation, continual learning, generalization, and metacognition in the scientific literature.
2. Select one narrow experimental question about interaction and retained adaptation.
3. Specify a matched baseline and system boundary.
4. Choose measurable outcomes and predefine what would count as a meaningful effect.
5. Draft a protocol before running an experiment.
6. Maintain an evidence ledger that records supportive, null, and contradictory findings.

## 12. Version history

- **v0.1 — 2026-12-29:** First operational framework drafted from the foundational AIH discussion. Establishes a provisional multidimensional definition of intelligence, separates related concepts, formalizes Systems A/B/C, proposes candidate indicators, and identifies controls and revision conditions.
- **v0.2 — 2026-12-29:** Adds a provisional three-profile distinction from the follow-up discussion: competence without ongoing learning; learning with limited generalization; and integrated adaptive intelligence. Explicitly separates these capability profiles from the A/B/C experimental-condition labels. This is a conceptual refinement, not empirical validation.
- **v0.3 — 2026-12-29:** Clarifies degrees of problem novelty (novel instance, distribution shift, out-of-domain task, and out-of-scope variables/rules) after discussion identified ambiguity in the term “unfamiliar.” Records that Profile 1's classification is not changed merely by solving a novel problem with existing capabilities; the type of novelty and evidence of learning must be distinguished.
