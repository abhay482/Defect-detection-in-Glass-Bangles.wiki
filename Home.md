# ** Degine of Project**

1. We take a image as a Input from the user.
2. Now, we normalize the image to remove the colors the image.
3. After that we resize the image into 180*180 pixel size to accelerate the processing speed of image
and make it suitable to store it.
4. We Augment our image by flip it into horizontal image and we make 4 augmented images.
5. Now these four images are converted into a csv file.
6. We load are pre-trained model and pass the csv file through it and get the answer.
7. We take the majority answer we get from it and print the output.

**Summary of Algorithms for defect detection:**

**1 Random Forest:**
Random forests are a way of averaging multiple deep decision trees, trained on different parts of the
same training set, with the goal of reducing the variance. This comes at the expense of a small increase
in the bias and some loss of interpretability, but generally greatly boosts the performance in the final
model. The training algorithm for random forests applies the general technique of bootstrap aggregating,
or bagging, to tree learners.

**2 Support-vector machine:**
In machine learning, support vector machine (SVM) are supervised learning models with associated
learning algorithms that analyze data used for classification and regression analysis. Given a set of
training examples, each marked as belonging to one or the other of two categories, a Support vector
machine training algorithm builds a model that assigns new examples to one category or the other,
making non probabilistic binary linear classifiers.

**3 K- Nearest Neighbor:**
K-nearest neighbors algorithm (KNN) is a non-parametric method used for classification and regression.
KNN is a type of instance-based learning, or lazy learning, where the function is only approximated
locally and all computation is deferred until function evaluation.Both for classification and regression, a
useful technique can be to assign weights to the contributions of the neighbors, so that the nearer
neighbors contribute more to the average than the more distant ones. For example, a common weighting
scheme consists in giving each neighbor a weight of 1/d, where d is the distance to the neighbor.

**4 Stacking classifier:**
Stacking is an ensemble learning technique to combine multiple classification models via a metaclassifier.
The individual classification models are trained based on the complete training set; then, the
meta-classifier is fitted based on the outputs -- meta-features -- of the individual classification models in
the ensemble. The meta-classifier can either be trained on the predicted class labels or probabilities from
the ensemble.

**5 XGBoost :**
XGBoost is an optimized distributed gradient boosting library designed to be highly efficient, flexible,
and portable. It implements machine learning algorithms under the Gradient Boosting framework.
XGBoost is an implementation of gradient boosted decision trees designed for speed and performance.
XGBoost provides a parallel tree boosting that solves many data science problems in a fast and accurate
way. The implementation of the model supports the features of the scikit-learn and R implementations,
with new additions like regularization

**6 AdaBoost:**
It can be used in conjunction with many other types of learning algorithms to improve performance. The
output of the other learning algorithms ('weak learners') is combined into a weighted sum that represents
the final output of the boosted classifier. AdaBoost is adaptive in the sense that subsequent weak
learners are tweaked in favor of those instances misclassified by previous classifiers. AdaBoost is
sensitive to noisy data and outliers. In some problems it can be less susceptible to the overfitting
problem than other learning algorithms. The individual learners can be weak, but as long as the
performance of each one is slightly better than random guessing, the final model can be proven to
converge to a strong learner.

# **Implementation**

1 Stacking of Random Forest and KNN along with logistic regression:
Classification of defects is done using Random Forest and KNN in which 1000 decision trees are added
for better results. As a result, the accuracy of 96.11% is obtained.

2 Stacking of Random Forest and SVM along with logistic regression:
Classification of defects is done using Random Forest and SVC in which 1000 decision trees are added
for better results. As a result, the accuracy of 96.94% is obtained.

3 XGBoost using Dmatrix :
We are using XGboost’s simplest parameters ie; the max_depth (maximum depth of the decision trees
being trained), objective (the loss function being used), and num_class (the number of classes in the
dataset) and the eta parameter that gives us a chance to prevent overfitting. After 200 iterations of
training with the we achieved an accuracy of 94.3%.

4 AdaBoost classifier with Decision tree as base Estimator:
AdaBoost is sensitive to noise data. AdaBoost is slower compared to XGBoost. And this is shown in our
results as it only achieved an accuracy of 77.2% with significant processing time difference. we used an
n_estimator value as 100 ie; Number of weak learners to train iteratively and with learning rate as 1, we
expected much higher accuracy.

5 Stacking of Random Forest with XGBoost:
Classification of defects first done with Random Forest and afterward which is classified with the help
of XGBoost. As a result, the accuracy of 93.33% is obtained.
Chapter 6: Experimental Results and Analysis

Advanced algorithm was applied to obtain better results. The processing time, accuracy and model Size
are as follows:

6.1 Comparison Table:
Model           Processing Time(s) Accuracy (%) Model Size (MB)
Random Forest         2.68            90            68
SVM                   3.11            96            465
XGboost               1.96            94.3           1
Adaboost              2.05            77.2         0.168
Stack(SVC+RF)         2.83            96.94         406
Stack(RF+KNN)         3.1             96.11         750
Stack(RF)             2.68            93.33         35
As we can see that we get best accuracy with Stack(SVC+RF) which is 96.94% with model size 406MB
but after time when we increase our dataset with the time its slowly start losses its accuracy with time
due which after some time we start getting wrong answers due to data overfitting where as
Stack(RF+KNN) there is no such problem of data overfitting and it has a fairly good accuracy which is
96.11% and has a size of 750MB due which it take a slightly more time than other models so we
recommend to use XGBoost or Stack(RF) with XGboost. XGBoost have a good accuracy with a best
time of 1.96sec and 1MB size which is so far best we can see and it have a feature which stop it from
overfitting and Stack(RF) with XGBoost is one of the best combination of models and it also have good
accuracy and moderate running time which make it suitable for use.