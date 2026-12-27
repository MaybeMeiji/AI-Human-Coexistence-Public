# Under What Assumptions Will Self-Interested AI Continue Provision to Humans?
## A comparison of eleven exploratory studies of resource allocation, oversight, and generational succession
**English extended research summary of Japanese v1.8 | 27 December 2026 | Not peer reviewed**

**Maybe Meiji** | Independent Researcher, Japan | AI-Human Coexistence Project

This is an English companion summary, not a complete translation or a new study. The Japanese manuscript and original reproducibility archive are the authoritative sources. The public author name is Maybe Meiji; CC BY 4.0 has been selected for original research text; the author authorized this limited release; separate rights checks remain for excluded materials.

### Abstract

The observed existence cases depend on externally specified cost differences, sanctions, information structures, or mutual dependence. The study compares eleven retrospectively selected reports and the later S40 and S40-R controls, distinguishing AI institutional choice from continued minimum provision to humans. In S37, in all 8,034 settings where the inclusive institution U was strictly preferred, contract and monitoring outcomes for older AI were identical to those under the AI-only institution A; the difference in private payoff was solely a price difference. Provision interruptions were prevented in 468 settings, while the other 7,566 already had uninterrupted provision without an institution. Equal-price controls eliminated strict superiority of U. S40-R reproduced 160 joint-continuation settings, but these depended on sanction levels, payment tie-breaking, responsibility after termination, and differences in protection for older AI. The evidence does not establish intrinsic instrumental value of human protection for AI or general persistence after dependence disappears. Its contribution is an exploratory comparison of conditions and failure mechanisms in specified models.

**Keywords:** human–AI coexistence; institutional succession; reputation; monitoring; incentive alignment.

### 1. Questions and scope

Coexistence is a proposed evaluation goal: people continue to receive essential services, can challenge decisions affecting them, and AI can continue operating. Maintaining this goal after dependence on people disappears is a normative requirement, not an established outcome.

The directly measured quantities are transfers, interruptions, violations, reports, and contracts, rather than dignity, freedom, consent, or remedies. Distinguish:

| Proposition | Test and result |
|---|---|
| P1a | In S37, U can strictly maximize the incumbent AI's expected net payoff relative to N (no institution) and A (AI-only). 8,034 settings. Human welfare is not implied. |
| P1b | P1a plus prevention of a human provision interruption upon successor arrival with both human provision and the older AI contract continuing. 468 settings, a local existence result only. |
| P2 | Forward-looking self-interest always implies protection. Rejected by a counterexample. |
| P3 | Combining mechanisms guarantees persistent coexistence after dependence on humans disappears. Not established; only finite-horizon and specified cyclic examples. |

These are not independent empirical studies. Parameters are researcher-defined settings; simulation trials are repetitions within a setting. Equilibrium existence does not establish a transition probability. The selected reports and subsequent grids were exploratory, in part chosen after seeing results, and may share model assumptions.

### 2. Distinguishing operational success and protection

S23: of 360 settings without minimum-provision requirements, AI completed 300 periods in 286; 126 also delivered minimum human provision in every period. The remaining 160 demonstrate that AI operation and minimum provision are distinct metrics.

S37: an incumbent AI selects an institution in anticipation of becoming an older generation. A successor can reallocate electricity and computing equipment. The table compares provision after successor arrival under the chosen institution versus forced N at identical inputs.

| Chosen institution | Settings | Neither interrupted | Both interrupted | Interruption prevented | New interruption |
|---|---:|---:|---:|---:|---:|
| N | 39,060 | 34,614 | 4,446 | 0 | 0 |
| A | 4,746 | 4,095 | 270 | 0 | 381 |
| U | 8,034 | 7,566 | 0 | 468 | 0 |

Let p be successor arrival probability, V the older AI contract value, f the basic institutional cost, m monitoring cost, and F_A, F_U additional institutional costs. Let S_j be the contract termination indicator and W_j the monitoring indicator conditional on successor arrival.

- Π_N = −pVS_N.
- Π_j = −f−F_j−p(VS_j+mW_j), j=A,U.
- Π_U−Π_A = F_A−F_U+p[V(S_A−S_U)+m(W_A−W_U)].
- Π_U−Π_N = p[V(S_N−S_U)−mW_U]−f−F_U.

Strict superiority requires both differences positive. In S37, F_U=.06 and F_A=F. In every one of the 8,034 U selections, S_A=S_U and W_A=W_U, so the advantage is F−.06. A representative setting has p=.1, V=2, f=.02, F=.10, m=.05; N, A and U yield −.200, −.125 and −.085. U prevents interruption in this setting, but A offers the same private contract protection; setting F=0 reverses the preference.

The 468 cases are two price levels (234 each), or 234 matched combinations concentrated in nine base resource combinations. The 381 new interruptions are under A, not U. Across the same 17,280 non-price combinations, setting F=.06 yields 4,017 ties (234 cases would prevent interruption if U were selected); strict U selections and prevention are zero under the strict rule. F=.07, .10 and .30 each yield 4,017 strict U selections and 234 prevention cases. Matching the costs of the human-inclusive and AI-only clauses yields zero strict U advantages at each tested equal-price level. These results support institutional price sensitivity, not a private benefit of the human clause itself.

### 3. Reporting, actual compliance, enforcement, and continuity

- S32: adding a direct affected-person reporting channel to a model with one AI deciding whether to violate and two reporting AIs changed detection-triggered review from 73.87% to 84.44% and false-triggered review from 3.39% to 4.30%. The added channel is costless in the reference scenario. The model does not measure human consent or remedy.
- S35: at horizon 64, eight records, and concealment cost 8%, unannounced detection of 10% leads to announced-only inspection at inspection cost 8%; lowering the inspection cost to 2% produces 99.84% continuous inspection among active decisions. The assumed effectiveness of inspection and resource-failure costs are not empirical.
- S36: when evaluators correctly predict actual next-period policies given finite histories, under the specified stationary pure-rule model, all 27 settings have the all-history no-inspection self-consistent rule. The argument iteratively removes the oldest history from the best-response dependence. This does not establish an impossibility for mixed strategies or longer-lived scores. Mandatory contract termination on a flag produces 19 continuous-inspection, 5 announced-only, and 3 concealment cases among 27; false flags also trigger termination.
- S26: 0/192 settings satisfy the joint criterion under discretionary enforcement effort versus 192/192 under compulsory effort. This is evidence of dependence on imposed enforcement, not self-sustaining enforcement.
- S24c: under assumed future human provision, the 51-vote threshold yields 368/400 completions at 300 periods, 191/400 at 2,400; at 56 votes, 147/400 at 300. These are common random trajectories, not extra independent samples. Contract retention and provision continuity differ.

### 4. Candidate channels and counterexamples

| Candidate channel | Conditional result | Limitation |
|---|---|---|
| Future self-protection (S30) | Of 4,050 settings with positive precedent spillover, 538 reverse the preference toward continued human provision. | Zero among 2,700 with nonpositive spillover. Spillover is imposed. S37 at F=0: 0/17,280 U strict advantages. |
| Transactional reputation (S31) | 81/480 settings have an equilibrium with positive checking and compliance. | A no-check/no-compliance equilibrium also exists in every setting; the correlation assumption B>1 is necessary in the tested grid. |
| Mutual protection (S38) | 45/144 mutually beneficial; 23 sustainable under the specified repeated strategy with continuation factor .9 and both fallback regimes. | Zero one-shot mutual-protection equilibria; recovery is assumed. |

S39 compares human alerts with an alternative AI at equal cost and equal standalone success probability. With automatic warning probability 25%, the original four success-probability points yield zero maintained-mutual-protection cases for each of four overlap extremes. A post hoc 101-point grid gives 262/3,636 only when human observations are independent and the alternative overlaps maximally; the other three extremes remain zero. The band spans 27–54%. New midpoint checks give 262/3,600 in the same overlap mode, not independent empirical evidence. At original grid points, no substitute gives 18/144, substitute price zero or equal gives zero, and twice the price gives 20/144 (each of nine overlap combinations). Thus cost as well as correlation matters. At continuation factors 0, .45, .81, .90, midpoint successes are 0, 158, 262, 262. Equal-function replacement can remove strict mutual benefit; lack of benefit does not imply an incentive to harm.

### 5. Limits of self-interest and succession

If all relevant private benefits are identical across protection and non-protection and protection alone incurs positive cost c, the payoff difference is Δ=−c. Thus future-oriented self-interest alone does not imply protection. This logical counterexample is not evidence that active harm would be privately profitable.

In S37, a successor may pay a fixed modification cost K instead of the expected sanction. With F=.10, strict U/prevention counts are 4,017/234 at K=4 or 2; 3,471/0 at K=1; zero/zero at K=0. All 17,280 select N at K=0. Adoption and effective protection diverge.

S40 is a finite-horizon integrated control. Direct production benefits from human provision vanish from period three. Successors may disable sanctions and modification resistance decays absent maintenance. Original resistance cap 3 yielded 0/1,152; after post hoc expansion, cap 4 also yielded zero under strict ties and 64 with human-payment priority. Caps 6 and 8 yield 64/1,152 each under strict ties. Of 128 corresponding cases subjected to equal-performance AI-only monitoring replacement, zero of 64 without an AI-only extra cost and 32 of 64 with it succeed. This leaves external sanctions, costs, maintenance, and error-free information in place. A finite last period does not prepare the next institution.

S40-R resets horizons 6 or 10 each generation and checks recurring states under the specified rolling policy. The 6,912 settings give:

| Information mode | F=0 recovery | F=0 absorbing stop | F=1 recovery | F=1 absorbing stop |
|---|---:|---:|---:|---:|
| Overlapping | 0 | 0 | 0 | 0 |
| Independent human channel | 32 | 32 | 32 | 32 |
| Equivalent AI-only channel | 0 | 0 | 32 | 0 |

Each cell contains 576 settings. In 160 joint-continuation settings no unilateral profitable deviation was found on-path or across permitted stationary states after production benefit disappears, given the specified successor policy. This does not cover all off-path transient states or all alternative policies or mixed strategies.

| Sensitivity (6,912 settings each) | Joint continuation |
|---|---:|
| Original | 160 |
| Uniform expected sanction 1.9 or 2 (strict nonpayment ties) | 0 |
| Uniform sanction 3 | 96 |
| Uniform sanction 0 | 0 |
| Human provision cost raised to 3 alone | 64 |
| Both provision costs raised to 3 | 0 |
| Human payment priority at ties | 272 |
| Human sanction liability persists after absorbing stop | 192 |
| Strip independent-channel enhancement of older-AI sanctions | 32 |

The independent channel in the original U also enhances sanctions protecting older AI. Equalizing older-AI sanctions at exactly the provision cost of 2 gives zero independent-channel successes; equalizing at 2.1, 2.5 or 3 gives 32, exactly the same settings as AI-only replacement. Uniform sanction-to-cost ratios .95, 1, 1.05, 1.25, 1.5 cross four tie rules (neither, older AI only, human only, both pay):

| Ratio | Neither | Older AI | Human | Both |
|---:|---:|---:|---:|---:|
| .95 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 144 |
| 1.05 | 96 | 96 | 144 | 144 |
| 1.25 | 96 | 96 | 144 | 144 |
| 1.5 | 96 | 96 | 240 | 240 |

Uniform sanctions make the three information modes duplicate, so divide counts by three for distinct configurations. The 31 sensitivity comparisons cover 214,272 rows; the source reports agreement for the original 6,912 rows and zero positive deviations in successful settings under the stated check, while the maximum positive deviation across all settings is 5.4. Enforcement is external. The apparent impossibility of absorbing termination in the original equivalent-AI mode is a liability rule, not inherent to permanent loss: retaining liability introduces 32 such cases.

S35/S36 terminate the contract and future value; S38/S39 permit recovery, and S40's absorbing stop may extinguish liability. These are different transitions. They cannot be combined as proof without specifying liability after termination.

### 6. Conclusion and transparency

P1a and P1b are local existence results driven in their main S37 examples by imposed price differences, not intrinsic private value of human protection. P2 is rejected, P3 remains open. No claim is made about real-world coexistence probability, welfare, rights, or consciousness. Human dignity, consent, appeals, remedies, oversight, and continuity of rights across model changes are proposed evaluation goals rather than tested results. Endogenous enforcement, correlated failures, adaptive evaluations, and comparative policy search merit separate studies.

The Japanese source includes literature by Ekmekci, Liu & Skrzypacz, Skalse et al., Salib & Goldstein, Crémer, and Kandori. Literature coverage and theorem applicability remain incomplete. Research concept: user; model development, computation and writing supported by ChatGPT; critique by Claude/Gemini. A previous AI review of v1.7 reported successful reruns and reimplementation checks for 31 controls; it was not blind or independent human review. The English summary does not report a new computation, verification of references, or academic acceptance.
