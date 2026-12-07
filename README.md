# Détection de fraude bancaire sur le jeu de données PaySim

Ce dépôt présente une chaîne complète de détection de fraude sur des transactions de paiement mobile, depuis la vérification des données jusqu'à une politique de décision fondée sur le profit. L'attention porte sur l'absence de fuite de données, sur une évaluation temporelle honnête et sur une lecture économique des résultats.

## Contexte et données

Le jeu PaySim simule des transactions de paiement mobile à partir de journaux réels agrégés. Il contient 6 362 620 transactions réparties sur 743 pas horaires, dont 8 213 fraudes, soit 0,129 %. La fraude n'apparaît que sur les opérations de type TRANSFER et CASH_OUT.

La documentation du jeu de données indique que les transactions détectées comme fraude sont annulées, et que les colonnes de solde (oldbalanceOrg, newbalanceOrig, oldbalanceDest, newbalanceDest) ne doivent pas servir à la détection. Ces colonnes reflètent l'annulation des fraudes et encodent donc une partie de la cible : les utiliser introduit une fuite de données, qui conduit à une PR-AUC proche de 0,999, artefact fréquent sur ce jeu. Elles ne sont pas chargées et aucune variable n'en dérive.

## Résultats principaux

Les mesures sont calculées sur un ensemble de test temporel (steps 601 à 720 : 103 301 transactions, 1 328 fraudes), distinct des périodes d'entraînement, de calibration et de choix du seuil.

| Modèle | PR-AUC test | ROC-AUC test | Score de Brier |
|---|---|---|---|
| XGBoost, 19 variables, calibré | 0,673 | 0,970 | 0,0072 |

La PR-AUC est retenue comme métrique principale en raison du fort déséquilibre des classes. La robustesse est estimée par un backtest à origine glissante sur cinq fenêtres chronologiques, qui donne une PR-AUC de 0,63 plus ou moins 0,07.

Le seuil de décision est choisi pour maximiser un profit attendu (pertes évitées, moins le coût des investigations, moins le coût client des faux positifs) sous contrainte de capacité. Une politique à trois actions (laisser passer, authentification renforcée, blocage) laisse passer 10 fraudes sur 1 328 pour une charge d'investigation de 2,6 %.

Le détail des choix, des hypothèses et des résultats figure dans le [rapport technique](reports/comparatif_modeles_improved.md).

## Organisation du dépôt

```
notebooks/
  00_verification_donnees.ipynb   Contrôles de qualité du jeu brut
  01_exploration_donnees.ipynb    Analyse exploratoire
  02_preparation_donnees.ipynb    Construction des variables sans fuite, export Parquet
  03_modelisation.ipynb           Entraînement, calibration, décision économique, backtest
reports/
  comparatif_modeles_improved.md  Rapport technique détaillé
requirements.txt
```

## Méthode

1. Exclusion des variables de solde. Les historiques par compte sont calculés sur les pas strictement antérieurs (fenêtres DuckDB ROWS ... 1 PRECEDING), afin d'éviter toute fuite temporelle.
2. Découpage chronologique, avec un ensemble de test qui n'est utilisé ni pour l'entraînement, ni pour la calibration, ni pour le choix du seuil.
3. Modèle XGBoost (tree_method hist, scale_pos_weight), comparé à une régression logistique servant de témoin.
4. Calibration isotone des probabilités, nécessaire à une décision économique interprétable.
5. Décision par minimisation du coût espéré parmi trois actions possibles.

## Reproduire les résultats

Le jeu de données n'est pas inclus dans le dépôt (voir `.gitignore`). Il faut le télécharger et placer le fichier dans `data/raw/` :
https://www.kaggle.com/datasets/ealaxi/paysim1/data

Installer les dépendances, puis exécuter les notebooks dans l'ordre 00, 01, 02, 03.

```bash
pip install -r requirements.txt
```

Dépendances principales : pandas, numpy, scikit-learn, xgboost, duckdb, matplotlib.

## Limites

1. Les montants de PaySim sont très élevés (une fraude vaut en moyenne près de 1,5 million). Les profits absolus sont donc surévalués ; seuls les écarts relatifs entre politiques sont transférables.
2. Le chaînage virement vers retrait décrit par PaySim n'est pas traçable dans les données, le simulateur ne conservant pas le lien entre les deux étapes. La variable correspondante a été testée puis écartée pour apport nul ; elle serait pertinente sur des données réelles. Voir l'annexe du rapport technique.
3. Les signaux d'un système réel (appareil, géolocalisation, ancienneté du compte) sont absents de ce jeu simulé.

## Référence

Jeu de données PaySim (Lopez-Rojas, Elmir et Axelsson), simulateur de transactions de paiement mobile.
https://www.kaggle.com/datasets/ealaxi/paysim1/data
