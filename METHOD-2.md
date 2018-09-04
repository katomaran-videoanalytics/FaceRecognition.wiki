opencv
deep learning


Our network architecture for face recognition is based on ResNet-34 (https://arxiv.org/abs/1512.03385)not opening

The network itself was trained by Davis King on a dataset of ~3 million images. On the Labeled Faces in the Wild (LFW) dataset the network compares to other state-of-the-art methods, reaching 99.38% accuracy.(http://vis-www.cs.umass.edu/lfw/)


Before we can recognize faces in images and videos, we first need to quantify the faces in our training set. Keep in mind that we are not actually training a network here — the network has already been trained to create 128-d embeddings on a dataset of ~3 million images


Then, during classification, we can use a simple k-NN model + votes to make the final face classification.