# Étape 3 — MVP 2 : plateforme web interne

> **Objectif** : retrouver, visionner et réutiliser les plans. C'est l'étape qui rend **la démo annuelle faisable** (besoin B).
> **Prérequis** : étape 2 + test T9.
> **Taille** : L

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T6 | lecture image par image limitée | affichage du timecode calculé côté interface |
| T9 | import + proxy attaché OK | bouton « Importer dans Resolve » complet |
| T9 | proxy non attachable | import du proxy renommé `PROXY_…` + rapatriement demandé |
| T9 | lien `rushmaster://` impossible | bouton « copier le chemin » + script Resolve « importer depuis la bibliothèque » |

## Écrans
| Écran | Contenu |
|---|---|
| **Recherche** | grille de vignettes animées au survol ; filtres : client, projet, année, note, niveau, disque en ligne ou non, durée ; recherche texte dans les mots-clés et descriptions (la recherche sémantique arrive à l'étape 5) |
| **Fiche plan** | lecteur du proxy (saut au in/out, timecode source) ; métadonnées éditables (note, description, mots-clés) ; projet d'origine et projets où il est utilisé ; disponibilité (« natif sur le NAS » / « sur ARCHIVE_2024, hors ligne ») ; boutons d'action |
| **Projets** | liste des projets clôturés, avec leurs plans |
| **Mots-clés** | liste, fusion de doublons, synonymes (semi-contrôle, Q2.7) |
| **Tâches** | file en cours, erreurs, disques attendus |

## Actions
| Action | Comportement |
|---|---|
| **Importer dans Resolve** | pépite : import du fichier natif depuis le NAS (référencé, pas copié — N10). Niveau 2 : import avec proxy (selon T9) + **rapatriement automatiquement mis en file** (R1) |
| Afficher dans le Finder | lien `rushmaster://reveal/<id>` (même petite app que l'import) |
| Noter / décrire / taguer | enregistrement immédiat + ligne dans le `journal` (C4) |
| Demander le rapatriement | crée une tâche « en attente du disque X » (fonctionne pleinement à l'étape 6) |

## Tâches de développement
| # | Tâche |
|---|---|
| 3.1 | Gabarits Jinja + HTMX, mise en page claire et lisible sur grand écran |
| 3.2 | Recherche et filtres (SQL), pagination |
| 3.3 | Lecteur vidéo (balise `<video>` native, raccourcis J/K/L, image par image) |
| 3.4 | Édition des métadonnées + autocomplétion des mots-clés avec détection de doublons proches |
| 3.5 | Petite app macOS de gestion des liens `rushmaster://` (import, afficher dans le Finder), installée sur les 2 postes |
| 3.6 | Côté Resolve : réception de la commande d'import (API Resolve, bac « Bibliothèque ») |
| 3.7 | Écran des tâches et des erreurs |

## Critères de fin
- [ ] Les 2 utilisateurs retrouvent un plan d'un projet clôturé en **moins de 30 secondes**.
- [ ] Un plan importé depuis la plateforme apparaît dans le bac « Bibliothèque » du projet ouvert.
- [ ] Le réalisateur utilise la plateforme seul, sans aide.
