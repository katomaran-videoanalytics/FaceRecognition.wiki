# Data set : 

Data set contains two types: train-data and test-data
train-data contains 4 classes named : akila(183 images),janakalakshmi(183),letchumi(183),ramesh(269)
test data contains 20 images for each classes
this images are not aligned .

total number of images in train: 818
total number of images in test: 81

# Alignment process:
Aligned-train data

The data -set is aligned using “align_dataset_mtcnn.py” script
this gives aligned-train images which contains 
182 images for -akila
181 images for janakalkshmi
164 images for letchumi
121 images for ramesh

aligned-test data

20(akila),20(janakalakshmi),19(letchumi),10(rameh)

total number of aligned train images:648
total number of aligned test images :69

some images are skipped during alignment process, total number of skipped images for train:170
total number of skipped images for test:12


# Training Classifier:

the aligned-train images are used for the training , the training process is done by “classifier.py” script it will return a .pkl file 
here it is saved as classifier.pkl

input to the scripts are: pretrained-model
alignrd train images.
pickle file name with .pkl extension

Link for pickle file : https://drive.google.com/open?id=11iWZ0GkDPSXwhpaJtV7MRUPST_gfy2SE


# Testing the classfier:
input:

 aligned-test data set 
classifier.pkl file 
pre-trainedmodel

# Demo video:

 link:
i will share the link 

# Feature Exraction results:

the features of the images are calculated by the “export_embedding.py” script it gives embedding.npy and labels.numpy file

# SVM classifier result:

the embeddings .npy is feed as input(x) to the svm classfier and the labels.npy as y(labels). the confusion matrix ,classification result is obtained.
"basic.py script"


# output:

output for images:

 Refer the link: https://drive.google.com/open?id=1EdC82Al4y2nRMDutuu3RmVUouZD7rqxS
https://drive.google.com/open?id=1iVxFRlVEY4_gFJSOaxt0SKqVM3ZSlwG3
https://drive.google.com/open?id=1JwHp6a2ZpnY8wVsnkGQc3IOCkwAm1ifN
https://drive.google.com/open?id=19lN4BNGREhqRoyQO6IkWigSEtJvz5Y7Q