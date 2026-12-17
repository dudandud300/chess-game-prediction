# Chess game outcome and length

**Python, Scikit-learn**

**Data** · [Lichess on Kaggle](https://www.kaggle.com/datasets/datasnaek/chess)

Download the CSV and save it as `data/games.csv`. [Download instructions](data/README.md)

Can ratings and game settings predict the winner or the length of a chess game before the first move?

Logistic regression reached 0.63 accuracy and 0.43 macro F1 on the test set. Draws proved difficult to identify. For game length, linear regression had a mean absolute error of 25.12 turns and an R-squared of 0.051. Ratings offered more information about decisive outcomes than game length.

The [notebook](chess.ipynb) includes saved results, limitations and a description of AI assistance. Players may appear in both training and test games.

## Reproduce

Run chess.ipynb from top to bottom.

From this directory run `python -m pip install -r requirements.txt` and then `python -m jupyterlab`.

<details>
<summary>Data sources and citations</summary>

- datasnaek. [Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess). Kaggle.

</details>
