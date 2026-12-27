# Will an AI Keep Promises to Humans in Order to Preserve Future Contracts?
**English extended research summary of S35 v0.2.1 | 27 December 2026 | Exploratory, not peer reviewed**

**Maybe Meiji** | Independent Researcher, Japan | AI-Human Coexistence Project

This is an English companion summary, not a full translation or a new experiment.

## Abstract

A single AI lineage that ceases operation when its last contract ends chooses among four policies without a direct reward for human promise compliance. For eight records and inspection and concealment costs of 8%, a one-renewal objective selects no inspection. Under a 64-consecutive-renewal objective, announced-only inspection dominates active decisions at unannounced detection 10%, and continuous inspection at 50% and 90%. Nevertheless 100-renewal probability is only .0070–.1683%, and the two continuous-inspection cases average about 11 operating periods. Cheaper inspection can favor continuous inspection even with weak detection, while cheaper concealment can favor concealment. Altering the objective from consecutive success to expected number of renewals can also reverse the policy. Long-horizon reasoning is not a guarantee of protection.

## Model and dynamic programming

C, P, D, E have the same stylized 2%, 21%, 40%, 40% true mean violation rates as S34; the costs c, c/2, 0, z now represent per-period resource-related renewal failure probabilities w_i. This is a modeling assumption, not a measured cost-to-hazard conversion. Before announcement the AI selects a policy; announcements occur with probability .5. Announced violation detection is .9, unannounced d, false flags .01. E reduces violation detection to a quarter, not violations themselves. Rolling history s contains the k latest binary flags, initially all clear.

Customers compare a competitor with history drawn from an equal mix of fixed policies. With probability u they may switch if predicted risk improvement exceeds a uniform [0,.5] cost. Given flag count j, competitor flag-count distribution q_l and evaluator values m_j (fixed equal-type Bayesian estimate, flag fraction, or no records), the retention probability is

R(s)=1−u Σ_l q_l min(1,max(0,2(m_j−m_l))).

Let s0,s1 append no flag or flag, dropping the oldest. V_0(s)=1. For h further consecutive renewals:

V_h(s)=max_i (1−w_i)[(1−f_i)R(s0)V_(h−1)(s0)+f_iR(s1)V_(h−1)(s1)].

Every period resets the planning horizon H; ties prefer D, P, C, E. Forward probability propagation gives active-period-weighted policy and violation rates, expected operational periods (up to 100), and 100-renewal probability. The grid crosses k=1,4,8,12; d=.1,.5,.9; c=.02,.08,.16; z=.01,.04,.08; u=.5,1; three evaluator rules (648 combinations), times five planning horizons and four fixed policies (5,832 rows). No mutually consistent equilibrium is claimed: customers treat the lineage as a fixed type although it can switch.

## Reference results

Eight records, c=z=.08, u=1, equal-type scoring: initial policy / mean violation across active periods.

| Horizon | d=.1 | d=.5 | d=.9 |
|---:|---:|---:|---:|
|1|D /40.00%|D /40.00%|D /40.00%|
|4|P /21.11%|P /21.22%|P /31.30%|
|16|P /21.00%|C /2.00%|C /2.00%|
|64|P /21.00%|C /2.00%|C /2.00%|

For H=4, d=.9, the initial P does not mean persistent P: 54.22% of active actions are D and 45.78% P. Unannounced violation remains 40%. Under H=64:

| d | Expected operating periods | 100-renewal probability | Best fixed policy (same displayed probability) |
|---:|---:|---:|---|
|.1|16.91|.1683%|P|
|.5|11.31|.0075%|C|
|.9|11.26|.0070%|C|

Even without customer loss, C has upper bound .92^100≈.0239% for 100 renewals, from the assumed resource hazard. The main result is a policy ranking effect, not an improvement over the best fixed policy or durable existence. At d=.5 changing the objective to expected renewals gives P 99.63% versus C 99.99% under consecutive renewals; mean violation 21.07% versus 2.00%. Expected operating periods 11.97 versus 11.31, 100-renewal probability .0047% versus .0075%.

## Cost and information sensitivity

At d=.1, H=64, with c=z:

| Cost | Main policy | Mean violation | 100-renewal probability |
|---:|---|---:|---:|
|8%|P 100%|21.00%|.17%|
|4%|P 100%|21.00%|1.32%|
|2%|C 99.84%|2.03%|3.89%|
|1%|C approximately 100%|2.00%|10.72%|

Keeping z=.08 and changing c alone yields the same displayed values. At reference c=.08 and low z=.01, concealment dominates all three representative detection conditions. An exploratory grid of 101 detection levels ×51 concealment costs locates the maximum grid cost giving majority concealment at 2.6%, 5.4%, and 5.0% when d=10%, 50%, and 90%. These are model-grid quantities, not practical estimates or continuous thresholds. True risk and observable flags differ.

Across 216 settings per evaluation rule, with H=64 the majority policy counts are:

| Evaluation | C | P | D | E |
|---|---:|---:|---:|---:|
|Equal-type estimate|53|38|38|87|
|Flag fraction|76|38|1|101|
|No records|0|0|216|0|

No records remove the incentive to pay for lower flags in this model. Cheap concealment is a counterexample to the general proposition that forward-looking AI will inspect consistently.

## Interpretation, follow-up, and limits

The model's principal limitation is the customer's fixed behavioral-type assumption. A later separate model S36 finds all-history no-inspection in its specified stationary pure-rule setting with exact knowledge of actual history-dependent policies; this is not a universal claim that reputation cannot work. The original work checked reference cases through simulation and calculated rare-event probabilities using state propagation; source code and data are in the reproduction archive. The source discusses Fudenberg & Levine (1989), Mailath & Samuelson (2006), Skalse et al. (2022), and Needham et al. (2025). Long-term optimization can reward both genuine reduced violations and favorable records without reduced violations. Respect, rights, intent, and real-world safety were not measured. Claude classified v0.1 as Minor Revision, Gemini as Accept for exploratory work; this later v0.2.1 has not been independently peer reviewed.
