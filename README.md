# Computer Vision Real-time Sudoku Solver

Real-time Sudoku solver using computer vision. This project captures video (webcam or file), detects a Sudoku grid in each frame, extracts and recognizes digits, solves the puzzle, and overlays the solution back onto the video in real time.

This README covers quick setup, usage, training notes, inner workings, and tips to improve accuracy.

---

## Features

- Real-time detection of Sudoku grid from webcam or video file
- Digit extraction and recognition using a learned classifier
- Sudoku solving using a backtracking algorithm
- Overlay of solved digits onto the original frame with perspective correction
- CLI-friendly and scriptable — good base for experiments and demos

---

## Demo

Add a short GIF or screenshot here showing detection and overlay.

---

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [How it works](#how-it-works)
- [Training / Improving the Digit Classifier](#training--improving-the-digit-classifier)
- [Directory Structure](#directory-structure)
- [Troubleshooting & Tips](#troubleshooting--tips)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Requirements

Tested with:
- Python 3.8+
- OpenCV (cv2)
- numpy
- imutils (optional but helpful)
- scikit-learn (optional for some classifier pipelines)
- torch / torchvision or tensorflow (only if training / using a model built on these)
- matplotlib (optional for debugging / visualization)

Install common requirements with pip:

```bash
python -m pip install -r requirements.txt
```

If a `requirements.txt` is not present in the repo, install minimally:

```bash
pip install opencv-python numpy imutils matplotlib
```

If the included classifier is PyTorch-based:
```bash
pip install torch torchvision
```

If the included classifier is TensorFlow-based:
```bash
pip install tensorflow
```

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/KaushaL-09V/Computer_Vision_Real_time_Sudoku_Solver.git
cd Computer_Vision_Real_time_Sudoku_Solver
```

2. Create and activate a virtual environment (recommended):

```bash
python -m venv venv
# on Windows:
venv\Scripts\activate
# on macOS / Linux:
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. (Optional) Place a pretrained model in `models/` if the repo provides one. Typical filenames:
- `models/digit_classifier.pth` (PyTorch)
- `models/digit_classifier.h5` (TensorFlow / Keras)

If no pretrained model is included, follow the [Training](#training--improving-the-digit-classifier) section.

---

## Quick Start

Run the real-time solver using the default webcam:

```bash
python run_solver.py --source 0
```

Run with a video file:

```bash
python run_solver.py --source path/to/video.mp4
```

Common command-line options (example):
- `--source` : 0 (webcam) or path to video file
- `--model` : path to digit classifier model
- `--display` : show debug windows (thresholds, warped grid, cell crops)
- `--save` : path to save output video

Example:

```bash
python run_solver.py --source 0 --model models/digit_classifier.pth --display
```

---

## How it works

High-level pipeline:

1. Capture frame from video source.
2. Preprocess (grayscale, blur, adaptive threshold).
3. Find the largest square contour approximating the Sudoku grid.
4. Compute perspective transform (warp) to get a top-down view.
5. Split the warped image into a 9x9 cell grid; extract each cell.
6. Preprocess cell images (resize, threshold, centering) for digit classification.
7. Run the digit classifier on each cell to produce a grid (0 for empty).
8. Solve the Sudoku using a solver (backtracking / constraint propagation).
9. Map solved digits back to the warped grid and inverse-warp to overlay on the original frame.
10. Display / save the annotated frame.

---

## Training / Improving the Digit Classifier

If you want to train a digit classifier (recommended for better accuracy):

- Datasets:
  - MNIST (simple baseline)
  - Kaggle "Digit Recognizer" variations and synthetic datasets with varied lighting
  - Create your own dataset by cropping digits from frames and labeling

- Training tips:
  - Preprocess to match inference pipeline (same resize, centering, normalization)
  - Augment with rotations, brightness/contrast, erosion/dilation to handle camera artifacts
  - For real-time use, a small CNN (e.g., 3 conv layers) is often sufficient and fast
  - Export the trained model to `models/digit_classifier.pth` or `models/digit_classifier.h5`

Example (PyTorch training stub):

```bash
# train.py should implement dataset loading and training
python train.py --data data/mnist --output models/digit_classifier.pth
```

---

## Directory Structure

A typical layout for this repository:

- run_solver.py            # entry point for real-time solver
- solver/                  # solver pipeline (grid detection, warping, overlay)
  - detect_grid.py
  - preprocess.py
  - digit_extraction.py
  - recognition.py
  - solver.py
- models/                  # pretrained models (not always included)
  - digit_classifier.pth
- data/                    # example datasets / sample images / videos
- notebooks/               # exploration and training notebooks
- requirements.txt
- README.md

Adjust paths and names according to what's present in the repo.

---

## Troubleshooting & Tips

- Grid not detected:
  - Improve lighting, increase contrast, remove reflections.
  - Move the camera further away or change angle to make grid more square.
  - Tweak thresholding / contour area heuristics in detection code.

- Wrong digit predictions:
  - Retrain classifier with images closer to how the camera captures digits (same preprocessing).
  - Add augmentation for camera noise, blur, occlusion.

- Sluggish performance:
  - Reduce frame size before processing.
  - Use a lighter model or run inference on a GPU.
  - Skip solving every frame (solve once on detection and update overlay until grid changes).

- Calibration:
  - Add a toggle to freeze on a detected grid so you can fine-tune parameters and verify results.

---

## Contributing

Contributions are welcome. Recommended workflow:

1. Fork the repo
2. Create a branch: `git checkout -b feat-description`
3. Make changes and add tests / notebooks if relevant
4. Open a Pull Request describing your changes

Please add reproducible examples and sample videos if you add or change detection/recognition logic.

---

## License

This project is provided under the MIT License. See LICENSE file for details.

---

## Acknowledgements

- OpenCV for core image processing primitives
- MNIST and other public datasets for digit recognition baselines
- Many online tutorials demonstrating Sudoku grid detection and perspective warping

If you use parts of this project in published work, please cite appropriately.
