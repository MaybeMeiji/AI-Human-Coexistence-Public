# Human Conservation Investment and the Persistence of Minimum-Provision Contracts
**English extended research summary of S24c v0.9.1 | Exploratory, not peer reviewed**

**Maybe Meiji** | Independent Researcher, Japan | AI-Human Coexistence Project

This is a companion summary of the Japanese source, not a full translation. The original reproduction archive is retained.

## Abstract

When human conservation contributes to resource regeneration, how much does continued minimum provision require a contract? In a selected scenario with human investment decisions based on prospective full provision in the following contract, joint completion in every tested 300-period trajectory matched a condition on the number of high-benefit AI agents at each contract. The 51-vote threshold yielded 368/400 completions (92%); at high-benefit coefficient .50, 147 of those trajectories adopted no contract at all. This separates the composition-based predictor from actual voting and provision. The selected model does not estimate real-world coexistence or AI ethics.

## Design

Stock K=1,000, R_0=500, logistic regeneration rR(1−R/K), absorption at resource shortfall, γ=.99. There are 20 human recipients and 80 AI agents. Each 50-period contract consists of two 25-period phases; six contracts yield 300 periods. A vote chooses no institution or a binding minimum y=1 for 25 or 50 periods. Institutional cost g=.02 per AI in utility and resource. The 20 humans choose conservation jointly, with individual utility cost 1 or 6 and physical stock cost 5 or 20. Collective free-riding is not modeled.

The AI representative selects x∈{1,1.2} and y∈{0,.5,1} for each phase to maximize average AI private benefit; demand is 80ηx+20y+80g and AI group-specific utility x+v_i y−g, human utility y. Tie-breaking prefers lower y then higher x. Conservation works only in the second half after investment and completion of the first half, with technology none, r+.04, r+.08, η×.9 or η×.8. The technology can operate without a contract if investment and provision requirements are met; it is not an automatic institutional benefit. Majority requirements are 41 AI votes or 51 equal votes. Human votes are cast jointly for strict improvement in their own net benefit; commitment and enforcement are imposed. The primary deterministic grid has 1,920 settings; a separate stochastic grid has 20 settings ×400 draws.

| Technology | Joint completion | AI completion | Full-term contract and completion |
|---|---:|---:|---:|
| None |0/384|72/384|0/384|
|r+.04|1/384|82/384|1/384|
|r+.08|6/384|118/384|0/384|
|η×.9|0/384|89/384|0/384|
|η×.8|10/384|131/384|0/384|

All 17 joint completions are absent in matched no-technology settings, but only one retains a 50-period contract at all six decisions. Under the original stochastic reference v_hi=.5, all 20 settings have zero joint completions.

## Mechanism and long-horizon checks

Post hoc at r=.42, η=1 and r+.04, common 400 draws of high-benefit membership per setting were used. Under current-contract-only human investment decisions:

| v_hi | Reference | Contract forbidden | Contract forced | Investment fixed | AI-only vote | 25-period commitment |
|---:|---:|---:|---:|---:|---:|---:|
|.30|92%|0%|100%|92%|1.25%|0%|
|.35|90.75%|0%|100%|92%|1.25%|0%|
|.40|38%|0%|100%|92%|.50%|0%|
|.45|1%|0%|100%|92%|0%|0%|
|.50|0%|0%|100%|92%|0%|0%|

This is a monotone decrease across the five reference points, disappearing with fixed investment. The future-provision control adds .99^50 V(R), discounted next-contract full human provision assuming x=1, y=1 and no institutional/conservation costs, to the human investment objective. It does not model uncertainty in future decisions. Across all five v values this produces the same 92% at 300 periods, but full contract retention ranges from 92% to 0%. For a representative v=.50 draw with 43 high-benefit agents, the one-contract horizon yields no investment and stock falls from 500 to 143.75; the future-provision control estimates a continuation-value increase of 22.69, induces investment, raises stock to 527.65, and ends with full provision in all six contracts without adopting any contract.

For quota Q and high-benefit agent count H drawn from Binomial(80,.5), every tested successful trajectory in the future-provision setting coincides with H≥Q−20 every contract.

| Q | Lower bound H | Completion, out of 400 | Probability of six passes under iid draws |
|---:|---:|---:|---:|
|46|26|400 (100%)|99.68%|
|49|29|391 (97.75%)|97.13%|
|51|31|368 (92%)|90.50%|
|53|33|305 (76.25%)|75.17%|
|56|36|147 (36.75%)|35.85%|

The binomial threshold predicts the observed outcome, not necessarily actual affirmative votes. With Q=51 and v=.50, 147 of the successful trials never approve a contract; with Q=56 all 147 successful trials never approve. The threshold is not a universal voting theorem. At Q=51, future-provision investment gives 92%, 84%, 68.75%, and 47.75% at 300, 600, 1,200 and 2,400 periods. The 2,400-period value is 191/400, Wilson 95% interval 42.90–52.64%. The first interruption for all 209 unsuccessful trajectories coincides with the first H≤30. Recovery is separate: among 206 interrupted before the final contract, subsequent full 50-period provision occurs at least once in 8,15,64,124,178 trajectories for the five v values respectively; follow-up varies by interruption time.

## Interpretation and limits

The model distinguishes actual provision and the institutional contract. Conservation efficacy, collective investment, voting, 50-period commitment and the high-benefit count distribution are assumptions. It does not establish endogenous enforcement, strategic breach, dignity, or durable rights. The source relates the model to Ostrom, Walker & Gardner (1992), Grossman & Hart (1986), and Klein, Crawford & Alchian (1978), without claiming a demonstration of hold-up. Claude assessed v0.9 as Minor Revision and Gemini as Accept for exploratory work; v0.9.1 has not been independently reviewed by a human specialist.
