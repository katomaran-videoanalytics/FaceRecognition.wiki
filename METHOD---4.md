1.IT USES FACENET,DEEP FACE RECOGNITION


2.DATASET VGGFAEC2 


3.INCEPTION-RESNET-V1 MODEL TO TRAIN AS A CLASSIFIER


4.FACE ALIGNMENT IS DONE BY MTCNN Multi-task Cascaded Convolutional Neural Networks(https://github.com/davidsandberg/facenet/tree/master/src/align)/PYTHON SCRIPT
(https://github.com/pangyupo/mxnet_mtcnn_face_detection)


5.INPUT IMG after alignment 182 X 182 pixels but the input to the inception resnet model is 160 X 160 and giving some margin to use random crop .
 For the experiments that has been performed with the Inception-ResNet-v1 model an margin additional margin of 32 pixels has been used.The reason for this additional widen the bounding box given by the face alignment and give the CNN some additional contextual information. However, the setting of this parameter has not yet been studied and it could very well be that other margins results in better performance.



6.start training the classifier
The descriptor of the inference network is given by the model_def parameter. In the example above, models.inception_resnet_v1 points to the inception_resnet_v1 module in the package models. This module must define a function inference(images, ...), where images is a placeholder for the input images (dimensions <?,160,160,3>) and returns a reference to the embeddings variable.

for more details:
https://github.com/davidsandberg/facenet/wiki/Variational-autoencoder
