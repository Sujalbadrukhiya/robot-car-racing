# Robot Car Racing

An autonomous robot car built with Python, OpenCV, and LiDAR for camera-based line following and obstacle detection.

## Features
- Black-line detection and tracking using OpenCV.
- Line position and orientation estimation for steering.
- Differential motor control for directional adjustments.
- LiDAR-based front-obstacle detection.
- Automatic stopping when an obstacle is detected within 600 mm.

## Technologies
- Python
- OpenCV
- NumPy
- Raspberry Pi
- RPLIDAR
- GPIO Zero

## How It Works
The camera captures the track and OpenCV processes the images to detect the black line and estimate its position and orientation. The robot adjusts its left and right motor speeds to follow the line.

LiDAR measures the distance to obstacles in front of the robot. When an obstacle is detected within the configured 600 mm threshold, the motors stop.
