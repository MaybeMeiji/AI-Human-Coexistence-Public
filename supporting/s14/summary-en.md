# Finite-Horizon Operational Viability and Behavioral-Type Persistence under Frequency-Dependent Selection and Renewable Shared Resources
**English extended research summary of S14 v0.2.3 | 26 December 2026 | Exploratory, not peer reviewed**

**Maybe Meiji** | Independent Researcher, Japan | AI-Human Coexistence Project

This summary accompanies the authoritative Japanese manuscript and original code/data. It is not a full translation or a new experiment.

## Abstract

A stylized finite-population selection-resource process separates finite-horizon operational completion from behavioral-type persistence. Across 2,700 parameter combinations (500 replicates each), raising an exogenous frequency-dependent selection coefficient from 0 to 0.4 changes 100-period completion from 1.4% to 98.2% at the reference settings; reversing demand advantages reverses the association, while equal demands make resource survival independent of selection. New long-horizon runs (4,000 replicates per coefficient) show that completion at intermediate coefficients can represent delayed failure rather than persistence. Structural monotonicity, parameter-grid sensitivity, a fixed-demand resource boundary, and survivor conditioning are examined. This is a conditional benchmark, not evidence for ethical behavior, endogenous trust, or real-world AI survival.

## Methods

Population N=100, count C_t, p_t=C_t/N; shared stock R_t, carrying capacity K=1,000, initial R_0=500. Supply is A_t=min(K,R_t+rR_t(1−R_t/K)). Demand L_t=e_C C_t+e_D(N−C_t). If supply is insufficient (with computational tolerance 10⁻⁹), operation stops; otherwise R_(t+1)=A_t−L_t.

Selection weights f_C=(1−c)(1+b p_t), f_D=1; parent C probability q=C_t f_C/(C_t f_C+N−C_t). The next C count is binomial with N and probability qh+(1−q)u, where h is inheritance and u=.01 is D-to-C switching. C and D are behavior labels, not ethical measurements. Resource stock affects stopping, not selection weights before stopping.

The grid crosses five regeneration rates (.40,.42,.44,.46,.48), three costs (0,.1,.2), four b values (0,.15,.25,.4), three inheritance rates (.95,.99,1), three starting proportions (.1,.5,.9), and five demand pairs. PCG64 seed 2026122614. Completion, final count conditional on completing, and C≥50 at all 101 observed states plus completion are distinct metrics. Wilson intervals quantify Monte Carlo variation only.

In the no-switching deterministic selection model, C is favored when p>c/[b(1−c)] for 0<c<1 and b>0. With fixed demand, long-run viability requires L≤rK/4; positive stock fixed points are R±=(K/2)(1±√(1−4L/(rK))). At r=.44 and L=110 the unique stock fixed point is 500, semistable: initial stocks 499, 490, 450 stop at periods 2,275, 227, 44. Short-term completion can occur even slightly above the boundary. Unlike two-way game-environment feedback models, the pre-stop behavioral transition here is independent of R.

Monotone common-random-number coupling implies that for the grid, increasing b cannot decrease C while surviving. Thus e_C<e_D implies a nondecreasing completion probability, e_C>e_D reverses this, and equal demands remove the effect entirely. A common selection multiplier leaves q unchanged. These are structural consequences, not a discovery of a trust mechanism.

## Results

Reference r=.44, c=.1, h=.99, p_0=.5; 500 replicates:

| e_C/e_D | b=0 | b=.15 | b=.25 | b=.4 |
|---|---:|---:|---:|---:|
| .8/1.2 | 1.4% | 31.8% | 76.6% | 98.2% |
| 1/1 | 100% | 100% | 100% | 100% |
| 1.1/1.1 | 100% | 100% | 100% | 100% |
| 1.15/1.15 | 0% | 0% | 0% | 0% |
| 1.2/.8 | 100% | 97.6% | 47.8% | 3.8% |

Longer runs under the lower-C-demand reference, 4,000 trajectories per b (seed 1, a separate implementation):

| Period | b=0 | b=.15 | b=.25 | b=.4 |
|---:|---:|---:|---:|---:|
|100|1.150%|32.775%|76.825%|98.850%|
|300|0%|1.450%|64.975%|98.775%|
|1,000|0%|0%|48.475%|98.775%|
|5,000|0%|0%|9.075%|98.750%|
|10,000|0%|0%|1.325%|98.750%|

Even b=.4 does not prove indefinite persistence: for h=.99 and u=.01 the finite count chain has a uniformly positive probability of a sufficiently long all-D sequence, with demand 120 exceeding maximum regeneration 110. Eventual stopping has probability one within those assumptions; the timescale is not estimated.

At b=.25 and 10,000 periods, survivors' mean terminal C count is 87.755 versus 12.212 across all recorded endpoints and 11.197 among stopped trajectories. Later composition after stopping is undefined. Under e_C=e_D=1, all reference runs complete but final C means range from 9.79 (b=0) to 93.97 (b=.4), demonstrating separation of operation and type.

Equal-weight variance decomposition of 100-period completion over the grid gives main effects of 30.60% for r, 19.20% for demand pair, and .01% for b. Total effects including interactions are 61.72%, 68.24%, and 7.26% respectively. These include sampling noise and depend on grid weights, not real-world contributions. The exact finite-state Markov calculation under equal demand shows strong dependence on threshold and observation window: with p_0=.5 and b=.4, all-state C≥50 has probability 49.68%; all-state C≥51 is necessarily zero, but C≥51 throughout the last 50 states has probability 97.92%, and at the final state 99.00%.

## Interpretation and limits

Selection and demand advantages are externally assigned, and the direction of their relationship follows from model structure. The useful empirical-in-model quantities are finite-time stopping distributions, threshold sensitivity, and selection among surviving trajectories. There is no endogenous reputation, strategic learning, consciousness, or real AI behavior. This is not proof that cooperation, ethics or respect emerge from selection. The source discusses Axelrod & Hamilton, Nowak, Ostrom, Cooperative AI, Weitz et al., Tilman et al., and GovSim; systematic novelty assessment remains incomplete. Code/data and figures are preserved with the Japanese source. Claude/Gemini assessed v0.2.1 as Minor Revision; v0.2.3 is a later revised candidate, not a human-reviewed publication.
