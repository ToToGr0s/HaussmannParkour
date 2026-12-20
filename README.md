# Haussmann Parkour: level design

Rooftop parkour levels set in Haussmannian Paris, built in Unreal Engine 5.6 on top of Epic's Game Animation Sample (motion matching and traversal). This repository is the **level design** side of the project. The buildings come from my own tool, [HaussmannGen](https://github.com/ToToGr0s/HaussmannGen).

![Full run of "Toits au couchant"](Docs/run.gif)

▶ [Full video: fly-through of each section, then a full uncut run (1 min)](Docs/toits_au_couchant.mp4)

## Main level: *Toits au couchant* (Rooftops at sunset)

![Level design plan: top view and height profile along the run line](Docs/plan_toits_au_couchant.png)

A single run line across eight rooftops, from the start to a belvedere next to a golden dome. A clean run takes **27 seconds** (measured in playtest, red line on the plan).

| Section | Beats | Intent |
| --- | --- | --- |
| 1 · Warm-up | 1 low wall (vault), 2 pipe (step over), 3 2 m gap (jump) | Teach the three basic moves on flat ground, one at a time. |
| 2 · Climb | 4 orange block (+1 floor), 5 pipe (step over) | First vertical move, then a known move as a breather. |
| 3 · Descent | 6 drop (−1 floor), 7 2.5 m gap (jump) | Speed: lose height, then the longest jump of the level. |
| 4 · Ascent | 8 four orange blocks (+3 floors) | Rhythm: the same climb chained four times, rising toward the goal. |
| Arrival | 9 belvedere | Reward: the view over the rooftops and the dome. |

### Design rules

- **Colour code.** Orange = climbable. Grey = obstacle to vault or step over. The player never has to guess which surface works.
- **Edges tell you where you can go.** A parapet marks a boundary (no jump). A bare roof edge means a jump is possible.
- **Landmark.** The dome is visible from the very first step (sight line on the height profile), so the goal is always readable without UI.
- **Teach, then combine.** Each move is introduced alone on safe ground before it is used under pressure or chained.

## Traversal tests

Small test maps (`Content/Levels/L_Test_*`) used to check every move against the character's traversal system before placing it in a level.

| Low wall | Block to roof | Roof to higher roof |
| --- | --- | --- |
| ![](Docs/test_1_muret.gif) | ![](Docs/test_2_bloc_orange_vers_toit.gif) | ![](Docs/test_3_toit_vers_toit_plus_haut.gif) |
| **Offset block** | **Chained run** | |
| ![](Docs/test_5_bloc_orange_decale.gif) | ![](Docs/test_6_course_enchainee.gif) | |

## What is in this repository

| Path | Content |
| --- | --- |
| `Content/Levels/` | `L_Toits_Couchant` (main level), `L_HaussmannParkour`, `L_MiniVille` (+ tutorial and cinematic versions), traversal test maps |
| `Content/HaussmannGen/` | Building blueprints, rooftop props (chimneys, vents, water tanks, skylights…), materials, level sequences |
| `Content/Input/IMC_Sandbox.uasset` | Input mapping, adapted from the sample |
| `Docs/` | Plan, video and GIFs above |

**Not included:** the Game Animation Sample content (characters, MetaHumans, animations, audio, blueprints, UI). It belongs to Epic Games and cannot be redistributed. The HaussmannGen plugin lives in [its own repository](https://github.com/ToToGr0s/HaussmannGen).

## Opening the project

1. Install the **Game Animation Sample** for Unreal Engine 5.6 from Fab and create a project from it.
2. Clone this repository (Git LFS is used for `.umap` / `.uasset`):
   ```
   git clone https://github.com/ToToGr0s/HaussmannParkour.git
   ```
3. Copy the sample project's `Content` folder into the clone, **without overwriting** the files from this repository.
4. Copy `Plugins/HaussmannGen` from the [HaussmannGen repository](https://github.com/ToToGr0s/HaussmannGen) into `Plugins/`.
5. Open `HaussmannParkour.uproject`, then `Content/Levels/L_Toits_Couchant`.

## En bref (FR)

Niveaux de parkour sur les toits du Paris haussmannien, sous Unreal Engine 5.6 avec le Game Animation Sample d'Epic. Ce dépôt contient le **level design** : les maps, les props de toit et le plan du niveau *Toits au couchant* (4 sections, code couleur orange = grimpable, dôme visible dès le départ comme repère, run de 27 s en playtest). Les bâtiments sont générés par mon outil [HaussmannGen](https://github.com/ToToGr0s/HaussmannGen). Le contenu du sample Epic n'est pas inclus.
