# CAP-001 · Can the site accept ten more racks?

Each batch adds 10 × 100 kW, or 1 MW of IT load. In this exercise the first two batches fit, but the second leaves no firm IT headroom.

| Added racks | IT MW | Site MW at PUE 1.30 | Firm IT margin MW | Decision |
|---|---|---|---|---|
| 0 | 8 | 10.4 | 2 | Baseline |
| 10 | 9 | 11.7 | 1 | Fits |
| 20 | 10 | 13.0 | 0 | At limit |
| 30 | 11 | 14.3 | −1 | Rejected |

The model assigns 80% of 12.5 MW to firm IT capacity in its N+1 example. Heat removal supports 11 MW of IT and site power supports 14 / 1.30 ≈ 10.77 MW. The smallest limit is 10 MW. The third batch also exceeds site power by 0.3 MW.

**Cross-check** — At the baseline, 10.4 MW × 8,760 hours gives 91,104 MWh per year. At 10% annual IT growth, 8 × 1.10³ reaches 10.65 MW in year three. The annual energy estimate holds load constant and the growth projection is a separate scenario.

The reserve fraction is illustrative. Actual planning needs topology, maintenance states, local circuit limits and cooling distribution. PUE alone cannot establish rack availability.

[DOE design reference](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design.pdf)

[Run the exercise](https://xavierneal.dev/capacity/) · [Model](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/src/capacity.mjs) · [Test cases](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/test/workspace.test.mjs)

Run `node --test test/workspace.test.mjs` from the website repository to reproduce the automated checks.
