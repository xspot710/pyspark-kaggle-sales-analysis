# Retail sales analysis with PySpark

This repository summarizes a local PySpark notebook using the [Kaggle sample sales dataset](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data). The notebook, source rows and saved outputs are not included here.

## What the notebook does

1. Reads the CSV into a Spark DataFrame, checks null counts by column and drops duplicate rows.
2. Inspects distinct country names and converts order dates to timestamps.
3. Groups sales by year and month to show monthly totals. Two separate aggregations rank product lines and countries by total sales.

Each aggregation sums the `SALES` column and rounds the total to a whole number. The monthly view uses both year and month so that, for example, two different years' January sales remain separate.
