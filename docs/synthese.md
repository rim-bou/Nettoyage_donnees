
---

### 🔹 2. Le document de synthèse (pour ton rendu)

Dans `docs/`, crée un fichier `synthese_avant_apres.md` (ou un .docx si tu préfères) et écris par exemple :

```markdown
# Synthèse du nettoyage des données – Projet FastIA

## 1. Description du dataset initial
- 10 000 lignes, 9 colonnes numériques
- Valeurs manquantes principales :
  - `score_credit` ≈ 53 %
  - `historique_credits` ≈ 53 %
  - `loyer_mensuel` ≈ 29 %

## 2. Problèmes identifiés
- Valeurs manquantes nombreuses
- Outliers :
  - `loyer_mensuel` négatif
  - `poids` très faible pour des adultes
  - `taille` très faible pour des adultes
- Variables sensibles (revenu, loyer) à traiter avec soin

## 3. Choix méthodologiques
- Pas de suppression massive de lignes (préserver le volume, éviter >2 % de perte)
- Correction des valeurs aberrantes en les remplaçant par NaN
- Clipping des revenus et montants de prêt au 1er et 99e centile
- Imputation des NaN par médiane (robuste aux valeurs extrêmes)

## 4. Comparatif avant / après
Les fichiers :
- `stats_avant.csv`
- `stats_apres.csv`

montrent l'évolution des moyennes, médianes et écarts types après nettoyage.

## 5. Résultat
- Dataset final sans valeurs manquantes
- Outliers manifestement faux corrigés
- Fichier `fichier-de-donnees-numeriques-clean.csv` prêt pour l'entraînement d'un modèle d'IA.
