# 🚗 Analyse des stéréotypes dans les publicités automobiles

Ce dépôt contient un projet d'application en **Sciences des Données** dédié à l'étude et la détection des stéréotypes (de genre, sociaux, comportementaux, etc.) au sein des campagnes publicitaires de l'industrie automobile.

## 📋 Présentation du projet

La publicité automobile véhicule historiquement des codes culturels et sociaux marqués (performance et puissance associées à la masculinité, sécurité et praticité associées à la famille ou aux femmes, statut social, etc.). 

L'objectif de ce projet est d'utiliser des techniques d'analyse de données, de traitement automatique du langage naturel (NLP) et/ou de vision par ordinateur pour quantifier, visualiser et analyser l'évolution et la présence de ces biais dans un corpus de publicités automobiles.

## 📁 Structure du dépôt

Ce dépôt est volontairement épuré et ne contient que l'essentiel pour comprendre et reproduire l'analyse :

* **`README.md`** : Documentation générale du projet, méthodologie et résultats clés.
* **[Nom_de_votre_fichier.ipynb / .py / .pdf]** *(à adapter selon votre second fichier)* : Contient l'intégralité du code source, les étapes de prétraitement, les analyses exploratoires, la modélisation et les visualisations.

## 🛠️ Méthodologie & Approche Data Science

1. **Collecte et Prétraitement des données (Data Cleaning)** :
   * Nettoyage des textes (slogans, scripts, descriptions) et/ou standardisation des métadonnées (marque, année, type de véhicule, cible).
   * Tokenisation, lemmatisation et suppression des mots vides (*stopwords*).

2. **Analyse Exploratoire des Données (EDA)** :
   * Distribution des représentations selon le genre, l'âge ou le rôle des personnages.
   * Analyse des fréquences lexicales (TF-IDF, n-grammes) associées aux différents segments de véhicules (SUV, citadines, sportives, familiales).

3. **Modélisation et Détection des biais** :
   * *Analyse de sentiments et d'associations de mots* (Word Embeddings) pour mesurer la proximité sémantique entre certains attributs (ex: "puissance", "sécurité", "élégance") et des marqueurs genrés ou sociaux.
   * *Classification / Clustering* pour regrouper les publicités selon les archétypes narratifs utilisés.

4. **Visualisation des résultats** :
   * Graphiques comparatifs, nuages de mots et matrices de corrélation mettant en lumière les tendances majeures.

## 🚀 Utilisation

Pour consulter ou exécuter l'analyse :

1. Clonez ce dépôt sur votre machine locale :
   ```bash
   git clone https://github.com/votre-utilisateur/nom-du-repo.git
   ```
2. Ouvrez le fichier principal du projet (via Jupyter Notebook, Google Colab, ou votre éditeur Python préféré).
3. Assurez-vous d'avoir installé les bibliothèques standards de Data Science utilisées dans le projet (ex: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `nltk` ou `spacy`).

## 📊 Principaux enseignements

*(Vous pouvez compléter cette section avec 2 ou 3 conclusions phares tirées de votre étude, par exemple :)*
* **Segmentation marquée :** Une forte corrélation persiste entre le type de carrosserie (ex. SUV/berlines puissantes vs citadines) et le champ lexical utilisé.
* **Évolution temporelle :** Bien que les stéréotypes explicites tendent à diminuer dans les campagnes récentes, des biais implicites subsistent dans le choix des décors et des arguments de vente.

---
*Projet réalisé dans le cadre d'une application en Sciences des Données.*