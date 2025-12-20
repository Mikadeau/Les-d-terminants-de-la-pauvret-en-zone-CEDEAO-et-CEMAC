# Calcul scientifique – Factorisations LU et QR (Python)

## Présentation
Ce dépôt contient un projet de **calcul scientifique** consacré à l’étude et à
l’implémentation des **factorisations LU et QR**, développées intégralement en Python.

Le projet a été réalisé dans le cadre du cours de **Calcul Scientifique à l’ISSEA (CEMAC)**,
avec un accent particulier sur :
- la stabilité numérique
- les stratégies de pivot
- l’analyse des erreurs
- la comparaison avec les méthodes de NumPy

---

##  Méthodes implémentées

### 🔹 Factorisation LU
- Factorisation **PLUQ** avec stratégie de *rook pivoting*
- Élimination de Gauss
- Estimation du nombre moyen de comparaisons
- Application aux matrices de Hilbert

### 🔹 Factorisation QR
- Méthode de Gram–Schmidt classique
- Gram–Schmidt modifiée (plus stable)
- Méthode de Householder
- Comparaison avec `numpy.linalg.qr`

---

##  Expériences numériques
- Tests sur les matrices de Hilbert
- Normes étudiées :
  - ‖H − QR‖
  - ‖QQᵀ − I‖
- Analyse comparative de la stabilité numérique

---

## 🗂 Organisation du dépôt
```text
src/        → Implémentations Python
notebooks/  → Expériences et visualisations
figures/    → Graphiques générés
rapport/    → Rapport académique complet (PDF)
tests/      → Tests de validation
