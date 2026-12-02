# Skill-Up

Skill-Up models passenger flows to help evaluate and optimize building layouts.

## Using the application

1. Launch the application and create a project.
2. Add a floor plan as a PNG or SVG.
3. Open the simulation window, enter the parameters, and run the simulation.
4. When it finishes, open the project, select the simulation JSON file, and launch the visualizer.
5. Use the resulting maps to identify bottlenecks.

![Skill-Up application walkthrough](https://media.giphy.com/media/ukL8x86nxJWshs55v9/giphy.gif)

## Results at Vostochny railway station

We first simulated passenger movement through the original station layout.

![Generating maps for the original layout](https://media.giphy.com/media/8ExoTYmlmDRnTiPwMn/giphy.gif)

The congestion maps reveal narrow passages, areas with too few entrances or exits, and common passenger routes. We used those maps to revise the layout by hand and then ran the simulation again.

![Congestion map for the original layout](https://user-images.githubusercontent.com/57683566/139822026-1556b847-ddd4-44fe-a7d0-8a4581a52424.png)

![Passenger routes in the original layout](https://user-images.githubusercontent.com/57683566/139820950-fce9e3d9-e3a4-489f-83a9-82589a74ed93.png)

![Revised station layout](https://user-images.githubusercontent.com/57683566/139823678-7ba9a26d-9c7a-4043-b320-aba1b54f5232.png)

![Simulation of the revised layout](https://media.giphy.com/media/6uINPjcdoVdZem5vyI/giphy.gif)

In the revised simulation, queues almost disappeared and passenger flows moved more evenly.

## Algorithms

The simulator uses A* to find a lowest-cost route through the layout. Peter Hart, Nils Nilsson, and Bertram Raphael first described A* in 1968.

![A* pathfinding demonstration](https://media.giphy.com/media/v1pAsuYNLCzOfhaMe2/giphy-downsized-large.gif)

The team also built an agent behavior model to approximate how people move through the station.

![Passenger behavior model](https://user-images.githubusercontent.com/57683566/139825260-96bfcccb-1027-4157-8920-9f94ae174006.png)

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
