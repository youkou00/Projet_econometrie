# Analyse du taux de chômage des pays européens en 2022

## Contexte

Projet universitaire d'économétrie visant à expliquer les variations du taux de chômage dans les pays européens à partir d'indicateurs macroéconomiques (PIB, inflation, taux d'intérêt, dette publique, etc.).

## Problématique

> Quels sont les indicateurs communs aux différents pays européens permettant d'expliquer des variations du taux de chômage ?

## Données

- **Source** : Kaggle
- **Année** : 2022
- **Pays** : une quarantaine de pays européens
- **Variables** : taux de chômage, PIB/habitant, croissance PIB (annuelle/trimestrielle), inflation, taux d'intérêt, dette/PIB, balance courante, solde budgétaire

## Démarche

1. **Collecte et nettoyage** : suppression des valeurs manquantes, retrait de la zone euro (agrégat), exclusion de l'Ukraine (valeurs atypiques liées à la guerre)
2. **Analyse exploratoire** : boxplots, scatter plots, matrice de corrélation, ACP
3. **Spécification du modèle** : tests de transformations (logarithme), sélection de variables par BIC (méthode backward)
4. **Validation des hypothèses MCO** :
   - Hétéroscédasticité (Breusch-Pagan) → OK
   - Autocorrélation (Durbin-Watson) → OK
   - Normalité des résidus (Shapiro, QQ-plot) → OK
   - Multicolinéarité (VIF < 4) → OK
5. **Interprétation économique** des coefficients
6. **Variables indicatrices** : pays fondateurs de l'UE / effet guerre en Ukraine

## Modèle final retenu
log(Jobless.Rate) = β0 + β1*Interest.Rate + β2*Inflation.Rate

β3*log(Debt.GDP) + β4*log(GDPPA) + β5*Gov..Budget


| Indicateur | Valeur |
|------------|--------|
| R² ajusté  | 0.475  |
| F-statistic| 7.881  |
| RMSE       | 0.36   |

## Principaux résultats

| Variable | Effet sur le chômage | Interprétation |
|----------|----------------------|----------------|
| PIB par habitant (GDPPA) | Diminution | +10% de PIB/hab → -4,5% de chômage |
| Taux d'intérêt (Interest.Rate) | Diminution | +1 point → -8,2% de chômage |
| Dette/PIB (Debt.GDP) | Augmentation | +10% de dette → +3,2% de chômage |
| Inflation (Inflation.Rate) | Augmentation | +1 point → +1,2% de chômage |
| Solde budgétaire (Gov..Budget) | Non significatif | Effet non pertinent |

## Variables indicatrices

- **Pays fondateurs de l'UE** : non significatif → pas d'avantage structurel détecté
- **Ukraine** : très significatif (effet levier, distance de Cook ~0,97) → son retrait était justifié

## Outils utilisés

- R : tidyverse, ggplot2, corrplot, FactoMineR, stargazer, car, leaps, lmtest
- Régression linéaire multiple (MCO)
- ACP, sélection de modèle (BIC)

## Auteurs

- FOFANA Ladji Mohamed
- DELAR Emmarius

*Janvier 2024 - Cours d'économétrie*
