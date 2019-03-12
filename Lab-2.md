# Name of the Course:Python and Deep Learning
# Team ID-06
# Team Members:
## 1.Lakshmana Kumar Mettu (class ID-16)
## 2.Pavan Kumar Chongala(class ID-04)
## 3.Tarun Teja Kasturi(Class ID-11)
### Objective:The main objective of lab-2 is to know about machine learning concepts such are supervised and unsupervised approaches using different data sets as well as got insights on natural language processing techniques such are tokenizations,lemmetization,stemming,n-gram techinques.
### Video Link:[Question 1&2](https://youtu.be/CHN1vur6k08)

### Video link for 3 and 4 Questions:[Questions 3&4](https://youtu.be/VzzZ5k9TdxA)

### Documentation Link:[Documentation](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/tree/master/Lab2/Documentation)

### Source Code:[Source Code](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/tree/master/Lab2/Source)

### Task1:To Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...)and Applying the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives better result.

**1.a:Performing EDA on train dataset is shown below in the code snippets and explained each line with comments** 

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code1.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code1.2.PNG)

**1.b:Applying calssification algorithms such are Naive bayes,Knn and SVM model**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code1.3.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code1.4.PNG)

**Output for the above task**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output1.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output1.2.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output1.3.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output1.4.PNG)

**Observations On Task1:** 1. In above task EDA is applied on train dataset and did label encoding to convert string to float data type and removed some columns not related to target class and replace the null values with mean which were explained in the code snippets. 2.After applying various classification algorithms ,based on the accuracy we can say that Navie bayes is efficient than KNN and SVM model which are explained in the code snippets and video.

### Task:2 Applying K-means on the data set and visualize the clusters using seaborn and Reporting which K is the best using the elbow method also Evaluation with silhouette score for unsupervised approaches. 

**Code Snippets along with comments**
![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code2.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code2.2.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code2.3.PNG)

**Output Snippets along with graphs plotted using seaborn and k means graph**
![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output2.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output2.2.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output2.3.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output2.4.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output2.5.PNG)

**Observations on task-2:**As we were plotted elbow graph done by elbow method shown in the code snippet also shown the k-means graph.Coming to the best value of 'k' ,As the k value increases the silhouette score increased and at a particular value again it starts decreasing.Hence the best value of K for this customer data set is K=6 , corresponding score is 0.4520 .It is about Task-2.

### Task-3:Saving text file from given url ,performing NLP techniques such are a. Read the data from a file b. Tokenize the text into words and apply lemmatization technique on each word. c. Find all the trigrams for the words. d. Extract the top 10 of the most repeated trigrams based on their count. e. Go through the text in the file f. Find all the sentences with the most repeated tri-gramsg. Extract those sentences and concatenate h. Print the concatenated result.

**Code snippets along with comments are given below**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code3.1.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code3.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code3.2.PNG)

**Output Snippets:**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output3.1.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output3.2.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output3.3.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output3.4.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output3.5.PNG)

### Task-4:To Create Multiple Regression by Diabetes  dataset also (we did on train dataset) also Evaluate the model using RMSE and R2 and provide report on improvement before and after the EDA.

**Code snippets along with comments:**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code4.1fordiabetes.PNG)

**Code for train dataset before and after EDA**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code4.2fortraindata.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/code4.3.PNG)

**Output Snippets:**

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output4.1fordiabetes.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output4.1beforeEDA.PNG)

![](https://github.com/lakshmanamettu/CS5590-Python-DL-Session2/blob/master/Lab2/Documentation/output4.2aftereda.PNG)

**Observations on Task-4** In Task-4 we did multiple regression on diabetes dataset as well as train dataset .AS diabetes data does not contain any null values so we get same RMSE and R2 score before and after EDA,where as coming to train data we obtained Variance as 0.40 and R2 score as O.19 before EDA and after EDA these are changed to 0.14 and 0.14 which are shown in above snippets and explained in the video. 

### References:https://www.w3resource.com/python-exercises
               https://www.coursera.org/specializations/python?utm_source=gg&utm_medium=sem&campaignid=300366907&adgroupid=34186056677&device=c&keyword=coursera%20python&matchtype=e&network=g&devicemodel=&adpostion=1t1&creativeid=273185019772&hide_mobile_promo&gclid=Cj0KCQjwjpjkBRDRARIsAKv-0O3wmS5LaF_0wweCqW3FixnCjS7kZzbZnrt9zuQyzrtAoWRLhBVIj9IaAl7GEALw_wcB