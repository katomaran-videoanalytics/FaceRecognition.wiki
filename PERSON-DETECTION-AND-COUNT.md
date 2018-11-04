OBJECT DETECTION AND TRACKING:

OBJECT DETECTION:

When we apply object detection we are determining where in an image/frame an object is.

OBJECT TRACKING:

An object tracker, on the other hand, will accept the input (x, y)-coordinates of where an object is in an image and will:

   1. Assign a unique ID to that particular object
   2. Track the object as it moves around a video stream, predicting the new object location in the next frame based on various attributes of the frame (gradient, optical flow, etc.) object tracking algorithms include MedianFlow, MOSSE, GOTURN, kernalized correlation filters, and discriminative correlation filters, 

OBJECT TRACKING ALGORITHM USED:"centroid tracking "


REFERED LINKS:
https://www.pyimagesearch.com/2018/07/23/simple-object-tracking-with-opencv/

https://www.pyimagesearch.com/2018/08/13/opencv-people-counter/

