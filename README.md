# Lane Change Detection System

A classical **computer vision** pipeline that detects road lane markings in dashcam footage and **recognizes when the vehicle changes lanes**, labelling each change as left or right. It's built with **OpenCV** using edge detection and the Hough transform, with no deep learning, and adds temporal smoothing so it stays stable through traffic, shadows and worn paint.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## Demo

![Lane change detection demo](demo/preview.gif)

*A 12-second preview: the system tracks both lane lines and flags a right lane change.*

**Full demo video (4 minutes, 720p):** [`demo/lane_change_demo.mp4`](demo/lane_change_demo.mp4). On that page, click **View raw** to download or play it.

In the 4-minute demo, the system detected **13 lane changes: 6 left and 7 right**.

## What you see in the output

| On screen | Meaning |
|---|---|
| **Blue line** | Left lane boundary (solid divider) |
| **Green line** | Right lane boundary (dashed centre markings) |
| **Green fill** | The current lane. It turns **red** at the moment a lane change is detected |
| **"LANE CHANGE LEFT / RIGHT" banner** | Shown for about 1.5 s after each confirmed change |
| **Counter box** (top right) | Total lane changes, split into left and right |
| **Status** (top left) | `DETECTED` = found this frame · `HELD (Xs)` = reusing the last good line while markings are hidden · `LOST` = gave up after too long |
| **Offset bar** (bottom) | How far the car is from the lane centre. It turns **orange** past the lane-change threshold |

## How it works

```
Frame ─► Grayscale ─► Gaussian blur ─► Canny edges
                                          │
                 ┌────────────────────────┴────────────────────────┐
           Left ROI (solid line)                          Right ROI (dashed line)
           strict Hough transform                          relaxed Hough transform
                 │                                                  │
           slope filter + length-weighted line fit          slope filter + length-weighted line fit
                 │                                                  │
           LaneSmoother (EMA + hold)                         LaneSmoother (EMA + hold)
                 └────────────────────────┬────────────────────────┘
                                          ▼
                       LaneChangeDetector (offset from lane centre)
                                          ▼
                          Annotated frame (overlay + HUD)
```

1. **Edge detection**: grayscale, a 5×5 Gaussian blur, then Canny edges (thresholds 30 / 100).
2. **Two separate regions of interest**: the left and right lane markings look different (solid vs dashed), so each side gets its own trapezoid ROI and its own **Hough transform** settings. The right side uses relaxed settings so that short dashes still count.
3. **Line fitting**: segments with implausible slopes are thrown away (|slope| outside 0.3 to 5.0, or the wrong sign for that side). The rest are averaged, **weighted by segment length**, into a single line per side.
4. **Temporal smoothing** (`LaneSmoother`):
   - An **exponential moving average** (α = 0.15) stops the lines from jittering between frames.
   - If the markings disappear (covered by a car, faded paint), the last good line is **held** for up to 45 frames before being marked `LOST`.
   - Weak detections, with a total segment length under 50 px, are ignored.
5. **Lane change detection** (`LaneChangeDetector`):
   - Measures the **offset** between the centre of the lane and the centre of the image (the car).
   - A change is confirmed only if the offset stays beyond **±120 px**, in the **same direction**, for **12 frames in a row**. One frame back near the centre cancels it, which filters out bumps and curves.
   - After a confirmed change there is a **90-frame cooldown**, so the same manoeuvre isn't counted twice.

## Getting started

### Option 1: Google Colab (as originally built)

1. Upload your dashcam video to Google Drive as `MyDrive/Carvideo.mp4`.
2. Open `lane_change_detection.ipynb` in [Google Colab](https://colab.research.google.com/).
3. Run all cells. Approve the Drive mount when asked.
4. The notebook shows a preview grid (original vs detected frames), then writes the annotated video to `MyDrive/Carvideo_smoothed_lanes.mp4` and prints a lane-change summary.

### Option 2: Run locally

```bash
git clone https://github.com/Abdull-Moizz/Lane-Change-Detection.git
cd Lane-Change-Detection
pip install -r requirements.txt
jupyter notebook lane_change_detection.ipynb
```

Then make two edits in the notebook:
- Delete the two `drive.mount(...)` lines (they only work in Colab).
- Set `video_path` and `output_path` to files on your machine.

### Configuration

All tuning values are in the `P` dictionary at the top of the main cell:

| Parameter | Default | Effect |
|---|---|---|
| `SEGMENT_START_SEC` / `SEGMENT_END_SEC` | 60 / 300 | Which part of the video to process |
| `canny_low` / `canny_high` | 30 / 100 | Edge sensitivity |
| `L_*` / `R_*` ROI fractions | — | Shape of the left and right search regions, as fractions of the frame |
| `ema_alpha` | 0.15 | Smoothing: lower is steadier, higher reacts faster |
| `max_hold_frames` | 45 | How long to keep a line while the markings are hidden |
| `lc_offset_thresh` | 120 px | How far off-centre counts as changing lanes |
| `min_lc_frames` | 12 | Consecutive frames needed to confirm a change |
| `lc_cooldown_frames` | 90 | Frames to wait before detecting the next change |

## Project structure

```
Lane-Change-Detection/
├── lane_change_detection.ipynb   # Full pipeline: detection, smoothing, lane-change logic, rendering
├── requirements.txt
└── demo/
    ├── lane_change_demo.mp4      # 4-minute annotated output (720p, H.264)
    └── preview.gif               # 12-second preview used in this README
```

## Limitations and future work

- Tuned for one camera position and road type. Other dashcams will need different ROI and threshold values.
- Straight-line fitting struggles on sharp curves. A polynomial fit or a bird's-eye perspective transform would handle them better.
- Night driving, rain and heavy traffic reduce detection quality.
- The banner arrows render as `???` because OpenCV's `putText` can't draw Unicode characters.
- A deep-learning lane detector (for example LaneNet or Ultra-Fast-Lane-Detection) could replace the Hough stage.

## Tech stack

Python · OpenCV (Canny, HoughLinesP, drawing) · NumPy · Matplotlib · Google Colab

## Author

**Abdul Moiz**: [GitHub](https://github.com/Abdull-Moizz) · [LinkedIn](https://www.linkedin.com/in/abdul-moiz-333027374/)
