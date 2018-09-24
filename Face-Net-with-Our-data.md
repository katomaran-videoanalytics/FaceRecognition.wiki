**DATA SET**: 

dataset alignment method:MTCNN

**TRAIN** : 4 classes,109 images

**url**:https://github.com/katomaran-videoanalytics/kato-face/tree/master/align-data/aligned-train

**TEST** : 4 classes,21 images

**url**:https://github.com/katomaran-videoanalytics/kato-face/tree/master/align-data/aligned-test

both the data set are aligned.

**MODEL**:

download the model given using this link: https://drive.google.com/open?id=11zWiSDA_R1fehxKNO9tPvoP0s1DZnOi8

method for restoring:

refer this link : https://github.com/davidsandberg/facenet/wiki/Train-a-classifier-on-own-images


**TRAIN CLASSIFIER**:

**DATA SET** : aligned train dataset

after the training completed this will give a .pkl file 

pickle file link : https://github.com/katomaran-videoanalytics/kato-face/blob/master/train-classifier/kato.pkl

Train accuracy:


**TEST CLASSIFIER** :

**DATASET**: aligned test dataset



give the .pkl file as input : https://github.com/katomaran-videoanalytics/kato-face/blob/master/train-classifier/kato.pkl.

 test accuracy :1.00

**PREDICTION**:

**INPUT** : give a single image as input

load the model and the .pkl file .

**OUTPUT** : it will return the label name with prediction accuracy.



 


