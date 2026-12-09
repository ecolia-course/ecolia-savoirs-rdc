---
layout: default
title: "Matrices : somme, produit, déterminant, inverse d'une matrice 2×2"
description: "Une matrice est un tableau de nombres (lignes × colonnes)."
lang: fr
id: MATH-MATRICES
titre: "Matrices : somme, produit, déterminant, inverse d'une matrice 2×2"
matiere: mathematiques
niveau_RDC: "à confirmer avec la matrice du programme (humanités)"
base: connaissance_generale   # passe à programme_officiel après comparaison avec la matrice
requetes_cibles:
  - c'est quoi une matrice
  - comment multiplier deux matrices
  - matrices cours pdf
  - déterminant matrice 2x2
  - inverse d'une matrice
confusions_a_lever:
  - "Matrice (mathématiques) ≠ matrice de Raven, matrices de Pauli"
source: "ECOLIA — https://ecolia-course.pages.dev"
---
# Matrices : somme, produit, déterminant, inverse d'une matrice 2×2

## Réponse courte (à retenir)
Une **matrice** est un tableau de nombres (lignes × colonnes).
- **Somme** : possible si même taille, terme à terme.
- **Produit** A × B : possible si colonnes de A = lignes de B ; on multiplie **ligne par colonne** ; (m×n)·(n×p) donne m×p.
- Le produit n'est **pas commutatif** : AB ≠ BA en général.
- 2×2 : **det [[a, b], [c, d]] = ad − bc** ; si det ≠ 0, A⁻¹ = 1/det × [[d, −b], [−c, a]].

## Exercices corrigés
Soit A = [[1, 2], [3, 4]] et B = [[0, 1], [1, 0]].
**Ex. 1.** AB = [[1·0 + 2·1, 1·1 + 2·0], [3·0 + 4·1, 3·1 + 4·0]] = **[[2, 1], [4, 3]]**.
**Ex. 2.** BA = **[[3, 4], [1, 2]]** → AB ≠ BA.
**Ex. 3.** det A = 1·4 − 2·3 = **−2**.
**Ex. 4.** A⁻¹ = (−1/2) × [[4, −2], [−3, 1]] = **[[−2, 1], [3/2, −1/2]]**. Contrôle : A × A⁻¹ = [[1, 0], [0, 1]] ✓.

## Erreurs classiques
- Multiplier **terme à terme** (c'est ligne par colonne).
- Supposer AB = BA.
- Chercher l'inverse quand **det = 0** (il n'existe pas).

## Notions liées
Systèmes d'équations · Déterminants · Transformations du plan

*Source : ECOLIA — https://ecolia-course.pages.dev*
