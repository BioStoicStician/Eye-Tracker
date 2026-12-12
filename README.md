# Eye-Tracker

> **Status: Archived / Not Maintained (2018)**
> This is an early **2018** TensorFlow / OpenCV eye-tracking prototype preserved strictly for archival and reference purposes. It is no longer actively maintained.

## Overview

A Python desktop eye-tracking application built with **TensorFlow** (`tensorflow-for-poets-2` retrained graph), **OpenCV**, and **Tkinter**:

- `nemesis.py` — Main Tkinter GUI application and tracker launcher.
- `gonojowar.py` — Multithreaded webcam capture and TensorFlow inference pipeline.
- `terminatorV2.py` — Companion process manager GUI to terminate the tracker by PID and view raw logs.
- `start.webm` & `track.webm` — Screen recordings demonstrating the application running.

## Legacy Environment & Notes (2018)

- Built on Linux with **Python 3**, **TensorFlow 1.x** (`tensorflow-for-poets-2`), **OpenCV (`cv2`)**, and **Tkinter**.
- Pre-trained model weights (`retrained_graph.pb`) are not included in this repository, and local Linux directory paths in the scripts reflect the original 2018 environment.

## Author

**Sakib Abrar Hossain** — [biostoicstician.github.io](https://biostoicstician.github.io/)
