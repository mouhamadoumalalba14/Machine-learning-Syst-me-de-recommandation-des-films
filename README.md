# Machine-learning-Syst-me-de-recommandation-des-films
Etude et implémentation d'un système de recommandation de films comparant plusieurs approches: classement par popularité, filtrage base sur le contenu (TF-IDF), filtrage collaboratif par factorisation matricielle(SVD) et recommandation hybride




Movie Recommender System – Étude et comparaison de différentes approches


1. Présentation du projet

Ce projet consiste en l’étude, l’exécution et l’analyse d’un système de recommandation de films à partir du notebook Kaggle « Movie Recommender System ». Il vise à comprendre et à comparer différentes approches algorithmiques permettant de proposer des films aux utilisateurs en fonction de leur popularité, de leurs caractéristiques et des préférences observées.

À travers ce travail, plusieurs méthodes de recommandation ont été étudiées, allant du classement par popularité aux approches basées sur le contenu, au filtrage collaboratif et à la recommandation hybride personnalisée.

L’objectif est notamment de comprendre les principes mathématiques et algorithmiques qui sous-tendent ces méthodes, ainsi que leurs avantages, leurs limites et leurs performances.


2. Approches étudiées et implémentées

Quatre approches de complexité croissante ont été étudiées et comparées :

1. Recommandation basée sur la popularité

Mise en place d’un classement des films à partir d’une note pondérée, afin de proposer les films les mieux classés en tenant compte de leur popularité.

2. Filtrage basé sur le contenu (Content-Based Filtering)

Utilisation de la méthode TF-IDF (Term Frequency–Inverse Document Frequency) pour représenter les caractéristiques textuelles des films, puis calcul de la similarité cosinus afin d’identifier les films présentant des contenus similaires.

3. Filtrage collaboratif par factorisation matricielle

Implémentation d’une approche collaborative utilisant l’algorithme SVD (Singular Value Decomposition) de la bibliothèque Surprise. Cette méthode exploite les évaluations des utilisateurs pour identifier des préférences et produire des recommandations personnalisées.

L’évaluation du modèle a été réalisée par validation croisée à cinq plis (5-fold cross-validation), avec la métrique RMSE (Root Mean Squared Error).

4. Système hybride personnalisé

Combinaison de plusieurs approches de recommandation afin de tirer parti de leurs complémentarités et d’améliorer la pertinence des suggestions proposées aux utilisateurs.

3. Objectifs du projet

* Comprendre les principes fondamentaux des systèmes de recommandation.
* Étudier différentes méthodes de recommandation et leurs mécanismes.
* Mettre en pratique des techniques de traitement et d’exploitation des données.
* Comprendre la factorisation matricielle et son application au filtrage collaboratif.
* Évaluer les performances d’un modèle à l’aide de métriques adaptées.
* Comparer les avantages et les limites des différentes approches.

4. Compétences et connaissances développées

Ce projet a permis de développer des connaissances et compétences en :

* Machine Learning et systèmes de recommandation.
* Traitement et représentation des données textuelles.
* TF-IDF et similarité cosinus.
* Algèbre linéaire et factorisation matricielle (SVD).
* Évaluation de modèles et validation croisée.
* Utilisation de bibliothèques Python dédiées au machine learning.
* Conception et comparaison d’approches algorithmiques.

5. Conclusion

Ce travail nous a permis de mieux comprendre les mécanismes qui se trouvent derrière les systèmes de recommandation utilisés dans les plateformes numériques. Il met en évidence l’intérêt de combiner les méthodes mathématiques, les techniques d’apprentissage automatique et l’analyse des données pour construire des systèmes de recommandation personnalisés.


PROFESSEUR : M. Thibaut Liard - Université de Limoges
MODULE: Machine Learning
