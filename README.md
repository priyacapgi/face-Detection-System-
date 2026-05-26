# Face Detection System

A Python-based face detection system using OpenCV. Detect faces in images or from a live webcam feed, draw bounding boxes, and extend the project for recognition or attendance tracking.

## Features

- Real-time face detection from webcam
- Face detection in static images
- Haar cascade classifier (built into OpenCV)
- Easy to extend with face recognition or logging

## Requirements

- Python 3.9+
- [OpenCV](https://opencv.org/) (`opencv-python`)
- NumPy

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/priyacapgi/face-Detection-System-.git
   cd face-Detection-System-
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv

   # Windows
   .venv\Scripts\activate

   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Webcam (real-time)

```bash
python detect_faces.py
```

Press `q` to quit the video window.

### Single image

```bash
python detect_faces.py --image path/to/photo.jpg
```

Optional: save the annotated result:

```bash
python detect_faces.py --image path/to/photo.jpg --output result.jpg
```

## Project structure

```text
face-Detection-System-/
├── detect_faces.py      # Main detection script
├── requirements.txt     # Python dependencies
├── README.md
├── .gitignore
├── models/              # Optional: custom cascades or ML weights (gitignored)
├── data/                # Sample images (gitignored)
└── output/              # Saved results (gitignored)
```

## How it works

1. Load a Haar cascade XML (included with OpenCV) or a custom model.
2. Convert frames to grayscale for faster detection.
3. Run `detectMultiScale` to find face regions.
4. Draw rectangles around detected faces and display or save the result.

## Optional extensions

- **Face recognition**: add `face_recognition` or a deep-learning model (e.g. dlib, MediaPipe).
- **Attendance system**: log detected faces with timestamps.
- **GPU acceleration**: use OpenCV DNN with pre-trained models for better accuracy.

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Webcam not opening | Check camera permissions; try another index: `--camera 1` |
| No faces detected | Improve lighting; move closer to the camera |
| `ModuleNotFoundError: cv2` | Run `pip install opencv-python` inside your virtual environment |

## License

MIT License — see [LICENSE](LICENSE) if present, or add your preferred license.

## Author

[priyacapgi](https://github.com/priyacapgi)
