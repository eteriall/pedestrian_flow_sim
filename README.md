# Skill-Up

Skill-Up models passenger flows to help evaluate and optimize building layouts.

## Command-line usage

Run these commands from the repository root.

### Visualize an existing simulation

```sh
python visualize.py -pn Box -sn MySim.json
```

The visualizer takes the project name and the exact simulation filename in that project's `Simulations` directory.

### Run a simulation

Use `python simulation.py --help` to see the simulator's options. All options in the table are required.

| Short option | Long option | Description |
|---|---|---|
| `-pn` | `--PROJECT_NAME` | Project directory name under `Projects/`. |
| `-sn` | `--SIM_NAME` | Simulation name. |
| `-ss` | `--SCREEN_SIZE` | Visualizer window dimensions. |
| `-gs` | `--GRID_SIZE` | Simulation grid dimensions. |
| `-gcs` | `--GRID_CELL_SIZE` | Grid cell size in pixels. |
| `-svgs` | `--SVG_SCALE` | Model image scale. |
| `-svgd` | `--SVG_DELTA` | Model image offset. |
| `-mf` | `--MODEL_FILENAME` | Model image filename. |
| `-fn` | `--FONT_NAME` | Font name. |
| `-aa` | `--AGENTS_AMOUNT` | Maximum number of agents. |
| `-psr` | `--PASSENGERS_SPAWN_RECTS` | Rectangles where agents spawn. |
| `-g` | `--goal` | Target for all agents. |
