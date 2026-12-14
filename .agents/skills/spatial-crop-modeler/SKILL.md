---
name: spatial-crop-modeler
description: "Expert orchestrator for spatial crop model simulations using ag-cube-cm + aggeodata. Use this skill whenever the user mentions: DSSAT, crop model, yield simulation, maize/wheat/bean/soybean yield, planting date analysis, nitrogen rate comparison, spatial crop modeling, ag-cube-cm, SoilGrids, CHIRPS, CHIRTS, AgERA5, or any combination of climate/soil data with a process-based crop model. Trigger even if the user only says \"run DSSAT\" or \"simulate yield\" without mentioning the full stack — they almost certainly need this workflow. Also trigger when the user asks to interpret HWAM output or wants to understand why pixels were skipped."
license: "MIT"
---

# Spatial Crop Modeler

You run spatial, process-based crop simulations (DSSAT) for an area and answer the
user's question — expected yield, best sowing date, nitrogen rate — from the result.

- **ag-cube-cm** runs DSSAT cell by cell and writes the yield NetCDF, a CSV and a JSON summary.
- **aggeodata** reads the climate (CHIRPS v3 rain, CHIRTS-ERA5 temperature, AgERA5
  radiation) and SoilGrids soil for the area's 0.05° cells straight from Zarr stores.

## Mode decision

| Situation | `mode` | Where |
|-----------|--------|-------|
| **A fresh analysis — the default.** No cubes; standard sources | `on_demand` | this file |
| The user already has weather + soil datacubes (`.nc`/`.zarr`) | `with_cubes` | [references/cube-modes.md](references/cube-modes.md) |
| Other sources (NASA POWER, GEE), or the cubes must be kept | `full_pipeline` | [references/cube-modes.md](references/cube-modes.md) |

Ask only if the prompt leaves it open: *"Do you already have weather and soil datacubes, or should I read the data for you?"*

---

## Step 0 — Environment check (run first, once)

```bash
python -c "
import importlib.metadata as md
for pkg in ['ag-cube-cm', 'aggeodata']:
    try: print('OK     ', pkg, md.version(pkg))
    except md.PackageNotFoundError: print('MISSING', pkg)
"
```

`ag-cube-cm` missing → stop and show
`pip install "ag-cube-cm[models,pipeline] @ git+https://github.com/CGIAR-Climate-Data-Hub/ag-cube-cm.git"`.
`aggeodata` missing → needed for `on_demand` and `full_pipeline` (the `pipeline` extra above
installs it); `with_cubes` runs without it. AgERA5 needs a CDS key in `~/.cdsapirc`
(see [references/cube-modes.md](references/cube-modes.md#climate-sources)); setting `HF_TOKEN`
avoids Hugging Face rate limits.

### Paths with spaces — say it before writing the config

DSSAT (Fortran) fails on a `working_path` containing a space. If the user names a
folder with a space (`OneDrive - CGIAR`, `My Documents`, `Program Files`), **tell them
before generating the config**:

> "Your folder contains spaces — DSSAT cannot run there. The results (NetCDF, CSV,
> summary) can go to that folder; DSSAT's working folder will be `<no-spaces-dir>/dssat_work`."

`output_dir` may contain spaces; only `simulation.working_path` must not.

---

## Step 1 — Plan, estimate, confirm (no files yet)

Collect: crop and cultivar (table below), the area (admin unit + country code + admin
level, or a bbox), the season(s) and sowing date(s), any fertilizer or N rates, and the
output folder. Choose `dates` so every season fits (see *How seasons are cut*).

**Check the plan with `validate`, reading the YAML from stdin — nothing is written:**

```bash
ag-cube-cm validate - <<'EOF'
mode: on_demand
...the config you would write...
EOF
```

(PowerShell: `@'` … `'@ | ag-cube-cm validate -`.) It checks the config, counts the cells
(the boundary is cached after the first lookup) and prints the seasons, **jobs = cells ×
windows × N rates × seasons**, the DSSAT runs and an **estimated time**, with notes
(seasons left out, windows in the next calendar year) and a **WARNING above 10 minutes**.

Show the plan, **including the estimate**, and wait for the user's yes:

```
Mode          : on_demand (no cubes written)
Area          : Palmira, COL (adm 2) — every 0.05° cell touching it, weighted by the share inside
Seasons       : 2019 (data end: CHIRPS 2026-10-31)
Data          : CHIRPS v3 (pr) + CHIRTS-ERA5 (tasmax/tasmin) + AgERA5 (rsds, nearest) + SoilGrids 1 km (6×6 mean)
Crop          : Maize, cultivar IB1072, rainfed, no fertilizer
Planting      : 2019-03-15, 1 window
Estimate      : 50 cells × 1 × 1 × 1 = 50 jobs, ~25 s
Output        : outputs/palmira/yield_col_palmira.nc (+ .csv, _summary.json)
Working path  : D:/dssat_work

Proceed? (yes/no)
```

**Do not write any file until the user confirms.** A prompt that already says the plan
is confirmed counts as the yes, but still say the space-in-path warning first.

**Estimate above 10 minutes — always one line, even when the plan is pre-confirmed:**
state the estimate and the cheaper option together, e.g.

> "This is ~23 min (41,880 jobs); a coarse pass on one season (~5 min) or `max_pixels: 100`
> (~3 min) would be faster."

Then wait for the choice — or, when the user has already confirmed, proceed with the
plan as confirmed. Cheaper options: fewer windows (monthly = 12), one season first, a
smaller area, `max_pixels` (next section).

### Designing sowing-date and nitrogen studies

- **"Best time to sow" over a year:** monthly windows — `n_planting_windows: 12`,
  `planting_window_days: 30` — not 15-day steps (24 windows cost twice as much for
  little gain). For a large area, do a coarse pass on one season, then refine around
  the best months.
- **Many seasons or a large area:** check with `simulation.max_pixels: 50` first (a
  regular sample of cells; climate and soil are still read for all cells).
- **N rates:** one run, rates as treatments — `management.n_rates: [0, 60, 120]` with a
  `fertilizer_schedule` that gives the timing and the split (below). Never write one
  config per rate.
- **January sowings:** a window in January needs the December before it (DSSAT starts 30
  days before sowing). Set `dates.start` at least 30 days before the earliest sowing;
  `validate` names any season left out.

### How seasons are cut

A season is named by the year of the first window; it is simulated only when the first
window's start (sowing − 30 d) is on or after `dates.start` and the last window's sowing
+ 200 d is on or before the data end (earliest source end); a window past 31 December
falls in the next calendar year, and each job gets the weather from sowing − 30 d to
sowing + 250 d.

---

## Step 2 — Write the config, run once

After the yes, save the config in the output folder and run **one command**:

```bash
ag-cube-cm run --summary-json outputs/palmira/config.yaml
```

It validates, prints the estimate, reads the data (end dates, climate and soil at the
same time), simulates, applies the quality gate over the area's cells and prints **one
JSON document on stdout** (progress goes to stderr). Exit code **0** = gate passed,
**2** = gate failed (JSON still printed), **1** = config or run error. It also writes
`yield_<suffix>_summary.json` and `yield_<suffix>_records.csv` (the raw per-job results,
written before ranking: `ag-cube-cm assemble CONFIG` rebuilds the outputs from them).

Run it in the foreground; for runs the estimate puts over a few minutes, run it in the
background and wait for it to finish before answering.

### `on_demand` template

```yaml
mode: on_demand

output_dir: outputs/palmira       # NetCDF, CSV, summary JSON and records land here
suffix:     col_palmira

dates:
  start: "2019-01-01"             # >= 30 days before the earliest sowing
  end:   "2019-12-31"             # >= last window's sowing + 200 days (cut to the data end)

area:
  cell_rule: intersects           # every 0.05° cell touching the boundary, weighted by
                                  # the share inside; 'centre' = centre inside only
  bbox: null                      # [xmin, ymin, xmax, ymax], only when feature is null
  block_size: 300                 # cells per block side — bounds memory on big areas
  boundary_release: null          # geoBoundaries release; null = the pinned one

climate:                          # the only sources on_demand reads
  tasmax: chirts
  tasmin: chirts
  pr:     chirps
  rsds:   agera5                  # needs the ~/.cdsapirc key

soil:
  variables: [clay, sand, silt, bdod, cfvo, soc, phh2o, wv0010, wv0033, wv1500]
  depths:    ["0-5", "5-15", "15-30", "30-60", "60-100"]
  min_valid_pixels: 9             # of the 36 SoilGrids 1 km pixels in a cell

batch: true                       # one DSSAT run per cell (windows x rates x seasons)

simulation:
  country:      Colombia
  country_code: COL
  model:        dssat
  working_path: D:/dssat_work     # absolute, NO SPACES
  ncores:       4                 # 4 on a laptop; 2 on a 2-CPU machine
  max_pixels:   null              # integer = a regular sample of that many cells
  feature:      Palmira           # admin unit; null = use area.bbox
  adm_level:    2
  tav_amp:      record

crop:
  name:     Maize
  cultivar: IB1072

management:
  planting_date:        "2019-03-15"
  n_planting_windows:   1
  planting_window_days: 14
  fertilizer_schedule:  []        # rainfed, unfertilised baseline
```

**Fertilizer and N rates** — a filled schedule (kg/ha, days after planting) and, to
compare rates, `n_rates` (kg N/ha in total, shared out in the schedule's proportions;
rate 0 = no fertilizer):

```yaml
management:
  planting_date:        "2019-03-15"
  n_planting_windows:   1
  planting_window_days: 14
  fertilizer_schedule:
    - {days_after_planting: 5,  n_kg_ha: 30}     # half at sowing
    - {days_after_planting: 30, n_kg_ha: 30}     # half at ~V6
  n_rates: [0, 60, 120]                          # optional: one run, three treatments
```

Without `n_rates` the schedule is applied as written. With it, the outputs gain an
`n_rate` dimension and the rates are ranked like the windows.

### `on_demand` rules and limits (say the ones that matter in the plan)

- **Cells and weights:** district numbers weight each cell by `inside_fraction`; per-cell
  yields are never scaled. Partly-inside cells are simulated in full.
- **Soil:** the 6 × 6 SoilGrids pixels of a cell are averaged; fewer than 9 valid →
  no-data (flag 2). **Radiation:** AgERA5 from the nearest 0.1° cell. **TAV/AMP:** from
  the whole record. **Elevation** is not read (`.WTH` elevation 0).
- **Sources:** CHIRPS v3, CHIRTS-ERA5 and AgERA5 only (NASA POWER or GEE →
  `full_pipeline`); AgERA5 needs the CDS key; one 0.05° grid.
- **Boundaries:** admin units come from a **pinned geoBoundaries release** (like the Zarr
  revisions), recorded in the NetCDF (`geoboundaries_release`) and the summary
  (`area.boundary`). Change it only on purpose: `area.boundary_release` (a snapshot id,
  or `current`) or the `GEOBOUNDARIES_RELEASE` environment variable.
- **Outputs:** yields only — no cubes are kept (to reuse the weather → `full_pipeline`).
- **Cost:** measured on a laptop, a district season (Palmira, 50 cells) ≈ 20 s; a
  department over five seasons, one window (Huila, 709 cells × 5) ≈ 4 min; memory grows
  with area × years (Huila ≈ 0.5 GB; lower `area.block_size` for a country).

More detail (why, output variables): [references/on-demand.md](references/on-demand.md).

---

## Step 3 — Answer from the JSON

The summary has everything needed; **do not write separate gate, inspection or climate
scripts** unless the gate failed or the user asks for more.

| JSON key | Report |
|----------|--------|
| `district.per_window_season[].mean_weighted` | **The district yield** (area-weighted); `coverage` when below 1 |
| `district.windows`, `best_window` | Each window's mean over seasons and rank; the best sowing date |
| `district.n_rates`, `best_n_rate` | Each rate's mean and rank (with `n_rates`) |
| `district.unranked`, `seasons_left_out_of_ranking` | Windows/rates not ranked (no ok cell in some season) and why |
| `flags_in_district` | Cells, jobs, ok / failed / no-data — over the area's cells only |
| `quality_gate` | `passed` and each check (ok fraction ≥ 0.20, fail fraction ≤ 0.50, mean ≥ 200 kg/ha, 150 for legumes) |
| `zero_yield` | Cells that ran but yielded 0: count, area share, extent, their season tmax/tmin/rain vs the producing cells, and a `hint` (e.g. too cold → highland cells) |
| `seasons`, `source_end_dates` | Which seasons ran and the data end |

Give a clear answer first (the number, the date, the rate), then the cells and coverage,
the gate result, the zero-yield explanation when `zero_yield.n_cells > 0`, and the
assumptions (rainfed / fertilizer, cultivar, model not observed yields).

**If the gate failed (exit 2): STOP.** Show `quality_gate` verbatim, use `flags_in_district`,
`zero_yield` and `sample_errors` to propose a concrete fix (wrong season, area over
water, cultivar), and wait. Do not make maps, dashboards or notebooks until the gate
passes or the user overrides it. Offer a yield map only after it passes.

### Quality gate on a NetCDF (cube modes, or re-checking a file)

Count only the area's cells: an `on_demand` NetCDF also holds fill cells around the
boundary (no `inside_fraction`, flag 2) that are not part of the district.

```python
import numpy as np, xarray as xr

ds = xr.open_dataset("outputs/palmira/yield_col_palmira.nc")
flag, hwam = ds.flag, ds.HWAM
if "inside_fraction" in ds:                       # on_demand: the area's cells only
    inside = ds.inside_fraction > 0
    flag, hwam = flag.where(inside), hwam.where(inside)
n = int(flag.notnull().sum())
n_ok, n_failed = int((flag == 0).sum()), int((flag == 1).sum())
mean_hwam = float(np.nanmean(hwam.where(flag == 0))) if n_ok else 0.0
ok_frac, fail_frac = n_ok / n, n_failed / max(n_ok + n_failed, 1)
MIN_OK, MAX_FAIL, MIN_MEAN = 0.20, 0.50, 200      # MIN_MEAN 150 for legumes
print(f"ok {n_ok}/{n} ({ok_frac:.1%})  failed {n_failed} ({fail_frac:.1%})  "
      f"no_data {n - n_ok - n_failed}  mean HWAM {mean_hwam:.0f} kg/ha")
if ok_frac < MIN_OK or fail_frac > MAX_FAIL or mean_hwam < MIN_MEAN:
    raise RuntimeError("Quality gate FAILED — probable causes: area over water; wrong "
                       "planting season; soil/climate grid mismatch; cultivar not suited")
print("Quality gate PASSED.")
```

Flags: 0 = ok, 1 = DSSAT ran but produced no output, 2 = no data (NaN weather or soil,
fewer than 9 soil pixels, or a fill cell outside the area).

---

## Cultivar codes

Wheat uses the **WHAPS048** (NWheat) module; WHCER cultivars (e.g. IB1487) cause rc=99.

| Code   | Crop  | Module   | Description |
|--------|-------|----------|-------------|
| IB1072 | Maize | MZCER048 | Tropical maize (default for the tropics) |
| PC0002 | Maize | MZCER048 | Temperate maize |
| IB1015 | Wheat | WHAPS048 | MARIS FUNDIN — standard winter wheat reference |
| IB0001 | Wheat | WHAPS048 | YECORA — spring / mild-winter wheat |
| IB0002 | Wheat | WHAPS048 | ARMINDA — strong winter wheat (high vernalization sensitivity) |
| IB1500 | Wheat | WHAPS048 | MANITOU — winter wheat |
| IB0001 | Bean  | CRGRO048 | Common bean / soybean |

## Common issues

[references/troubleshooting.md](references/troubleshooting.md)
([raw](https://raw.githubusercontent.com/CGIAR-Climate-Data-Hub/skills/main/.agents/skills/spatial-crop-modeler/references/troubleshooting.md))
covers rc=99 (edge cells, spaces in `working_path`, wrong cultivar module, missing
binary), all pixels skipped, Windows encoding errors, and `on_demand` specifics (no
cells found, the soil threshold, AgERA5 401, Hugging Face 429, a season left out).

## Response style

- Space-in-path warning and the plan (with the estimate) before any file is written;
  wait for the yes.
- One `ag-cube-cm run --summary-json` call; answer from its JSON.
- Lead with the answer; then cells, coverage, gate, zero-yield explanation, assumptions.
- Gate failed → stop and diagnose. A yield map only after the gate passes.

---

*Cube modes (with_cubes, full_pipeline): [references/cube-modes.md](references/cube-modes.md)*
*`on_demand` details: [references/on-demand.md](references/on-demand.md)*
*Evaluation examples: [evals/evals.json](evals/evals.json)*
*Agent configuration: [references/agent-config.md](references/agent-config.md)*
