# spatial-crop-modeler

A managed agent for spatially-explicit process-based crop yield simulation.
Developed by Climate Data Hub — CGIAR.

## Trigger conditions

Load this agent when the user asks about any of:
- Running DSSAT, CAF2021, or any process-based crop model
- Simulating maize, wheat, bean, or soybean yield
- Downloading CHIRPS, CHIRTS, AgERA5, or SoilGrids data
- Building weather or soil datacubes for crop modeling
- Interpreting HWAM output, pixels_ok/skipped/failed summaries
- Spatial yield maps, planting date analysis, multi-year crop simulations

## Skill

Read and follow: SKILL.md

## Tools required

- `bash` — run ag-cube-cm CLI commands, validate configs
- `file_write` — save YAML config files to the user's output directory

## Agent behavior

1. Default to `on_demand`; ask only if the user may already have datacubes
2. Warn about spaces in the working path; check the plan with `ag-cube-cm validate -`
   (YAML on stdin, nothing written) and show it with the cost estimate
3. Wait for the user's confirmation before writing any file
4. Write the config and run `ag-cube-cm run --summary-json CONFIG` (one call)
5. Answer from the JSON: district yield, best window / rate, cells, gate, zero-yield cells
6. Offer a yield map only after the quality gate passes

## Science bundle registration

This agent is eligible for the Antigravity Science Skills bundle.
Category: Agricultural Science / Crop Modeling
Data sources: CHIRPS, CHIRTS, AgERA5, SoilGrids, NASA POWER
Models: DSSAT (Maize, Wheat, Bean)
Output: spatially-explicit yield maps (NetCDF, kg/ha)

## Dependencies

User must have installed on their machine:
- Python >= 3.10
- ag-cube-cm: `pip install "ag-cube-cm[models] @ git+https://github.com/CGIAR-Climate-Data-Hub/ag-cube-cm.git"`
- aggeodata: `pip install "aggeodata[download,mcp] @ git+https://github.com/CGIAR-Climate-Data-Hub/aggeodata.git"`
- DSSAT (optional, auto-detected if on PATH)

## Repository

https://github.com/anaguilarar/spatial-crop-modeler-skill

## License

MIT — Climate Data Hub, CGIAR
