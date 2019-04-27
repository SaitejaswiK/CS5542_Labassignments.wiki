**Submitted by:**
 
Saitejaswi Koppuravuri – 13

Team – 5

**Objectives:** 


The main objective of this lab is to implement a bottom-up attention model to generate captions for an image.

**Technologies:**

Pycharm – IDE for executing the python files


**Packages used:**

* nltk
* opencv-python
* numpy
* matplotlib
* Tensorflow
* BLEU score
* Inception_v3
* PIL
* logging
* Heapq

**Introduction:** 

Caption generation is the challenging artificial intelligence problem using NLP technique and computer vision. It requires the two pictures comprehension and language show from the field of Natural language processing. For sure, a depiction must catch the articles contained in a picture, yet it additionally should express how these items identify with one another, just as their characteristics and the exercises they are associated with.

**Screenshots:**
Using the MSCOCO dataset for the generation of features file.

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Dataset.png)

We have used the pretrained inception_v3 model which is an image recognition model, attained almost 70% of accuracy.

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Inception.png)

Using the inception file we are generating a “features.npy” file which contains all the features of the images and for building the attention model respective features are added in the python file.

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Features.png)

Generation of Vocabulary file: 

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Vocab.png)

Training the model and generating captions:

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Generation.PNG)

Image with BLEU score results and image captions:

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Output.JPG)
![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment4/Documentation/Output1.JPG)

**References:**

* Show and Tell: A Neural Image Caption Generator -Oriol Vinyals, Alexander Toshev, Samy Bengio, Dumitru Erhan

* https://arxiv.org/abs/1707.07998


