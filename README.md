# CV Optical Flow Field

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **Dense Farneback optical flow vector-field and HSV motion-direction visualizer.**

Category: **Motion, Tracking & Physics**

## Features

- Real-time Farneback dense optical flow computation
- Toggle between crisp motion vector arrows and HSV color wheel flow map
- Reports peak and average motion magnitude live

## Installation

```bash
git clone https://github.com/tanayProbo/cv-optical-flow-field.git
cd cv-optical-flow-field
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `v`: Toggle vector arrows / HSV flow view
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
