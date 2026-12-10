# License Plate Recognition (OpenCV + EasyOCR)

A Python computer vision script that detects rectangular license plate regions using OpenCV edge and contour detection, extracts text with EasyOCR, annotates detected plates, and logs results with timestamps to `detected_plates.csv`. It supports both single-image analysis and live webcam video.

## Features
- **Image Preprocessing:** Converts frames to grayscale, applies bilateral filtering to reduce noise, and runs Canny edge detection.
- **Contour-Based Localization:** Extracts top contours and filters for four-sided polygon approximations (`approxPolyDP`).
- **OCR Recognition:** Uses `easyocr` (`en`) to read text from the cropped plate region.
- **Visualization & Logging:** Displays cropped and annotated images via Matplotlib (or real-time OpenCV windows for video) and appends `Timestamp` and `Plate Number` rows to `detected_plates.csv`.

## Project Structure
```text
├── license_plate_detector.py   # Main script (rename from your .py file as needed)
├── requirements.txt            # Python dependencies
├── .gitignore                  # Ignored files and generated outputs
└── README.md                   # Project documentation
