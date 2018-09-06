**METHOD**

IT USES FACENET,DEEP FACE RECOGNITION

**DATASET**

VGGFAEC2 (https://www.robots.ox.ac.uk/%7Evgg/data/vgg_face2/)

**CNN**

INCEPTION-RESNET-V1 MODEL TO TRAIN AS A CLASSIFIER

**REASON FOR GOING TO MTCNN FACE DETECTOR**:

the Dlib face detector misses some of the hard examples (partial occlusion, silhouettes, etc). This makes the training set to "easy" which causes the model to perform worse on other benchmarks. To solve this, other face landmark detectors has been tested. One face landmark detector that has proven to work very well in this setting is the Multi-task CNN. A Matlab/Caffe implementation can be found here and this has been used for face alignment with very good results. A Python/Tensorflow implementation of MTCNN can be found here. This implementation does not give identical results to the Matlab/Caffe implementation but the performance is very similar.


**FACE ALIGNMENT**

 IS DONE BY MTCNN Multi-task Cascaded Convolutional Neural Networks(https://github.com/davidsandberg/facenet/tree/master/src/align)/PYTHON SCRIPT(https://github.com/davidsandberg/facenet/tree/master/src/align)
(https://github.com/pangyupo/mxnet_mtcnn_face_detection)


**INPUT**
 
IMG after alignment 182 X 182 pixels but the input to the inception resnet model is 160 X 160 and giving some margin to use random crop .

 For the experiments that has been performed with the Inception-ResNet-v1 model an margin additional margin of 32 pixels has been used.The reason for this additional widen the bounding box given by the face alignment and give the CNN some additional contextual information. However, the setting of this parameter has not yet been studied and it could very well be that other margins results in better performance.



**start training the classifier**

The descriptor of the inference network is given by the model_def parameter. In the example above, models.inception_resnet_v1 points to the inception_resnet_v1 module in the package models. This module must define a function inference(images, ...), where images is a placeholder for the input images (dimensions <?,160,160,3>) and returns a reference to the embeddings variable.




for more details:
https://github.com/davidsandberg/facenet/wiki/Variational-autoencoder
