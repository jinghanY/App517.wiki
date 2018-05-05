
# The selection of potential customers for a telemarketing promotion.

## Introduction 
This project is about telephone marketing. A bank wants to sell a financial product. The way to promote this product is through direct telephone call to a potential customer. We have a large data set of customers, containing some personal information, and purchase history etc. Given the large size of data set of clients, it is neither practical nor cost-efficient for a business to contact every customer. Therefore it is beneficial to select only a portion of the population that has a high probability to buy this product. The selection of the potential customers forms a typical **classification problem** with a **binary response**.

# First Milestone
# Dataset 
The original dataset contains 41188 datapoints and 20 features, where 10 numberic features and 10 categorical features. We randomly selected 40% datapoints for testing.

## Data Preprocess
Exploring knowledge of features, and then modifying and maybe designing new features are very important to final results of analysis. Sometimes it is much more important than the choice of algorithms.
- **categorical feature** There are many categorical features in the data set. But logistic regression only accepts numerical variables. Although tree based algorithms can build up models on categorical variables, it is actually using one hot encoding when builds up trees. So it’s more explicit to preprocess all categorical features to numerical ones. We used one hot encoding and results 63 features.
- **unkown categorical value** We treat "unkown" as an independent feature. Because it also contains some information. For instance, an client would check "unkown", if he/she doesn't want to tell his/her marital status. 

## Evaluation
Usually the first measure is the test accuracy. But in the real industry, there are some cases, even though the test accuracy seems big, it is similar to the base line of predicting the majoring class. For example, we have a large data set of customers, there are only a little percentage, say 5%, will buy a product. Our job is to predict who will buy such product. Model test accuracy is not very valuable for this case. Even if test accuracy is 95%, it is just equal to to the base line of predicting the majoring class. In this case, we might also care about F1 score, a trade off combination measure of precision and recall. I discussed more details of it for this particular bank telemarketing data set. Instead of accuracy, we also used AUC to show the performance, since AUC is a very good indicator for imbalance data. 

# Feature Selection
We used logistic regression with lasso and a shallow decision tree with six depth to do feature selection.
- This dataset has redundant features after one-hot encoding. 
- In pratice, sometimes, it might cost a lot to collect some features. So we’d better know what features are important before collecting them.
 

# Model 
## Method
- **Logistic Regression with Lasso**
- **Decision Tree**
## Results
**Accuracy**
``` js
*** logistic regression ***
training accuracy
0.9115004855940434
testing accuracy
0.910536537994659
testing AUC
0.9351311485694433
```
``` js
*** Decision Tree ***
training accuracy
0.9234784719974102
test accuracy
0.9133891721291576
testing AUC
0.929719460223673
```
**F1 Score**
``` js
*** logistic regression ***
highest F1 score 
0.6070381231671554
best threshold
0.2631578947368421
maximum number to reach out
2255
```
``` js
*** Decision Tree ***
highest F1 score 
0.6238819320214669
best threshold
0.2631578947368421
maximum number to reach out
2635
```



- **Test Accuracy** Test accuracy for these four methods varies a little bit, some number around 90%. Among these lasso logistic regression is lowest 89.98%. Ada boost is the highest, 90.19%. The accuracy seems high. But in this case, we have around 40,000 instances, but only about 4,000 people brought the financial product. Actually the buy rate is 11.27%. So even the highest test accuracy for Ada boost is just a little bit higher than the base line. So the accuracy is not good. There are two possible explanations. First, the algorithm is not performing well, possibly due to the missing of informative features. Second, the algorithm is performing better than the base line, but the evaluation measure is not discriminative enough.
So it’s better for us not using test accuracy as the only criterion for a model.
- **F1 Score** Another measure I considered for this case is F1, which is a combination of precision and recall. (Precision = TP/TP+FP = TP/# predicted positives, Recall = TP/TP+FN = TP/# positives in data). This is for the real cost consideration. For instance, this particular case, we have around 40,000 customers in our data set.
The job for us is to find our targeting customers, and then only make phone calls to promote the financial product for targeting group. If we make phone calls for all customers, we can reach out all potential customers who would buy the financial product. But negative consequence for such behavior is that a lot people who have no interest in the financial product will get annoyed by promotion phone calls. A bad reputation of the bank might be carved in their heart. That is the price if we reach out a wrong person. Obviously, we should decide who are our targeting group, containing a trade off between precision and recall. F1 is a measure setting equal weights on precision and recall. 
Using the probability threshold which gives the best F1. Logistic regression says we should call 2255 customers with threshold 0.26, which means that if the predicted probability for buying this financial product is bigger than 0.26,  we should target this customer as a positive one, comparing with 0.5 threshold for general indicator of accuracy. Decision tree says we should call 2635 customers. In a word, F1 score could tell us about the best threshold to choose. Considering model accuracy and real economy indicator F1 score, the better algorithm for this data set is Decision Tree. So the next step for the marketing group is to call these 2635 potential customers to promote this financial product.

## Analysis
 Logistic regression model is searching for a single linear decision boundary in our feature space, whereas a decision tree is essentially partitioning our feature space into half-spaces using axis-aligned linear decision boundaries. The net effect is that we have a non-linear decision boundary, possibly more than one.
This is nice when our data points aren't easily separated by a single hyperplane, but on the other hand, decisions trees are so flexible that they can be prone to overfitting. To combat this, we can try pruning. Logistic regression tends to be less susceptible (but not immune!) to overfitting. Lastly, another thing to consider is that decision trees can automatically take into account interactions between variables, e.g. xy if we have two independent features x and y. With logistic regression, you'll have to manually add those interaction terms yourself.

# Tree

![Graph of Decision Tree](https://github.com/jinghanY/App517/blob/jinghan/milestone_1/tree.png)




