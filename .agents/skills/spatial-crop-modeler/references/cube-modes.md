# Cube modes: `with_cubes` and `full_pipeline`

Read this when the user already has weather and soil datacubes (`with_cubes`) or
needs sources `on_demand` cannot read — NASA POWER, GEE — or wants the cubes kept
(`full_pipeline`). SKILL.md covers the shared steps (environment check, plan gate,
working-path rule, quality gate, reporting); this file holds what is specific to
the cube modes. The flow is: plan → confirm → write config → `ag-cube-cm validate`
→ `ag-cube-cm run` → quality gate (SKILL.md) → report.

## Parameters to collect

- Bounding box `[xmin, ymin, xmax, ymax]` (WGS84) — or the cube paths for `with_cubes`
- Date range `start`, `end`; crop, cultivar, planting date, output directory
- `full_pipeline` only: climate sources (defaults CHIRPS `pr`, CHIRTS `tasmax`/`tasmin`,
  AgERA5 `rsds`) and a suffix for file names
- Optional: `ncores` (2), `n_planting_windows` (1), `planting_window_days` (14),
  `max_pixels` (null = all)

Plan example:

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

## Config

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

### Reference variable choice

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

## Validate and run

```bash
ag-cube-cm validate path/to/config.yaml
ag-cube-cm run path/to/config.yaml        # add --dry-run to see the steps first
```

Common validation issues: `working_path` with spaces; weather/soil paths that do not
exist (`with_cubes`); a cultivar the bundled DSSAT does not know.

`full_pipeline` can take 10-60 minutes depending on area size and ncores.
Intermediate outputs (climate/soil files) are cached — re-runs skip completed steps.
Then run the **quality gate in SKILL.md** before anything visual.

## Interpreting the cube output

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

**Typical summary metrics to report** (match the NetCDF's `flag.long_name = "0=ok 1=failed 2=no_data"`):
```
pixels_ok       : N  flag=0  (DSSAT ran and produced Summary.OUT)
pixels_failed   : N  flag=1  (DSSAT ran but produced no output — rc=99, wrong season, etc.)
pixels_no_data  : N  flag=2  (NaN weather or soil — expected at grid edges / water bodies;
                              on_demand: also soil_n_valid < soil.min_valid_pixels)
mean HWAM       : X kg/ha    (over flag=0 pixels)
```

## Manual datacube fixes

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

## Climate sources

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

## Soil cube — delegate to `soil-data-download`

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

