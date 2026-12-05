# Predictive Maintenance Assessment

## Run

1. Create a Python 3.10+ environment.
2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Open `work.ipynb` in VS Code/Jupyter and select **Run All**.

The notebook discovers the raw CSV and JSON files under `data/raw`.

## Outputs

- `data/processed/`: wide 15-minute and preprocessed tables
- `outputs/tables/`: inventories, decision log, assumptions, and residual scores
- `outputs/figures/`: EDFA, outage, temperature, and residual plots

All processing is CPU-only and uses no external services.

## AI assistance

GitHub Copilot was used to structure the notebook, implement data checks and plotting, and verify the code. All assessment decisions, assumptions and interpretations should be reviewed and explained by the submitter.
