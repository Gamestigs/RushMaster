# Étape 4 — Pépites : marqueurs verts → natif sur le NAS

> **Objectif** : pendant ou après le dérush, les plans marqués en **vert** sont envoyés dans la bibliothèque, après une fenêtre de validation, et leur version **native** est copiée sur le NAS.
> **Prérequis** : étape 3 + tests T7, T8.
> **Taille** : M

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T7 | découpe ffmpeg OK | extrait natif (in/out + 2 s) découpé par l'agent, sans Resolve |
| T7 | seul le Trim de Resolve marche | découpe via Resolve sur le Mac fixe (Resolve ouvert) |
| T7 | aucune découpe fiable | **fichier entier** copié ; in/out en base ; alerte de budget à 80 % des 3 To |
| T8 | panneau Workflow Integration OK | panneau latéral permanent dans Resolve |
| T8 | UIManager seulement | fenêtre de script |
| T10 (si déjà fait) | VLM rapide | descriptions pré-remplies dans la fenêtre ; sinon, complétées la nuit |

## Parcours utilisateur
1. Pendant le dérush, le monteur pose des **marqueurs verts** (geste déjà habituel, C10) :
   - marqueur **avec durée** = in/out du meilleur moment ;
   - marqueur **d'une image** = rush entier (Q2.5) ;
   - nom ou note du marqueur = mots-clés et description libres.
2. *« Rush Master : envoyer les pépites »* (ou le panneau).
3. Fenêtre de validation **obligatoire** (Q2.6) : une ligne par marqueur, avec vignette, mots-clés proposés (autocomplétion + suggestion de doublons), note, description. Les marqueurs déjà envoyés sont grisés.
4. Validation → les pépites apparaissent dans la plateforme ; copie native mise en file.

## Tâches de développement
| # | Tâche |
|---|---|
| 4.1 | Lecture des marqueurs verts sur la timeline (sur la règle et/ou sur les clips selon N16) et conversion en plages source |
| 4.2 | Fenêtre de validation (selon T8) + appel à l'API pour l'autocomplétion des mots-clés |
| 4.3 | Mémoire des marqueurs déjà envoyés (identifiant stocké dans la note du marqueur ou en base) |
| 4.4 | Endpoint `POST /pepites` : création ou **promotion** du plan en niveau 1 (fusion avec un plan de niveau 2 existant) |
| 4.5 | Agent : tâche `extraction_native` (selon T7) → `pepites/AAAA/Client/Projet/…` ; vérification par empreinte après copie |
| 4.6 | Proxy et vignettes de la pépite (réutilise l'étape 2) |
| 4.7 | Promotion depuis la plateforme (« rapatrier en natif ») et à l'import (R1) : même tâche, déclenchée autrement |
| 4.8 | Suivi du budget de stockage (jauge dans l'interface, alerte à 80 %) |

## Règles
- Côté client, pépites et plans de niveau 2 sont **indiscernables** (C3) : le niveau n'est jamais exposé hors de l'interne.
- Une fois copié, un fichier natif ne bouge plus (référencé par les projets Resolve).

## Critères de fin
- [ ] Un dérush réel complet envoyé en une fois, en **moins de 5 minutes** de validation.
- [ ] Les fichiers natifs se relisent dans un **nouveau** projet Resolve, avec Canon Log et les 4 pistes audio.
- [ ] Une pépite déjà présente en niveau 2 est promue sans doublon.
