# LHD Screening — Claude Code instructions

This is Paige's fork of the LHD (low-head dam) screening project, being
reworked to make it her own. The original project is the `upstream` remote.

## Working with Paige (read first)
- Paige is new to programming: explain each step in plain language, say what
  you are about to do and why, and define technical terms the first time.
- **Never touch the data.** Do not edit, move, delete or write into
  `C:\Users\blocker0\fork-lhd-screening` (Paige's data and run folder), nor the
  data files in `data\`. Reading is fine.
- **Never launch a pipeline run** (`run_wsp_pipeline.py`, staging, rebuilds).
  Give the commands instead, with
  full real paths and what each part does; Paige runs them after review.
- **Paige does all `git commit` / `git push`**, only after she has checked the
  change. Give the commands; don't run them.
- Keep the code professional: follow the `project-standards` skill
  (`.claude/skills/project-standards/`).
- Don't add sections or content to documents unless asked.
- Be specific: name exact files and paths (e.g. `data\full_lhd_website.parquet`),
  never "the table" or "the file".
- Comments explain **why**, not what: only enough to understand the reasoning.
  Don't comment what the code plainly does.
- Documentation lives in `docs/plans/` (see `docs/plans/README.md`):
  `findings/` (F-###), `future-work/` (FW-###, the backlog), active plans directly
  in `docs/plans/`, finished ones in `completed-plans/`. Move files with `git mv`
  and update the folder `README.md` indexes and links.

## Environment (uv)
- Python **3.10** (`.python-version`), packages locked in **`uv.lock`** (committed).
- Install: `uv sync --frozen` · Run: `uv run --frozen python ...`
- In PowerShell set `$env:PYTHONUTF8 = "1"` first (the pipeline prints `→`).
- `environment.yml` (conda) is the older setup and is missing packages; use uv.

## Git
- Repository: `origin` = Paige's fork; `upstream` = the original project.
- Work on branches (currently `rework/make-it-mine`), not `main`: on GitHub
  Pages setups `main` publishes the website.

## Dam table (Parquet)
- Master table: `data/full_lhd_website.parquet` (18,804 dams × 93 columns,
  41 non-ASCII characters). Never read the old `data/full_lhd_website.csv` as latin-1.
- Always read/write through `backend/lhd_processor/dam_table.py`
  (`read_dam_table`, `write_dam_table`).
- Pipeline flag `--dams-table`; each run uses its own copy of the table, never
  the one in `data\`.
- Website (`frontend/mapping-logic.js`) reads the Parquet with hyparquet 1.32.0.
- Details: `docs/plans/completed-plans/parquet-switch-README.md`.

## Where things are
| What | Where |
| --- | --- |
| Paige's data and runs (read only) | `C:\Users\blocker0\fork-lhd-screening` |
| Index of plans, findings and future work | `docs/plans/README.md` |
| Findings (F-001 to F-004) and future work (FW-001, FW-002) | `docs/plans/findings/`, `docs/plans/future-work/` |

Paths in `docs/plans/` that start with `C:\Users\clmill00\` or `D:\` belong to
the original author's computers and don't exist here.

## Known problems inherited from upstream (not yet fixed in code)
1. NLDI outages accepted as final → seed-only flowlines.
2. TNM HTTP 500s → `no_dem` or coarser DEM; `dam_failures.json` makes them permanent.
3. DEMs in EPSG:4269 (degrees): `screening/wsp.py` treats degrees as metres (F-002).
4. 835 dams without `Reach_ID`; aggregate/danger-range failures only print `WARN`.

Normal statuses (not bugs): `negative_delta_wse`, `insufficient_dem_coverage`,
`no_comid`, `no_flowline`.

## Height method (for reference)
P = (ΔWSE + y_T) − H. ΔWSE from the DEM at the upstream/downstream points
(`backend/screening/wsp.py`), y_T from the rating curve at median NWM flow,
H from the weir equation with crest length L = `owp_tw_bf` (Lynker).
