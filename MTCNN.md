**METHOD**

It uses 3 steps and one neural network for each

at first it predicts potential face positions and their bounding boxes like an attention network in Faster R-CNN


The result of this step is a large number of face detections and lots of false detections. The second part uses images and outputs of the first prediction

It makes a refinement of the result to eliminate most of false detections and aggregate bounding boxes. The last part refines even more the predictions and adds facial landmarks predictions

**IMPLEMENTATION**

see the link for implementation (https://medium.com/wassa/modern-face-detection-based-on-deep-learning-using-python-and-mxnet-5e6377f22674)

https://github.com/pangyupo/mxnet_mtcnn_face_detection