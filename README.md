# Détection de fausses nouvelles (NLP)

Classification d'articles de presse en anglais, vrais ou faux, par traitement du langage naturel, avec une petite application web de démonstration.

Projet de master réalisé en binôme par Adel Sidi M'Hamed et Mohamed Abderrahmane Ebnou (Faculté des Sciences de Bizerte, Université de Carthage, 2021/2022).

![Interface de la démo](docs/demo.jpg)

## Méthode

1. **Données** : jeu de la compétition Kaggle « Fake News », 20 800 articles (10 413 faux, 10 387 vrais). La page de la compétition n'est plus en ligne ; le rapport cite aussi [cette page Kaggle](https://www.kaggle.com/shahidkhan1/fake-news-detection-using-lstm-90-accuracy/data).
2. **Nettoyage** : ponctuation, mots vides, racinisation (Porter).
3. **Vectorisation** : TF-IDF.
4. **Comparaison** de six modèles : test sur 20 % des données, puis validation croisée à 10 plis.

## Résultats (exactitude)

| Modèle | Test (20 %) | Validation croisée |
|---|---|---|
| **SVM** | **97,3 %** | **97,0 %** |
| AdaBoost | 96,7 % | 96,7 % |
| Régression logistique | 96,4 % | 96,1 % |
| Arbre de décision | 95,6 % | 96,1 % |
| Random Forest | 93,0 % | 93,2 % |
| KNN | 85,6 % | 85,7 % |

Le SVM obtient le meilleur score. La démo utilise la régression logistique.

## Lancer la démo

Versions d'origine du projet : Python 3.6 à 3.8.

```bash
cd demo
pip install -r requirements.txt
python index.py
```

Ouvrir ensuite http://127.0.0.1:5000 et coller le texte d'un article en anglais.

Pour relancer le notebook, installer `requirements-notebook.txt` et placer le fichier `train.csv` du jeu de données dans un dossier `fake-news/`.

## Contenu

- `Fake_News_Detection.ipynb` : préparation des données, entraînement et comparaison
- `demo/` : application Flask, modèle et vectoriseur entraînés
- `docs/` : rapport et présentation

## Limites

- Le nom de l'auteur fait partie du texte d'entraînement : le modèle peut reconnaître des auteurs plutôt que le style d'un faux article.
- La démo n'applique pas au texte saisi le nettoyage utilisé à l'entraînement.
- Le modèle ne connaît que des articles en anglais de ce jeu de données.
