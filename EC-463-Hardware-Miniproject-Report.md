# EC 463 Hardware Miniproject Report 
## Overview 
The objective of this project is to count automobiles, including trucks and bicycles, over time in the areas surrounding Boston University to obtain information regarding vehicle usage. This information will then be useful to devise public policies that reduce pollution levels. 

## Approach 
The approach taken in this project was to make a video of traffic and then use a Raspberry Pi to process it and make it count the number of vehicles. To do this, the operating system Raspbian was installed in an SD card and placed in the Pi. Then, an SSH client was installed in our computer. Python was chosen to be the programming language because of the vast online resources and because it is the most intuitive language for this project. 

Firstly, the Pi-NoIR camera makes a video recording of traffic. Secondly, the Pi processes the video file and the algorithm then detects the moving vehicles and counts them. Finally, the algorithm stores the vehicle count in a file. 

## Algorithm 
• explain a bit about your chosen algorithm. Chances are you're using library functions--why did you choose them? (Performance, accuracy, ...)

The algorithm sets the resolution of the camera to 360x240 at 1 fps. A low resolution and a low frame rate were chosen to reduce the load on the Pi's processor. Then, the algorithm orders the camera to take a 20 seconds video of the traffic and saves the file. 

The algorithm converts the video into grayscale for each frame to reduce the processing load. Then, the library function car_cascade.detectMultiScale is used to detect the incoming cars and green rectangles are drawn in their centroid and are displayed in the video. This library function was used because it served the purpose of detecting cars in an efficient way and it saved coding time. 
 
To count the vehicles, two lines were plotted in the video: an entrance line and an exit line. The rationale behind this is that whenever a car object crosses either the entrance or exit line, a vehicle will be counted. It is worth noting that if a particular object crosses the entrance line, it will be only be counted once (crossing the exit line will not produce another count). 

## User-Defined Functions 
• Whether or not you use a user-defined function, indicate why it was or wasn't a good idea to use
a user-defined function for your code. 

User-defined functions employed were not employed in the algorithm. This is because the inclusion of user-defined functions would not bring signifciant benefits to the efficiency of the code. For this reason is that only built-in functions were employed. 

## False Detections and False Negatives 
• Estimate the system performance with regard to false detection and false negatives.


## Improvements 
• How do you think the system could be improved? (E.g. accuracy, energy)