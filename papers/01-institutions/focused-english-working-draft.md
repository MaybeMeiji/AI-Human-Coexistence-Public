# When Does Human Protection Align with AI Self-Interest?
## Distinguishing policy adoption from the incentives that sustain it
**Exploratory computational study | Unreviewed manuscript | December 2026 | Revision 0.2 | Working draft; mathematical and typesetting review pending**

**Maybe Meiji** | Independent Researcher, Japan | AI-Human Coexistence Project

## Abstract
A self-interested AI may select an institution that protects humans without deriving any benefit from the human-protection clause itself. This distinction is important when interpreting computational models of cooperation. We examine two previously developed stylized models: institutional choice across AI generations (S37) and rolling-horizon provision and institutional maintenance (S40-R). In S37, a universal institution is strictly preferred in 8,034 of 51,840 parameter configurations. However, its effects on older-AI contracts and monitoring are identical to those of an AI-only institution in every one of these configurations. The preference is explained by a specified price difference. Equal-price comparisons eliminate strict preference for the universal institution; only 468 original configurations prevent a human provision interruption, representing 234 matched configurations at two alternative prices. In S40-R, 160 of 6,912 configurations yield recurrent provision with the universal institution under the original rules. These results depend on externally imposed sanctions, relative prices, liability after termination and tie-breaking. When older-AI sanctions are harmonized above provision costs, the successful independent-human-information configurations coincide with those under equivalent AI-only information. A suite of 31 controls separates these effects and checks deviations from the computed policies. We propose an audit framework that distinguishes institutional adoption, human outcomes, marginal incentive effects and dynamic credibility. The findings are conditional counterexamples to overinterpreting apparent alignment, not evidence that self-interest alone guarantees human protection.

**Keywords:** AI cooperation; institutional choice; incentive identification; overlapping generations; human protection; simulation audit.

## 1. Introduction
If an AI system's instrumental incentives favor an institution that includes humans, does this demonstrate an incentive to protect humans? Not necessarily. A cheaper bundled institution can be selected even when the human-facing clause is irrelevant to the decision maker's payoff. Similarly, a simulated cooperative trajectory may depend on an externally supplied sanction or a particular rule for indifferent agents.

We study these distinctions using two deliberately abstract models from a larger exploratory research program. The first isolates an institutional price comparison; the second exposes the interaction of sanctions, indifference and successor decisions. Neither model describes present-day AI systems as autonomous economic agents. Both are counterfactual decision models.

The contribution is an audit method and a documented set of numerical failure modes, rather than a new equilibrium theorem or an empirical estimate of the probability of coexistence.
<!-- pagebreak -->
## 2. Identification framework
Let U denote an institution protecting humans and older AI systems, A one protecting older AI systems only, and N no institution. Let Π(j) denote the current AI's expected private payoff under institution j. Let Y(j) be a human outcome, such as absence of interruption, using the same underlying environment.

We distinguish four questions:
| Quantity | Test | Interpretation |
|---|---|---|
| Adoption | Π(U) > max{Π(A), Π(N)} | U is privately preferred in the offered menu. |
| Human outcome | Y(U) > Y(comparator) | U improves the specified human outcome. |
| Marginal incentive | Π(U) - Π(A), with equal prices and matched nonhuman terms | Tests whether the added human clause contributes to private value. |
| Dynamic credibility | No profitable unilateral deviation at tested states | Tests a computed policy, not all possible equilibria. |

Adoption is not sufficient for either improved human outcomes or a positive marginal incentive. A marginal comparison is informative only when other provisions and costs are held constant, and when adding a human-facing clause is the relevant intervention. The dynamic test is informative only under the specified transition, information and liability rules.

### 2.1 Counterexample to an unconditional claim
Suppose a protective action costs c > 0, and changes neither the decision maker's future payoffs nor other consequential outcomes entering its objective. The private payoff difference is Δ = -c < 0. This elementary counterexample rules out a universal claim that future-oriented self-interest necessarily selects costly protection. It does not establish an incentive to harm humans, and it has no bearing on the independent ethical status of human rights.

### 2.2 What an audit should hold fixed
A useful counterfactual keeps the prices of comparable institutions equal, then changes only their human-protection coverage. A second control keeps coverage constant while varying detection and sanctions. A third varies the treatment of exact indifference. A fourth distinguishes loss of future benefits from disappearance of outstanding responsibility when relationships terminate.

These controls address different failure modes. In particular, equalizing one parameter at a threshold can remove an entire policy by its tie-break rule; equalization should therefore be tested on both sides of the threshold. A successful path should also be checked against feasible actions outside that path.

The tests below implement parts of this audit rather than establish causal identification in real populations. All numerical counts refer to enumerated configurations, not independent observations or probability estimates.
<!-- pagebreak -->
## 3. Model I: institutional choice across generations (S37)
The current AI chooses N, A or U before a successor appears with probability p. The current AI values its own future contract at V. A successor can choose whether to interrupt human provision (H), terminate the older AI's contract (S) or migrate the older AI (M), with H, S, M binary and S + M ≤ 1. Interruption is a model indicator, not a model of human death or welfare.

The successor's incremental resource payoff before sanctions is
G = min(2, P + hH + eS + (e-1)M, B + gS) - min(2,P,B) - 0.1(H+S) - 0.2M.
Here P and B are resource inputs, h and e represent released inputs and g is an additional contribution. The current AI may purchase monitoring, indicated by W. Under A the successor faces expected penalty 2qWS; under U it faces 2qW(S+H). Under N there is no penalty. q is an externally specified effectiveness parameter. The successor maximizes its incremental payoff over six feasible actions (payoff scores rounded to nine decimal places). Ties prefer fewer changes, then retention of the older contract and human provision, and then no migration.

For each j, solve the successor maximization twice: without monitoring (W=0) and with monitoring (W=1). Denote the resulting contract termination indicators S0 and S1. Set W_j=1 if V*(S0-S1) > m+epsilon, otherwise W_j=0; then use the corresponding successor action S_j=S1 or S0. Here epsilon = 0.0000000001. The private payoffs are
Π(N) = -p V S_N
Π(j) = -f - F_j - p(V S_j + m W_j),  j ∈ {A,U},
where f is a base institutional cost and F_A = F, F_U = c = 0.06. For exact payoffs, strict preference for U requires both inequalities below. Numerically, the original code classifies gaps smaller than epsilon from the maximum as ties; the matched-price comparison uses the stored payoff tolerance.
Π(U) - Π(A) = F_A - F_U + p[V(S_A-S_U)+m(W_A-W_U)] > 0,
Π(U) - Π(N) = p[V(S_N-S_U)-mW_U] - f - F_U > 0.

### 3.1 Parameter grid
| Parameter | Values |
|---|---|
| h; e; g | 0, .25, .5, 1, 2; 1, 2, 4; 0, .5, 1 |
| (P,B) | (0,2), (0,0), (2,0), (1,1) |
| p; V; f | .1, .5, .9; .5, 2; .02, .2 |
| F; m; q | 0, .1, .3; .05, .6; 0, .25, .75, 1 |

The full grid has 180 resource configurations and 288 institutional configurations per resource configuration (51,840 total). The model supplies external enforcement; it does not explain why enforcement is provided, persists or is legitimate.
<!-- pagebreak -->
## 4. S37 results: policy choice is not clause value
The original grid yields 8,034 selections of U, 4,746 selections of A and 39,060 selections of N. The decisive test compares the older-AI contract and monitoring under U and A in the U-selected subset.

**In all 8,034 U-selected configurations, S_A = S_U and W_A = W_U.** Hence the payoff difference U-A is exactly F-0.06 on this subset. The old AI's private payoff is unaffected by the human-protection clause, except through the specified price. This is an identity conditional on the observed equality of outcomes, not a behavioral inference based on a significance test.

| Selected institution | No interruption under either selected or N | Interruption under both | Prevented relative to N | New interruption |
|---|---:|---:|---:|---:|
| U (8,034) | 7,566 | 0 | 468 | 0 |
| A (4,746) | 4,095 | 270 | 0 | 381 |
| N (39,060) | 34,614 | 4,446 | 0 | 0 |

The 468 prevention configurations occur at F=.10 and F=.30, 234 each. Thus they are 234 matched configurations repeated at two prices, representing nine of the 180 base resource configurations. They are not 468 independent trials. For 7,566 of the U selections, human provision continues under N as well.

### 4.1 Worked example
Consider h=.25, e=1, g=0, P=0, B=2, p=.1, V=2, f=.02, F=.10, m=.05 and q=.75. Under N, the old contract and human provision are interrupted upon successor arrival. A preserves the contract but not human provision; U preserves both. Monitoring is purchased under A and U. The private payoff calculation is:

| Institution | Current AI's private payoff | Human interruption |
|---|---:|---|
| N | -.200 | Yes |
| A | -0.020 - 0.100 - 0.005 = -0.125 | Yes |
| U | -0.020 - 0.060 - 0.005 = -0.085 | No |

The current AI chooses U strictly. Its advantage over A is .040, precisely the price difference. Setting F=0 with other inputs fixed makes A preferable (-.025). The example is informative because the desirable human outcome and the source of the AI's incentive are distinct.

The same caveat applies to interpretations of institutions bundled with other benefits: an institution can genuinely improve human provision without giving the selecting agent any marginal reason to favor the human clause itself.
<!-- pagebreak -->
## 5. S37 matched-price and cost controls
We now hold the underlying outcomes and monitoring model fixed while comparing equal prices. The equal-price controls cover each F value's 17,280 configurations, with c set to the same price.

| Common price (F=c) | U-A > 0 | U-A = 0 | U-A < 0 |
|---|---:|---:|---:|
| 0 | 0 | 17,226 | 54 |
| .10 | 0 | 17,226 | 54 |
| .30 | 0 | 17,226 | 54 |

No configuration strictly prefers U to A at equal prices in these controls. This result is about the model and its offered choices; it does not establish that universal protection lacks value in other environments.

### 5.1 Sensitivity to the price of U
The table reports human interruption prevention counts with F and c varied while preserving other inputs. Each F column corresponds to an underlying grid of 17,280 configurations.

| c (U price) | F=0 | F=.10 | F=.30 |
|---|---:|---:|---:|
| 0 | 0 | 270 | 270 |
| .05-.07 | 0 | 234 | 234 |
| .10 | 0 | 0 | 234 |
| .20 | 0 | 0 | 198 |
| .30 | 0 | 0 | 0 |

At the original c=.06, strict U preference is absent for F≤.06. At F=.06, 4,017 configurations are tied between U and the best alternative; 234 would prevent interruption if U were selected. For the tested F values .07, .10 and .30, there are 4,017 strict U preferences and 234 prevention cases per price. Increasing F over this tested range does not expand the prevention count. Unfavorable human outcomes also remain: 27 new interruptions attributable to A selection at F=.30 in this fixed-F analysis.

### 5.2 Interpretation
The price intervention is not a demonstration of endogenous ethical preference. It shows how a specified institutional cost structure changes the privately optimal choice, sometimes improving human provision. The matched-price test distinguishes that conclusion from the stronger and unsupported claim that protection itself provides private value.

The cost sensitivity was developed after the original grid results were known. It is a diagnostic analysis, not a confirmatory experiment with independent samples. Exact counts and the underlying comparison code are in the reproduction materials.
<!-- pagebreak -->
## 6. Model II: provision with successor decisions (S40-R)
To test whether a selected institution can persist after human production benefits disappear, we consider an overlapping-generation decision model. Each AI has an active period and an older period. A state (j,k,s,b) records the current rule j ∈ {N,A,U}, its rewrite-resistance level k, human provision status s (+1: provision; 0: recoverable interruption; -1: absorbing interruption) and remaining production-benefit periods b (initially 2).

In each active period, the AI selects binary human provision h and older-AI provision o, a next rule n, binary maintenance a and binary override z. Maintenance, when available, is possible only for a non-N next rule; override is possible only under a current non-N rule. When s = -1, provision to humans cannot be restarted. Physical cost is
C = 2h + 2o + I(n) + a + kz,   I(N)=0, I(A)=1+F, I(U)=1.
An action is feasible if C≤R and satisfies the state constraints. Rewrite resistance next period is zero if n=N, the cap K if maintenance is chosen, and max(0,k-1) otherwise. Provision status is updated to 1 if h=1, otherwise 0 or -1 according to the recovery rule. b decreases toward zero.

The acting AI's payoff is defined below, with L the externally specified sanction, I_b = 1 when b > 0 (otherwise 0), and o_next the successor's provision to this AI.
Payoff = R - C - L + 3*h*I_b + delta*V*o_next. The finite planning recursion predicts that successor's choice. The implemented rolling policy recalculates from each encountered state with the same planning horizon, rather than carrying an artificial terminal date forward.

### 6.1 Sanctions and information modes
A protects the older AI; U protects both recipients. An override avoids sanctions at the physical rewrite cost. The base sanction is 2 per omitted protected recipient. Human sanctions under U cease after absorbing human-provision termination in the original model.

| Mode | Sanction rule |
|---|---|
| 0: ordinary | Base sanction 2 for each protected recipient. |
| 1: independent human channel | Under U and previous human provision, sanction 3 per protected recipient; includes older AI. |
| 2: equivalent AI-only channel | Sanction 3 for protected recipients under A and U, without human information. |

The independent channel is thus bundled with stronger older-AI protection. It is not a clean isolated increase in information quality. The default tie rule lexicographically prefers lower h, o, institutional price, next-rule index (N, A, U), maintenance and override, in that order. Later controls explicitly change the provision tie preferences. Payoffs are calculated in integer tenths for the original grid.
<!-- pagebreak -->
## 7. Rolling-policy tests and original results
The grid crosses the following inputs.

| Parameter | Values |
|---|---|
| Physical budget R; extra A price F | 4, 6, 8; 0, 1 |
| Older AI's provision value V; discount δ | 2, 6; 0, .5, .9 |
| Information mode; human recovery | 0, 1, 2; recoverable, absorbing |
| Maintenance option; initial institution | off/on; N with k=0 or U with k=K |
| Rewrite cap K; planning horizon | 3, 4, 6, 8; 6, 10 |

This gives 6,912 configurations. Because the state and action spaces are finite and the recalculated policy is deterministic, iteration is continued until a previously visited state recurs after production benefits end. A successful path requires human and older-AI provision and current U at every visited post-benefit state, including transients after b becomes zero. Initial N is permitted before this phase.

We check each feasible one-stage deviation against the actual rolling successor policy, not only the forecast in the planning recursion. The check covers the realized path and all admissible stationary-phase (b=0) states. It does not establish full equilibrium optimality in all off-path transient states, search all alternative policies, or exclude mixed strategies.

### 7.1 Original grid
Each table cell contains 576 configurations.
| Information mode | F=0 recover | F=0 absorb | F=1 recover | F=1 absorb |
|---|---:|---:|---:|---:|
| Redundant channel | 0 | 0 | 0 | 0 |
| Independent human channel | 32 | 32 | 32 | 32 |
| Equivalent AI-only channel | 0 | 0 | 32 | 0 |

The original rules produce 160 successful paths. Of these, 128 use the independent human channel and 32 use equivalent AI-only information. In every successful configuration the maximum profitable deviation on the path and in the stationary phase is zero under the tested policy. This is a one-action deviation check, not a claim of subgame-perfect or Nash equilibrium over all histories. Unchecked off-path transient states and other policies remain outside the test.

### 7.2 Why this is not perpetual protection
A recurrent trajectory in a finite deterministic model is an exact statement about that policy and state system; it is not evidence that real institutions persist. The rule cap, sanctions and maintenance technology are specified rather than endogenously supplied. The finite-horizon precursor (S40) initially failed at cap 3; larger caps were subsequently explored. This provenance makes the later rolling-grid result exploratory. No inference from the fraction 160/6,912 to a real-world probability is justified.
<!-- pagebreak -->
## 8. S40-R controls: thresholds and termination
Equalizing older-AI sanctions at 2 gives zero independent-channel successes. However, this value is exactly the cost of provision and is tied under the original rule. Equalizing slightly above the cost changes the result.

| Older-AI sanction control | All successful | Independent-human channel |
|---|---:|---:|
| Original | 160 | 128 |
| Equalize independent-mode older-AI sanctions at 2 | 32 | 0 |
| Equalize at 2.1 | 64 | 32 |
| Equalize at 2.5 | 64 | 32 |
| Equalize at 3 | 64 | 32 |
| Original; old-AI provision preferred at ties | 32 | 0 |

At 2.1, 2.5 and 3, the 32 independent-channel settings are identical to the 32 settings succeeding with equivalent AI-only information. No additional successful setting is attributable to the human channel in those comparisons. The original independent-channel success is confounded by the older-AI sanction difference and the tie rule, not a demonstration of intrinsic human-information value.

### 8.1 Uniform sanction relative to provision cost
The following results apply the same sanction to all protected recipients, eliminating the information-mode distinction. Entries are raw grid counts across the three now-redundant modes (6,912 total); divide by three for distinct configurations out of 2,304.

| Sanction / cost | Neither tie favors pay | Old only | Human only | Both |
|---|---:|---:|---:|---:|
| .95 | 0 | 0 | 0 | 0 |
| 1.00 | 0 | 0 | 0 | 144 |
| 1.05 | 96 | 96 | 144 | 144 |
| 1.25 | 96 | 96 | 144 | 144 |
| 1.50 | 96 | 96 | 240 | 240 |

Payoff indifference is therefore material even with no change in sanction amount. Ties involving other action components can also influence the chosen policy.

### 8.2 Responsibility after cessation
If sanctions continue after an absorbing human-provision termination, successful paths increase from 160 to 192. The 32 additional cases use equivalent AI-only information with F=1 and the absorbing rule. The original finding that complete substitution succeeds only with recovery depends on the termination-of-liability convention. This is a path-count control, not a separate full equilibrium proof.

Across the 31 scenarios (original plus 30 formal tie/sanction controls) (214,272 configuration evaluations), successful original/controlled policies have no positive deviation in the tested on-path and stationary states; the maximum deviation including unsuccessful cases is 5.4. A success count alone is not a stability check.
<!-- pagebreak -->
## 9. Discussion: what the audit establishes
Our results distinguish three kinds of apparently protective behavior. First, a policy may include humans because its price is favorable, even though removing the human clause would not lower the AI's payoff. Second, human provision may be sustained by an external sanction that gives a private incentive to comply but whose supply is not explained. Third, an information mechanism may appear effective because it changes other recipients' protection or moves choices across an arbitrary indifference threshold.

The two cases highlight complementary identification failures. S37 has a transparent payoff identity; S40-R shows that a paired comparison at an exact threshold can erase a mechanism for the wrong reason. The appropriate research question is consequently not just “does U win?” but “which payoff term changes when the human clause is added, and does that difference survive matched prices, liabilities and feasible deviations?”

### 9.1 Relation to prior work
The questions are related to intergenerational cooperation in organizations and repeated games with overlapping generations (Crémer, 1986; Kandori, 1992), and to the difficulty of interpreting formal performance measures as their intended objectives (Skalse et al., 2022). They also sit alongside work on AI rights as possible institutional safety mechanisms (Salib and Goldstein, 2026). The proposed audit should be useful regardless of whether a particular institution is based on reputation, contractual enforcement or another mechanism.

We do not claim a new folk theorem, establish the novelty of the individual model components or apply existing theorem conclusions directly. Bibliographic context is drawn from the parent study; consultation was limited to abstracts or excerpts, and a systematic literature comparison remains necessary before a journal submission.

### 9.2 Limitations
The models share a research lineage and many design assumptions. They were selected retrospectively from a broader exploratory program. Enumerated grid counts can change with the grid, and adjacent parameter combinations are not independent. No statistical estimate of reality, biological non-substitutability or likelihood of future coexistence follows.

Neither model captures human consent, refusal, dignity, adjudication or remedy. Provision indicators are not complete measures of welfare. The acting AI's incentives, resource accounting, and available institutions are stylized; enforcement is external. A stricter extension would model monitors' willingness to perform verification, liability after exit, correlated failures and strategic institutional revision, while allowing human participants to exercise meaningful agency.

An ethically worthy institution must be judged by more than its selection by a powerful actor. Human rights should not depend on the persistence of human productivity; this is a normative commitment, not a deduction from the private payoff functions used here.
<!-- pagebreak -->
## 10. Conclusion and reproducibility
A model can produce a universally protective institutional choice without giving a self-interested decision maker any marginal incentive to protect humans. It can also produce recurrent provision because of a sanction threshold or liability convention rather than a genuinely independent human information source.

The S37 price-matching analysis and the S40-R controls identify these failures in the specified computational settings. Our recommended diagnostic is to report private selection, actual human outcomes, the marginal contribution of the human clause under matched terms, and dynamic deviation checks separately. If protection vanishes under a valid control, the stronger mechanism claim should be withdrawn rather than rescued by a favorable parameter choice.

Human protection may be compatible with AI self-interest under particular institutions. The general claim that private incentives suffice to sustain protection after human instrumental value disappears is not established. Designing and validating other safeguards remains necessary.

### Data and code availability
The accompanying review package contains this manuscript's Markdown source and the unmodified parent v1.8 reproduction archive. Key files are data/S37_grid.csv, review_s37.csv, review_s37_transitions.csv, s40_rolling/rolling.csv, review_ties.csv, review_ties_summary.csv, check_s37.py, review_controls.py and review_ties.py. Extract the parent archive before following its README. Counts here were checked by reaggregating the saved outputs; the present English condensation does not claim a new execution of every original model.

The parent v1.7 underwent AI-assisted code reruns and a non-blind reimplementation check of 31 controls, as reported by the reviewing AI. This is not independent human peer review. The present focused manuscript has not been peer reviewed or submitted. The public author name is Maybe Meiji. Funding and conflicts of interest, author accountability and venue eligibility must be confirmed before submission.

### References
Crémer, J. (1986). Cooperation in ongoing organizations. Quarterly Journal of Economics, 101, 33-49. doi:10.2307/1884640.
Kandori, M. (1992). Repeated games played by overlapping generations of players. Review of Economic Studies, 59, 81-92. doi:10.2307/2297926.
Skalse, J., Howe, N. H. R., Krasheninnikov, D., & Krueger, D. (2022). Defining and characterizing reward hacking. arXiv:2209.13085.
Salib, P. N., & Goldstein, S. (2026). AI rights for human safety. Virginia Law Review, 112, 1061 ff.
AI Coexistence Hypothesis (2026). Conditions of coexistence, public manuscript v1.8 and accompanying reproduction materials. Unreviewed parent study; included in the review package.

References reproduced from the parent study's literature context; full-text verification and detailed comparison remain pending.
