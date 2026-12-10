# Credit Risk Portfolio Optimisation: Executive Dashboard & Policy Simulator

**A 5,000-account retail credit book is losing $2.4M a year because nothing stops a poor-risk applicant from being approved. Two underwriting rules (credit score ≥ 580, no more than 3 late payments) turn that into a $1.3M profit, a $3.7M swing, and this dashboard lets a credit committee test the trade-off before touching a live book.**

[**▶ Live demo**](https://rohit-968.github.io/Credit_Risk_Portfolio_Analysis/) · [Findings](#what-the-analysis-found) · [How it works](#how-it-works) · [Run it locally](#run-it-locally)

![Policy simulator with the recommended policy applied](docs/simulator.jpg)

---

## The business problem

The lender had no minimum underwriting thresholds: any applicant could be approved regardless of credit score, delinquency history or debt load. **76.6% of the book sat in high-risk tiers**, 2.9% of accounts were fraudulent, and the portfolio ran at a **net loss of $2,414,000**.

The question: **which rules, at which thresholds, make this portfolio profitable, and what does each one cost in approval volume?**

## What the analysis found

| | Baseline (no policy) | Recommended policy |
|---|---|---|
| Minimum credit score | none | **580** |
| Maximum late payments | none | **3** |
| Approval rate | 100% | 25.0% (1,248 accounts) |
| High-risk share of approved book | 76.6% | **6.3%** |
| Fraud incidence | 2.9% | 0.2% |
| **Net portfolio margin** | **−$2,414,000** | **+$1,326,000** |

- **Late-payment history is the dominant risk driver.** Accounts with 4+ late payments are high-risk in ~97% of cases, against ~53% for 0–3.
- **The credit-score signal is a cliff, not a slope.** The "Poor" band (<580) is 99.5% high-risk; every band above 580 sits at a similar ~53–57%. A single floor at 580 captures almost all of the value.
- **Demographics barely matter.** Risk rates are flat across age and employment status, so policy should target payment behaviour, not who the customer is.
- **A debt-to-income cap adds nothing here.** Searching every combination of the three sliders, the best margin comes from the two rules above; adding a 45% DTI cap removes 66 good accounts and lowers margin to $1.26M.

> Figures come from the dashboard's own simulation engine on its seeded dataset. Profit and loss per account are stated assumptions ($1,200 profit per good account, $800 loss per default, $6,000 per fraud), editable at the top of `app.js`.

![Overview dashboard](docs/overview.jpg)

## How it works

1. **Segment the book** by credit-score band, late payments, debt-to-income, age and employment status to see where risk concentrates.
2. **Policy simulator.** Three sliders (score floor, max late payments, max DTI) recalculate approval rate, risk, fraud and net margin instantly, and a recommendation panel explains whether the configuration beats the baseline.
3. **Risk cohort matrix.** A 35-cell heat map of score band × late payments; clicking a cell loads that cohort's thresholds into the simulator.
4. **Portfolio explorer.** All 5,000 accounts with search, filters, sorting and CSV export, so anyone can check the numbers against the rows.

## Why this matters for risk and portfolio roles

This is the core loop of a credit-risk or portfolio analyst: find where losses concentrate, price each policy lever, and give a non-technical committee a recommendation they can interrogate themselves. Every view leads with the number that matters, then the method.

## Run it locally

Download the repo and open `index.html` in a browser. Nothing to install.

| File | What it is |
|---|---|
| `index.html` | Dashboard layout and styles |
| `app.js` | Simulation engine, charts, recommendation text |
| `data_generator.js` | Seeded (Mulberry32) generator for the 5,000-account synthetic book |
| `credit_risk_dataset.csv` | The same dataset as a CSV |

**Stack:** HTML, CSS and vanilla JavaScript, with Chart.js for charts. Data is synthetic and reproducible from a fixed seed; no real customer data is used.
