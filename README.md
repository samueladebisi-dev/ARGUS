<div align="center">

<h1>ARGUS</h1>

<p><strong>Point your webcam at the world. ARGUS tells you what it sees.</strong></p>

<p>A small Python program that watches your webcam live and draws a green box around everyday objects, with a name and a score for each one.</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Model-YOLOv8-00FFFF" alt="YOLOv8">
  <img src="https://img.shields.io/badge/OpenCV-video-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
</p>

</div>

![ARGUS finding a chair and a book](screenshot.png)

---

## What is ARGUS?

ARGUS is an **object detector**. It looks at what your webcam sees and answers two questions about every object it finds:

- **What is it?** For example, `chair` or `book`.
- **Where is it?** It draws a green box around it.

Next to each box it prints a number between 0 and 1. That is the **confidence score**, which is how sure ARGUS is. `0.90` means very sure. `0.30` means "maybe".

In the picture above, ARGUS found a chair (`0.37`) and a book (`0.28`). The scores are low because the book is tilted and the room is dim. That is normal for a small, fast model: it is good at finding things, but it is not always certain.

The whole program is one short file, [`object_detection.py`](object_detection.py), about 40 lines long, so it is a friendly place to start learning computer vision.

## How it works

ARGUS repeats these steps many times every second:

1. **Grab a picture** (a "frame") from your webcam. OpenCV does this.
2. **Ask the model** what is in the picture. The model is YOLOv8, from a library called Ultralytics.
3. **Draw the answers.** For each object, ARGUS draws a green box and writes the name and score above it.
4. **Show the picture** in a window. Because this happens over and over, you see a live video with boxes that follow the objects around.

```mermaid
flowchart LR
    A[Webcam] --> B[Frame<br/>OpenCV]
    B --> C[YOLOv8 model<br/>finds objects]
    C --> D[Boxes, names<br/>and scores]
    D --> E[Draw on the picture]
    E --> F[Live window]
    F -->|next frame| A
```

## What can it recognise?

The model that comes with ARGUS, `yolov8n.pt`, knows **80 everyday things**: people, chairs, books, cups, laptops, phones, bottles, cars, cats, dogs and more. It was trained by the YOLO team on a famous picture collection called COCO. ARGUS did not train it.

The `n` in `yolov8n` means "nano": the smallest and fastest size. It runs on an ordinary laptop, with some loss of accuracy compared with bigger models.

## Quick start

You need:

- Python 3.10 or newer (tested on Python 3.13)
- `pip` (it comes with Python)
- Git
- A working webcam

### 1. Download the project

```bash
git clone https://github.com/samueladebisi-dev/ARGUS.git
cd ARGUS
```

### 2. Make a virtual environment

A virtual environment keeps this project's packages away from your other Python projects.

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install what ARGUS needs

```bash
pip install ultralytics opencv-python
```

This also installs PyTorch, the engine the model runs on, so it is a big download (a few hundred megabytes or more). Be patient.

> The repository contains a `requirements.txt` too. It lists exact versions, including PyTorch builds named `+cpu` that a plain `pip install -r requirements.txt` cannot find. The command above is the simpler way to install.

### 4. Run it

```bash
python object_detection.py
```

A window called **YOLO Object Detection** opens with your webcam picture. Hold up a book, a cup or a phone and watch the boxes appear.

**Press `q`** (with the video window selected) to stop.

The first time you run it, the model file `yolov8n.pt` is already in the project folder, so nothing extra is downloaded.

## If something goes wrong

| What you see | What it means |
|---|---|
| `Cannot open webcam` | ARGUS could not find a camera. Plug one in, close other apps that use it (video calls, for example), then try again. |
| `Failed to grab frame` | The camera stopped sending pictures. ARGUS closes. Run it again. |
| It runs but feels slow | The model runs on your computer's processor, so older laptops show fewer pictures per second. |
| It is unsure or misses things | Try more light, hold the object closer, or show it from a clearer angle. |

## Things to know

- **It only knows its 80 things.** An object outside that list may be skipped or given the wrong name.
- **It can be wrong.** A score is a guess, not a promise. Boxes with a score under about 0.25 are not drawn.
- **Only live video.** ARGUS shows the video in a window. It does not save pictures, count objects or follow one object from frame to frame.
- **Webcam number 0.** It uses your computer's first camera. If you have several, change the `0` in `cv2.VideoCapture(0)` inside `object_detection.py`.

## What it is built with

| Part | What it does |
|---|---|
| [Python](https://www.python.org/) | The language the program is written in |
| [OpenCV](https://opencv.org/) | Reads the webcam, draws the boxes, shows the window |
| [Ultralytics YOLOv8](https://docs.ultralytics.com/) | The model that finds the objects |

## Project files

```text
ARGUS/
├── object_detection.py   # The whole program
├── yolov8n.pt            # The ready-made nano model
├── requirements.txt      # Exact package versions
├── screenshot.png        # The picture at the top of this page
├── LICENSE
└── README.md
```

## Ideas for what to build next

- Count how many of each object are on screen.
- Play a sound when a certain object appears.
- Save a picture whenever a person shows up.
- Follow one object as it moves.
- Try a bigger model, such as `yolov8s.pt`, for better accuracy.

## License

ARGUS is released under the [MIT License](LICENSE). The YOLOv8 model and Ultralytics library have their own licence terms, which you can read in the [Ultralytics documentation](https://docs.ultralytics.com/).
