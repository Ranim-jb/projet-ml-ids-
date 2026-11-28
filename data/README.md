# Données (non versionnées)

Placer ici les deux fichiers CSV utilisés par le projet :

- `UNSW_NB15_training-set.csv` (82 332 lignes)
- `UNSW_NB15_testing-set.csv` (175 341 lignes)

**Attention :** ces noms sont inversés par rapport aux tailles des partitions canoniques UNSW (train : 175 341 lignes; test : 82 332 lignes). Le notebook suit les noms des fichiers : il entraîne sur le premier et utilise le second pour l'évaluation finale. Cette évaluation n'est donc pas un score sur le test canonique UNSW. Si tu télécharges les partitions canoniques avec les noms corrects, adapte les lignes `read_csv` et vérifie le protocole avant d'interpréter les résultats.

Sources : page officielle UNSW Canberra (UNSW-NB15) ou Kaggle (chercher « UNSW-NB15 »).
Ne pas utiliser les 4 gros fichiers bruts `UNSW-NB15_1.csv` à `_4.csv` (colonnes différentes).
Si les noms diffèrent, modifier les lignes `read_csv` du notebook; ne pas renommer les fichiers sans vérifier leur nombre de lignes et leur partition canonique.
