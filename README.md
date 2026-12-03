## Data / videos

The original evaluation clip from the brief is a low-altitude view only. At that camera height, vehicles do not appear at the ranges required by the task metrics (especially the 200–400 m band), so a reliable detector for both distance bands cannot be trained or measured from that clip alone. Additional aerial Pexels videos were therefore used for evaluation (and the overall dataset), while keeping the provided training scenes as a base.

**Videos used**

Train:
- https://www.pexels.com/video/8968356/ — highway interchange
- https://www.pexels.com/video/5382494/ — rural highway, light traffic
- https://www.pexels.com/video/8457857/ — simple highway, top-down
- https://www.pexels.com/video/3405804/ — urban intersection

Eval (replacements for the original low-altitude eval clip):
- https://www.pexels.com/video/13722965/
- https://www.pexels.com/video/14697861/
- https://www.pexels.com/video/15978612/

## Notebooks and intermediate results

The notebooks either download the intermediate results automatically or let you run any step from scratch:

- source videos: [Google Drive](https://drive.google.com/drive/u/0/folders/1og1Ui7Uu4fE9CByX5kXXzi0uXz-jMYdT)
- labeled dataset (`train.zip`, `val.zip`) and distance-band CSVs: [Google Drive](https://drive.google.com/drive/folders/1n56jb1aFiVNk0MIeQASCMYme7txOQkEp)
- trained models (`yolo11t_internal_640`, `yolo11t_internal_tile1280`, `yolo11t_full_tile1280`): [Google Drive](https://drive.google.com/drive/u/0/folders/1TGmOsyt8-fU5PJIQrrclM0cogYidWEPB)

Each step writes its output to disk, and the next step reads it from there. A training cell skips training if its checkpoint already exists. This means you can either download everything and go straight to evaluation, or delete any intermediate result and regenerate it from that point.

## Dataset (`create_dataset.ipynb`)

**Frames at 2 FPS.** The clips are smooth aerial footage with no rapid action, so neighbouring frames at 30 FPS are almost identical. 2 FPS gives enough variety without near-duplicates, and there is no need to vary the rate per clip. This yields 185 train frames and 140 val frames.

**Auto-labeling with Grounding DINO + SAHI.** Grounding DINO (`grounding-dino-tiny`, prompt `"vehicle. car. motorcycle."`) is a zero-shot, open-vocabulary detector, so no labeled data is needed to bootstrap. Frames are 4K and distant vehicles are only a few pixels wide, so running on the whole frame misses them. SAHI slices each frame into 1024 px tiles with 15% overlap and merges the tile predictions with NMS. Boxes larger than 4% of the frame are dropped as false positives.

**Manual verification in CVAT.** The notebook starts a local CVAT (v2.44.2, Docker) and uses `cvat_sdk` to create a project with one task per split. It uploads the frames together with the DINO labels in YOLO 1.1 format. Every frame is then reviewed by hand in the CVAT UI: missing boxes are added, wrong ones deleted, and loose ones adjusted. The corrected annotations are exported back as YOLO 1.1 (`train.zip` / `val.zip`).

**Distance to vehicle.** Distance comes from the pinhole model, using box size and an assumed vehicle length:

$$
d = \frac{L \cdot f_{px}}{s_{px}}, \quad f_{px} = \frac{W}{2\tan(\mathrm{HFOV}/2)}
$$

The assumptions are `L = 4.5 m` (typical car length), `HFOV = 70°` (consumer drone), `W` = image width, and `s_px = max(w, h)` of the box in pixels. Each box is assigned to a band: `0-200m`, `200-400m` or `>400m` (`data/{train,val}_distance_bands.csv`).

## Model

A custom `yolo11t` (`models/yolo11t.yaml`) is used to stay under the 500k-parameter limit. It has the same architecture as YOLO11, but with a different scale:

| | YOLO11n | yolo11t |
|---|---|---|
| scale `[depth, width, max_channels]` | `[0.50, 0.25, 1024]` | `[0.50, 0.10, 512]` |
| classes | 80 | 1 (`vehicle`) |
| parameters | ~2.6M | 444,276 |
| GFLOPs | 6.5 | 2.0 |

It is trained from scratch (no pretrained weights) for 50 epochs, at `imgsz=640` with `tile=1280` and `tile_overlap=0.2`. Each 4K frame is cut into 1280 px tiles, and each tile is resized to 640 px. Inference uses the same tiling, so vehicles have the same apparent size at train and test time.

Every decision made while training the model (tiling, `conf`, NMS IoU, and so on), along with the metrics behind it, is documented in [`training.ipynb`](training.ipynb).

## Results

Metrics are per distance band, with a match counted at IoU ≥ 0.5. FA/min is computed assuming 1 frame = 1 second.

**Final model (`yolo11t_full_tile1280`, trained on all of train) on val**, `conf=0.15`, `nms_iou=0.5`:

| band | det_rate | precision | FA/min | TP | FP | FN |
|---|---|---|---|---|---|---|
| 0-200m | 0.368 | 0.296 | 293.57 | 288 | 685 | 494 |
| 200-400m | 0.092 | 0.186 | 78.86 | 42 | 184 | 415 |
| >400m | 0.326 | 0.321 | 147.43 | 163 | 344 | 337 |

**Previous iteration (`yolo11t_internal_tile1280`, trained on 80% of train) on the 20% train holdout**, same settings:

| band | det_rate | precision | FA/min | TP | FP | FN |
|---|---|---|---|---|---|---|
| 0-200m | 0.873 | 0.599 | 449.19 | 414 | 277 | 60 |
| 200-400m | 0.616 | 0.441 | 437.84 | 213 | 270 | 133 |
| >400m | 0.495 | 0.462 | 181.62 | 96 | 112 | 98 |

The gap between the two tables suggests that vehicles in the val clips look noticeably different from those in the train clips.

**Videos of the model running on the val clips** (`conf=0.05`, `nms_iou=0.5`): [Google Drive](https://drive.google.com/drive/u/0/folders/1M8ZwbX-TxhLF6kreDEt7txC2DfdZd4ol)

## Use of AI

AI assistants were used to write routine code (data download, CVAT setup, frame extraction, metrics boilerplate) and as a search engine for library APIs. All decisions, including data choice, labeling approach, model configuration and inference parameters, as well as the interpretation of metrics, were made by a human.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name=thefourthlaw-testtask --display-name="Python (thefourthlaw-testtask)"
```

## Run Jupyter

```bash
source .venv/bin/activate
jupyter notebook
```

Or with JupyterLab:

```bash
jupyter lab
```

## Scripts

- `scripts/hello.py` — starter script
