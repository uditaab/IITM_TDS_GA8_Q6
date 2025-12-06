# RAWGraphs Circle Packing — Portfolio Allocation Sample Data

This folder contains sample hierarchical investment portfolio data suitable for creating a **Circle Packing** visualization in RAWGraphs.

**Author / Contact:** 24ds3000072@ds.study.iitm.ac.in

## Files included
- `raw_portfolio.csv` — CSV with fields: `sector`, `asset`, `investment`
- `INSTRUCTIONS.txt` — Step-by-step instructions for producing the Circle Packing chart in RAWGraphs

## Notes
- The CSV contains 18 rows representing sectors and individual assets with realistic investment values.
- To generate the required circle packing chart, open https://rawgraphs.io/ and paste/import the `raw_portfolio.csv` contents, choose *Circle Packing*, map `hierarchy` (sector > asset) and `size` to `investment`, customize colors/labels, and export PNG (300–512px).
