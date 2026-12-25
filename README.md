# Credit card fraud detection

**How much fraud can a model miss while still scoring 99.91% accuracy?** In the saved decision tree run, roughly one in four fraudulent transactions went undetected.

[Open the notebook](15_3_credit_card_fraud_detection.ipynb) · [Get the dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## Reading the results

The stratified test split contains 56,962 transactions, of which just 98 are labelled as fraud. The saved **decision tree baseline** reports the following results.

| Test metric | Value | What it measures |
| --- | ---: | --- |
| Accuracy | 99.91% | Share of all predictions that were correct |
| Fraud precision | 0.75 | Share of alerts that were fraud |
| Fraud recall | 0.74 | Share of fraud cases detected |
| Average precision | 0.561 | How well the model ranks fraud across thresholds |

The notebook also sets up a random forest search with stratified cross-validation and average precision as its objective. The figures above belong to the baseline. Rerun the later cells before comparing the two models.

## Reproduce the experiment

1. Download the anonymised transactions and put `creditcard.csv` beside the notebook. The CSV is excluded from this repository.
2. Create a virtual environment and run the commands below. The [full environment snapshot](requirements.txt) includes Windows-specific dependencies.
3. Run the cells in order. Check the class counts, the log transformation of `Amount` and the 80/20 split with seed 42 before training.

```sh
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn
python -m jupyter lab 15_3_credit_card_fraud_detection.ipynb
```

The notebook counts duplicate rows but leaves removal optional. If you change that choice, compare the resulting class balance and update the example row indices at the end.

**Attribution** · The original README credits [Mousom Koley](https://github.com/Mousam098). The dataset is the ULB Machine Learning Group’s credit card fraud dataset.
