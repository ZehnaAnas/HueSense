# 🎨 HueSense – Real-Time Colour Detection

HueSense is a real-time colour detection application built using **Python and OpenCV**. It uses HSV colour segmentation to identify specific colours in live webcam footage and highlights detected regions using bounding boxes.

The project explores fundamental computer vision concepts, including image processing, colour space conversion, thresholding, and object localisation.

## ✨ Features

- 📷 Real-time webcam video capture.
- 🎨 Colour detection using HSV colour segmentation.
- 🎯 Customisable HSV colour ranges.
- 🟩 Automatic bounding box generation around detected colour regions.
- 🖥️ Live video feed and binary mask visualisation.
- ⚡ Real-time image processing using OpenCV.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Image processing and computer vision |
| NumPy | Array manipulation and numerical operations |
| Pillow (PIL) | Image processing and bounding box extraction |

## 📁 Project Structure

```text
HueSense/
│
├── main.py          # Main application and webcam processing
├── util.py          # HSV colour range utility functions
├── requirements.txt # Project dependencies
├── LICENSE          # Copyright and usage restrictions
└── README.md        # Project documentation
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/ZehnaAnas/huesense-opencv.git
```

### 2. Navigate to the project directory

```bash
cd huesense-opencv
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install them manually:

```bash
pip install opencv-python numpy Pillow
```

### 6. Run the application

```bash
python main.py
```

Ensure that your webcam is connected and accessible.

Press **Q** to exit the application.

## 🧠 How It Works

HueSense follows a simple computer vision pipeline to detect and highlight specific colours.

1. **Video Capture:** Captures live video frames using OpenCV's `VideoCapture()`.

2. **Colour Space Conversion:** Converts each frame from BGR to HSV colour space using `cv2.cvtColor()`.

3. **HSV Thresholding:** Defines lower and upper HSV boundaries for the target colour.

4. **Mask Generation:** Uses `cv2.inRange()` to generate a binary mask containing pixels within the specified colour range.

5. **Bounding Box Extraction:** Uses Pillow's `getbbox()` to identify the smallest rectangular region containing the detected pixels.

6. **Visualisation:** Draws a bounding box around the detected colour region using `cv2.rectangle()`.

## 🎨 Colour Configuration

The target colour can be customised by changing the BGR colour value in `main.py`.

Example:

```python
yellow = [0, 255, 255]
```

The `get_limits()` utility function converts the target colour into HSV and calculates its lower and upper detection boundaries.

This allows the application to detect different colours by adjusting the input colour.

## 🔒 License & Usage

Copyright © 2026 Zehna. All Rights Reserved.

This repository is publicly available for viewing and educational reference purposes only.

No permission is granted to copy, modify, distribute, or reuse any part of this source code without prior written permission from the copyright owner.

See the `LICENSE` file for details.
