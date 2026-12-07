# Détection de fraude sur PaySim : rapport technique

Ce document détaille les choix de modélisation, les résultats et les limites du projet. La détection porte sur le jeu PaySim (6 362 620 transactions, 8 213 fraudes, soit 0,129 %). Sauf mention contraire, toutes les mesures sont calculées sur l'ensemble de test temporel (steps 601 à 720 : 103 301 transactions, 1 328 fraudes), qui n'est utilisé ni pour l'entraînement, ni pour la calibration, ni pour le choix du seuil.

## 1. Contrainte : exclusion des variables de solde

La documentation PaySim indique que les transactions détectées comme fraude sont annulées, et que les colonnes de solde (oldbalanceOrg, newbalanceOrig, oldbalanceDest, newbalanceDest) ne doivent pas servir à la détection. Ces colonnes reflètent l'annulation des fraudes : les employer comme variables revient à lire partiellement la cible, c'est-à-dire à introduire une fuite de données. Un modèle exploitant ces colonnes atteint une PR-AUC proche de 0,999, valeur caractéristique d'une fuite. Elles sont entièrement exclues, elles ne sont pas chargées, et aucune variable n'en dérive.

## 2. Décisions de conception

| Décision | Justification |
|---|---|
| Exclure toutes les variables de solde | Annulation des fraudes, donc fuite de la cible (consigne du jeu de données). |
| Variables légitimes uniquement : amount, log_amount, type, step_hour, historiques émetteur et destinataire sur les steps strictement antérieurs, orig_is_new, dest_is_new, dest_is_merchant, ratios amt_to_dest_mean et amt_to_orig_mean | Toutes disponibles au moment du scoring, sans fuite ni solde. |
| XGBoost (tree_method hist), environ 38 secondes | Rapide et performant. Random Forest écarté car trop lent, LightGBM instable sur ce problème. |
| Régression logistique conservée comme témoin | Mesure l'apport du feature engineering indépendamment du modèle. |
| Découpage temporel avec vrai holdout (steps 601 à 720) | Non utilisé pour l'entraînement, la calibration ou le seuil. |
| Calibration isotone | Probabilités interprétables pour une règle de décision économique. |

## 3. Résultats sur l'ensemble de test

| Modèle | Variables | n | PR-AUC validation | PR-AUC test | ROC-AUC test | Score de Brier |
|---|---|---|---|---|---|---|
| Régression logistique | initial | 10 | 0,154 | 0,291 | 0,929 | 0,0106 |
| Régression logistique | amélioré | 19 | 0,255 | 0,344 | 0,942 | 0,0103 |
| XGBoost | initial | 10 | 0,386 | 0,513 | 0,956 | 0,0086 |
| XGBoost (retenu) | amélioré | 19 | 0,571 | 0,673 | 0,970 | 0,0072 |

Le périmètre initial (step, type, amount et historiques du destinataire) reproduit l'approche d'origine et atteint une PR-AUC de test proche de 0,51. Le feature engineering légitime porte cette valeur à 0,673, soit un gain relatif d'environ 32 %, sans aucune fuite.

## 4. Points de fonctionnement (XGBoost amélioré, test)

| Budget d'alertes | Alertes | Précision | Rappel | Fraudes détectées | Fraudes manquées |
|---|---|---|---|---|---|
| 0,5 % | 517 | 94,2 % | 36,7 % | 487 | 841 |
| 1 % | 1 033 | 70,6 % | 54,9 % | 729 | 599 |
| 2 % | 2 066 | 46,4 % | 72,2 % | 959 | 369 |
| 5 % | 5 165 | 21,6 % | 83,9 % | 1 114 | 214 |

En ne contrôlant que 0,5 % des transactions, le modèle détecte 37 % des fraudes avec une précision de 94 %. Le compromis précision-rappel reste réaliste, sans la précision parfaite que produirait l'usage des soldes.

## 5. Décision économique

Le seuil n'est pas choisi sur une métrique statistique mais sur le profit attendu, défini comme les pertes de fraude évitées, moins les coûts d'investigation, moins les coûts client des faux positifs.

Les hypothèses du scénario de base sont explicites et recalibrables : coût de review de 20 euros par alerte, taux de récupération de 25 % (soit 75 % de perte en cas de fraude non bloquée), efficacité de blocage de 90 %, et coût de faux positif croissant avec le montant (25 euros fixes plus 1 % du montant bloqué). Ce dernier terme traduit le fait que bloquer un gros virement légitime détériore la relation client. Le seuil est optimisé sur la seule période de validation, sous contrainte de capacité (au plus 2 % des transactions investiguées), puis évalué sur le test.

| Politique (test) | Taux d'alertes | Rappel en montant | Coût des faux positifs | Profit net |
|---|---|---|---|---|
| Ne rien alerter | 0 % | 0 % | 0 | 0 |
| Tout alerter | 100 % | 100 % | 164 M | 1 326 M |
| Tous les TRANSFER et CASH_OUT | 41,9 % | 100 % | 118 M | 1 373 M |
| Politique retenue (profit sous capacité) | 3,1 % | 97,6 % | 11 M | 1 445 M |

La politique ciblée dégage le profit le plus élevé en investiguant environ 30 fois moins de transactions que la règle qui alerte tout, car elle évite le coût des faux positifs sur les clients légitimes.

L'analyse de sensibilité (grille taux de récupération par coût de faux positif, seuil re-choisi à chaque point) montre que la politique ciblée domine les règles naïves sur toute la grille. Le principal levier du profit est le taux de récupération, davantage que le coût unitaire d'un faux positif.

Les montants de PaySim sont très élevés (une fraude vaut en moyenne près de 1,5 million), donc les profits absolus, en centaines de millions, sont surévalués et ne doivent pas être pris au pied de la lettre. Ce qui est robuste et transférable est la domination relative de la politique ciblée et le respect d'une capacité d'investigation réaliste.

## 6. Actions graduées

Plutôt qu'une décision binaire, trois actions sont modélisées.

| Action | Effet sur une fraude | Coût sur un client légitime | Capacité |
|---|---|---|---|
| Laisser passer | la fraude aboutit | nul | sans objet |
| Authentification renforcée (2FA) | stoppée dans environ 70 % des cas | friction faible et fixe (environ 3 euros), indépendante du montant | automatique |
| Bloquer et investiguer | stoppée dans environ 90 % des cas | coût analyste, plus un terme fixe et 1 % du montant | limitée |

Pour chaque transaction, le coût espéré de chaque action est calculé à partir de la probabilité calibrée et du montant, et l'action de coût minimal est retenue (règle de décision bayésienne). Comme le coût d'un faux blocage croît avec le montant alors que celui du 2FA est fixe, les cas incertains sont dirigés vers le 2FA, et le blocage est réservé aux fraudes à la fois probables et de montant élevé.

| Action | Transactions | Part | Montant moyen | Fraudes traitées |
|---|---|---|---|---|
| Laisser passer | 63 913 | 61,9 % | 107 k | 10 |
| Authentification renforcée (2FA) | 36 734 | 35,6 % | 227 k | 294 |
| Bloquer et investiguer | 2 654 | 2,6 % | 1,18 M | 1 024 |

Le profit passe de 1 448 M avec la politique binaire à 1 472 M avec les trois actions. Seulement 10 fraudes sur 1 328 passent entièrement, et la charge d'investigation tombe à 2,6 %. Le 2FA absorbe les cas intermédiaires à faible coût.

## 7. Robustesse : backtest à origine glissante

Le modèle est ré-estimé sur cinq fenêtres chronologiques glissantes. À chaque pli, l'entraînement porte sur le passé, la calibration sur la fenêtre suivante, et l'évaluation sur la fenêtre encore suivante.

| Fenêtre de test | Fraudes | PR-AUC | Profit (M) | Blocages % | 2FA % |
|---|---|---|---|---|---|
| 421-480 | 608 | 0,671 | 642 | 0,9 | 34,4 |
| 481-540 | 642 | 0,544 | 590 | 2,3 | 42,0 |
| 541-600 | 622 | 0,571 | 503 | 1,5 | 36,0 |
| 601-660 | 684 | 0,715 | 648 | 3,4 | 29,3 |
| 661-720 | 644 | 0,642 | 824 | 2,2 | 32,4 |

La PR-AUC vaut 0,629 plus ou moins 0,071 (de 0,54 à 0,72) et le profit 641 plus ou moins 117 M par fenêtre. La performance varie avec la période, conséquence de la dérive propre à PaySim, mais reste positive. La variabilité est ainsi quantifiée plutôt que résumée par un chiffre unique.

## 8. Variables les plus importantes (XGBoost amélioré)

1. Indicatrices de type d'opération (PAYMENT, TRANSFER, CASH_IN, CASH_OUT).
2. dest_is_new (0,14) : bénéficiaire jamais observé auparavant, signal fort et légitime.
3. dest_is_merchant (0,06) : un marchand ne reçoit pas de fraude dans ce jeu.
4. log_amount, step_hour et historiques.

La fraude cible des bénéficiaires nouveaux, par des opérations TRANSFER et CASH_OUT de montants élevés. Ce constat est cohérent avec le mécanisme décrit et transférable à d'autres jeux de données.

## 9. Reproduction

Exécuter les notebooks dans l'ordre.

1. notebooks/00_verification_donnees.ipynb : contrôles de qualité.
2. notebooks/01_exploration_donnees.ipynb : analyse exploratoire.
3. notebooks/02_preparation_donnees.ipynb : construction des variables sans solde, écriture de data/processed/features_fraude.parquet.
4. notebooks/03_modelisation.ipynb : entraînement, calibration, décision économique, backtest et exports (modèle dans models/, tables de résultats dans reports/).

Les tables de résultats citées dans ce rapport sont régénérées par le notebook 03.

## 10. Annexe : variable de chaînage testée puis écartée

Le mode opératoire décrit par PaySim (virement vers un compte relais, puis retrait) suggère une variable de chaînage : un compte qui vient de recevoir un virement puis initie une opération est suspect. Cette variable a été construite sans fuite, sur les steps strictement antérieurs : nombre et montant des virements reçus par le compte émetteur, et rapport du montant courant au montant reçu.

Le résultat est sans apport. L'importance de ces variables est nulle et la PR-AUC de test est inchangée (0,668 contre 0,672, soit une différence dans le bruit).

L'explication tient au simulateur. Sur 6 362 620 transactions, seuls 4 comptes ont reçu un virement puis initié une transaction, et aucun n'est frauduleux. PaySim ne conserve pas le lien d'identifiant entre les deux étapes de la fraude. Le chaînage existe conceptuellement mais n'est pas traçable dans les données : c'est une limite du simulateur et non du modèle. Sur des données réelles, où le lien de compte existe, cette variable serait un signal pertinent.
