# Human Pose Estimation — Basketball Demo

A basketball shot analysis project that uses **ViTPose** to track a shooter's pose and **SAM 3.1** to follow the ball and hoop. It labels shots as makes or misses, draws a top-down shot chart, and can visualize shooting form.

This repository contains the `basketball` demo from [jeremyipark/vision-demos](https://github.com/jeremyipark/vision-demos/tree/main/basketball), with its required source files, environment definition, and Apache 2.0 license. The demo calls the [VLM Run Gateway](https://www.vlm.run/gateway); inference is not performed by this repository alone.

## Run locally

1. Install Conda (or Mamba) and get a VLM Run API key from [app.vlm.run](https://app.vlm.run).
2. From this repository's root, create your local environment file and add your key:

   ```bash
   cp .env.example .env
   ```

   Set `VLMRUN_API_KEY` in `.env`. Keep this file private; it is ignored by Git.

3. Create and activate the Conda environment:

   ```bash
   conda env create -f basketball/environment.yml
   conda activate basketball
   ```

4. Put your own landscape video in `basketball/data/input/`. Keep the camera still and include both the shooter and hoop in frame.
5. Run one video:

   ```bash
   cd basketball
   python main.py data/input/your-video.mov
   ```

   Or run every supported video in `basketball/data/input/`:

   ```bash
   python main.py
   ```

Results are written under `basketball/data/output/`; model responses are cached under `basketball/data/cache/`. Those local videos, cached data, and outputs are excluded from Git.

For command-line options and optional analysis scripts, see [`basketball/README.md`](basketball/README.md). For the method overview, see [`basketball/how-it-works.md`](basketball/how-it-works.md).

## Using your own videos

Replace the files in `basketball/data/input/` with your clips and run the program locally. Your clips do not need to be uploaded to GitHub. The program sends video frames to VLM Run's hosted models for pose and object detection, so you need an API key and should review that provider's current data-handling terms before processing private footage. Model replies and generated results stay in your local `basketball/data/` directory.

## Attribution and license

Adapted from the `basketball` project by [Jeremy Park](https://github.com/jeremyipark) in [vision-demos](https://github.com/jeremyipark/vision-demos). The upstream project is distributed under the [Apache License 2.0](LICENSE); its license is included here.
