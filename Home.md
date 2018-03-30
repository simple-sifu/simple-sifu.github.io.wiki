Welcome to the simple-sifu.github.io wiki!


Probability that the application will be booked.
based on decision variables - Lender will determine, monthly, rate, ....

100,000 rows of data from CDK to use as our model.
Feb - Sept, One lender.

get new data predict probability to book. There will be multiple reasons.


# Logistic Regression
Logit Function
* probability that belongs to class '1'
* dependent variable - Binary
* independent variables - Numeric

Predictive Outputs
* Probability (0 to 1) that given the values of 'x'. It belongs to Class 1
* Threshold = probability after which, x is considered to belong to Class 1

Given this set of X's what is the probability that something would occur.

Cutoff changes with more fresh data.

Variables | Booked Flag
-------------------------

What is the correct cutoff point?

Before putting your model against new data try against same data and improve accuracy.

# Cross-Validation

Train data set vs Test data set
* dont want your model to capture the abnormalities that is overfitting.
* they want to just catch the pattern. 
* Not catching the pattern than you are underfitting.

Training your model over and over again to make sure you do not over or under fit the data.

randomly selecting 80 out of 100 to test your model. Model will be robust. computation will be expensive.
you will need to repeat this process 10 times. With more data it becomes more accurate.

Train a new model, which features change the 10 curves the most. 

# Confusion Matrix



True Positive vs False Negative

    Actual    Predicted
    1           0
    0           0
    1           1
    0           1
    1           1
    ---------------
    5
