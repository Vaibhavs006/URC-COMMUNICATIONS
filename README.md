 URC-COMMUNICATIONS
--
## Project Overview

This is a **University Rover Challenge (URC)** camera streaming system for the **Tara rover**. It transmits live video feeds between a **Jetson Nano** (on the rover) and **base station** laptops over a local network using **WebSocket** connections and **OpenCV**.

## Architecture

### Two-tier streaming pipeline

1. **Sender scripts** (run on **Jetson/Rover** at `192.168.0.5`): Capture frames from USB cameras via OpenCV, encode as base64 JPEG, and broadcast over WebSocket.
2. **Receiver / UI scripts** (run on **Base Station**): Connect to sender WebSocket ports, decode frames, and display them.

### Key data flow

```
[USB Camera] → cv2.VideoCapture → JPEG encode → base64 → WebSocket → base64 decode → cv2.imdecode → display/re-broadcast
```

All frames are transmitted as JSON: `{"camera": <idx>, "image": "<base64-jpeg>"}`.

### Port allocation (sender → receiver)

| Camera        | Sender Port (Jetson) | Broadcast Port (roverUI) |
|---------------|---------------------|--------------------------|
| Front View    | 8765                | 9001                     |
| Rear View     | 8766                | 9002                     |
| Top View      | 8767                | 9003                     |
| Arm Camera    | 8768                | 9004                     |
| ZED RGB       | 8769                | 9005                     |
| ZED Depth     | 8770                | 9006                     |
| Extra Camera  | 8771                | 9007                     |
| Health Check  | —                   | 9000                     |

## Key Files

- **`RoverCam.py`** — Multi-camera sender (grayscale, cameras 0 & 2). Runs on Jetson.
- **`CAM/source cam color.py`** — Multi-camera sender (color, up to 5 cameras). Runs on Jetson. Primary production sender.
- **`CAM/source Grayscale .py`** — Multi-camera sender (grayscale). Runs on Jetson.
- **`CAM/webcam1.py`, `webcam2.py`, `webcam3.py`** — Simple single-camera senders (ports 8765–8767, camera indices 1–3). Raw base64 without JSON wrapping.
- **`CAM/run_all.py`** — Launcher that spawns `webcam1-3.py` as subprocesses.
- **`CAM/roverUI.py`** — **Main base station app**. Acts as a WebSocket relay (receives from Jetson senders, re-broadcasts to browser clients) AND serves an embedded React-like HTML UI on HTTP port `8080`.
- **`CAM/test.py`** — Lightweight OpenCV receiver for 2 cameras; displays side-by-side with `cv2.imshow`.

## Conventions & Patterns

### CameraStreamer class pattern
All sender scripts use a `CameraStreamer` class with this structure:
- `__init__(cam_idx, port, width=320, height=240, quality=50)` — cam_idx is the `/dev/video*` index (typically even numbers: 0, 2, 4, 6, 8)
- `init_camera()` → `process_frame(frame)` → `broadcast_frames()` → `start_server()`
- Cameras are always bound to `0.0.0.0`; quality defaults to JPEG quality 50

### Color vs Grayscale
- `source cam color.py` keeps BGR frames as-is (color)
- `source Grayscale .py` and `RoverCam.py` convert to grayscale via `cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)`
- `roverUI.py` re-decodes with `cv2.IMREAD_COLOR` and re-encodes at quality 85 for browser display

### Network assumptions
- Rover Jetson IP is hardcoded as `192.168.0.5` in receiver scripts
- All scripts bind senders to `0.0.0.0`
- **Always update IP addresses** in receiver scripts when the network changes

## Running the System

```bash
# On Jetson (Rover) — start camera senders:
python3 "CAM/source cam color.py"     # color mode, 5 cameras

# On Base Station — start the UI relay + web dashboard:
python3 CAM/roverUI.py
# Then open http://<base-station-ip>:8080 in a browser

# Alternative: simple OpenCV receiver
python3 CAM/test.py
```

## Dependencies

Python 3 with: `opencv-python` (`cv2`), `websockets`, `numpy`. No `requirements.txt` exists — install manually:
```bash
pip install opencv-python websockets numpy
```

## Known Issues / Gotchas

- **Indentation errors**: `RoverCam.py` and `CAM/source Grayscale .py` have broken indentation in `handler()` and `init_camera()` — fix before running.
- **Filenames with spaces**: `source cam color.py`, `source Grayscale .py`, and `Rover CamFeed` have spaces — always quote paths.
- `webcam1-3.py` send **raw base64** (no JSON wrapper), which is incompatible with `roverUI.py`'s JSON parser. They are standalone demo scripts.
- Camera indices are hardware-dependent (even numbers on Linux USB: 0, 2, 4, 6, 8). Verify with `ls /dev/video*` on the Jetson.
- No tests or CI exist. Validation is manual — run senders, then receivers.
