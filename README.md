# Operation Dust Veil

**Cadets: download your data pack from the table below. You do not need to open the folders above or save files one at a time.**

## Get your data pack

1. Find your pack number in the table. Your instructor tells you which one is yours.
2. Click the zip link in that row. The file is 145 to 180 MB.
3. Right-click the downloaded zip and choose **Extract All**. On a Mac, double-click it.
4. Open the extracted folder and start with `brief.html`. It gives the situation, the tasks and what to hand in.

| Pack | Ground | Download |
|---|---|---|
| 1 | Mojave Desert, California, on and around Fort Irwin | [dust_veil_pack_01.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_01.zip) |
| 2 | Fort Irwin | [dust_veil_pack_02.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_02.zip) |
| 3 | Fort Bliss | [dust_veil_pack_03.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_03.zip) |
| 4 | Yuma Proving Ground | [dust_veil_pack_04.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_04.zip) |
| 5 | White Sands Missile Range | [dust_veil_pack_05.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_05.zip) |
| 6 | Fort Irwin | [dust_veil_pack_06.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_06.zip) |
| 7 | Pinon Canyon Maneuver Site | [dust_veil_pack_07.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_07.zip) |
| 8 | Orchard Combat Training Center | [dust_veil_pack_08.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_08.zip) |
| 9 | Yakima Training Center | [dust_veil_pack_09.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_09.zip) |
| 10 | Fort Huachuca | [dust_veil_pack_10.zip](https://github.com/usma-stats/dust_veil/releases/download/v1/dust_veil_pack_10.zip) |

Every pack poses the same problem, but each has its own enemy brigade on its own ground. The numbers in one pack do not match
the numbers in another, so check that you have the right one.

**Do not use the green Code button.** It downloads all ten packs at once, about 1.6 GB.

**The folders above** hold the same data files, for viewing in the browser. You can ignore them unless your instructor gives you
R code that reads from them.

## Start working

1. Look through the `imagery` folder before you write any code. See how many frames you have from each day and what is in them.
2. Open `eda.qmd` in RStudio and work through it first.
3. Then open `project.qmd`, the slides for your briefing. Each slide says what to paste from your EDA and what is new work.

Keep both files in the extracted pack folder, next to `sightings.csv`. They read the tables and pictures from that folder, so they
will not run from anywhere else. If you need a blank copy again, download [eda.qmd](https://github.com/usma-stats/dust_veil/releases/download/v1/eda.qmd) or
[project.qmd](https://github.com/usma-stats/dust_veil/releases/download/v1/project.qmd). They are the same for every pack.

## The project

You are the intelligence officer of a task force. You have two drone sweeps over an enemy brigade, flown two days apart, and
the imagery cell's table of what it saw. Your commander has three questions about that brigade. You answer them with the
statistics from this course and brief what you found. You can also read the [brief](brief.md) here.

## What is in a pack

| File | What it is |
|---|---|
| `brief.html` | The project brief. It opens in any browser. |
| `eda.qmd` | The starter file for your exploratory data analysis |
| `project.qmd` | The starter file for your briefing slides |
| `PACK.txt` | The pack sheet: the pack number, where the ground is from, the grid zone, local time and the times of the two sweeps |
| `sightings.csv` | The imagery cell's sighting table, one row per report |
| `frames.csv` | One row per frame: when it was taken, from how high, and the grid of its center |
| `imagery/` | The 24 frames. `IMG-101` to `IMG-112` are sweep 1 (8 December) and `IMG-201` to `IMG-212` are sweep 2 (10 December). Each frame has an overview with its named areas of interest and a zoom of every position the table reports. The files named `_zoom_` are the same zooms at full size for the frames that show infantry squads. |
| `sittemp/` | The S2 section's two situation templates, one for each day |

The two CSV files are enough to do every task. The imagery lets you check a report you doubt and recover what the table missed.

## What is real and what is not

The imagery is synthetic. It was rendered for this course, and every frame says so in its banner. The scenario, the units and the
place names are invented. The roof numbers on the vehicles are a device of the scenario and do not show how any army marks its
vehicles. The enemy is organized along the lines of ATP 7-100.3, so you can look up every unit and vehicle role there.

Only the ground is real: the elevation is USGS 3DEP lidar and the surface is USDA NAIP aerial imagery of U.S. Army training
areas, both in the public domain. Each pack's sheet names its ground.
