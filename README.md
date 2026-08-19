# 🎾 Padel/Tennis Performance Analytics & 2D Tactical Minimap System

An end-to-end AI video analytics pipeline for Padel & Tennis matches using YOLOv8, ByteTrack, and Supervision. Features real-time spatial player tracking with quadrant-locked IDs, motion heatmaps, movement traces, and a 2D top-down tactical minimap projected via Homography transformation.

---

### 🌟 Key Features
* **Object Detection & Tracking:** Utilizes **YOLOv8** for real-time human detection paired with **ByteTrack** for multi-object tracking.
* **Spatial Player ID Mapping:** Implements spatial quadrant logic to dynamically assign and lock consistent Player IDs (`Player #1` to `Player #4`) despite occlusions or camera cuts.
* **Heatmap & Motion Traces:** Generates real-time court coverage heatmaps and movement line-traces for tactical analysis.
* **2D Tactical Minimap (Homography):** Applies OpenCV **Perspective Transformation Matrix** to convert 3D camera angles into a 2D top-down tactical minimap overlay.

---

### 🛠️ Tech Stack
* **Language:** Python 3.12
* **Deep Learning Framework:** Ultralytics YOLOv8 (`yolov8m.pt`)
* **Computer Vision Tools:** Supervision Framework, OpenCV, NumPy
* **Environment:** Google Colab (T4 GPU Accelerated)
