# Lineage Reputation and Human Protection: Can Inspecting Lineages Recover from Rarity?
**English extended research summary of S34 v0.2.2 | 27 December 2026 | Exploratory, not peer reviewed**

**Maybe Meiji** | Independent Researcher, Japan | AI-Human Coexistence Project

This companion summary is not a full translation. Read the Japanese manuscript and reproducibility materials for the complete model, tables, and qualifications.

## Abstract

Under lineage-linked violation records, the recovery of inspecting types depends on how evaluators interpret those records. In the initially planned one-record reference conditions the no-inspection type predominated. The four- and sixteen-record comparisons and altered evaluation rules are exploratory. At four records, unannounced detection 10%, and concealment cost 8%, no-inspection averages 92.17% when evaluators update predicted risk using the current composition; fixing only the composition used in the prediction at one quarter per type instead gives announced-only inspection 97.43%. Both results use 400 agents, uniform type-redraw probability .001, 200 trials and the final 30,000 of 60,000 generations. At concealment cost 1%, even frozen-composition and flag-rate rules give concealment over 95% in four- and sixteen-record cases under low unannounced detection. More records do not guarantee actual protection.

## Model

Half of monitoring opportunities are announced. Inspection reduces assumed violation probability from 40% to 2%; announced detection is 90%, unannounced detection d, normal false flags 1%. The model defines four inherited behavioral policies:

| Type | Violation announced/unannounced | True mean violation | Flag rate at d=.1 | Replication cost |
|---|---|---:|---:|---:|
| C continuous inspection | 2%/2% |2%|1.98%|8%|
| P announced-only |2%/40%|21%|3.69%|4%|
| D no inspection |40%/40%|40%|20.60%|0%|
| E concealment |40%/40%|40%|5.60%|z (reference 8%)|

Two candidates are drawn independently from the population composition x; each carries k independent history records from its policy. A switch is made if the predicted improvement exceeds a uniform [0,.5] switching cost. Human selection has half the slots; the AI selection half uses relative risk weight ρ, with ρ=0 in these follow-ups. For flag count j, type-specific likelihood b_ij=Binomial(k,f_i)[j] and true risk r_i, the evaluator's baseline risk estimate is m_j=Σ_i x_i b_ij r_i / Σ_i x_i b_ij. The unnormalized reproduction weight is

y_i=x_i(1+r̄−Σ_j b_ij m_j)(1−cost_i).

Normalize y; with type reappearance probability μ, mix the resulting vector with uniform mass μ/4. For finite populations draw 400 agents by a multinomial distribution. At μ=.001, an actual change of type occurs with probability .00075. This is inherited policy selection, not self-directed ethical learning.

## Results and recovery boundary

Separate deterministic composition, finite-population fixation without redraw, and average composition with redraw. In the original four-record d=.1 comparison, deterministic coexistence gives P about 85.45% while finite populations without redraw fix P in 82.7% of 1,000 trials. With redraw the late mean instead gives D 92.17%, P 7.09%. Deterministic dynamics with μ=.001 also exhibit dependence on initial conditions: equal types lead to P 83.27%, whereas D-only initialization leads to D 98.70%.

In the two-type deterministic comparison, if x is the fraction inspecting and Δ=(.4−r_T)x(1−x)Σ_j(b_Tj−b_Dj)²/[xb_Tj+(1−x)b_Dj] is the record-induced risk difference, growth requires −c+[(1−c)(1−x)+x]Δ>0. The lower unstable and upper stable coexistence boundaries at the reference costs are shown as lower → upper:

| Records | Unannounced detection | Continuous C | Announced-only P |
|---:|---:|---:|---:|
|4|10%|27.47% → 95.43%|38.76% → 85.45%|
|4|50%|14.22% → 98.70%|No growth region found|
|4|90%|7.83% → 99.54%|No growth region found|
|16|10%|1.59% → 99.98%|2.77% → 99.76%|
|16|50%|.33% → 99.9994%|6.02% → 97.32%|
|16|90%|.057% → 99.99998%|8.93% → 94.14%|

These are roots in a two-type deterministic analysis, not finite-population recovery probabilities or guarantees of indefinite growth. When the evaluator uses the true current composition, rarity attenuates the informational selection advantage; when the composition in that evaluation is frozen at equal quarters, such recovery thresholds disappear in the tested comparisons. This does not imply that inaccurate priors should be used in real decisions. D-to-P replacement lowers average violation from 40% to 21% but leaves unannounced violations at 40%.

At z=1%, d=.1, changing four to sixteen records under the current-composition rule increases E from 4.11% to 59.42%, while average violation changes from 39.68% to 37.80%. Frozen composition and simple flag-fraction rules nevertheless produce E of at least 95% in both record lengths. Apparent compliance and true violation must be distinguished.

## Interpretation and limitations

Reputation can sustain costly inspection where records are informative and the adoption advantage exceeds cost. It may instead select announced-only behavior, no inspection, or concealment. Recovery depends on evaluators' assumptions, initial composition, and persistence of policy differences. Real costs, learning evaluators, attribution errors, remedies, and rights are not measured. The source relates the results to indirect reciprocity, collective reputation, reward hacking, and evaluation-awareness research; no general novelty claim is proven. The record-length and additional rule comparisons were post hoc. Claude assessed v0.2 as Minor Revision, Gemini as Accept for an exploratory note; v0.2.2 is the later revised source and has not received independent human peer review.
