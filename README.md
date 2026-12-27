# Demo Bank: 12-month AI transformation roadmap

A board-level plan for bringing AI into home and business lending at a mid-size Indian public sector bank.

**The answer:** approve six months (Rs 2.9 crore, capped at Rs 3.7 crore), not the full programme. In the base case the
full programme is still Rs 8.3 crore short after three years. The pilot exists to measure the one number that decides
the case: how many officer minutes a file really saves.

Demo Bank is fictional. Its size is borrowed from Bank of Maharashtra's published figures for 31 March 2026. Nothing
else here describes that bank, and no bank's internal material is used.

## What is here

| File | What it is |
| --- | --- |
| [roadmap.pdf](roadmap.pdf) | The plan, 12 pages: where to start, 12 months with four gates, first 30 days, RBI compliance, cost and benefit, risks, people, stop rules |
| [cost-model.xlsx](cost-model.xlsx) | Low, base and high cases with live formulas. Change the inputs on the Assumptions sheet |
| [risk-register.csv](risk-register.csv) | Nine risks with the reason, response and owner |
| [charts/](charts/) | Gantt chart, risk matrix, running total and sensitivity |

![Gantt chart: 11 workstreams and four gates, April 2027 to March 2028](charts/gantt.png)

## Three-year result, Rs crore

| | Low | Base | High |
| --- | --- | --- | --- |
| Cost | 22.3 | 18.3 | 17.0 |
| Benefit | 0.6 | 10.0 | 34.0 |
| Net | -21.7 | -8.3 | +17.0 |

![Running total of benefit minus cost by quarter](charts/running-total.png)

## Stop rule at six months

| Minutes saved per home loan file, timed | Decision |
| --- | --- |
| 105 or more | Continue |
| 25 to 104 | Shrink |
| Below 25 | Stop |

The base case assumes 56 minutes.

## What is not proven

- No officer has been timed. The minutes saved are largely one banker's estimate.
- Engineer, hosting, link and validation costs are assumptions, not vendor quotes.
- The prototype behind the plan was tested on made-up files only.
- The Sensitivity sheet holds results from separate runs. It does not update when you change an input.

Prototype: [origination-precheck](https://github.com/anuragthakur73/origination-precheck).
