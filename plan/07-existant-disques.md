# Étape 6 — Import de l'existant, catalogue des disques, rapatriement

> **Objectif** : intégrer les projets **2022 à 2025** (~250) au niveau 2, connaître chaque disque annuel et rapatrier automatiquement les natifs demandés dès qu'un disque est branché.
> **Prérequis** : étapes 2 et 5 (pour indexer l'existant d'un coup) + tests T11, T12.
> **Taille** : L — c'est une **campagne** sur plusieurs semaines, disque par disque.

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T2 | base Resolve lisible | inventaire et lecture des timelines **depuis le NAS**, sans ouvrir les projets |
| T2/T3 | base non exploitable | export OTIO de nuit par l'agent (ouverture de chaque projet dans Resolve) |
| T11 | correspondance ≥ 95 % | import automatique + liste d'exceptions |
| T11 | ambiguïtés fréquentes | empreinte partielle ajoutée à la correspondance |
| T11 | structure par projet sur les disques | projet d'origine déduit du chemin (N15) |
| T11 | pas de structure | projet d'origine = premier projet chronologique, corrigeable |
| T12 | disques sur le Mac fixe | l'agent du Mac gère détection, rapatriement et proxys |
| T12 | disques sur le NAS | détection et copie côté NAS, proxys toujours sur le Mac |

## Partie A — Catalogue des disques
| # | Tâche |
|---|---|
| 6.1 | Enregistrement d'un disque : UUID, nom humain, étiquette à imprimer |
| 6.2 | Détection du branchement et du débranchement (selon T12) → statut en ligne / hors ligne |
| 6.3 | Au branchement : exécution de toutes les tâches « en attente de ce disque », puis notification (« 3 rapatriements terminés depuis ARCHIVE_2022 ») |
| 6.4 | Interface : liste des disques, tâches en attente par disque, « à brancher : ARCHIVE_2022 » |

## Partie B — Import de l'existant
| # | Tâche |
|---|---|
| 6.5 | Inventaire des projets 2022-2025 (base Resolve ou API) |
| 6.6 | Pré-sélection de la timeline finale (`Vx` le plus élevé, tri numérique) → **écran de validation par lot** (R5) : tableau projet / timeline proposée / client, à corriger puis valider d'un coup |
| 6.7 | Remapping des chemins (règle de T11) → `fichier_source` sur le bon disque |
| 6.8 | Création des plans de niveau 2 et des utilisations (même code que l'étape 2) |
| 6.9 | Proxys + IA **disque par disque** : on branche ARCHIVE_2022, l'agent traite tout, on passe au suivant |
| 6.10 | Rapport par année : plans importés, non résolus, fichiers introuvables |

## Ordre de campagne conseillé
1. **2025** (la plus récente, la plus utile pour la prochaine démo), puis 2024, 2023, 2022.
2. Après chaque année : contrôle par échantillon (10 plans au hasard, lecture du proxy, vérification de la source).

## Critères de fin
- [ ] Les 4 années sont importées, avec un taux de plans non résolus connu et documenté.
- [ ] Brancher un disque déclenche seul les rapatriements en attente.
- [ ] Un plan de 2022 est retrouvé, importé dans Resolve, puis relinké en natif après branchement du disque.
