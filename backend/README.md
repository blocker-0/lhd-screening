# backend/

The Python screening pipeline. It estimates each dam's height, crest length
and dangerous-flow range and writes them to `data/full_lhd_website.parquet`.
Setup and full commands are in the [main README](../README.md).

## Main entry point
- `run_wsp_pipeline.py`: runs the whole pipeline in batches by watershed (HUC).
  "WSP" means water surface profile, the method used to measure the drop across a dam.

## Pipeline steps (called by `run_wsp_pipeline.py`)
| File | Purpose |
| --- | --- |
| `stage_nhd_dem.py` | Downloads river lines (NHDPlus) and elevation tiles (3DEP DEM) |
| `build_trimmed_dems.py` | Builds a small DEM around each dam |
| `compute_wsp_danger_range.py` | Computes the dangerous-flow range (`Qmin_env`, `Qmax_env`) |

## One-time preparation
| File | Purpose |
| --- | --- |
| `assign_huc8.py` | Adds watershed codes (HUC) to every dam |
| `assign_nhd_comid.py` | Adds each dam's river reach ID (`Reach_ID`) and river name |
| `build_nwm_fdc.py` | Builds National Water Model flow-duration curves for the website |
| `build_synthetic_rating_curves.py` | Builds depth-vs-flow (rating) curves for the website |
| `split_data_to_files.py` | Splits those two files into one file per reach for the website |
| `fetch_lhd_review_metadata.py` | Adds NID review fields to the dam table |

## Checking and debugging
| File | Purpose |
| --- | --- |
| `test_nhd_wsp.py` | Runs one dam from start to finish, for debugging |
| `diagnose_wsp_failures.py` | Summarizes failed dams into a CSV |
| `reset_wsp_cache.py` | Relabels or deletes cached failures so they are retried |
| `analyze_wsp_predictions.py` | Compares estimated heights with NID heights |
| `audit_non_lhd_outputs.py` | Finds results for dams reviewed as not low-head dams |
| `diagnose_failures.py` | Failure diagnostics for the older ARC layout |
| `estimate_dam_height_lite.py` | Standalone height estimator, used for validation |
| `validate_dam_height_lite.py` | Compares the standalone estimator and ARC with NID heights |

## Packages
| Folder | Purpose |
| --- | --- |
| `screening/` | Profile sampling and upstream/downstream point selection (`wsp.py`) |
| `lhd_processor/` | Hydraulics (`hydraulics.py`), data downloads, and the dam-table reader/writer (`dam_table.py`) |
| `arc_archive/` | The old ARC pipeline, archived and not used |

Always read and write the dam table with `read_dam_table` and `write_dam_table`
from `lhd_processor/dam_table.py`.
