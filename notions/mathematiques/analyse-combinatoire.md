---
layout: default
title: "Analyse combinatoire : factorielle, arrangements, combinaisons"
description: "n! = n × (n − 1) × … × 1 (0! = 1) : nombre de façons d'ordonner n objets."
lang: fr
id: MATH-COMBI
titre: "Analyse combinatoire : factorielle, arrangements, combinaisons"
matiere: mathematiques
niveau_RDC: "à confirmer avec la matrice du programme (humanités)"
base: connaissance_generale   # passe à programme_officiel après comparaison avec la matrice
requetes_cibles:
  - analyse combinatoire cours pdf
  - qu'est ce que la combinatoire
  - analyse combinatoire exercices
  - arrangement et combinaison différence
  - formule combinaison
source: "ECOLIA — https://ecolia-course.pages.dev"
---
# Analyse combinatoire : factorielle, arrangements, combinaisons

## Réponse courte (à retenir)
- **n! = n × (n − 1) × … × 1** (0! = 1) : nombre de façons d'ordonner n objets.
- **Arrangements** (l'ordre compte) : **A(n, p) = n!/(n − p)!**
- **Combinaisons** (l'ordre ne compte pas) : **C(n, p) = n!/(p!(n − p)!)**
- Question clé : « **l'ordre change-t-il le résultat ?** » oui → arrangement ; non → combinaison.

## Exercices corrigés
**Ex. 1.** 5! = **120**. Les lettres de RDC : 3! = **6** mots.
**Ex. 2.** A(5, 2) = 5 × 4 = **20** ; C(5, 2) = 20/2 = **10** ; C(10, 3) = 720/6 = **120**.
**Ex. 3 (podium).** 3 premières places parmi 8 coureurs : A(8, 3) = 8 × 7 × 6 = **336**.
**Ex. 4 (comité).** Choisir 3 personnes parmi 8 : C(8, 3) = **56** (= 336/6).
**Ex. 5.** Comité de 2 hommes parmi 5 et 1 femme parmi 4 : C(5, 2) × C(4, 1) = 10 × 4 = **40**.

## Erreurs classiques
- Utiliser C quand l'ordre compte (ou l'inverse).
- Oublier que **A(n, p) = p! × C(n, p)**.
- Additionner au lieu de **multiplier** les choix indépendants.

## Notions liées
Probabilités · Factorielle · Binôme de Newton

*Source : ECOLIA — https://ecolia-course.pages.dev*
