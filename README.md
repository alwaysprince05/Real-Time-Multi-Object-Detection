# Real-Time Multi-Object Detection HUD

This project runs real-time object detection on webcam input using YOLOv8 and OpenCV, then renders a HUD-style overlay with bounding boxes, labels, confidence scores, FPS, and inference timing.

## Features
- Real-time multi-object detection with YOLOv8
- Live webcam processing with OpenCV
- Class labels and confidence scores on each detection
- FPS and inference latency overlay
- HUD-style visual effects (frame border, scan line, crosshair)

## Project Structure
- `main.py`: main detection loop and HUD rendering
- `yolov8n.pt`: YOLOv8 nano model weights used by the app
- `LICENSE`: project license

## Requirements
- Python 3.9+
- Webcam connected and available to OpenCV

Install dependencies:

```bash
pip install opencv-python ultralytics numpy
```

## Run

```bash
python main.py
```

Press `Esc` to close the app window.

## Notes
- The application uses `yolov8n.pt` from this repository.
- Update thresholds, colors, and rendering behavior in `main.py` to customize the HUD.
