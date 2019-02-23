**Submitted by:**
 
Saitejaswi Koppuravuri – 13

Team – 5

**Objectives:** 

_The objectives of the Lab assignment 1:_
 
* Downloading the dataset according to the idea of the project proposal.
* Performing tokenization and lemmatization on the caption or text data.
* Reporting the image statistics from the caption data extracted.
* Perform feature extraction using SIFT algorithm on the image data extracted.

**Technologies:**

Pycharm – IDE for executing the python files

**Packages used:**

* nltk
* opencv-python
* numpy
* matplotlib
* Tensorflow

**Dataset:**

*  There are many datasets available out of which an SBU dataset is chosen, which gives the data in the form of two separate files “URL’s” and the “captions” respectively.
* The following screenshots describes the dataset URL’s and their corresponding captions.

**Tokenization and Lemmatization:** 
* Tokenization generally splits the sentence or a paragraph and splits them into words and store them in the form of list. 
* It can be done in two ways namely word tokenization(word_tokenize) and sentence tokenization(sent_tokenize).
* We have used word tokenization in order to extract the different keywords required to extract the data from the entire dataset.
* By tokenizing the data the extracted captions are stored in the new file and by using the line cache the corresponding urls are retrieved and stored in another file.

**Lemmatization:** 

* Lemmatization is the process of getting a root word to the given keyword which is very helpful inoder to pre-process the data. 
* For example, consider a word running which is present in the caption. It’s root word is run and when one predicts the output on ‘run’ may loose certain data. 
* We eliminate stopwords when lemmitization is done as those words are not important.

**Image statistics:**

A word count has been performed and respected data has been plot using a matplotlib library. 

**SIFT Algorithm:** 

