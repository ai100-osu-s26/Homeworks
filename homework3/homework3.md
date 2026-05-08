# AI 100 Homework 3

In this homework, you’ll explore the capabilities and limitations of some traditional machine learning classification models including K-nearest-neighbor classifiers, decision tree classifiers, and perceptrons.

## Submission Format

Please follow the submission format outlined [here](../../submission-format.md).

## Assignment

Follow the below steps, and prepare a document answering the questions. **Submit your document as a PDF or DocX to Canvas.** Please adhere to the Submission Format section at the bottom of this document.

If you encounter errors while working with Google Colab, refer to the Troubleshooting section at the bottom of this document.

1. Open the Google Colab notebook here:\
\
<https://colab.research.google.com/drive/1qAN4WM3nUr8pwh6AikR_mv5ZZ3ADW-w_?usp=sharing>

2. Click the run button on the first code cell to initialize the dataset and machine learning models.\
\
![Screenshot of the run button on a code cell](figs/run-button.png)

3. It will warn you that this Google Colab notebook was not authored by Google. Click the "Run anyway" button.\
\
![Screenshot of the Run Anyway button](figs/run-anyway.png)

4. Wait a few seconds for the initialization to complete. You'll know it's done when a green checkmark appears below the run button:\
\
![Screenshot of the green checkmark signalling that the code cell is done executing](figs/checkmark.png)

5. Some context: The dataset that you'll be working with is an income classification dataset. It contains some information about various people, including:

    - Age
    - Sector of employment
    - Highest form of education (e.g., high school grad, bachelors degree, etc)
    - Marriage status (e.g., single, married, divorced, etc)
    - Occupation
    - Race
    - Biological sex
    - Number of hours the person works each week
    - Country of residence
    - Whether or not the person makes more than $50,000 per year.

    Throughout the rest of this assignment, you'll be training various kinds of classification models to predict whether a given person makes more than $50,000 based on all the other recorded information about them (their age, employment sector, education, marriage status, etc).\
\
The numeric input features (age and number of hours worked per week) are rescaled to be between 0 and~2. For example, if the youngest person in the train set is 20 years old, and the oldest person is 60, then 20 is rescaled to 0; 60 is rescaled to 2; and everything between is rescaled according to the training data distribution. The purpose of this rescaling is to ensure that the numerical features are weighted similarly to the categorical features (see below) with respect to distance metrics (e.g., for the KNN classifier).\
\
The remaining input features are categorical, and they're converted to one-hot representations. For example, a person's country of origin is represented as a series of several numbers---one corresponding to each country of residence present in the train set. For a given person, all of these numbers have value 0 except for the one corresponding to their country of origin, which has value 1.

6. The dataset should now be downloaded and available within the Google Colab notebook. Click the files icon on the left:\
\
![Screenshot of the files icon in the left area of the page in Google Colab](figs/files.png)

7. Open the `hw2data` folder and <u>double-click</u> the `income.train.5k.csv` file:\
\
![Screenshot of the train dataset file name in Google Colab's file viewer](figs/traincsv.png)

8. A table containing data about various people should have appeared on the right. This is the training dataset.\
\
![Screenshot of the first page of the training dataset table](figs/traincsvopen.png)

9. Navigate to the 500th page of data in the training dataset by clicking this button:\
\
![Screenshot of a button that says "500". Clicking on it jumps to the 500th page of data in the table.](figs/page500.png)

    - **(0.5 pts) Question 9.a: Find the row corresponding to the person with `id` 4995. What country are they from?**

    - **(0.5 pts) Question 9.b: Looking at the same row as before (`id` 4995), scroll to the very right to find the `target` column. Does this person make more than $50,000 per year?**\
    \
    (If they make more than $50,000, the `target` column will be labeled `>50K`. Otherwise, it'll be labeled `<=50K`).

    - **(0.5 pts) Question 9.c: The person with ID `4996` has the marriage status `Married-civ-spouse`. Some other people (e.g., the person with ID `32`) have the marriage status `Married-AF-spouse`. Review the bulleted list on [this](https://www.kaggle.com/code/rxsraghavagrawal/income-classification) page, which explains the various categorical features and their values. What is the difference between `Married-civ-spouse` and `Married-AF-spouse`?**

10. Scroll down to the code cell in Google Colab titled "Fit KNNs with various values of K" and run it. This will train several KNN models on the train set, each using a different number of neighbors (i.e., different odd values of K).\
\
![Screenshot of the run button for the next code cell.](figs/train-knn.png)\
\
Wait a few minutes for it to finish.

    - **(0.5 pts) Question 10.a: After the training finishes, it should display a graph depicting the KNNs' error rates on the train dataset and held-out dev (validation) dataset for each of the various values of K. Immediately below the graph, it should print out the best value of K (the one that achieved the lowest error rate on the dev dataset) as well as the dev error rate that it achieved. What was the best value of K, and what was its dev error rate? Provide a screenshot of <u>the graph and the text below it</u> to support your answer.**\
    \
    Note: You might also notice that for higher values of K, the error rate on the dev dataset is consistently lower than the error rate on the training dataset. You'll see this in other graphs throughout this assignment as well. The reason for this pattern is explained later in this document (but you might not understand it until you've answered all the questions).

    - **(1 pt) Question 10.b: Notice that the model's training error rate is nearly 0% when K=1. Why is that? How is the model predicting the label almost perfectly for each training point?**

    - **(1 pt) Question 10.c: When K=1 and the training error rate is nearly 0%, the dev error rate is still quite high. Is this an example of overfitting, or underfitting?**

11. Run the next code cell, "Display example predictions of best K-Nearest-Neighbors classifier." This will print out five examples from the dev set and their predicted labels according to the KNN with the best value of K. For each example, it shows the five neighbors from the train set that are nearest to it (i.e., whose input features are most "similar"). Note that this model's value of K is much greater than 5, but only 5 neighbors are displayed for each example.\
\
("nearest," in this case, means minimum euclidean distance between vectors).\
\
For example, the below excerpt from the output specifies the first (nearest) neighbor from the train set of the first example from the dev set:\
\
![Screenshot depicting information about the nearest neighbor of the first example prediction. The example from the dev set shares many features with its nearest neighbor from the train set.](figs/neighbor-visualization.png)\
\
Notice that many of the features are similar between the dev example and its nearest neighbor from the train set. Both people work in the federal government; they both have a bachelor's degree; they both do administrative clerical work; they're both married; they're both white males living in the US; and they work a similar number of hours per week. The only notable difference between their input features is their ages. However, the neighbor has a positive label (i.e., they make more than $50,000 per year), whereas the dev example has a negative label (they make less than or equal to $50,000 per year). The KNN also (incorrectly) predicts this dev example to have a positive label. It makes this prediction because the majority of its K nearest neighbors from the train set (of which only 5 are displayed here) have positive labels.

    - **(1 pt) Question 11.a: Scroll down to the second dev example ("Example 2"). What is its true label? What is its predicted label? <u>And</u> what is the label of its nearest neighbor ("Neighbor 1")? Provide a screenshot to support your answer.**

12. Run the next code cell, "Fit decision trees with various maximum depths." This will train several decision tree classifiers on the train data and evaluate them on the dev set. Each of the decision trees will be restricted so that it can't grow beyond a certain maximum depth. The exact maximum depth is different for each tree.

    - **(0.5 pts) Question 12.a: After the training finishes, it should display a graph depicting the decision trees' error rates on the training set and dev set for each of the various values of max depth. Immediately below the graph, it should print out the best max depth value (the one that achieved the lowest error rate on the dev dataset) as well as the dev error rate that it achieved. What was the best max depth value, and what was its dev error rate? Provide a screenshot of <u>the graph and the text below</u> it to support your answer.**

    - **(1 pt) Question 12.b: Take a look at the graph. When the decision tree is allowed to grow too large, its error rate on the dev set increases to around 22%, but the error rate on the train set decreases to nearly 0%. Is this an example of underfitting, or overfitting?**

    - **(1 pt) Question 12.c: Restricting the decision tree's max depth to 1 results in a high training error rate *and* high dev error rate. Is this an example of underfitting, or overfitting?**

13. Run the next code cell, "Visualize best decision tree classifier". It will display a diagram of the decision tree followed by five example decision paths. Scroll up in the output box to find the diagram. For reference, it should look something like this (but it may look slightly different for each student):\
\
![Screenshot of an example of what the decision tree diagram might look like.](figs/dtdiagram.png)\
\
Click on the diagram in Google Colab to zoom in.\
\
Here's some context for how to interpret this diagram:\
\
Each box represents a node in the decision tree, and the arrows represent edges. Since the non-leaf nodes are decision points, their corresponding boxes in the diagram each record a threshold for a certain input feature. For example, the top node says `cat__marriage_Married-civ-spouse <= 0.5`:\
\
![Cropped screenshot of the top three nodes in the decision tree diagram (the root and its two children).](figs/topnode.png)\
\
During the classification process, this node checks whether the given person's `Married-civ-spouse` value is less than or equal to 0.5. Recall that categorical input features (all inputs except the person's age and number of hours worked per week) are converted to a one-hot representation, so a person's `Married-civ-spouse` value will either be 0 or 1: 1 if their marriage status is `Married-civ-spouse`, and 0 otherwise. If a given person does <u>not</u> have this marriage status, the classification process moves down the <u>left</u> edge in the diagram (labeled `True`). If the person <u>does</u> have this marriage status, then it moves down the right edge in the diagram (labeled `False`). It starts at the root (the top) and keeps moving down until it reaches a leaf node, at which point it predicts the label according to the training instance counts in that leaf node.\
\
Try not to get confused by "True" and "False". "True" means the node's test passed, and "False" means it didn't. The top node's test is `cat__marriage_Married-civ-spouse <= 0.5`. So for this test to pass, the person's `Married-civ-spouse` value must be 0 (the alternative is 1, which is not less than or equal to 0.5). So "True" indicates a categorical value of 0 in this case, which means the person does <u>not</u> have the marriage status `Married-civ-spouse`.\
\
Notice that each node is also labeled with a "samples" count as well as a "values" tuple. The "samples" count tells you how many training examples fall into that node. The two numbers in the "values" tuple tell you how many of those training examples had negative labels and positive labels, respectively. For example, 2,342 of the training examples have the marriage status `Married-civ-spouse` (and therefore take the right edge down from the root node to its right child node). Of those 2,342 training examples, 1,264 have negative labels, and 1,078 have positive labels.\
\
The nodes are also colored. Nodes that are more blue in color contain more positive training examples in them than negative. Nodes that are more red in color contain more negative training examples in them than positive.\
\
Finally, each node is labeled with a class (label): "positive" or "negative". This is simply the class for which more training examples fall into the node (i.e., if the first number in the "values" tuple is larger, then the class is "negative"; else it's "positive"). If a given person falls into a leaf node labeled "negative", then their label is predicted to be negative. If they fall into a leaf node labeled "positive", then their label is predicted to be positive.

    - **(1 pt) Question 13.a: Consider a person with the following input features:**
        - **Age after min-max rescaling (described earlier): 0.4**
        - **Employment sector: Private**
        - **Education: Bachelor's degree**
        - **Marriage status: Married, civil spouse**
        - **Occupation: Professor / specialty**
        - **Race: White**
        - **Sex: Female**
        - **Hours worked per week after min-max rescaling: 1.5**
        - **Country of residence: United States**
    
        **Trace the decision tree diagram starting from the top and determine what leaf node (node at the bottom of the tree) the above person falls into. Is this leaf node's class positive or negative? <u>And</u> how many training samples does this leaf node contain in total? Provide a screenshot containing the relevant nodes in your decision tree diagram to support your answer.**\
        \
        (Hint: If you get confused, take a look at some of the dev examples' decision paths. They're printed out just below the decision tree diagram.)

14. Run the next code cell, "Train perceptron and evaluate." It will train a regular perceptron on the train set for 100 epochs. It will then display a graph of the model's error rate on both the train and dev sets after each epoch of training. It will also print the lowest dev error rate achieved across all the epochs.

    - **(0.5 pts) Question 14.a: What is the lowest dev error rate achieved by the perceptron (printed below the graph)? Provide a screenshot to support your answer.**

15. There are a couple problems with regular perceptrons that are partially addressed by the more advanced **averaged perceptrons**. Run the next code cell, "Train averaged perceptron and evaluate." It does the same as the previous code cell, except it trains an averaged perceptron instead of a regular perceptron.

    - **(0.5 pts) Question 15.a: What is the best dev error rate achieved by the averaged perceptron (printed below the graph)? Provide a screenshot to support your answer.**

    - **(1 pt) Question 15.b: Compare the dev error rate (the blue line) from the averaged perceptron's graph with that of the regular perceptron's graph. Which model's error rate is less "stable" throughout training (i.e., which one oscillates more)?**

16. Run the next code cell, "Display averaged perceptron analytics." It will print out a list of the averaged perceptron's ten most "important" input features (the ones with the highest weight magnitudes after training). They're printed in descending order of importance (i.e., the most important feature is at the top of the list).\
\
Below the list of important input features, it will also print out five example predictions from the dev set. For each example, it displays the input features from that example that had the largest "contributions" toward the model's prediction (a contribution is the product of the input feature and the corresponding weight in the perceptron). These examples are not relevant to the next question; they're just provided for the curious reader.

    - **(0.5 pts) Question 16.a: What is the averaged perceptron's 3 most important input features? Provide a screenshot to support your answer.**\
    \
    Hint: One of them is probably the `<bias>` feature, which corresponds to the model's bias. The other two should correspond to actual input features from the data.

17. Context: Take a look at the next two code cells, "Positive prediction rate for KNN" and "Positive prediction rate for decision tree". You're actually going to have to modify the code inside these code cells a little bit.\
\
The purpose of these code cells is to allow you to explore the positive prediction rates of some of the models that you trained throughout this assignment on various categories of data. In other words, they can help you figure out what percent of the time a KNN or decision tree will predict a positive label (greater than $50K salary) for a given group of people. For example, you can use the first of these two code cells to find the answer to the question, "What percent of white females in the dev set does the KNN with k=13 predict to have a positive label?". Besides showing you the positive prediction rate, these code cells also show you the *actual* positive rate for the given group of people in the dev set (e.g., what percent of white females *actually* have a positive label in the dev set).\
\
When you first look at these code cells, they should be configured to calculate the positive prediction rates for all men with bachelors degrees. The first code cell is specifically configured to analyze the predictions of a KNN with `k=15`, and the second code cell is configured to analyze the predictions of a decision tree with `max_depth=20`. These are just placeholder configurations. You'll need to modify them to complete the next tasks in this assignment. Here's a rundown of how to do that:\
\
To modify `k` in the first code cell, simply replace the value, `15`, with any other odd whole number between 1 and 99. To modify `max_depth` in the second code cell, simply replace the value, `20`, with any other whole number between 1 and 100.\
\
Besides modifying `k` and `max_depth`, you also need to know how to modify the filter criteria for the group of people (dev set data points) to be considered when computing positive rates and positive prediction rates. This is configured by the `criteria` dictionary in each code cell. This dictionary is enclosed in curly braces. Each criterion appears on its own line, and each line ends in a comma (except for the last line). In the initial configuration, there are two criteria: `"sex": "Male"`, and `"edu": "Bachelors"`. Put together, these criteria filter the dev data so that only males with bachelors degrees are considered.\
\
Each criterion is composed of two parts: a column name, and a filter value. These two parts are separated by a colon. The column name can be any one of the following: `"sector"`, `"edu"`, `"marriage"`, `"occupation"`, `"race"`, `"sex"`, or `"country"`. These are case-sensitive (e.g., `"Sex"`, with a capital S, is not valid). Note that the column name (on the left of the colon) and corresponding filter value (on the right of the colon) **must** each be enclosed in quotation marks.\
\
The filter value (on the right side of the colon) must be a proper / valid value for the given column. For example, if the column name (on the left of the colon) is `"sex"`, then the filter value (on the right of the colon) must be either `"Male"` or `"Female"` (case-sensitive; e.g., using `"female"` would not work). To learn what values are supported for each column, refer to [the dataset description page](https://www.kaggle.com/code/rxsraghavagrawal/income-classification) again, or explore the `income.dev.csv` file, which is right next to the `income.train.5k.csv` file that you explored earlier.

> [!NOTE]
> If you accidentally mess up the code and don't know how to fix it, use CTRL+Z to undo your changes, and / or refresh the page to reset the code to its initial state (at which point you'll need to re-run **all** the code cells from top to bottom).

18. You should now be prepared to edit the code in these two code cells, "Positive prediction rate for KNN" and "Positive prediction rate for decision tree". Complete the following:

    - **(0.5 pts) Question 18.a: In the dev dataset, what percent of all females made over $50,000 per year? What percent of all males made over $50,000 per year? You can discover the answers to these questions by editing and running either of these two code cells. Provide screenshots to support your answer.**
    
    - **(0.5 pts) Question 18.b: Out of all the females in the dev dataset, what percent of them are predicted to have made over $50,000 per year by the KNN with `k=41`? Similarly, what percent of *males* in the dev dataset are predicted to have made over $50,000 per year with the KNN with `k=41`? You can discover the answers to these questions by editing and running the "Positive prediction rate for KNN" code cell. Provide screenshots to support your answer.**

19. The last two questions were very guided. Now you'll explore on your own. Choose your own `max_depth` value and filter criteria. Update the code in the "Positive prediction rate for decision tree" cell accordingly and run the code cell. Remember: lower values of `max_depth` will result in underfitting, whereas higher values of `max_depth` will result in overfitting. Now answer these questions, **providing a single screenshot to support your answers**:

    - **(0.5 pts) Question 19.a: What max depth value did you choose, and for what group of people did you compute the positive rate and positive prediction rate?**

    - **(0.25 pts) Question 19.b: What percent of this group of people *actually* had a positive label?**

    - **(0.25 pts) Question 19.c: For what percent of this group of people did the decision tree *predict* a positive label?**

20. Your answers to questions 18.a and 18.b from earlier should exemplify a common issue: many ML models tend to exaggerate bias in the data distribution. For example, according to the data, males are more likely than females to make more than $50,000 per year, but the models' predictions exaggerate the gap even *further*.\
\
That is, these models are "unfair". By exaggerating bias in the data, they tend to sacrifice accuracy on kinds of data that are less common than others, while gaining accuracy on kinds of data that are more common than others (thereby increasing total accuracy at the cost of fairness).

    - **(1 pt) Question 20.a: Provide an example of a possible consequence that could occur as a result of this unfairness when using one of these models for some real-world application.**

> [!NOTE]
> This unfairness issue is often caused in large part by *underfitting*. A simple, underfit model will often focus primarily on a few, large majority groups of data while essentially "giving up" on smaller minority groups, so as to maximize total accuracy over the whole train set. This leads to exaggerated bias and other unfairness phenomena. On the other hand, models with severe *overfitting*, and therefore little-to-no underfitting, avoid such issues by simply maximizing accuracy on *all* data in the whole train set simultaneously, which they're capable of doing because of their higher model complexity (but, of course, severely overfit models exhibit low accuracy outside the train set, so they're not very useful). Indeed, if you set `k` to `1` or `max_depth` to `100` and recompute the positive prediction rates for males and females, you'll find that the gap is much less exaggerated and more in line with the true rates in the dev set. That's because KNNs with low values of `k` and decision trees with large max depths tend to exhibit more overfitting but less underfitting.

21. Take a look at the last code cell, "Inference on custom data."\
\
In this code cell, you should initially see some code that describes a hypothetical person: a 50-year-old married white female who works in farming/fishing for 60 hours a week in the US. When the code cell is run, it uses the various models that you've explored throughout this homework to predict whether or not this person would make greater than $50K per year. For each model, it shows the final prediction as well as a breakdown / analysis of that prediction (e.g., for the KNNs, it shows the nearest neighbors from the train set on which the prediction is based; for the decision trees, it shows the decision path from root to leaf; etc).\
\
Your goal is to modify the code in this code cell to represent a different person, and then run it to make predictions about their salary. It can be anyone you want---perhaps a family member, your boss, your hypothetical future self---it's up to you.

    - **(0.5 pts) Question 21.a: Who did you make predictions about?**
    
    - **(0.5 pts) Question 21.b: What label (<=50K, or >50K) was made by the averaged perceptron? Provide a screenshot to support your answer.**

## Troubleshooting

Occasionally, running a code cell in Google Colab can fail and produce an error message. This usually only happens if you do something unexpected that confuses the notebook. For example, if you start running a code cell and then immediately cancel it by clicking the stop button, you may encounter errors the next time you try to run it:

![Screenshot of an example of an error message that could appear in a code cell's output when running it](figs/example-error.png)

Also, errors can occasionally occur that are out of your control. For example, Google Colab is a public, shared platform, and it only has so many computing resources to go around. If your notebook is found to be using too many resources (e.g., too much GPU time), Google Colab may suddenly (and unpredictably) take those resources away from you so that they can be redistributed to other users / notebooks with higher priority (e.g., premium / professional users). That can also cause errors to appear when running code cells.

If you encounter any errors during this assignment, complete the following steps:

1. Restart the runtime environment by clicking "Runtime" -> "Restart session" in the menu bar:

![Screenshot of the Restart Session button within the Runtime dropdown menu in Google Colab.](figs/restart-session.png)
    
This restarts your runtime environment to its initial state, re-requesting any computing resources that might have been taken away from you, unloading previously imported libraries, and so on.
    
2. Rerun each of the code cells in the notebook one at a time, starting from the top and working your way down, until you've gotten back to where you were before you started encountering issues.

## Why are the dev error rates lower than the train error rates?

(This content is just for the curious reader; there are no points associated with this section).

As you might've noticed throughout this assignment, the error rate on the dev set was often lower than the error rate on the training set. This can sometimes happen by random chance with models that don't suffer from overfitting issues, but in this case, it happened consistently with most of the models. There's a reason this is the case.

As you explored in this homework, ML models that suffer from underfitting tend to exaggerate bias in the data distribution. In this dataset, the majority of examples have negative labels (most people made less than $50,000 per year when this data was collected). In the training set in particular, 74.98% of examples are negative. Since underfitted models tend to exaggerate bias in the data, many of these models predict slightly *more* than 74.98% of examples to be negative.

If a model overpredicts negative labels, then it will tend to have higher accuracy when more of the examples actually *are* negative. The dev set has a higher percent of negative examples than the training set (76.4% vs 74.98%), so these models tend to perform slightly better on the dev set than the training set. This might not explain the full difference in the error rates, but it's likely a strong effect.

(As a thought experiment, consider a model that *always* predicts the label to be negative, regardless of the input features. This is an example of an extremely underfitted model; a decision tree with max_depth=1 will do exactly this. Such a model will be correct 74.98% of the time on the training set, but it'll be correct 76.4% of the time on the dev set.)
