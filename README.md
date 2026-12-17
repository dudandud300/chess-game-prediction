# Can we predict the outcome before the first move?

**Python · scikit-learn · Lichess**

Logistic regression correctly predicted the outcome of **63% of games** in the test set. It missed every draw.

![Confusion matrix for logistic regression. No games were classified as draws.](assets/confusion-matrix.png)

Every value in the middle column is zero. The model predicted a win for White or Black in every game. Its macro F1 score was **0.43**.

I also tried to predict game length. Linear regression missed by 25.12 turns on average. Some players may appear in both the training and test sets.

[Notebook](chess.ipynb) · [Lichess on Kaggle](https://www.kaggle.com/datasets/datasnaek/chess)

<details>
<summary>Model evaluation and reproducibility</summary>

The R-squared for game length was 0.051. The [notebook](chess.ipynb) includes saved results, limitations and a description of AI assistance.

Run chess.ipynb from top to bottom.

From this directory run `python -m pip install -r requirements.txt` and then `python -m jupyterlab`.

</details>

Download the CSV and save it as `data/games.csv`. [Download instructions](data/README.md)

<details>
<summary>Data sources and citations</summary>

- datasnaek. [Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess). Kaggle.

</details>
