# Minho Fresh — Practical Worksheet 2

This project analyses Minho Fresh's 2025 revenue using a Python notebook and a KNIME workflow.

## Run the Python notebook

From the repository folder, run:

```bash
conda env create -f environment.yml
conda activate ctds
jupyter nbconvert --to notebook --execute notebooks/f2_fixed.ipynb --output f2_fixed_run.ipynb
```

Open `notebooks/f2_fixed_run.ipynb` to see the results.

## Run the KNIME workflow

Import `workflows/P2_fixed.knwf` into KNIME Analytics Platform and select
**Reset all**, then **Execute all**. The workflow reads its embedded CSV files
and writes the ranking to `outputs/revenue_by_store.csv` in its data area.

## Control values

| Check | Expected result |
|---|---:|
| Sales rows after joining | 9,420 |
| Sales records in 2025 | 3,120 |
| Total revenue in 2025 | €1,328,819.85 |
| Braga Centro revenue | €289,215.49 |
| Store with the highest total revenue | Porto Boavista (€310,833.70) |
| Store with the highest revenue per square metre | Barcelos (€168.96/m²) |
| Last week in the dataset and its revenue | 29 December 2025 (€23,655.99) |
| Mean revenue of the 500-record sample (`random_state=28504`) | €441.6274 |