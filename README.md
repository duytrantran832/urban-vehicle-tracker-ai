# YOLOv8 Vehicle Counting

A small computer-vision workflow built around [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for training on custom traffic datasets and running inference on videos. Configuration is centralized in `config.yaml` so the same notebooks work locally or on **Google Colab** with Google Drive.

## Features

- **Train / validate** YOLOv8 detection models using paths from `config.yaml`
- **Split** raw YOLO-format data (`images/` + `labels/`) into train/validation sets
- **Predict** on video files using a trained `best.pt` checkpoint
- **Extract frames** from video (optional notebook) for dataset creation
- Portable paths: set `base_dir` once when your data lives under Drive on Colab

## Project layout

| Path | Description |
|------|-------------|
| `config.yaml` | Root data directory (`base_dir`) and relative paths for datasets, weights, and input video |
| `requirements.txt` | Python dependencies |
| `notebook/train_` | Jupyter notebook: dataset split + YOLO training (open in Jupyter/Colab; you may rename to `train.ipynb`) |
| `notebook/testing_videoNb.ipynb` | Run prediction on a video using weights from config |
| `notebook/Extract_Frames_From_Video.ipynb` | Sample pipeline to download a video and export frames |
| `Result_train_12/` | Example training run output (`args.yaml`, metrics, `weights/best.pt` if present) |

Expected **raw** dataset layout before splitting:

```text
raw_dataset/
  images/
  labels/   # YOLO .txt labels, same stem as images
```

After splitting, YOLO expects something like:

```text
split_dataset/
  data.yaml
  train/images  train/labels
  val/images    val/labels
```

Adjust `paths` in `config.yaml` if your folder names differ.

## Requirements

- Python 3.9+ recommended
- GPU optional but recommended for training

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Edit `config.yaml` at the repository root:

- **`base_dir`**: Leave empty to resolve all paths from the folder that contains `config.yaml`. On Colab, after mounting Drive, set this to your project folder, e.g. `/content/drive/MyDrive/YourProject`.
- **`paths`**: Relative segments appended to `base_dir` (or project root if `base_dir` is empty), including `raw_dataset`, `split_dataset`, `data_yaml`, training `model_project` / `train_experiment_name`, inference `weights`, and `predict_video`.
- **`predict_conf`**: Default confidence threshold for video prediction in the testing notebook.

## Usage (high level)

1. Place data and optional video files according to `config.yaml`.
2. Open `notebook/train_`: install Ultralytics if needed, run the split cell, then the training cell (tweak epochs, batch size, and model file in the notebook as required).
3. Update `paths.weights` in `config.yaml` to your exported `best.pt` if it is not under `Result_train_12/weights/`.
4. Open `notebook/testing_videoNb.ipynb`, install dependencies, and run the prediction cell.

On **Google Colab**, upload or clone this repo, set `base_dir` in `config.yaml`, and ensure `config.yaml` is discoverable from the notebook working directory (project root or parent of `notebook/`).

## Notes

- Training hyperparameters in the notebook (epochs, image size, batch size, model checkpoint such as `yolov8n.pt`) can be edited directly in the training cell.
- Large artifacts (datasets, videos, `.pt` weights) are usually kept outside the repo or under Git LFS; only example `args.yaml` / small exports may be committed.
