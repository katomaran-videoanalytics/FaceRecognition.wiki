**input**:center alignment of images based on location of eyes and bottom lips is done by
dlib face landmark predictor are used to localize and represent salient region of face 



    Eyes
    Eyebrows
    Nose
    Mouth
    Jawline


    Step #1: Localize the face in the image.
    Step #2: Detect the key facial structures on the face ROI.

**FACIAL LAND MARK DETECTOR**:


These annotations are part of the 68 point iBUG 300-W dataset which the dlib facial landmark predictor was trained on.


THERE IS ANOTHER ALTERNATE EXTRA:


It’s important to note that other flavors of facial landmark detectors exist, including the 194 point model that can be trained on the HELEN dataset.

**PROCESS OF ALIGNMENT**:

crop-dimensional of faces from the input image = 180 (thumbnail = cv2.warpAffine(rgbImg, H, (imgDim, imgDim)))

find the largest face and align the face to center

it will skip if the image contains multi faces

aligned faces input 96 X 96

**create embeddings**:  These embeddings can then be used as input to a classification


**as side by side parallel process**


**data manipulation**:
param random_brightness: 
param random_flip:
:param random_flip: Random Flip image
:param random_brightness: Apply random brightness transform to image
:param random_contrast: Apply random contrast transform to image 


**TRAINING**:

**cnn**:
Inception Resnet V1
create a file to download the weight of model 


128 facial embeddings are created by the model and it is feed to the classifier

These images will be fed in a batch size of 128 into the model. This model will return a 128 dimensional embedding for each image, returning a 128 x 128 matrix for each batch

In this paper we present a system, called FaceNet, that directly learns a mapping from face images to a compact Euclidean space where distances directly correspond to a measure of face similarity. Once this space has been produced, tasks such as face recognition, verification and clustering can be easily implemented using standard techniques with FaceNet embeddings as feature vectors.
Our method uses a deep convolutional network trained to directly optimize the embedding itself, rather than an intermediate bottleneck layer as in previous deep learning approaches. To train, we use triplets of roughly aligned matching / non-matching face patches generated using a novel online triplet mining method. The benefit of our approach is much greater representational efficiency: we achieve state-of-the-art face recognition performance using only 128-bytes per face.

after these embeddings are created, we will use them as feature inputs into a scikit-learn’s SVM classifier to train on each identity.Identities with less than 10 images will be dropped.





**NOTE FOR BETTER PERFORMANCE IN TRANSFER LEARNING**

New dataset is small but very different from the original dataset. Since the data is small, it is likely best to only train a linear classifier. Since the dataset is very different, it might not be best to train the classifier form the top of the network, which contains more dataset-specific features. Instead, it might work better to train the SVM classifier from activations somewhere earlier in the network







train a classifier:
batch size :128
it returns a 128 dimensional embedding for each image 


param split_ratio: Ratio to split train/test datase
it store the train and test set in list


deep convolutional networks:
Inception Resnet V1

DOUBT:
whrere the triplet loss we are using ?????
   MY GUESS IS THEY ARE USING IN TRAINING PROCESS 

