# Analyse des stéréotypes dans les publicités automobiles

Ce dépôt contient un projet d'application en **Sciences des Données** dédié à l'étude et la détection des stéréotypes (de genre, sociaux, comportementaux, etc.) au sein des campagnes publicitaires de l'industrie automobile.

## Présentation du projet

La publicité automobile véhicule historiquement des codes culturels et sociaux marqués (performance et puissance associées à la masculinité, sécurité et praticité associées à la famille ou aux femmes, statut social, etc.). 
L'objectif de ce projet est d'utiliser des techniques d'analyse de données, de traitement automatique du langage naturel (NLP) et/ou de vision par ordinateur pour quantifier, visualiser et analyser l'évolution et la présence de ces biais dans un corpus de publicités automobiles.

## Méthodologie & Approche Data Science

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


---
*Projet réalisé dans le cadre du cours "cas d'application en Sciences des Données" de L3.*
