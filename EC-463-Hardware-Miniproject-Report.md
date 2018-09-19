# EC 463 Hardware Miniproject Report 
## Overview 
The objective of this project was to count automobiles, including trucks and bicycles, over time in the areas surrounding Boston University to obtain information regarding vehicle usage. This information will then be useful to devise public policies to reduce pollution levels. 

## Approach 
The approach taken in this project was to make a video of traffic and then use a Raspberry Pi to process it and make it count the number of vehicles. To do this, a Pi-NoIR camera first makes a video recording of traffic at a resolution of 360x240. Secondly, a Raspberry Pi processes the video by converting it into a grayscale. The algorithm then detects the moving vehicles and stores the vehicle count in a file. 

## False detection and false negatives 
• Estimate the system performance with regard to false detection and false negatives.


## Improvements 
• How do you think the system could be improved? (E.g. accuracy, energy)


## Algorithm 
• explain a bit about your chosen algorithm. Chances are you're using library functions--why did you choose them? (Performance, accuracy, ...)
by comparing the frame by frame grayscale

## User-Defined function 
• Whether or not you use a user-defined function, indicate why it was or wasn't a good idea to use
a user-defined function for your code. 