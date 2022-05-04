# Setup:

* Required: Python 3.x
* Install [ZED SDK](https://www.stereolabs.com/developers/release/) onto Jetson Nano
* Libraries: Pyzed (included with ZED SDK install), OpenCV, Pynput, JSON

# Calibrating Fisheye and 1 Zed Camera

Before we can reconstruct anything using this setup, we must first achieve intrinsic matrices and rotation/translation between the fisheye camera and each ZED2 camera. These steps must be repeated for both cameras, individually to save their respective intrinsics and position.

1. Print the [OpenCV Camera Calibration Chessboard](https://github.com/opencv/opencv/blob/4.x/doc/pattern.png) and tape it to something portable and flat (like a binder or clipboard). 
2. Run record_fish_zed.py.
3. Position the chessboard so that it is in the view of both cameras, and press 's' to take a synchronized image from both the fisheye and the ZED.
4. Repeat Step 3 around 20 times with the chessboard in different positions. Press 'q' to close the program.


***


## Scripts Utilized:


