# Key-Person Capacity Check

A capacity dashboard for the experts many teams depend on: a year of weekly load ratios, overtime against slipped work, single-point critical tasks, leave cover and new requests waiting for a decision.

<p align="center">
  <a href="https://athar-karim.github.io/key-person-capacity/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/Decision%20Frameworks-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: Decision Frameworks">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/key-person-capacity/"><img src="https://athar-karim.github.io/img/key-person-capacity.png" alt="Key-Person Capacity Check live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/key-person-capacity/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Every organisation has a few specialists that many teams lean on, and their overload rarely shows until something slips or someone goes on leave. This check tracks each key person's weekly load, separates structural overtime from seasonal peaks, finds critical work only one person can do, and shows what should move first before a new request is accepted. Flags point to where to investigate; they are not a judgement of individual performance.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Overview** | Load ratio by key person, items needing a decision, weekly load ratio, the next 30 days, how the gap is paid and single-point critical work. |
| **Load by Person** | Weekly load ratio by person, with overtime and slipped hours. |
| **Who Takes the Hours** | Weighted hours a week by dependent team, by department, type of work and criticality. |
| **Continuity** | Critical tasks by cover (covered, partly covered, single point), leave in the next 90 days and what it leaves uncovered, and the critical task register. |
| **Requests** | Requests waiting for a decision, by month received, with the load now, if accepted, and if accepted with changes. |
| **By Month** | Load ratio, overtime and slipped hours month by month. |
| **What to Move First** | The tasks to reassign or back up first. |
| **Guided Questions** | Who is overloaded and for how long, what stops if someone is away, whether new requests can be taken on, where a hire or backup helps most and whether overtime is structural. |

**Screens in the Demo:** Overview · Load by Person · Who Takes the Hours · Continuity · Requests · By Month · What to Move First · Definitions and Method

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Load Ratio by Key Person** | Workload against capacity for each key person, weekly and month by month. |
| **Overtime Hours** | Overtime worked by each key person, by week and by month. |
| **Slipped Hours** | Hours of work that slipped, by person and by month. |
| **Weighted Hours a Week** | Hours a week weighted by criticality, grouped by dependent team, department and type of work. |
| **Critical Tasks by Cover** | Critical tasks classed as covered, partly covered or single point, with leave in the next 90 days and what it leaves uncovered. |

## How It Works

```text
key-person-capacity/
├── index.html         # the demo: synthetic data, calculation logic, charts and interface
├── kit/
│   ├── kit.css        # shared dashboard styles
│   └── kit.js         # shared dashboard helpers (local, no packages)
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **No packages or build tools.** Data, logic and charts live in `index.html`, with shared styles and helpers in the local `kit/` folder. Keep the folder structure together.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/key-person-capacity.git
cd key-person-capacity
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html` and the page only needs the local `kit/` folder beside it, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks. The capacity check is my own framework, first written in 2024 as a capacity note and workload tracker.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
