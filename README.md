# Minimal YOLOv7: Single-Notebook Refactor

This repo/notebook provides a minimal, fully self-contained implementation of [YOLOv7](https://github.com/WongKinYiu/yolov7) for object detection, simplified from the original implementation using [this procedure](https://zenodo.org/records/18216741).

Features:

- **Single `.ipynb` file, no extra code dependencies.**
- **Preprocessing, model, and postprocessing** for COCO-style object detection.
- **Step-by-step, documented** for education and research purposes.

## Usage

1. Clone or download this repo.
2. Download YOLOv7 weights [here](https://github.com/jifengwu2k/Minimal-YOLOv7-Single-Notebook-Refactor/releases/download/v1.0.0/yolov7.ckpt). This file contains the same tensors as [the original](https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7.pt), but can now be loaded with `weights_only=True`.
3. Set up a Python virtual environment (e.g., using Conda), and install the following requirements:

```sh
pip install hwc-bgrx-8888-ndarray-to-chw-rgb-0-1-tensor hwc-ndarray-letterbox matplotlib numpy opencv-python-headless torch torchvision
```

## Credit/License

- Original model: [YOLOv7](https://github.com/WongKinYiu/yolov7)
