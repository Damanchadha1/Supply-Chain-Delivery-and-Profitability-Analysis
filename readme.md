# Supply Chain Delivery & Profitability Analysis (DataCo, 2015–2018)

An end-to-end exploratory data analysis and late-delivery risk modeling project built on **172,765 active orders** from the DataCo Global Supply Chain dataset. The project examines delivery delays, order profitability, and a checkout-time classification pipeline.

---

## Key Findings

- **Late deliveries are associated with expedited shipping modes:** **54.71%** of active orders (**94,523 / 172,765**) ship later than scheduled (`Delay > 0`; 90th-percentile delay: **3.00 days**). First Class has a **100.0%** late rate and Second Class **79.8%**, compared with Standard Class (**39.8%**) and Same Day (**0.0%**). These are observational results and do not establish that shipping promises cause delays.
- **Most delays are small:** **30.97%** of orders arrive 1 day late and **15.95%** arrive 2 days late; severe delays (+3 to +4 days) represent **7.80%** combined.
- **Loss-making orders are a significant margin concern:** Profitable orders (**80.7%**) generate **$7.5M gross profit**, while **18.7% (32,295 orders)** lose money—erasing **~$3.7M** and leaving **~$3.8M net profit** (`$22.03` mean order profit). Delayed orders average **$21.75** profit versus **$22.37** for on-time/early orders (~$0.62 gap).
- **Other operational dimensions vary narrowly:** Region (**55.1%–58.7%**), department (**54.0%–56.9%**), order status (**53.0%–55.3%**), payment type (**53.8%–55.0%**), month (**53.7%–55.4%**), and weekday (**54.0%–55.5%**) all cluster near the **54.7%** average.
- **Preliminary predictive modeling (`Late_delivery_risk`; not tuned):** The original, pre-fix Random Forest + SMOTE run achieved **74% accuracy**, **0.79 precision**, **0.75 recall**, and **0.77 F1** on the positive class (`n_test = 34,553`), compared with a **57.3%** majority-class baseline. These are preliminary results from the original pipeline—not results from the leakage-free pipeline. Hyperparameter tuning has not been performed.

---

## Repository Structure

```text
├── data/
│   └── DataCoSupplyChainDataset.csv        # Raw dataset (not committed; place here locally)
├── supply_chain_analysis_portfolio.ipynb   # Strengthened notebook (leakage-free pipeline & baselines)
├── supply_chain_analysis.ipynb             # Original exploratory & modeling notebook
├── Supply_Chain_Analysis_Portfolio_Report.pdf  # 4-page portfolio summary report
├── Supply_Chain_Analysis_Report.pdf        # Original report
└── readme.md
```

---

## Dataset & Attribution

This project uses the structured `DataCoSupplyChainDataset.csv` file from the DataCo supply-chain dataset.

**Original dataset citation:**

> Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS* (Version 5). Mendeley Data. [https://doi.org/10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5)

The Mendeley Data record lists the dataset under **CC BY 4.0**. The [Kaggle copy used for this project](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) lists **CC0: Public Domain**. Because those license labels differ, this repository does not include or redistribute the raw dataset. Refer to the source records and their terms before redistributing the data.

---

## Modeling & Methodological Upgrades

`supply_chain_analysis_portfolio.ipynb` preserves the original exploratory structure and includes changes to address modeling limitations identified during review:

1. **Leakage-free preprocessing:** Performs a stratified 80/20 `train_test_split` before fitting `TrainOnlyFrequencyEncoder` and `SMOTE` inside an `imblearn.pipeline.Pipeline`.
2. **Proxy feature removal:** Drops `Days for shipment (scheduled)`, which maps 1-to-1 with `Shipping Mode`.
3. **Baselines & evaluation:** Includes a `DummyClassifier` (majority class) and a simple `Shipping Mode` rule (`First Class` or `Second Class` → late), plus `confusion_matrix`, `classification_report`, ROC-AUC, PR-AUC, and feature importances.
4. **Subgroup sample counts:** Prints `total_orders` alongside `delay_pct` in the regional drill-down (`top_drivers_for_region`) to make subgroup sizes transparent.

The leakage-free pipeline has **not yet been rerun** with the raw dataset. Its post-fix scores and comparisons are therefore pending. The reported original-run metrics above are not tuned results; hyperparameter tuning is future work.

---

## How to Reproduce

1. **Obtain the dataset:** Download `DataCoSupplyChainDataset.csv` from the linked source and place it at `data/DataCoSupplyChainDataset.csv`.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the portfolio notebook:**
   ```bash
   jupyter notebook supply_chain_analysis_portfolio.ipynb
   ```

Execute all cells top-to-bottom to regenerate the cleaned dataset metrics (**180,519 → 172,765** active orders after removing **7,754** canceled orders), charts, subgroup order counts, and leakage-free model evaluation.

---

## Limitations & Pending Work

- **Observational scope:** Historical associations do not establish causality. **7,754** canceled orders are excluded from delay and profit calculations.
- **Pending local run:** The raw `DataCoSupplyChainDataset.csv` is not bundled with this repository. Post-fix pipeline scores, exact 2×2 confusion-matrix counts, the `Shipping Mode` rule benchmark, and Central Africa subgroup sample sizes require running `supply_chain_analysis_portfolio.ipynb` locally with the raw CSV.
- **Model not tuned:** Hyperparameter tuning has not been performed. First rerun and evaluate the leakage-free pipeline; model tuning and further comparison are future work. The original-run metrics are preliminary and should not be interpreted as optimized performance.

---

## Prioritized Recommendations

1. **Review First and Second Class delivery promises:** Investigate the high observed late rates for these modes and validate potential SLA changes against operational data.
2. **Audit the 18.7% loss-making orders:** Review pricing, discounting, and shipping subsidies across the **32,295** unprofitable orders erasing **~$3.7M**.
3. **Verify Central Africa order counts first:** Check subgroup sample sizes behind `PAYMENT_REVIEW` (**80.0%**) and `PENDING` (**69.1%**) before investing in payment automation.
4. **Benchmark ML against a simple rule:** Consider deploying a checkout risk model only if the leakage-free pipeline outperforms a `Shipping Mode` rule on F1 and PR-AUC.