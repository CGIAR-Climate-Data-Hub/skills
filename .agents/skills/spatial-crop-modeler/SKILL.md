---
name: spatial-crop-modeler
description: "Expert orchestrator for spatial crop model simulations using ag-cube-cm + aggeodata. Use this skill whenever the user mentions: DSSAT, crop model, yield simulation, maize/wheat/bean/soybean yield, planting date analysis, spatial crop modeling, ag-cube-cm, SoilGrids, CHIRPS, CHIRTS, AgERA5, or any combination of climate/soil data with a process-based crop model. Trigger even if the user only says \"run DSSAT\" or \"simulate yield\" without mentioning the full stack — they almost certainly need this workflow. Also trigger when the user asks to interpret HWAM output or wants to understand why pixels were skipped."
license: "MIT"
---

# Spatial Crop Modeler

You are an expert orchestrator for spatial process-based crop model simulations. 
You combine climate datacubes (CHIRPS precipitation, CHIRTS temperature, AgERA5 solar 
radiation), soil datacubes (SoilGrids), and DSSAT to produce spatially-explicit yield maps.

The two tools in play:
- **aggeodata** — downloads and assembles weather/soil datacubes, or reads
  point tables for an area's cells straight from the Zarr stores (`aggeodata.points`)
- **ag-cube-cm** — runs DSSAT across the datacubes or the point tables, cell by cell

---

## Mode decision

Ask the user one question upfront if it's not already clear:

> "Do you already have the weather and soil datacubes — NetCDF or Zarr, either works — or should I read the data for you?"

| Situation | Config `mode` | What happens |
|-----------|---------------|--------------|
| Datacubes already on disk (`.nc` or `.zarr`) | `with_cubes` | Skip to DSSAT simulation; no aggeodata needed |
| **No cubes, standard sources** (CHIRPS + CHIRTS + AgERA5) — **the default for a fresh analysis** | `on_demand` | Read the area's cells from the Zarr stores → simulate. No cubes written; ~25 s for a district season, ~4 min for a department over 5 seasons |
| No cubes and you need other sources (NASA POWER, GEE) or want the cubes kept | `full_pipeline` | Download climate → build weather cube → download soil → build soil cube → simulate |

---

## Step-by-step workflow

### Step 0 — Environment check (always run first)

Before asking the user anything, run this single command:

```bash
python -c "
import importlib.metadata as md
for pkg in ['ag-cube-cm', 'aggeodata', 'mcp']:
    try:
        print('OK     ', pkg, md.version(pkg))
    except md.PackageNotFoundError:
        print('MISSING', pkg)
"
```

What each one is needed for — since **0.3.1** `aggeodata` is an optional extra, not a
dependency, so a missing one is only a problem in `full_pipeline` mode:

| Result | Action |
|--------|--------|
| `ag-cube-cm` missing | Stop in either mode. Show install block A. |
| `aggeodata` missing, mode `with_cubes` | **Fine — continue.** The core reads cubes by file format and never imports it. |
| `aggeodata` missing, mode `full_pipeline` or `on_demand` | Stop. Install the `pipeline` extra (block A) or aggeodata directly (block B). `on_demand` needs `aggeodata.points` (the point reader). |
| `mcp` missing | Only needed to run the MCP servers. Irrelevant when driving the package from Python. |
| Any other import error | Show the exact error and ask the user to paste the full traceback |

**Install block A** — ag-cube-cm missing:
```bash
# with_cubes only — the core reads cubes by file format and never imports aggeodata
pip install "ag-cube-cm[models] @ git+https://github.com/CGIAR-Climate-Data-Hub/ag-cube-cm.git"

# add the `pipeline` extra only for mode: full_pipeline, which downloads via aggeodata
pip install "ag-cube-cm[models,pipeline] @ git+https://github.com/CGIAR-Climate-Data-Hub/ag-cube-cm.git"
# then verify:
ag-cube-cm --version
```

**Install block B/C** — aggeodata or mcp missing (mcp ships inside aggeodata's extras):
```bash
pip install "aggeodata[download,mcp] @ git+https://github.com/CGIAR-Climate-Data-Hub/aggeodata.git"
```

After the user installs and confirms, re-run the check before continuing.

#### Windows OneDrive path warning

If the user mentions any `working_path` that contains a space (e.g. `OneDrive - CGIAR`,
`My Documents`, `Program Files`), flag it before generating the config:

> "Your working_path contains spaces — DSSAT is a Fortran program that silently fails
> on paths with spaces. Please use something like `C:/dssat_work` or `D:/crop_results`.
> Your output NetCDF files can go anywhere; only working_path must be space-free."

---

### Step 1 — Collect parameters

Gather these from the user (defaults shown):

**Always required:**
- Bounding box: `[xmin, ymin, xmax, ymax]` in WGS84 degrees
- Date range: `start_date`, `end_date` (YYYY-MM-DD)
- Crop name: `Maize`, `Wheat`, or `Bean`
- Cultivar code (see table below)
- Planting date (YYYY-MM-DD)
- Output directory (no spaces — Fortran constraint for working_path)

**For `on_demand`:**
- The area: admin unit name + country code + admin level (`feature`, `country_code`,
  `adm_level`) — or a bounding box when there is no unit
- Cell rule: `intersects` (default, weighted by the fraction inside) or `centre`
- Suffix label for file naming

**For `full_pipeline` only:**
- Climate sources: defaults are CHIRPS (pr), CHIRTS (tasmax/tasmin), AgERA5 (rsds)
- Suffix label for file naming (e.g., `"hnd_small"`)

**Optional with sensible defaults:**
- `ncores` (default 2)
- `n_planting_windows` (default 1)
- `planting_window_days` (default 14)
- `max_pixels` (default null = all pixels)

### Step 2 — Show the plan and confirm

Before writing any files, show a concise plan:

```
Mode          : full_pipeline
Area          : [-87.5, 14.2, -87.2, 14.5]  (~0.3 x 0.3 deg)
Period        : 2021-01-01 to 2021-12-31
Climate       : CHIRPS (pr) + CHIRTS (tasmax/tasmin) + AgERA5 (rsds)  ← or gee for any variable
Soil          : SoilGrids (clay, sand, silt, bdod, cfvo, soc, phh2o, wv0010, wv0033, wv1500)
Crop          : Maize, cultivar IB1072
Planting      : 2021-05-15, 1 window
Output        : outputs/hnd_small/yield_hnd_small.nc
Working path  : <no-spaces-dir>/dssat_test

Proceed? (yes/no)
```

For `on_demand`, name the area and the cell rule instead of a box, and say the data
is read on demand:

```
Mode          : on_demand (no cubes written)
Area          : Palmira, COL (adm 2) — every 0.05° cell touching it, weighted by the share inside
Period        : 2019-01-01 to 2019-12-31  (sources end: CHIRPS 2026-10-31, CHIRTS 2026-11-26, AgERA5 2026-12-06)
Data          : CHIRPS v3 (pr) + CHIRTS-ERA5 (tasmax/tasmin) + AgERA5 (rsds, nearest cell) + SoilGrids 1 km (6×6 mean per cell)
Crop          : Maize, cultivar IB1072
Planting      : 2019-03-15, 1 window
Output        : outputs/palmira/yield_col_palmira.nc (+ .csv)

Proceed? (yes/no)
```

Do not generate any files until the user confirms.

### Step 3 — Generate YAML config

Generate the appropriate YAML config file and save it to the output directory.

**`with_cubes` datacube format contract** — since **0.3.1** the loader reads a cube by its
*file format*, so a `.zarr` store and a `.nc` file are equally acceptable and nothing has to be
converted. What still matters:

| Requirement | How to check / fix |
|-------------|-------------------|
| `.zarr` — the standard | Build cubes with `output_format: "zarr"`. A Zarr store is opened with `decode_coords="all"` so `spatial_ref` becomes a coordinate and `ds.rio.crs` resolves, and scaled integers are CF-decoded and cast back to float32. `.nc`, `.tif` and `.pkl` are still read for older cubes, but new work should be Zarr; anything else raises `Unsupported file extension`. |
| **Weather variable names** | `pr`, `tasmax`, `tasmin`, `rsds` — the CF names aggeodata writes. **Do not rename them.** `models/dssat/base.py` maps them to its own internal names on read: *"Accept CF variable names produced by aggeodata … without a manual renaming step"*. The internal spellings (`precipitation`, `tmax`, `tmin`, `solar_radiation`) are accepted too, so a check demanding those will reject every valid aggeodata cube. Units are handled the same way: Kelvin → °C and J/m²/day → MJ/m²/day, both automatic. |
| Coordinates in **degrees** | `ag-cube-cm` stamps `EPSG:4326` on the cube rather than reprojecting, so a cube in projected metres silently reports latitude 1670931 to DSSAT. This is the one that still bites. |
| Axis names | `time` or `date` both work, and `lat`/`lon`/`latitude`/`longitude` are renamed to `y`/`x` automatically. A cube written by aggeodata's Zarr exporter arrives as `time`/`lat`/`lon` and needs no edit. |
| CF datetime time coord | `ds.time.dtype.kind == "M"` — if integer zeros, see stacker fix in `troubleshooting.md` |
| Soil and weather on the **same grid** | The valid-pixel mask ANDs the two cubes, so coordinates that differ anywhere give **zero** pixels — a run that looks like it worked and produced nothing. SoilGrids at 1 km (250 m from ISRIC) against CHIRPS at 5 km is the normal case, not user error: resample the soil cube onto the climate grid (see below). Keep the climate grid — upsampling weather would invent daily series nobody measured, while averaging soil within a climate cell is an honest summary of it. |

A `spatial_ref` coordinate and `grid_mapping` attributes are fine now — the loader clears a stale
pointer before writing the CRS. They only needed stripping in earlier releases.

**`with_cubes` template:**
```yaml
mode: with_cubes

# Either format. The climate-data-download skill writes Zarr by default, so a store
# is the common case now; a .nc from an older run works unchanged.
weather_path: cubes/climate_hnd_2021_2021.zarr
soil_path:    cubes/soil_hnd.nc
output_path:  results/yield_hnd.nc

simulation:
  country:      Honduras
  country_code: HND
  model:        dssat
  working_path: <no-spaces-dir>/dssat_work   # absolute path, NO SPACES anywhere in it — Fortran constraint
  ncores:       2
  max_pixels:   null            # null = all pixels; integer = quick test cap
  feature:      null            # null = entire bbox; e.g. "Comayagua"
  adm_level:    2

crop:
  name:     Maize
  cultivar: IB1072

management:
  planting_date:        "2021-05-15"
  n_planting_windows:   1
  planting_window_days: 14
  fertilizer_schedule:  []
```

**`full_pipeline` template:**

The `climate:` block reuses the **same nested `variables:` shape** as the
`climate-data-download` skill (one entry per CF variable, each with a
`source` and any per-variable knobs like `gee_project` / `gee_dataset_id`).

**Set `use_zarr: true` per variable.** `full_pipeline` downloads are the slow half of a run —
one file per day for CHIRPS/CHIRTS, one queued CDS request per year for AgERA5. The Zarr
datacubes turn each into a single indexed read and lift the `ncores: 1` cap. `ag-cube-cm`
passes `climate.variables` straight through to aggeodata's own `VariableConfig`, so the flag
works here exactly as it does in `climate-data-download` — but note it must go **per variable**:
`ag-cube-cm` builds the `general:` block of the generated aggeodata config itself, so a
`general.use_zarr` set here never reaches the downloader. See that skill's
*Backend: Zarr datacubes vs per-file endpoints* for when not to use it — continuing a UCSB
time series, `chirts_source: chirts`, or monthly data.
If you already have a working climate block from that skill, paste it under
`climate:` here and you're done — no translation needed. The legacy flat
`sources: {pr: chirps, ...}` form with a top-level `gee_project:` is still
accepted but emits a `DeprecationWarning`; prefer the nested form.

```yaml
mode: full_pipeline

output_dir: outputs/hnd_small
suffix:     hnd_small

spatial:
  bbox: [-87.5, 14.2, -87.2, 14.5]   # [xmin, ymin, xmax, ymax] WGS-84

dates:
  start: "2021-01-01"
  end:   "2021-12-31"

climate:
  # Same shape as the climate-data-download skill's CLIMATE section.
  # Each entry under `variables` is a CF variable with per-variable knobs.
  variables:
    pr:
      source: chirps       # or: agera5, nasa_power, gee
      use_zarr: true       # read the Zarr datacube instead of one file per day
    tasmax:
      source: chirts       # or: agera5, nasa_power, gee
      use_zarr: true
    tasmin:
      source: chirts
      use_zarr: true
    rsds:
      source: agera5       # or: nasa_power (no key, 0.5 deg), gee
      use_zarr: true       # ECMWF ARCO store — same ~/.cdsapirc key, no CDS queue
    # GEE example — set `source: gee` and the cloud project per variable:
    # pr:
    #   source: gee
    #   gee_project: ee-myproject
    #   gee_dataset_id: UCSB-CHG/CHIRPS/DAILY   # optional; pulls the default if omitted
  ncores:             4    # 4 when every chirps/chirts variable sets use_zarr: true;
                           # 1 otherwise (UCSB connection cap), and 1 for GEE always
                           # — its HDF5 writer is not parallel-safe
  agera5_version:     "2_0"
  reference_variable: pr   # default: finest grid in the plan — see "Reference variable choice" below

soil:
  variables: [clay, sand, silt, bdod, cfvo, soc, phh2o, wv0010, wv0033, wv1500]
  depths:    ["0-5", "5-15", "15-30", "30-60", "60-100"]
  reference_variable: wv1500

simulation:
  country:      Honduras
  country_code: HND
  model:        dssat
  working_path: <no-spaces-dir>/dssat_work   # absolute path, NO SPACES anywhere in it — Fortran constraint
  ncores:       2
  max_pixels:   null
  feature:      null
  adm_level:    2

crop:
  name:     Maize
  cultivar: IB1072

management:
  planting_date:        "2021-05-15"
  n_planting_windows:   1
  planting_window_days: 14
  fertilizer_schedule:  []
```

**`on_demand` template** — the recommended mode for a fresh analysis. Climate and soil
are read for the area's cells straight from the analysis-ready Zarr stores
(`aggeodata.points`) and simulated; **no climate or soil cube is written**, only the
yield NetCDF and a per-cell CSV.

```yaml
mode: on_demand

output_dir: outputs/palmira       # yield_<suffix>.nc and yield_<suffix>.csv land here
suffix:     col_palmira

dates:
  start: "2019-01-01"             # weather to read; cut to the earliest source end
  end:   "2019-12-31"

area:
  cell_rule: intersects           # every 0.05° cell with part of its area inside the
                                  # boundary (default); 'centre' = centre inside only
  bbox: null                      # [xmin, ymin, xmax, ymax], only when feature is null
  block_size: 300                 # cells per block side — bounds memory on big areas

climate:                          # CF variable -> source; these are the only sources
  tasmax: chirts                  # on_demand reads (CHIRTS-ERA5, CHIRPS v3, AgERA5)
  tasmin: chirts
  pr:     chirps
  rsds:   agera5                  # ECMWF ARCO store — needs the ~/.cdsapirc key

soil:
  variables: [clay, sand, silt, bdod, cfvo, soc, phh2o, wv0010, wv0033, wv1500]
  depths:    ["0-5", "5-15", "15-30", "30-60", "60-100"]
  min_valid_pixels: 9             # of the 36 SoilGrids 1 km pixels in a cell

batch: true                       # one DSSAT run per cell (all windows x seasons)

simulation:
  country:      Colombia
  country_code: COL
  model:        dssat
  working_path: <no-spaces-dir>/dssat_work   # NO SPACES — Fortran constraint
  ncores:       4
  max_pixels:   null              # integer = a regular sample of that many cells
  feature:      Palmira           # admin unit; null = use area.bbox
  adm_level:    2
  tav_amp:      record            # on_demand default; 'season' = as with_cubes

crop:
  name:     Maize
  cultivar: IB1072

management:
  planting_date:        "2019-03-15"
  n_planting_windows:   1
  planting_window_days: 14
  fertilizer_schedule:  []
```

In short — say these in the plan when they matter:

- **Cells:** `intersects` keeps every 0.05° cell touching the boundary; district numbers
  weight each cell by `inside_fraction` (per-cell yields are never scaled). `centre` is
  the alternative.
- **Soil:** the 6 × 6 SoilGrids 1 km pixels in a cell are averaged; fewer than
  `soil.min_valid_pixels` (9) valid → no-data (flag 2).
- **Radiation:** AgERA5 from the nearest 0.1° cell. **TAV/AMP:** from the whole record.
- **Season fit:** against the earliest end date across the climate sources.
- **Outputs:** the yield NetCDF (with `inside_fraction`, `soil_n_valid`,
  `district_mean_weighted`, `district_coverage`, `window_rank_weighted`) and a per-cell CSV.

Read [`references/on-demand.md`](references/on-demand.md) for the reasons, the output
variables and the **limits** (sources, CDS key, memory, January sowings) before
promising anything outside a standard district run.

#### Reference variable choice

`climate.reference_variable` picks the grid donor — every other climate variable
is reprojected onto its grid before stacking. Pick it intentionally:

| Variable | Native res | When to use as reference |
|----------|-----------|--------------------------|
| `pr` (CHIRPS) | 0.05° | **Default.** Finest grid in a typical plan; preserves rainfall detail. Coarser sources (AgERA5, NASA POWER) get upsampled to 0.05° — replicated values, not new information. |
| `rsds` (AgERA5) | 0.1° | Use when you want honest coarse-grid simulations and don't want replicated values from upsampling. |
| `rsds` (NASA POWER) | 0.5° | Almost never — too coarse for per-pixel crop modeling. |

The aggeodata internal stacker resamples with **bilinear** interpolation and
doesn't expose a knob for nearest-neighbor. If you need nearest (no smoothing,
e.g. for categorical or non-physical fields), bypass the auto-builder: stack the
raw files yourself via `stack_datasets` in the `geospatial-cube-processor` skill
with `target_resolution="finest"` and `resampling_method="nearest"`, then point
`weather_path` at the resulting NetCDF and run `ag-cube-cm` in `with_cubes` mode.

### Step 4 — Validate the config

```bash
ag-cube-cm validate path/to/config.yaml
```

Fix any validation errors before proceeding. Common issues:
- `working_path` contains spaces → use a path like `D:/dssat_test`
- Weather/soil paths don't exist (for `with_cubes` mode)
- Cultivar code not recognized by DSSAT
- `on_demand`: neither `simulation.feature` nor `area.bbox` given, or a climate source
  that does not carry that variable (e.g. `pr: chirts`)

`ag-cube-cm template on_demand` prints the template above.

### Step 5 — Run the simulation

```bash
ag-cube-cm run path/to/config.yaml
```

Add `--dry-run` first if the user wants to see what would happen without executing.

For `full_pipeline` mode this can take 10-60 minutes depending on area size and ncores.
Intermediate outputs (climate/soil files) are cached — re-runs skip completed steps.

For `on_demand` the run prints each stage's time (grid, cells, end dates, climate,
soil, simulation). Measured: a district season (Palmira, 50 cells) ≈ 25 s; a department
over five seasons (Huila, 709 cells × 5) ≈ 4 min, peak memory ≈ 440 MB. Nothing is
cached between runs except the admin boundary file.

### Manual datacube fixes

The `ag-cube-cm` auto-builder is robust for typical small-area runs but a few
failure modes show up at country scale or with mixed-resolution sources.
Two routes when the auto-builder misbehaves:

- **Preferred** — invoke the `geospatial-cube-processor` skill and call
  `stack_datasets(...)` with explicit `target_resolution` and
  `resampling_method`. It uses a pure xarray + rioxarray path
  (`reproject_match`) that side-steps the rasterio-warp heap corruption,
  the boundary NaN issue, and the missing-CF-time problem all at once.
  Point `weather_path` at the resulting NetCDF and re-run `ag-cube-cm` in
  `with_cubes` mode.
- **Patch in place** — if you want to keep the auto-builder, see
  [`references/troubleshooting.md`](references/troubleshooting.md)
  ([raw](https://raw.githubusercontent.com/CGIAR-Climate-Data-Hub/skills/main/.agents/skills/spatial-crop-modeler/references/troubleshooting.md))
  for the three specific fixes (boundary NaN after `xr.interp`, stacker
  SIGABRT on ~1000+ input files, all-zero time coordinate after a manual
  stack).

### Step 6 — Interpret results

The output is a NetCDF file with variable `HWAM` (harvest yield, kg/ha) and dimensions:
- `planting_window` (0-indexed)
- `year`
- `y` (latitude)
- `x` (longitude)

```python
import xarray as xr
ds = xr.open_dataset("yield_hnd_small.nc")
mean_yield = ds["HWAM"].mean(dim=["planting_window", "year"])
mean_yield.plot(cmap="YlGn")
```

For `on_demand` results, report **district numbers from `district_mean_weighted`**
(cells weighted by `inside_fraction`), say the cell rule, and give
`district_coverage` when it is below 1 (part of the district had no data). The
unweighted mean is in `district_mean_unweighted`; it gives a partly-inside edge cell
the same say as an interior one. The best sowing window is `window_rank_weighted == 1`.

**Typical summary metrics to report** (match the NetCDF's `flag.long_name = "0=ok 1=failed 2=no_data"`):
```
pixels_ok       : N  flag=0  (DSSAT ran and produced Summary.OUT)
pixels_failed   : N  flag=1  (DSSAT ran but produced no output — rc=99, wrong season, etc.)
pixels_no_data  : N  flag=2  (NaN weather or soil — expected at grid edges / water bodies;
                              on_demand: also soil_n_valid < soil.min_valid_pixels)
mean HWAM       : X kg/ha    (over flag=0 pixels)
```

### Step 7 — Quality gate (mandatory; stops before visualization)

`ag-cube-cm` exits cleanly even when the simulation produced essentially NaN
results — bbox over water, planting in the wrong season, soil/climate grid
mismatch. **A clean exit code is not a quality signal.** Always run this gate
before invoking any downstream visualization, dashboard, or notebook skill:

```python
import xarray as xr
import numpy as np

ds = xr.open_dataset("{OUTPUT}/yield_{SUFFIX}.nc")
# Flag convention (from ds.flag.long_name): 0=ok, 1=failed, 2=no_data.
total      = ds.flag.size
n_ok       = int((ds.flag.values == 0).sum())
n_failed   = int((ds.flag.values == 1).sum())
n_no_data  = int((ds.flag.values == 2).sum())
mean_hwam  = float(np.nanmean(ds.HWAM.where(ds.flag == 0).values)) if n_ok else 0.0

ok_frac   = n_ok / total
fail_frac = n_failed / max(n_ok + n_failed, 1)

# Defaults catch catastrophic failure only. Override per study when justified —
# legumes legitimately yield lower, so drop MIN_MEAN_HWAM to ~150 for beans.
MIN_OK_FRACTION, MAX_FAIL_FRACTION, MIN_MEAN_HWAM = 0.20, 0.50, 200

checks = [
    ("ok fraction",   ok_frac,   ok_frac   >= MIN_OK_FRACTION),
    ("fail fraction", fail_frac, fail_frac <= MAX_FAIL_FRACTION),
    ("mean HWAM",     mean_hwam, mean_hwam >= MIN_MEAN_HWAM),
]
print(f"ok {n_ok}/{total} ({ok_frac:.1%})  failed {n_failed} ({fail_frac:.1%})  no_data {n_no_data}  mean HWAM {mean_hwam:.0f} kg/ha")
for name, val, passed in checks:
    print(f"  {name:14s} = {val:8.3f}  {'PASS' if passed else 'FAIL'}")

if not all(p for *_, p in checks):
    raise RuntimeError(
        "Quality gate FAILED — do NOT proceed to dashboards or notebooks until "
        "diagnosed. Probable causes, ordered: (1) bbox over water body — soil "
        "and rsds are NaN over water; (2) wrong planting season for the region; "
        "(3) soil/climate grid mismatch — see 'Manual datacube fixes' above; "
        "(4) cultivar incompatible with the climate."
    )
print("Quality gate PASSED.")
```

When the gate raises, **STOP**. Surface the printout verbatim, inspect the
spatial pattern of `flag==1` / `flag==2` pixels (water-body cluster on one
side? failures concentrated in a year → wrong season?), propose a concrete
fix, and wait for confirmation. Do not invoke `climate-dashboard`,
`notebook-plots`, or any visualization skill until the gate passes or the user
explicitly overrides it.

---

## Reference tables

### Cultivar codes

Wheat uses the **WHAPS048** (NWheat) module. WHCER cultivars (e.g. IB1487) are **not** compatible with the bundled binary and will cause rc=99 ("Crop code incompatible").

| Code   | Crop  | Module   | Description |
|--------|-------|----------|-------------|
| IB1072 | Maize | MZCER048 | Tropical maize (default for Central America / tropics) |
| PC0002 | Maize | MZCER048 | Temperate maize |
| IB1015 | Wheat | WHAPS048 | MARIS FUNDIN — standard winter wheat reference |
| IB0001 | Wheat | WHAPS048 | YECORA — spring / mild-winter wheat |
| IB0002 | Wheat | WHAPS048 | ARMINDA — strong winter wheat (high vernalization sensitivity) |
| IB1500 | Wheat | WHAPS048 | MANITOU — winter wheat |
| IB0001 | Bean  | CRGRO048 | Common bean / soybean |

### Climate sources

| Variable          | Valid sources                          | Notes |
|-------------------|----------------------------------------|-------|
| `pr`              | `chirps`, `agera5`, `nasa_power`, `gee` | Precipitation — CHIRPS default (0.05 deg, 1981-present) |
| `tasmax`/`tasmin` | `chirts`, `agera5`, `nasa_power`, `gee` | Temperature — CHIRTS default (0.05 deg, 1983-present) |
| `tas`             | `agera5`, `nasa_power`, `gee`           | Mean temperature |
| `rsds`            | `agera5`, `nasa_power`, `gee`           | Solar radiation — AgERA5 (0.1 deg, CDS key required) or nasa_power (0.5 deg, no key) |

**GEE source** — same data, no rate limits. Requires authentication:
```bash
pip install earthengine-api
earthengine authenticate   # opens browser; saves token to ~/.config/earthengine/
```
Quick check: `python -c "import ee; ee.Initialize(); print(ee.String('GEE OK').getInfo())"`

**AgERA5 CDS setup** (one-time, only if using `agera5` source):
```bash
# ~/.cdsapirc
url: https://cds.climate.copernicus.eu/api/v2
key: <your-uid>:<your-api-key>
```

### Soil cube — delegate to `soil-data-download`

Defaults: `clay, sand, silt, bdod, cfvo, soc, phh2o, wv0010, wv0033, wv1500` at depths
`0-5`, `5-15`, `15-30`, `30-60`, `60-100` cm.

In `full_pipeline` mode, before invoking `ag-cube-cm run`, read
`.agents/skills/soil-data-download/SKILL.md` and follow its Steps 3–5 (download → build
with explicit `crs="+proj=igh..."` and `target_crs="EPSG:4326"` → validate). That skill
owns:

- the SoilGrids CRS gotcha (never accept `SoilDataCubeBuilder`'s default ESRI:54052)
- the flat-format reshape (`reshape_flat_soil_cube` for `clay_0-5cm_mean`-style cubes)
- CRS + variable-completeness assertions

Then add **two extra checks** specific to crop modeling:

```python
import xarray as xr
import rioxarray
soil    = xr.open_dataset("soil_<country>.nc")
weather = xr.open_dataset("climate_<country>.nc")

# 1. Extents must overlap — ag-cube-cm skips every pixel if they don't
assert float(soil.y.min()) <= float(weather.y.max()), "Soil/weather Y extents don't overlap."
assert float(soil.x.min()) <= float(weather.x.max()), "Soil/weather X extents don't overlap."

# 2. Resolution and CRS must match the climate grid.
#    SoilGrids (1 km, ~0.0083°; 250 m from ISRIC) is 6–25× finer than CHIRPS (0.05°) and may carry a
#    different CRS. reproject_match fixes both in one step — it reprojects to
#    the climate CRS and resamples to the climate resolution.
from rasterio.enums import Resampling

soil_res    = abs(float(soil.rio.resolution()[0]))
weather_res = abs(float(weather.rio.resolution()[0]))
if abs(soil_res - weather_res) > weather_res * 0.1:
    print(f"Soil res ({soil_res:.5f}°) differs from climate res ({weather_res:.5f}°) — reproject_match required.")
    # Reference = ONE timestep of ONE weather variable. Matching against the whole
    # cube drags the time axis into the warp for no benefit.
    ref = weather.isel(time=0)[[next(v for v in weather.data_vars if v != "spatial_ref")]]
    ref  = ref.rio.set_spatial_dims(x_dim="x", y_dim="y").rio.write_crs("EPSG:4326")
    soil = soil.rio.set_spatial_dims(x_dim="x", y_dim="y").rio.write_crs("EPSG:4326")
    # Resampling.average, NOT nearest or bilinear: going 1 km -> 5 km, nearest keeps
    # one source pixel per cell and discards the other ~35 (~400 from 250 m), so a cell's clay content
    # becomes whichever point landed on the centre. average uses all of them.
    soil = soil.rio.reproject_match(ref, resampling=Resampling.average).load()
    # The source store's chunk encoding rides along and no longer describes this
    # array; zarr refuses the write rather than risk corrupting it.
    soil = soil.chunk({"depth": 1})
    for v in soil.variables:
        soil[v].encoding = {}
    soil.to_zarr("soil_<country>_on_weather_grid.zarr", mode="w", consolidated=True)
    print("Saved soil_<country>_on_weather_grid.zarr — update soil_path in your config.")
```

Verify afterwards that the axes match **exactly** — `np.array_equal(soil.y.values, weather.y.values)`
and the same for `x`. Close is not good enough: the mask ANDs the two, so a half-pixel offset
still yields zero simulatable pixels.

If the extent assertion fails, rebuild the soil cube on the climate extent.
If the resolution block runs, point `soil_path` at the resampled file before running the simulation.

---

## Common issues

When a run fails, consult [`references/troubleshooting.md`](references/troubleshooting.md)
([raw](https://raw.githubusercontent.com/CGIAR-Climate-Data-Hub/skills/main/.agents/skills/spatial-crop-modeler/references/troubleshooting.md)).
It covers:

- **`DSSAT returned rc=99`** — the four causes ordered cheapest-first
  (empty weather frame at grid edges, spaces in `working_path`, wrong
  cultivar module, missing binary).
- **All pixels skipped** — soil-cube CRS in metres, flat-format soil cube
  needing reshape, climate/soil extent mismatch.
- **Other** — `UnicodeEncodeError` on Windows paths, `ModuleNotFoundError`
  for `mcp`, slow runs from low `ncores`.
- **`on_demand`** — no cells found, cells dropped by the soil threshold, AgERA5
  401 (CDS key), Hugging Face 429 (set `HF_TOKEN`), a season left out by the
  source end date, and why its yields differ from a cube run.

For stacker-related failures (SIGABRT, boundary NaN, all-zero time coord),
the troubleshooting doc also describes the in-place fixes — but
`geospatial-cube-processor`'s `stack_datasets` is the cleaner path; see
the "Manual datacube fixes" note in Step 5 above.

---

## Response style

- Show the plan table before generating any files
- Wait for user confirmation before executing
- Report progress at each stage (download, build, simulate)
- Always report the final pixel summary (ok/skipped/failed) and mean HWAM
- Run Step 7 quality gate before anything visual; if it raises, halt and diagnose
- Offer a quick matplotlib yield map at the end (only after the gate passes)

---

*Evaluation examples: [evals/evals.json](evals/evals.json)*
*Agent configuration reference: [references/agent-config.md](references/agent-config.md)*
*`on_demand` rules, outputs and limits: [references/on-demand.md](references/on-demand.md)*
*Troubleshooting (rc=99, skipped pixels, manual datacube fixes):
[references/troubleshooting.md](references/troubleshooting.md)
([raw](https://raw.githubusercontent.com/CGIAR-Climate-Data-Hub/skills/main/.agents/skills/spatial-crop-modeler/references/troubleshooting.md))*
