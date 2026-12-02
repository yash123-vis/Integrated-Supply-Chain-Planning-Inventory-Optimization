<div align="center">

<img src="assets/supply-chain-planning-banner.png" alt="End-to-End Supply Chain Planning and Inventory Optimization" width="100%">

# Integrated Supply Chain Planning & Inventory Optimization

### Demand Planning · Supply Planning · Inventory Optimization

**A data-driven planning system to forecast demand, align supply, and maintain the right inventory at the right place and time.**

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Forecasting-Time%20Series-2563EB" alt="Forecasting">
  <img src="https://img.shields.io/badge/Planning-Supply%20%26%20Demand-7C3AED" alt="Planning">
  <img src="https://img.shields.io/badge/Optimization-Inventory-059669" alt="Inventory">
  <img src="https://img.shields.io/badge/Analytics-Python%20%7C%20Pandas-0F766E" alt="Analytics">
</p>

[Overview](#-overview) · [Planning Process](#-how-the-planning-process-works) · [Features](#-project-modules) · [Architecture](#-system-architecture) · [Getting Started](#-getting-started) · [Evaluation](#-evaluation) · [Roadmap](#-roadmap)

</div>

---

## 📦 Overview

The **Integrated Supply Chain Planning & Inventory Optimization** project demonstrates how a business can connect three important planning activities:

1. **Demand Planning:** Estimate what customers are likely to buy, how much they will buy, and when.
2. **Supply Planning:** Determine how the forecasted demand can be fulfilled using available production, procurement, supplier, and distribution capacity.
3. **Inventory Optimization:** Decide how much stock to hold, when to replenish it, and how to balance service levels against inventory costs.

The project uses a reproducible synthetic retail / consumer-products dataset. It is designed as an accessible end-to-end planning exercise that can later be extended with real, authorised sales and supply data.

### The business problem

A company may have many products, stores, warehouses, suppliers, and changing customer requirements. A demand forecast alone is not enough. The business must also check whether supply can meet that demand and whether inventory is positioned correctly.

This project connects those decisions in one analytical workflow.

> **Planning principle:** A forecast is an input to a plan, not the plan itself. A useful planning process translates expected demand into feasible supply and inventory decisions.

## 🧭 How the planning process works

<img src="assets/planning-cycle.svg" alt="Integrated planning cycle: demand planning, supply planning, inventory planning, execution review" width="100%">

### 1. Demand Planning — What are we likely to sell?

The demand-planning module analyses historical sales and demand drivers to estimate future demand at product, store, and time-period level.

Potential demand signals include:

- Historical sales and order quantities
- Day-of-week and seasonal patterns
- Promotions and price changes
- Product and location characteristics
- Trend and demand variability

**Example:** A store sold an average of 120 units of a product per week. Based on historical trends and a planned promotion, the forecast model estimates demand of 145 units for the next week.

The system compares forecasting methods such as:

- Seasonal naive forecast
- Moving average
- Gradient Boosting

Forecast performance can be evaluated using WMAPE, MAE, RMSE, and forecast bias.

### 2. Supply Planning — How can we fulfil the demand?

Once the demand forecast is available, the supply-planning module checks how demand can be fulfilled.

It considers planning inputs such as:

- Available inventory
- Supplier lead times
- Production or procurement capacity
- Inbound supply
- Distribution and location requirements
- Supply constraints and shortages

**Example:** The forecast indicates that 1,000 units are required next week, but only 750 units are available or expected to arrive. The planning process identifies a 250-unit gap and highlights the need for an alternative supply decision.

This project can model a simplified supply plan using rules and constraints. It does not claim to reproduce a full enterprise planning solver.

### 3. Inventory Optimization — How much stock should we keep?

The inventory module translates demand and lead-time information into practical inventory policies.

It includes:

- Economic Order Quantity (EOQ)
- Safety stock
- Reorder point (ROP)
- Order-up-to level
- Inventory holding and ordering cost
- Stockout exposure
- Fair-share allocation across locations
- Risk-pooling analysis

**Example:** If average demand is 20 units per day, supplier lead time is 5 days, and safety stock is 30 units:

\[
ROP = (20 \times 5) + 30 = 130 \text{ units}
\]

When inventory position reaches the reorder point, the system can recommend replenishment.

## 🧩 Project modules

| Module | Main question | Example output |
|---|---|---|
| Data preparation | Is the planning data usable? | Clean product-store-day demand |
| Demand planning | What will customers need? | Daily / weekly SKU forecast |
| Forecast evaluation | Which forecast is more reliable? | WMAPE, MAE, RMSE, bias |
| Supply planning | Can available supply meet demand? | Supply-demand gap |
| Inventory optimization | How much stock is required? | EOQ, safety stock, ROP |
| Allocation | How should constrained stock be distributed? | Fair-share allocation |
| Planning review | Where should planners focus? | Shortage and excess-stock exceptions |

## 🔄 From data to planning decisions

<img src="assets/data-to-decision.svg" alt="Planning data pipeline from historical data to forecast, supply and inventory decisions" width="100%">

## 🏗️ System architecture

The following flow represents the intended project architecture. It is a conceptual view of the analytical pipeline, not a claim that the project is integrated with an enterprise planning platform.

```mermaid
flowchart TD
    A["Historical Sales / Demand Data"] --> B["Data Preparation"]
    A2["Product, Store & Calendar Data"] --> B
    A3["Price & Promotion Data"] --> B
    B --> C["Feature Engineering"]
    C --> D["Demand Forecasting"]
    D --> E["Forecast Evaluation"]
    E --> F["Selected Demand Forecast"]
    F --> G["Supply Planning"]
    G --> H["Demand-Supply Balance"]
    H --> I["Inventory Optimization"]
    I --> J["EOQ / Safety Stock / Reorder Point"]
    J --> K["Allocation & Replenishment Recommendations"]
    K --> L["Planning Reports / Dashboard"]
```

### Planning decision loop

```mermaid
flowchart LR
    A["Review actuals"] --> B["Update demand forecast"]
    B --> C["Check supply constraints"]
    C --> D["Review inventory position"]
    D --> E{"Shortage or excess?"}
    E -->|Shortage| F["Expedite / reallocate / replenish"]
    E -->|Excess| G["Reduce or defer planned supply"]
    F --> H["Publish revised plan"]
    G --> H
    H --> A
```

## 🏢 Enterprise planning context: inspired by real planning workflows

The project is also useful for understanding the type of connected planning process used in enterprise platforms such as **o9 Solutions**.

In an enterprise planning environment, demand, supply, inventory, and scenario decisions are connected rather than managed as unrelated spreadsheets. o9 publicly describes capabilities across demand planning, AI/ML forecasting, supply planning, scenario planning, and multi-echelon inventory optimization. See the official [o9 Demand Planning](https://o9solutions.com/solutions/demand-planning), [o9 Supply Chain Planning](https://o9solutions.com/solutions/supply-chain-planning), and [o9 solutions overview](https://o9solutions.com/solutions). 

### Conceptual mapping to an enterprise planning workflow

| Enterprise planning concept | What this project demonstrates |
|---|---|
| Demand planning | Baseline and ML-based demand forecasts |
| Forecast accuracy and bias | WMAPE, MAE, RMSE and bias tracking |
| Supply planning | Basic demand-supply balancing and constraint checks |
| Inventory planning | Safety stock, EOQ, reorder point and inventory cost |
| Allocation | Fair-share distribution of constrained inbound stock |
| Scenario planning | Compare demand, lead-time, and supply scenarios |
| Exception-based review | Highlight shortage, excess-stock, and forecast-risk cases |

**Important:** This is an independent Python learning project. It is not an o9 integration, o9 clone, or reproduction of proprietary o9 algorithms, data models, or workflows. The enterprise examples are included to explain how the planning concepts relate to real-world supply-chain work. No confidential employer or client information should be used.

## 💡 Example business scenario

Imagine a consumer-products company selling several SKUs across three stores.

| Planning input | Example |
|---|---:|
| Forecast demand for next week | 1,000 units |
| Current usable inventory | 500 units |
| Confirmed inbound supply | 250 units |
| Expected available supply | 750 units |
| Forecast supply gap | 250 units |

The planning system identifies a potential shortage of 250 units. It can then evaluate possible responses:

- Reallocate available inventory from another location.
- Increase or expedite procurement.
- Check whether production capacity can be increased.
- Prioritise products or customer demand based on business rules.

The objective is to make the trade-off visible to the planner, not to automatically make a business commitment.

## 📊 Forecasting approach

The starter project creates synthetic demand with realistic components such as trend, weekly and annual seasonality, promotions, holidays, and random variation.

The forecasting workflow compares simple baselines with a machine-learning model.

| Model | Purpose |
|---|---|
| Seasonal naive | Baseline using demand from a comparable prior period |
| Moving average | Smooth short-term fluctuations |
| Gradient Boosting | Learn nonlinear relationships from engineered features |

### Forecast evaluation

| Metric | What it tells us |
|---|---|
| WMAPE | Weighted forecast error relative to actual demand |
| MAE | Average absolute forecast error |
| RMSE | Penalises larger forecast errors more heavily |
| Bias | Shows systematic over- or under-forecasting |

The source repository reports a time-based 56-day holdout evaluation and compares these models. Re-run the pipeline in your environment before quoting results in your own portfolio.

## 📦 Inventory optimization concepts

### Economic Order Quantity (EOQ)

EOQ estimates an order quantity that balances ordering cost and inventory holding cost.

\[
EOQ = \sqrt{\frac{2DS}{H}}
\]

Where:

- \(D\): annual demand
- \(S\): ordering cost per order
- \(H\): annual holding cost per unit

### Safety stock

Safety stock is a buffer against demand and lead-time uncertainty. The starter project uses a service-level-based calculation that accounts for demand and lead-time variability.

### Reorder point

The reorder point estimates when replenishment should be triggered:

\[
ROP = \text{Expected demand during lead time} + \text{Safety stock}
\]

### Risk pooling

Combining inventory across locations can reduce the total buffer required when demand variations are not perfectly correlated. The project includes a simple centralised-versus-distributed safety-stock comparison.

## 🧰 Technology stack

| Technology | Usage |
|---|---|
| Python | End-to-end project implementation |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical calculations |
| Scikit-learn | Gradient Boosting forecasting |
| Matplotlib | Visualisation and reporting |
| Jupyter Notebook | Exploratory analysis and explanation |

## 📁 Repository structure

The upstream starter repository has a modular structure similar to this:

```text
integrated-supply-chain-planning/
│
├── main.py
├── 01_analysis.ipynb
├── requirements.txt
│
├── src/
│   ├── generate_data.py
│   ├── features.py
│   ├── forecast.py
│   ├── evaluate.py
│   └── allocation.py
│
├── reports/
│   ├── forecast_metrics/
│   ├── inventory_plans/
│   └── figures/
│
├── assets/
│   ├── supply-chain-planning-banner.png
│   ├── planning-cycle.svg
│   └── data-to-decision.svg
│
└── README.md
```

Check the actual repository contents before changing file names or folder paths.

## ⚙️ Getting started

### Prerequisites

- Python 3.10 or later
- Git
- Jupyter Notebook (optional)

### 1. Clone the original starter repository

The current codebase used as the starting point is:

```bash
git clone https://github.com/jozeph2k/Supply-chain-forecasting.git
cd Supply-chain-forecasting
```

If you create your own renamed GitHub repository, use your own repository URL instead.

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the pipeline

```bash
python main.py
```

Or open `01_analysis.ipynb` in Jupyter Notebook and run the cells.

The starter repository uses generated data, so the initial pipeline can be reproduced without access to company sales systems.

## 🧪 Suggested improvements for your own version

To make the project more substantial than simply reproducing the starter repository, build these extensions in stages.

### Level 1 — Planning analytics

- Add product and location-level forecast visualisations.
- Compare forecast accuracy by SKU and store.
- Add ABC classification by annual consumption value.
- Add XYZ classification by demand variability.
- Create a planning exception report.

### Level 2 — Supply planning

- Add supplier lead-time tables.
- Model basic production or procurement capacity.
- Calculate demand-supply gaps by week.
- Add a simple constrained allocation rule.
- Compare planned supply with forecast demand.

### Level 3 — Inventory and scenario planning

- Simulate a supplier delay.
- Simulate a demand spike due to a promotion.
- Compare centralised and decentralised inventory.
- Measure stockout exposure, holding cost, and service level.
- Compare inventory policies under multiple scenarios.

### Suggested research question

> How can demand forecast accuracy and supply constraints be combined to improve inventory decisions across multiple products and locations?

Possible experiments:

| Experiment | Comparison | Evaluation |
|---|---|---|
| Forecasting | Seasonal naive vs moving average vs Gradient Boosting | WMAPE, MAE, RMSE, bias |
| Demand volatility | Stable vs volatile demand scenarios | Safety stock and stockout exposure |
| Lead-time uncertainty | Fixed vs variable supplier lead time | Reorder point and service level |
| Allocation | Equal allocation vs demand-based fair share | Fill rate and unmet demand |
| Risk pooling | Centralised vs distributed inventory | Total safety stock and inventory cost |

## 🗺️ Roadmap

Update these checkboxes as you implement and test each feature.

- [x] Generate reproducible synthetic demand data
- [x] Create time-based demand features
- [x] Compare baseline and Gradient Boosting forecasts
- [x] Calculate forecast accuracy and bias
- [x] Calculate EOQ, safety stock, and reorder point
- [x] Model fair-share allocation and risk pooling
- [ ] Add an interactive planning dashboard
- [ ] Add explicit production and supplier capacity constraints
- [ ] Add multi-period supply planning
- [ ] Add ABC-XYZ segmentation
- [ ] Add demand and lead-time scenario simulation
- [ ] Add service-level and stockout analysis
- [ ] Add SQL-based planning data model

The checked items describe functionality documented in the upstream starter repository; verify them against the code you publish.

## ⚠️ Assumptions and limitations

- The starter dataset is synthetic, not actual company or customer data.
- Forecast performance on synthetic data does not guarantee performance on real demand.
- The supply-planning layer is a simplified planning model, not a full enterprise optimisation engine.
- EOQ assumptions may not hold when there are minimum order quantities, quantity discounts, shelf-life constraints, or complex capacity limits.
- Safety-stock recommendations depend on the assumptions used for demand and lead-time variability.
- Human review is required before using recommendations in operational decisions.

## 📚 Acknowledgements

This project builds on the open-source work by **Jozeph Kierkegaard**:

[jozeph2k/Supply-chain-forecasting](https://github.com/jozeph2k/Supply-chain-forecasting)

The original repository provides the synthetic demand data, forecasting pipeline, inventory calculations, risk-pooling analysis, and allocation logic used as the starting point.

If you fork or adapt the code, retain the original author's attribution and applicable licence. Clearly document your own modifications, experiments, and additions. Do not present inherited code as entirely original work.

## 📄 License

Review the upstream repository's `LICENSE` file and preserve its terms and copyright notices when redistributing modified code. Add a separate licence only when compatible with the upstream licence.

---

<div align="center">

### Forecast demand. Balance supply. Optimise inventory.

**Integrated Supply Chain Planning & Inventory Optimization**

</div>
