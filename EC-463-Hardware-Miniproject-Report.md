## Overview 
The objective of this project is to count automobiles, including trucks and bicycles, over time in the areas surrounding Boston University to obtain information regarding vehicle usage. This information will then be useful to devise public policies that reduce the pollution levels and to impose proper traffic regulations.

## Approach 
The approach taken in this project was to make a video of traffic and then use a Raspberry Pi to process it and make it count the number of vehicles. To do this, the Raspbian Jessie operating system was installed in an SD card via Etcher and placed on the Pi. Then, the config and cmdline files on the operating system image were modified, and an empty ssh bash file was created - these changes enabled the SSH connection to the Raspberry Pi, as well as transferring of the files from a computer through SCP. Then the serial number of the Raspberry Pi was obtained (see .serial_number file).
Python was chosen to be the programming language because of the vast online resources and because it is the most intuitive language for this project - this fact makes a great impact on the development speed, which was one of the most important engineering considerations for this project. 

## Algorithm 
The algorithm sets the resolution of the camera to 360x240 at 1 fps. A low resolution and a low frame rate were chosen to reduce the load on the Pi's processor (If the video is of HD quality, the Raspberry Pi CPU takes more than 6 seconds to process one frame).

The Python script employed in this project runs at the booting of the operating system - this is achieved by scheduling the corresponding task in the crontab file. After the Python script is launched, the Pi-NoIR camera makes a 20-second video recording of traffic at 1 frame per second and stores it in a compressed .h264 file. It is assumed that every second the traffic completely changes so that every second the cars are all new. Secondly, the Pi processes the video file with the OpenCV video processing library - in order to detect the cars, a specially trained XML classifier is used, which helps the algorithms to "understand" what is a car and what is not. Finally, the algorithm counts the vehicles and stores their number with the time in a .txt file. Then the data from this file can be, for example, further processed with Google Docs or Excel to generate nice plots - this approach has been taken at the end of the project for the comparison of manual car count and the automatic one.

The algorithm converts the video into grayscale for each frame to reduce the processing load. Then, the library function car_cascade.detectMultiScale is used to detect the incoming cars and green rectangles are drawn in their centroid and are displayed in the video. This library function was used because it served the purpose of detecting cars in an efficient way and it saved coding time. 

(If the video is of HD quality, the Raspberry Pi CPU takes more than 6 seconds to process one frame)

For the convenience, if the user uses an HDMI monitor with the Pi, they can observe the car detection in the live mode on screen:
![](https://pp.userapi.com/c847124/v847124606/f61ec/-YWpArmthzU.jpg)

## User-Defined Functions 
User-defined functions were not employed in the algorithm. This is because the inclusion of user-defined functions would not bring significant benefits to the efficiency of the code, which is rather short and straightforward. For this reason is that only advanced built-in functions were employed. 

## Evaluation of the results
In order to demonstrate the capabilities of the algorithm, we needed a recording with many cars on it. In order to do that, we decided to process a ready video file instead of recording our own. However, since most of the video files run at 30 frames per second, our code could not have processed them directly. So we had to create a separate testing_script.py, which was processing the video on Raspberry pi in such a way that only every 30th frame was counted, so we would look on the video file almost at one frame per second. The results of this testing over a 32-second video file are presented below. It can be seen that there are much more false negatives than false positives: the situation when the algorithms do not detect a present car is much more frequent than detecting something else as a car (false positive).
![](https://pp.userapi.com/c851336/v851336208/8cfe/BN29mOUxwJE.jpg)

## False Detections and False Negatives 
The system's design is prone to false detections. This is because the algorithm is made using the assumption that vehicles will only be recorded once by the 1 fps recording. Therefore, if vehicles are slow they will be counted multiple times, thus inflating the count. And, of course, there are the flaws in the car detection algorithms themselves - after all, machine learning employed in the creation of the XML classifier is not perfect. Sometimes the system also throws false positives, detecting parts of the road as cars. 

## Possible Improvements 
Of course, this system could be improved by using a faster processor or be delegating some of the tasks to the GPU. The resolution and frame rate of the video were limited in order to allow the Raspberry Pi to process it. However, this limited processing speed leads to the assumption that vehicles will only be counted once in the 1 fps recording, thus affecting the reliability of the data collected. So with a better processor, it would be possible to add tracking of the cars in order to prevent the same car from being counted twice. This will reduce the uncertainty caused by multiple vehicle counting. 

## Reference
[1] The XML classifier trained to detect cars used in this project, as well as the rudimentary script for car detection, were found on the following link: https://www.youtube.com/watch?v=IM9hJte4DZY

[2] A project with counting moving objects with OpenCV on Raspberry Pi: https://www.hackster.io/phfbertoleti/counting-objects-in-movement-using-raspberry-pi-opencv-015ba5

[3] A Raspberry Pi camera wiki page with guidelines on how to record video: https://picamera.readthedocs.io/en/release-1.10/recipes1.html

[4] Guidelines on enabling SSH on Raspbian: https://desertbot.io/blog/headless-pi-zero-ssh-access-over-usb-windows

[5] EC463 HArdware Miniproject Wiki: https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki

[6] Guideline on scheduling tasks with Crontab on Raspberry Pi: https://www.raspberrypi.org/documentation/linux/usage/cron.md