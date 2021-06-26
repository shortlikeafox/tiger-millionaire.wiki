[TM-get-bets.ipynb](https://github.com/shortlikeafox/tiger-millionaire/blob/master/get_bets/TM-get-bets.ipynb)

# Usage
trains a model to predict the bets for upcoming fights.

Variables to set
* `remove_fight_island` in cell 2.  If set to True removes all fights that occurred on fight island from the training set.

* The model with the highest score will automatically be used.

# Output
`output_df` has the fighter names and probabilities of victory.  Can be used for the [Kaggle UFC Bet Contest](https://www.kaggle.com/mdabbert/ultimate-ufc-dataset/tasks?taskId=4905)