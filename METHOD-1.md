input:center alignment of images based on location of eyes and bottom lips
dlib face landmark predictor are used to localize and represent salient region of face 
    Eyes
    Eyebrows
    Nose
    Mouth
    Jawline


    Step #1: Localize the face in the image.
    Step #2: Detect the key facial structures on the face ROI.


These annotations are part of the 68 point iBUG 300-W dataset which the dlib facial landmark predictor was trained on.

It’s important to note that other flavors of facial landmark detectors exist, including the 194 point model that can be trained on the HELEN dataset.

aligned faces input 96 X 96
it will skip if the image contains multi faces
find the largest face and align it to center
crop-dimensional=180 

create embeddings:  These embeddings can then be used as input to a classification

cnn:
Inception Resnet V1
create a file to download the weight of model 
transfer learning:(https://cs231n.github.io/transfer-learning/)

New dataset is small but very different from the original dataset. Since the data is small, it is likely best to only train a linear classifier. Since the dataset is very different, it might not be best to train the classifier form the top of the network, which contains more dataset-specific features. Instead, it might work better to train the SVM classifier from activations somewhere earlier in the networ


data manipulation:
param random_brightness: 
param random_flip:
:param random_flip: Random Flip image
:param random_brightness: Apply random brightness transform to image
:param random_contrast: Apply random contrast transform to image 


train a classifier:
batch size :128
it returns a 128 dimensional embedding for each image 
after these embeddings are created, we will use them as feature inputs into a scikit-learn’s SVM classifier to train on each identity.Identities with less than 10 images will be dropped.

param split_ratio: Ratio to split train/test datase
it store the train and test set in list


deep convolutional networks:
Inception Resnet V1

