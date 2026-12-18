# Fake news detection (NLP)

Classification of English news articles as real or fake using natural language processing, with a small demo web application.

Master's project by Adel Sidi M'Hamed and Mohamed Abderrahmane Ebnou (Faculty of Sciences of Bizerte, University of Carthage, 2021/2022).

![Demo interface](docs/demo.jpg)

## Method

1. **Data**: dataset from the Kaggle "Fake News" competition, 20,800 articles (10,413 fake, 10,387 real). The competition page is no longer online; the report also cites [this Kaggle page](https://www.kaggle.com/shahidkhan1/fake-news-detection-using-lstm-90-accuracy/data).
2. **Cleaning**: punctuation, stop words, stemming (Porter).
3. **Vectorization**: TF-IDF.
4. **Comparison** of six models: test on 20% of the data, then 10-fold cross-validation.

## Results (accuracy)

| Model | Test (20%) | Cross-validation |
|---|---|---|
| **SVM** | **97.3%** | **97.0%** |
| AdaBoost | 96.7% | 96.7% |
| Logistic regression | 96.4% | 96.1% |
| Decision tree | 95.6% | 96.1% |
| Random forest | 93.0% | 93.2% |
| KNN | 85.6% | 85.7% |

SVM achieves the best score. The demo uses logistic regression.

## Run the demo

Original project versions: Python 3.6 to 3.8.

```bash
cd demo
pip install -r requirements.txt
python index.py
```

Then open http://127.0.0.1:5000 and paste the text of an English article.

To rerun the notebook, install `requirements-notebook.txt` and place the dataset's `train.csv` file in a `fake-news/` folder.

## Contents

- `Fake_News_Detection.ipynb`: data preparation, training and comparison
- `demo/`: Flask application, trained model and vectorizer
- `docs/`: report and presentation (in French)

## Limitations

- The author's name is part of the training text: the model may recognize authors rather than the style of a fake article.
- The demo does not apply the training-time text cleaning to the input text.
- The model only knows English articles from this dataset.
