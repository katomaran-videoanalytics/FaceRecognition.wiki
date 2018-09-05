**METHOD EMPLOYED**

deep learning



**CNN**

Our network architecture for face recognition is based on ResNet-34 based on deep residual learning for image recognition (https://arxiv.org/abs/1512.03385)not opening


 **DETAILS OF THE CNN**

**The network itself was trained by Davis King on a dataset of ~3 million images**: On the Labeled Faces in the Wild (LFW) dataset the network compares to other state-of-the-art methods, reaching 99.38% accuracy.(http://vis-www.cs.umass.edu/lfw/)

**TRAINING**


TRAINING THE NETWORK IS DONE BY TRIPLETS


IT WILL CHECK THE EMBEDDINGS(128) OF THE POSITIVE IMAGE AND NEGATIVE IMAGE AND COMPARE WITH THE ANCHOR IMAGE

DEEP RESIDUAL LEARNING FOR IMAGE RECOGNITION (https://arxiv.org/abs/1512.03385)


Before we can recognize faces in images and videos, we first need to quantify the faces in our training set. Keep in mind that we are not actually training a network here — the network has already been trained to create 128-d embeddings on a dataset of ~3 million images

**CLASSIFICATION**


Then, during classification, we can use a simple k-NN model + votes to make the final face classification.


**DOUBTS**:
 WHETHER THE FACE ARE ALIGNED OR NOT DURING CREATING THE EMBEDDING?