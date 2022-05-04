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
5. Run calcRT.py, changing the image file location folders as needed as inputs into the script. This will write a JSON file with the best Rotation and Translation approximation between the fisheye and 1 ZED camera. 


***


## Scripts Utilized:
* record_fish_zed.py - allows for synchronized calls to capture from fisheye camera and ZED2 camera
* calibration.py - script to capture images on the fisheye camera
* CalibrationHelpers.py - helper functions for capturing images using the fisheye
* zed_capture.py - script to capture images and pointclouds on the ZED2 camera
* zed_spatial_map.py - script that capures a fused point cloud on the ZED2 camera


### calibration.py

To set the directory where the calibration images from the fisheye will save to, change the parameter inside line 11 to the name of the folder:
In our example, "data" is the folder images are saved to. It is recommended to choose a different name for your fisheye images from your ZED images in order to effectively parse through them.

`CalibrationHelpers.CaptureImages('calib_fish')` 

### zed_capture.py

Within _save_sbs_image_, change the directory the images from the ZED are saved to by changing the first portion of the opencv imwrite call. 

In our example, "calib_zed" is the directory that is being saved to.

` cv2.imwrite("calib_zed"+'/'+filename, image_cv_left)`

### zed_spatial_map.py:

Constructs a Spatial Map Fused point Cloud and saves Zed Rotation and Translation Matrices at that timestamp. Click S on the image viewer to start saving a fused point cloud. A second click of S will stop saving the fused point cloud and write the point cloud to a .ply file. Q to Exit the program. Point Cloud and JSON with R_T Matrices is saved in same directory program is run from. Modify save paths on line 145-150.

### record_fish_zed.py:
Record both Fisheye and Zed data simulatenously. Run by clicking S on the viewer to begin capturing data, and click S again to stop and save data. Q to exit both programs. 


