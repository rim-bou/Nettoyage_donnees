# Projet FastIA – Nettoyage de données numériques

## Objectif
Nettoyer et préparer un jeu de données numériques pour qu'il soit exploitable dans un projet d'IA
(scoring / risque crédit).

## Données
- Fichier brut : `data/fichier-de-donnees-numeriques-brut.csv`
- Fichier propre : `data/fichier-de-donnees-numeriques-clean.csv`
- 10 000 lignes, 9 variables numériques

## Méthodologie
1. Analyse exploratoire (EDA) : valeurs manquantes, distributions, outliers
2. Correction de valeurs aberrantes :
   - `loyer_mensuel < 0` → NaN
   - `poids < 30` pour `age >= 18` → NaN
   - `taille < 140` pour `age >= 18` → NaN
3. Clipping de `revenu_estime_mois` et `montant_pret` (1er–99e centile)
4. Imputation des valeurs manquantes par médiane
5. Export d'un CSV propre

## Fichiers importants
- `notebooks/01_nettoyage_OK.ipynb` : notebook complet
- `data/fichier-de-donnees-numeriques-clean.csv` : dataset final
- `docs/stats_avant.csv` et `docs/stats_apres.csv` : stats avant / après

## Exécution
```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_nettoyage_OK.ipynb
