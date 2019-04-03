**Submitted by:**
 
Saitejaswi Koppuravuri – 13

Team – 5

**Objectives:** 

_There are two objectives of the Lab assignment 3:_

* Image Caption Generator
* Data Analytics based on Unsupervised Learning

**Technologies:**

Pycharm – IDE for executing the python files

IntelIJ - IDE for executing the Scala files

**Packages used:**

* nltk
* opencv-python
* numpy
* matplotlib
* Tensorflow
* BLEU score
* Show and tell model
* PIL
* logging
* Heapq

**Explanation of Objective 1:** 

_Create your own Show and Tell Model using your dataset._

_Generate captions for your own dataset using the Show and Tell model._

_Report your accuracy in BLEU, CIDER, METEOR and ROGUE measures._

The dataset I have choosen is SBU. I have choosen SBU as it is flexible for accessing the data. The SBU dataset have a caption text file along with an image URL file which can be accessed easily.

**The screenshot of the dataset for the required keywords extracted is as follows.**

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment1/Documentation/Screenshot%20(78).png)

* A show and tell model is created for a caption generation technique. The output of the show and tell model is as follows:

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Caption%20generator/output.PNG)

**Sequence of steps required for show and tell model:**

* Initially when the show and tell model is executed a .pb extension file is generated which contains the model parameters
* Next step is that we have to train the model which needs the vocabulary file that contains all the words required in for the caption.
* When the model is trained it is tested by giving an input image to the model.
* The final captions are obtained.

**The screenshots of the show and tell model are as follows:**

_The requirements of the show and tell model_

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Caption%20generator/requirements.PNG) 

_The model functionality is described by the following snippet._

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Caption%20generator/Model%20functionality.PNG)

* _load model_ function is used for loading the model using the os library. In case of any error that is handled by the catch block as an exception.
* _feed_image_ function generally feeds an image to LSTM model for predicting the next word in the caption generation.
* Along with the above two functions _inference_step_ function is available which is a softmax function implementation which is a final stage.

_Next functionality is Beam size.The screenshot of the Beam score is as follows:_

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Caption%20generator/Beam%20size.PNG)

* As per the picture beam_size is 4 i.e., four captions per image are predicted with various probabilities.

_Next feture is BLEU score which generally determines a metric for evaluating the generated sentence which varies between 0 and 1._

_The screenshot is as follows:_

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Caption%20generator/BLEU%20score.PNG)

**Sequence of steps for Data Analytics based on Unsupervised Learning**

* Various Clustering techniques have been implemented in this section which includes KMeans and EM clustering.
* Both represent the various clustering techniques when applied on unsupervised data clusters them accordingly.

**The screenshots of the techniques are as follows:**

_The output of KM_clustering is as follows:_

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Data%20Analytics/output_KM_clustering.PNG)

_The output of EM_clustering is as follows:_

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Data%20Analytics/output_EM_clustering.PNG)

_The code snippet for the KM_clustering technique:_

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Data%20Analytics/KM_clustering.PNG)

* The above screenshot represents the input data along with setting the hadoop property.

![](https://github.com/SaitejaswiK/CS5542_Labassignments/blob/master/Lab_assignment3/Documentation/Data%20Analytics/KM_clustering_1.PNG)

* The code represents pushing the captions into a hash map and then clustering them accordingly, then storing the values in the form of csv file.



