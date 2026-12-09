---
layout: default
title: "Suites numériques : arithmétique, géométrique, formules et sommes"
description: "Une suite (uₙ) associe un nombre à chaque entier n."
lang: fr
id: MATH-SUITES
titre: "Suites numériques : arithmétique, géométrique, formules et sommes"
matiere: mathematiques
niveau_RDC: "à confirmer avec la matrice du programme (humanités)"
base: connaissance_generale   # passe à programme_officiel après comparaison avec la matrice
requetes_cibles:
  - suites numériques
  - suites numériques formules
  - suites numériques exercices corrigés pdf
  - suite arithmétique formule
  - suite géométrique formule
source: "ECOLIA — https://ecolia-course.pages.dev"
---
# Suites numériques : arithmétique, géométrique, formules et sommes

## Réponse courte (à retenir)
Une **suite** (uₙ) associe un nombre à chaque entier n.
- **Arithmétique** (raison r) : uₙ₊₁ = uₙ + r ; **uₙ = u₀ + n r**.
- **Géométrique** (raison q) : uₙ₊₁ = q uₙ ; **uₙ = u₀ qⁿ**.
- Somme de n + 1 termes (u₀ à uₙ) : arithmétique **(n + 1)(u₀ + uₙ)/2** ; géométrique (q ≠ 1) **u₀ (1 − qⁿ⁺¹)/(1 − q)**.

## Exercices corrigés
**Ex. 1 (arithmétique).** u₀ = 3, r = 4 : u₁₀ = 3 + 10 × 4 = **43** ; somme u₀…u₁₀ = 11 × (3 + 43)/2 = **253**.
**Ex. 2 (géométrique).** u₀ = 2, q = 3 : u₄ = 2 × 3⁴ = **162** ; somme u₀…u₄ = 2(1 − 3⁵)/(1 − 3) = **242** (2 + 6 + 18 + 54 + 162 ✓).
**Ex. 3 (reconnaître).** 5 ; 8 ; 11 ; 14 : différence constante 3 → arithmétique de raison **3**.

## Convergence
Géométrique de raison q : si |q| < 1, qⁿ → 0 ; si q > 1, qⁿ → +∞.

## Erreurs classiques
- Confondre l'indice de départ (u₀ ou u₁) : le **nombre de termes** change.
- Mélanger les formules arithmétique/géométrique.
- Oublier que uₙ = u₀ + n r commence à **u₀**.

## Notions liées
Limites · Récurrence · Logarithme

*Source : ECOLIA — https://ecolia-course.pages.dev*
