[TM-Optimize-Models.ipynb](https://github.com/shortlikeafox/tiger-millionaire/blob/master/automated_model_creation/TM-Optimize-Models.ipynb)

# Purpose
The purpose of this notebook is to optimize models automatically for prediciting profitable UFC bets.

# Steps
1. Optimize Features
2. Optimize Hyperparameters
3. Optimze EV
4. Remove Features
5. Repeat Steps 1-4 until no improvement

# Models currently supported:
* `LogisticRegression`
* `DecisionTreeClassifier`
* `RandomForestClassifier`
* `GradientBoostingClassifier`
* `GaussianNB`

### Input: models.csv

A csv file containing the model to be optimized.  The file can contain any number of models.

**models.csv example:**
![models.csv example](https://github.com/shortlikeafox/tiger-millionaire/blob/master/images/models_csv.PNG)
Each column in models.csv contains a model.  Each model has four rows:

* Model Name
* Model with Hyperparameters
* Features
* Minimum EV per 100 units bet
* Score

# Use

To choose the model to optimize change `model_num` in the 2nd box of the notebook.  This refers to list of models from the csv (the first model in the csv is 0, 2nd is 1, etc....)

There is only one other feature to consider.  `remove_fight_island` in the first box of the notebook can be set to `True` if you want to remove Fight Island fights from the model optimization process.

That's it!  Run the whole notebook.  There will be an attempt to optimize the model using cross validation on a training set.  The final score is determined on a test set that the model will never see.  The model will be saved back into `models.csv`
