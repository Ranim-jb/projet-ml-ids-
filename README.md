# Interprétabilité d'un détecteur d'intrusion — UNSW-NB15

Projet de machine learning appliqué à la cybersécurité : comparaison d'une régression logistique, d'une Random Forest et de XGBoost, puis analyse des variables avec MDI, permutation et SHAP.

Question centrale : le modèle identifie-t-il des comportements d'attaque ou des particularités du jeu de données et de sa collecte ?

## Résultats

**Attention à l'ordre des partitions :** les fichiers fournis sont inversés par rapport aux tailles canoniques UNSW. `UNSW_NB15_training-set.csv` contient 82 332 lignes (taille du test canonique), alors que `UNSW_NB15_testing-set.csv` en contient 175 341 (taille du train canonique). Pour rester cohérent avec les noms des fichiers, le projet entraîne sur le premier et évalue sur le second; l'évaluation présentée n'est donc pas un score sur le test canonique UNSW.

Après nettoyage, le train et la validation du projet contiennent chacun 38,9 % d'attaques, contre 51,8 % pour la partition d'évaluation du projet (fichier `testing-set.csv`) avec ses recouvrements; cette proportion est de 51,4 % après leur retrait. Les modèles sont ajustés sur le train; les comparaisons, explications et ablations sont faites sur la validation. Les encodeurs d'arbres font partie du pipeline de recherche d'hyperparamètres : ils sont donc ajustés séparément dans chaque fold de validation croisée. L'évaluation du fichier `testing-set.csv` est réservée au compte rendu final et ne sert pas à retoucher le modèle.

| Modèle | Partition | PR-AUC | ROC-AUC | F1 attaque |
|---|---|---:|---:|---:|
| Régression logistique | Validation | 0.9446 | 0.9589 | 0.8454 |
| Random Forest | Validation | 0.9924 | 0.9946 | 0.9590 |
| XGBoost | Validation | 0.9942 | 0.9959 | 0.9642 |
| Régression logistique | Évaluation `testing-set.csv`, recouvrements conservés | 0.9568 | 0.9581 | 0.8401 |
| Random Forest | Évaluation `testing-set.csv`, recouvrements conservés | 0.9764 | 0.9751 | 0.8470 |
| XGBoost | Évaluation `testing-set.csv`, recouvrements conservés | 0.9755 | 0.9751 | 0.8510 |
| Régression logistique | Évaluation sans recouvrements train/évaluation | 0.9562 | 0.9582 | 0.8387 |
| Random Forest | Évaluation sans recouvrements train/évaluation | 0.9761 | 0.9754 | 0.8461 |
| XGBoost | Évaluation sans recouvrements train/évaluation | 0.9752 | 0.9752 | 0.8502 |

Pour XGBoost, le rappel de la classe attaque passe de 0.962 en validation à 0.756 sur la partition d'évaluation du projet, tandis que la précision passe de 0.966 à 0.974. Le rappel de `Fuzzers` passe de 0.874 à 0.259 alors que celui de `Normal` reste proche de 0.979 puis 0.978; l'écart de rappel ne s'explique donc pas uniquement par une variation de prévalence. La différence de composition et le décalage des variables sont des explications possibles, pas une preuve de causalité.

![Courbes précision-rappel calculées sur la validation](figures/pr_curves_validation.png)

Au seuil de référence fixé à 0,5, XGBoost obtient sur la validation 141 faux positifs et 160 faux négatifs (matrice de confusion `[[6700, 141], [160, 4188]]`, ordre normal/attaque). Les faux négatifs correspondent à des attaques manquées; les faux positifs consomment du temps d'analyste et alimentent la fatigue d'alerte. Ce seuil est conservé comme référence, pas présenté comme optimal. En pratique, son choix dépend du coût relatif des erreurs et de la capacité de triage; toute calibration doit se faire sur la validation, jamais sur le test final.

### Décalage train/test

Après nettoyage, la prévalence des attaques est de 38,9 % dans le train et la validation du projet, contre 51,8 % dans la partition d'évaluation nommée `testing-set.csv` (51,4 % après retrait des recouvrements). La composition des familles change également : `Fuzzers` passe de 8,6 % du train à 15,0 % de l'évaluation, et `Exploits` de 13,7 % à 18,4 %; la part `Normal` baisse de 61,1 % à 48,2 %. Cette partition d'évaluation correspond à la partition d'entraînement selon les tailles canoniques UNSW.

Parmi les dix variables les plus importantes selon SHAP sur la validation, ces décalages univariés train/test sont observés :

| Variable | KS D | Médiane train | Médiane test |
|---|---:|---:|---:|
| `dbytes` | 0.077 | 354 | 354 |
| `ct_srv_dst` | 0.072 | 3 | 3 |
| `ct_state_ttl` | 0.069 | 1 | 1 |
| `ct_dst_src_ltm` | 0.062 | 2 | 2 |

`sttl` prend quelques valeurs discrètes; sa médiane peut donc basculer autour du seuil des 50 % et masquer la forme de la distribution. Voici la part des quatre valeurs dominantes après nettoyage et découpage :

| Valeur `sttl` | Train projet | Évaluation `testing-set.csv` |
|---:|---:|---:|
| 0 | 0.5 % | 0.7 % |
| 31 | 29.8 % | 36.3 % |
| 62 | 16.5 % | 14.6 % |
| 254 | 53.0 % | 48.3 % |

Les autres valeurs de `sttl` sont rares. KS D compare les distributions complètes; ces écarts descriptifs ne démontrent pas à eux seuls la cause de la baisse de rappel.

![Importances RF MDI, permutation et SHAP calculées sur la validation](figures/feature_importance_validation.png)

### Sensibilité aux doublons entre partitions

Après nettoyage interne (valeurs manquantes/non finies et doublons dans chaque partition), l'évaluation du projet (`testing-set.csv`) contient 107 740 flux. Parmi eux, 1 722 (1,6 %) ont les mêmes caractéristiques qu'un flux du train. Le notebook présente les scores sur tous les flux nettoyés, puis sur les 106 018 flux restants après retrait des recouvrements. Les F1 changent peu : XGBoost 0.8510 contre 0.8502, Random Forest 0.8470 contre 0.8461 et régression logistique 0.8401 contre 0.8387. Ce sont des variantes de l'évaluation du projet, et non deux scores sur le test canonique UNSW.

![F1 sur la validation et les deux variantes du test](figures/f1_validation_vs_test.png)

### Ablation sur validation

En retirant conjointement `sttl`, `dttl` et les dix variables `ct_*` (dont `ct_state_ttl` et `ct_dst_src_ltm`), le F1 Random Forest passe de 0.9590 à 0.9007 et la PR-AUC de 0.9924 à 0.9721. Les hyperparamètres ne sont pas réajustés après l'ablation. Cette baisse montre que ce groupe porte une part importante du signal prédictif; elle ne permet pas de départager signal réseau et particularités de collecte.

### Stabilité SHAP

Trois Random Forest sont entraînées sur des sous-échantillons stratifiés différents (80 % du sous-ensemble d'entraînement). Les trois utilisent le même `X_val` indépendant pour l'explication; le Jaccard moyen des ensembles top-10 est de 1.00. Sur les 42 variables, la corrélation de rang de Spearman moyenne est de 0.990 (0.987–0.993 selon les paires), donc les rangs globaux sont proches. Pour les dix variables communes, la corrélation moyenne entre les rangs est de 0.943 (paires 1–2 : 0.964; 1–3 : 0.939; 2–3 : 0.927). Ces mesures portent sur les rangs, pas sur la stabilité des contributions individuelles.

Les figures intégrées ci-dessus sont produites par les cellules du notebook. Exécuter le notebook de haut en bas pour les régénérer.

## Données

Télécharger les deux CSV décrits dans [data/README.md](data/README.md) et les placer dans `data/`. Attention : les fichiers fournis portent des noms inversés par rapport aux tailles des partitions canoniques UNSW :

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

Les CSV ne sont pas inclus dans Git. Voir [data/README.md](data/README.md) pour les consignes. Le notebook supprime les identifiants, valeurs non finies/manquantes et doublons internes; il écarte aussi du test les doublons exacts de caractéristiques présents dans le train, sans consulter leurs étiquettes.

## Installation et exécution

Windows PowerShell, Python 3.12 recommandé :

```powershell
cd C:\projet-ml-ids
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Ouvrir JupyterLab depuis l'URL affichée dans le terminal, puis ouvrir `projet1_unsw_nb15_interpretabilite.ipynb`. Exécuter les cellules dans l'ordre. La partition provenant du fichier `testing-set.csv` n'est évaluée que dans le bloc final, avec et sans recouvrements train/évaluation. En raison de l'inversion des noms, cette mesure ne correspond pas au test canonique UNSW; ne pas modifier le modèle à partir de ces résultats.

## Reproductibilité et limites

- Graine fixée à 42 pour les découpages, les modèles et les échantillons.
- L'encodeur et les modèles sont ajustés sur le train seulement.
- Les explorations, importances, exemples SHAP et l'ablation utilisent la validation.
- Les noms des deux CSV sont inversés par rapport aux tailles canoniques; l'évaluation du projet porte sur la partition publiée comme train.
- Le découpage est non temporel; les fichiers ont des proportions et des familles d'attaques différentes après nettoyage.
- SHAP porte sur un échantillon de validation; les variables corrélées peuvent se partager l'importance.
- Un seul jeu est étudié : les performances ne garantissent pas la généralisation à du trafic réel.

## Références

1. N. Moustafa et J. Slay (2015). “UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set).” *MilCIS*, 1–6. [doi:10.1109/MilCIS.2015.7348942](https://doi.org/10.1109/MilCIS.2015.7348942).
2. N. Moustafa et J. Slay (2016). “The evaluation of Network Anomaly Detection Systems: Statistical analysis of the UNSW-NB15 data set and the comparison with the KDD99 data set.” *Information Security Journal: A Global Perspective*, 25(1–3), 18–31. [doi:10.1080/19393555.2015.1125974](https://doi.org/10.1080/19393555.2015.1125974).
3. M. Ring et al. (2019). “A survey of network-based intrusion detection data sets.” *Computers & Security*, 86, 147–167. [doi:10.1016/j.cose.2019.06.005](https://doi.org/10.1016/j.cose.2019.06.005).

## Auteur

Ranim Jbeli — [profil GitHub](https://github.com/Ranim-jb).

## Métadonnées suggérées pour GitHub

- **Description** : Interprétabilité d'un détecteur d'intrusion sur UNSW-NB15 avec Random Forest, XGBoost, SHAP et analyse du décalage train/test.
- **Topics** : `cybersecurity`, `intrusion-detection`, `machine-learning`, `unsw-nb15`, `explainable-ai`, `shap`, `jupyter-notebook`
