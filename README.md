# My Face Recognizer

My Face Recognizer is a personalized face-recognition project that learns one user's face and marks other faces as unknown. It uses OpenCV's Haar Cascade detector and LBPH face recognizer.

## Highlights

- Collects face samples from a webcam.
- Trains an LBPH model on the collected face images.
- Detects whether the live webcam face matches the trained user.
- Shows green boxes for the recognized user and red boxes for unknown faces.
- Saves recognized captures with timestamps.
- Supports retraining from the live detection flow.
- Designed as a beginner-friendly computer vision project.

## Tech Stack

| Area | Tools |
| --- | --- |
| Language | Python |
| Computer vision | OpenCV |
| Recognition | LBPH Face Recognizer |
| Data | Local image samples |

## Project Structure

```text
my-face-recognizer/
├── collect_faces.py       # Capture training images from webcam
├── train_and_detect.py    # Train/load the model and run recognition
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9+
- Webcam access

### Installation

```bash
git clone https://github.com/rs9313399-dot/my-face-recognizer.git
cd my-face-recognizer
python -m venv .venv
.venv\Scripts\activate
pip install opencv-contrib-python numpy
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

## Usage

### 1. Collect face samples

```bash
python collect_faces.py
```

This creates local training images in:

```text
my_face_data/
```

### 2. Train and run recognition

```bash
python train_and_detect.py
```

The script trains a model if one does not exist, then starts webcam recognition.

## Controls

| Key | Action |
| --- | --- |
| `Q` | Quit |
| `S` | Save a manual capture |
| `R` | Retrain the face model |

## Output

- Training images: `my_face_data/`
- Trained model: `my_face_model.yml`
- Saved detections: `captured_faces/`

## Privacy Note

Face images and trained models are biometric data. Keep generated folders private and avoid committing personal face datasets to public repositories.

## Author

Built by [Ratnesh Singh](https://github.com/rs9313399-dot).

