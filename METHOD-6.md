**METHOD**

facial recognition system in Python using OpenFace and dlib


**FINDING THE FACES**

USING Histogram of Oriented Gradients
BY making the image black and white


**HOG METHOD**:

 to detect faces: how dark the current pixel is compared to the pixels directly surrounding it. Then we want to draw an arrow showing in which direction the image is getting darker.If you repeat that process for every single pixel in the image, you end up with every pixel being replaced by an arrow. These arrows are called gradients and they show the flow from light to dark across the entire image
break up the image into small squares of 16x16 pixels each(https://gist.github.com/ageitgey/1c1cb1c60ace321868f7410d48c228e1)

**posing and projecting face**

(turned different directions look):face land mark estimation is done by (http://www.csc.kth.se/~vahidk/papers/KazemiCVPR14.pdf)landmark on facial

 the image is centered as best as possible by using (affine transformations)
https://gist.github.com/ageitgey/82d0ea0fdb56dc93cb9b716e7ceb364b

**train Deep convolution Neural Network**

we are going to train it to generate 128 measurements for each face using triplet function


encoding our face image 
this is done by openface already . w can use directly
https://github.com/cmusatyalab/openface/tree/master/models/openface
So all we need to do ourselves is run our face images through their pre-trained network to get the 128 measurements for each face
(https://gist.github.com/ageitgey/ddbae3b209b6344a458fa41a3cf75719)


**CLASSIFICATION**

 SVM classifier






