# data/

Data files used by the pipeline and the website.

| File | Purpose |
| --- | --- |
| `full_lhd_website.parquet` | **The master dam table** (18,804 dams). Read by the website; written by the pipeline. Read and write it only with `backend/lhd_processor/dam_table.py`. |
| `cb_2025_us_state_20m*.json` | US state outlines for the website map (Census 2025, 1:20 million) |
| `full_lhd_website.csv` | Old CSV version of the dam table, kept until it is removed. Don't use it; never read it as latin-1. |
| `full_lhd_website.archivedkenney.csv` | Heights from June 2026 (older code); see `docs/plans/findings/F-003-kenny-csv-vs-conda-archive.md` |
| `full_lhd_website.csv.pre_*.bak` | Backups of the old CSV taken before two data merges |
| `archive/` | Older copies of the dam table |

Each pipeline run uses its own copy of the table (`--dams-table`); don't copy
a run's table back here without reviewing it first.
