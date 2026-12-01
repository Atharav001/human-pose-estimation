# Human Pose Estimation

This repository contains four video analysis demos. They use AI pose estimation to follow body movement and create an annotated video and results for each session.

- **Basketball:** follows the shooter, ball, and hoop; marks shots as makes or misses and creates a shot chart.
- **Chin-ups:** counts chin-up repetitions and shows how long each pull takes.
- **Pull-ups:** counts pull-up repetitions, measures their timing, and marks each as full or partial range.
- **Push-ups:** counts repetitions and checks depth and whether the back stays straight.

The basketball, chin-up, pull-up, and push-up demos come from [Jeremy Park’s vision-demos project](https://github.com/jeremyipark/vision-demos). The original Apache 2.0 license is included in [`LICENSE`](LICENSE).

## What you need

- Conda or Mamba, to set up Python and the video tools.
- A VLM Run API key, used to send video frames to the pose estimation models.
- Your own video clips. Use clear footage where the full person is visible.

The programs run on your computer, but pose estimation uses VLM Run’s hosted service. Keep your API key in the root `.env` file. That file, your videos, cached model results, and generated outputs are excluded from Git.

Create the local key file once from the repository root:

```bash
cp .env.example .env
```

Then add your key after `VLMRUN_API_KEY=` in `.env`.

## Run a demo

Each demo has its own Conda environment. Run the setup command for the demo you want from the repository root.

### Basketball

```bash
conda env create -f basketball/environment.yml
conda activate basketball
cd basketball
```

Put a landscape clip in `basketball/data/input/`. Keep the camera still and include the shooter and hoop. Run one clip by name, or run all clips in that folder:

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

Put your video at `chin_ups/data/input/chin_ups.mov`, then run:

```bash
python main.py
```

If your video has a different name, change `INPUT_VIDEO` in `chin_ups/config.py` to match it.

### Pull-ups

```bash
conda env create -f pull_ups/environment.yml
conda activate pull_ups
cd pull_ups
```

Put your clips in `pull_ups/data/input/`. Film from the front or back and keep the person and bar visible. Run one clip, or all clips in the folder:

```bash
python main.py data/input/my-set.mov
python main.py
```

Optional: calibrate the pull-up demo with a set where each rep reaches full range. This helps it grade partial reps against your own range:

```bash
python calibrate.py data/input/full-set.mov
```

### Push-ups

```bash
conda env create -f push_ups/environment.yml
conda activate push_ups
cd push_ups
```

Put your clips in `push_ups/data/input/`. Film from the side, with the person’s full body visible and the camera roughly level with the floor. Run one clip, or all clips in the folder:

```bash
python main.py data/input/my-set.mov
python main.py
```

## Results and settings

Each demo saves its finished video and reports under its own `data/output/` folder. It also caches model results locally, so a repeated run can reuse previous work. These files are not committed to this repository.

To change a demo’s thresholds, video settings, or input options, edit its `config.py`. For extra options and a fuller explanation, open that demo’s README:

- [Basketball guide](basketball/README.md)
- [Chin-up guide](chin_ups/README.md)
- [Pull-up guide](pull_ups/README.md)
- [Push-up guide](push_ups/README.md)

## Using your own videos

Add your own clips to the chosen demo’s `data/input/` folder and run it locally. The clips stay on your computer and are not added to GitHub. During analysis, frames are sent to VLM Run for pose estimation, so the service processes those frames. Do not use private footage unless you are comfortable with that data sharing.
