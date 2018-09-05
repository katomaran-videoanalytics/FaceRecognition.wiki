**METHODS EMPLOYED**
Deep face recognition with Keras, Dlib and OpenCV:


approch by facenet using 128 embedding vector(https://arxiv.org/abs/1503.03832) with modification by openface based on 6 th method. keras for implementing cnn.

**CNN**

model:nn4.small2

param:3733968


**INPUT**
preprocessing:

input images are aligned by opencv and DLib

**CNN ARCHITECTURE AND TRAINING**

nn4.small2

This  uses a Keras implementation of that model whose definition was taken from the Keras-OpenFace project.

it’s only useful to know that there is a fully connected layer with 128 hidden units followed by an L2 normalization layer on top of the convolutional base.These two top layers are referred to as the embedding layer from which the 128-dimensional embedding vectors can be obtained.


model:(https://github.com/krasserm/face-recognition/blob/master/model.py)
The OpenFace project provides pre-trained models that were trained with the public face recognition datasets FaceScrub and CASIA-WebFace. The Keras-OpenFace project converted the weights of the pre-trained nn4.small2.v1 model to CSV files which were then converted here to a binary format that can be loaded by Keras with load_weights



**custom dataset**:

dataset: consists of 100 face images of 10 identities.

**alignment**:
its done by Dlib for face detection 

opencv for  image transformation and cropping to produce aligned 96x96 RGB face images.

Let’s implement face detection, transformation and cropping as align_image function for later reuse

align method1 process

**embedding vectors**:

Embedding vectors can now be calculated by feeding the aligned and scaled images into the pre-trained network

by triplet loss function


**distance thershold**:
To find the optimal value for τ, the face verification performance must be evaluated on a range of distance threshold values. At a given threshold, all possible embedding vector pairs are classified as either same identity or different identity and compared to the ground truth. Since we’re dealing with skewed classes (much more negative pairs than positive pairs), we use the F1 score as evaluation metric instead of accuracy.



**face recognition**:

Given an estimate of the distance threshold τ, face recognition is now as simple as calculating the distances between an input embedding vector and all embedding vectors in a database. 

he input is assigned the label (i.e. identity) of the database entry with the smallest distance if it is less than τ or label unknown otherwise. 
This procedure can also scale to large databases as it can be easily parallelized. 

A more robust approach is to label the input using the top k scoring entries in the database which is essentially KNN classification with a Euclidean distance metric.

Alternatively, a linear support vector machine (SVM) can be trained with the database entries and used to classify

The KNN classifier achieves an accuracy of 96% on the test set, the SVM classifier 98%.

**Classification results should actually be checked whether (a subset of) the database entries of the predicted identity have a distance less than τ, otherwise one should assign an unknown label. This step is skipped here but can be easily added**.






 
