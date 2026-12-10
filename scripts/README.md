# scripts/

Helper scripts that are not part of the main pipeline (`backend/run_wsp_pipeline.py`).
Run them from the repository root, for example:

```powershell
uv run --frozen python scripts/maintenance/convert_dam_table_to_parquet.py
```

## paper/
Statistics and figures for the paper.

| Script | Purpose |
| --- | --- |
| `paper_stats_summary.py` | Summary statistics for the paper; writes `output/paper_stats_per_dam.csv` |
| `joint_error_propagation.py` | How width and height errors combine in the estimate |
| `regenerate_fig2_72cohort.py` | Redraws figure 2 (width methods) from `output/paper_stats_per_dam.csv` |
| `regenerate_fig3_72cohort.py` | Redraws figure 3 (height methods) from `output/paper_stats_per_dam.csv` |

## comparisons/
Comparisons of estimation methods. The `paper/` scripts import from here.

| Script | Purpose |
| --- | --- |
| `compare_height_methods.py` | Compares downstream tailwater sampling strategies for dam height |
| `compare_width_methods.py` | Compares two crest-width sampling strategies against known widths |
| `compare_weir_methods.py` | Compares two weir-length methods against published weir lengths |
| `_pool_weir_method.py` | Pool-mask weir-length method used by `compare_weir_methods.py` |
| `validate_water_width.py` | Tests DEM water-surface width as a stand-in for weir length |
| `plot_wsp_all.py` | Plots the water-surface profile of every processed dam |

`compare_height_methods.py`, `compare_width_methods.py`, `compare_weir_methods.py`
and `plot_wsp_all.py` still contain hard-coded paths to the original author's
computer (`/Users/kennyquintana/...`), so they need those paths changed before
they run here.

## enrichment/
Scripts that add information to the dam table, `data/full_lhd_website.parquet`.

| Script | Purpose |
| --- | --- |
| `enrich_nid_height.py` | Adds dam dimensions from the National Inventory of Dams (NID) |
| `enrich_gnis_name.py` | Adds river names (`GNIS_Name`) from NHDPlus |
| `osm_rename_dams.py` | Renames generic dam entries from OpenStreetMap names; logs go to `output/osm_rename/` |
| `logs/fatality_merge_log.csv` | Record of the fatality fields changed when fatality data was merged in |

## maintenance/
One-time fixes and migrations, kept for reference.

| Script | Purpose |
| --- | --- |
| `convert_dam_table_to_parquet.py` | Converts the old CSV dam table to Parquet |
| `merge_flat_into_huc.py` | Moves an old flat staging folder into the watershed (HUC) layout |
| `repair_zipped_dem_tiles.py` | Unzips DEM tiles that older staging runs left zipped |
