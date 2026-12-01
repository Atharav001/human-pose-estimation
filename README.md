# Human Pose Estimation

Analyze basketball and exercise videos with pose estimation. Each demo creates a video with movement overlays and a report of the results.

## Demos

| Demo | What it does |
|---|---|
| **Basketball** | Tracks the shooter, ball, and hoop; labels shots as makes or misses and creates a shot chart. |
| **Chin-ups** | Counts reps and measures each pull. |
| **Pull-ups** | Counts reps, measures pull time, and marks reps as full or partial range. |
| **Push-ups** | Counts reps and checks depth and back position. |

## Setup

You need [Conda or Mamba](https://conda-forge.org/download/) and a [VLM Run API key](https://app.vlm.run/). The demos run on your computer, while pose detection uses VLM Run's hosted service.

Create a local `.env` file from the repository root:

```bash
cp .env.example .env
```

Add your key after `VLMRUN_API_KEY=` in `.env`. Keep this file private; Git ignores it.

## Run a demo

Each demo has its own Conda environment. Create the environment from the repository root, activate it, then move into that demo's folder.

### Basketball

```bash
conda env create -f basketball/environment.yml
conda activate basketball
cd basketball
```

Put a landscape video in `basketball/data/input/`. Keep the camera still, with both the shooter and the hoop visible. From the `basketball` folder, run one clip or all clips in the input folder:

```bash
python main.py data/input/my-session.mov
python main.py
```

### Chin-ups

```bash
conda env create -f chin_ups/environment.yml
conda activate chin_ups
cd chin_ups
```

Put your video at `chin_ups/data/input/chin_ups.mov`. From the `chin_ups` folder, run:

```bash
python main.py
```

To use another filename, update `INPUT_VIDEO` in `chin_ups/config.py`.

### Pull-ups

```bash
conda env create -f pull_ups/environment.yml
conda activate pull_ups
cd pull_ups
```

Put videos in `pull_ups/data/input/`. Film from the front or back, with the person and bar visible. From the `pull_ups` folder, run one clip or all clips:

```bash
python main.py data/input/my-set.mov
python main.py
```

To grade full and partial reps against your own range, you can first calibrate using a clip where each rep reaches full range:

```bash
python calibrate.py data/input/full-set.mov
```

### Push-ups

```bash
conda env create -f push_ups/environment.yml
conda activate push_ups
cd push_ups
```

Put videos in `push_ups/data/input/`. Film from the side, with the full body visible and the camera level with the floor. From the `push_ups` folder, run one clip or all clips:

```bash
python main.py data/input/my-set.mov
python main.py
```

## Results and settings

Each demo saves its videos and reports in that demo's `data/output/` folder. Cached model responses are saved in `data/cache/` so repeated runs can reuse them. Input videos, cache files, and results are excluded from Git.

To change a demo's input path or analysis settings, edit its `config.py`. More details and command options are in each demo's guide:

- [Basketball](basketball/README.md)
- [Chin-ups](chin_ups/README.md)
- [Pull-ups](pull_ups/README.md)
- [Push-ups](push_ups/README.md)

## Video privacy

Your original clips stay in the local input folders and are not committed to this repository. The demos send video frames to VLM Run for pose detection. Check the provider's data policies before processing footage you consider private.

## License

Licensed under the Apache License 2.0. See [`LICENSE`](LICENSE).
