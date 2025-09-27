# Retail Market Basket Analysis

**Objective:** Find patterns in customer purchases (e.g., what products are bought together) and recommend product bundles.

## What's included
- `notebooks/Market_Basket_Analysis.ipynb` — full analysis notebook (preprocessing, Apriori, FP-Growth, visualizations, recommendations).
- `requirements.txt` — packages needed to run the notebook.
- `.gitignore`
- `data/README.txt` — instructions to download the dataset (not included due to Kaggle license).

## Dataset
Please download the **Online Retail** dataset from Kaggle and place the CSV file into `data/OnlineRetail.csv`:
https://www.kaggle.com/datasets/henrysherman/online-retail-dataset

## How to use
1. Clone / unzip the repo.
2. Put `OnlineRetail.csv` into the `data/` folder.
3. Create a virtual env and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter and open `notebooks/Market_Basket_Analysis.ipynb`.
5. Run cells in order. The notebook will generate frequent itemsets, association rules, visualizations, and a `top_rules.csv` file in the project root.

## Notes
- The notebook is sized to run on a typical laptop. If your machine has low RAM, reduce dataset size by filtering to a single country or sample of invoices.
- You can tweak `min_support`, `min_confidence`, and other parameters in the notebook to get different results.


## Dashboard Preview
![Dashboard](images/dashboard.png)
