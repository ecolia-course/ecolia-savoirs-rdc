---
layout: default
title: "Dérivée : définition, formules, dérivée d'un produit et d'un quotient, tangente"
description: "La dérivée f'(a) est le nombre qui mesure la pente de la tangente à la courbe en x = a (taux de variation instantané)."
lang: fr
id: MATH-DERIV
titre: "Dérivée : définition, formules, dérivée d'un produit et d'un quotient, tangente"
matiere: mathematiques
niveau_RDC: "à confirmer avec la matrice du programme (humanités)"
base: connaissance_generale   # passe à programme_officiel après comparaison avec la matrice
requetes_cibles:
  - c'est quoi une dérivée
  - dérivée formule
  - dérivée exercices corrigés pdf
  - dérivée définition simple
  - dérivée de 1/x
  - comment dériver
confusions_a_lever:
  - "Dérivée d'une fonction ≠ dérivée partielle (niveau supérieur)"
source: "ECOLIA — https://ecolia-course.pages.dev"
---
# Dérivée : définition, formules, dérivée d'un produit et d'un quotient, tangente

## Réponse courte (à retenir)
La **dérivée** f'(a) est le **nombre qui mesure la pente de la tangente** à la courbe en x = a (taux de variation instantané).
Si f' > 0 sur un intervalle, f est **croissante** ; si f' < 0, f est **décroissante**.

## Formules de base
| f(x) | f'(x) |
|---|---|
| constante k | 0 |
| xⁿ | n xⁿ⁻¹ |
| 1/x | −1/x² |
| √x | 1/(2√x) |
| sin x | cos x |
| cos x | −sin x |
| eˣ | eˣ |
| ln x | 1/x |

Règles : (u + v)' = u' + v' · (k u)' = k u' · **(u v)' = u'v + u v'** · **(u/v)' = (u'v − u v')/v²**.

## Exercices corrigés
**Ex. 1.** f(x) = 3x² − 5x + 2 → f'(x) = **6x − 5**.
**Ex. 2.** f(x) = x³ ; pente en x = 2 : f'(2) = 3 × 2² = **12**.
**Ex. 3.** f(x) = (x² + 1)(x − 3) → u' v + u v' = 2x(x − 3) + (x² + 1) = **3x² − 6x + 1** (contrôle : en développant x³ − 3x² + x − 3, on dérive pareil ✓).
**Ex. 4.** f(x) = x/(x + 1) → [1·(x + 1) − x·1]/(x + 1)² = **1/(x + 1)²**.
**Ex. 5 (tangente).** f(x) = x² en x = 1 : f(1) = 1, f'(1) = 2 → y = 2(x − 1) + 1 = **2x − 1**.

## Erreurs classiques
- **(u v)' = u' v'** : faux.
- Dérivée d'un quotient : oublier le carré du dénominateur ou inverser l'ordre u'v − uv'.
- Dériver xⁿ en n x^n (oublier de diminuer l'exposant).
- Oublier que la dérivée d'une constante est 0.

## Notions liées
Limites · Études de fonctions · Primitives et intégrales

*Source : ECOLIA — https://ecolia-course.pages.dev*
