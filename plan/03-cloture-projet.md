# Étape 2 — MVP 1 : clôture de projet → niveau 2

> **Objectif** : à la fin d'un projet, le monteur lance un script sur la timeline de son choix ; tous les rushs montés arrivent dans la plateforme avec leur proxy (5 s de marge, Rec709), leurs vignettes et leur référence au fichier d'origine.
> **Prérequis** : étape 1 + tests T4, T5, T6.
> **Taille** : L
> **Pourquoi en premier** : c'est automatique, ça ne demande aucune discipline, et c'est la même mécanique que l'import de l'existant (étape 6).

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T2 | base Resolve lisible | le script envoie seulement « projet + timeline » ; le NAS lit les plans dans la base |
| T2 | base non exploitable | le script exporte la timeline en OTIO et l'envoie à l'API |
| T4 | prérendus non résolubles | le script **avertit** et propose de désactiver les prérendus avant clôture |
| T4 | multicam / clips composés problématiques | section « plans à résoudre » dans la fenêtre de clôture |
| T5 | proxy rapide | proxys générés dans la foulée |
| T5 | proxy lent | proxys générés la nuit ; plans visibles dès la clôture avec vignette seule |
| T6 | format validé | MP4 H.264 720p `faststart` |

## Parcours utilisateur
1. Dans Resolve, le monteur ouvre la timeline à sauvegarder (décision C12 : celle sur laquelle on lance le script est la bonne).
2. *Workspace → Scripts → « Rush Master : clôturer le projet »*.
3. Fenêtre de clôture :
   - projet et **client** (liste déroulante, création possible) ;
   - nombre de plans trouvés, de plans ignorés (titres, générateurs…) et de plans **non résolus** ;
   - pour un projet déjà clôturé (autre livrable, N11) : « 12 plans déjà présents, 3 nouveaux ».
4. « Envoyer » → les plans apparaissent immédiatement dans la plateforme avec le statut « proxy en cours ».

## Tâches de développement
| # | Tâche | Où |
|---|---|---|
| 2.1 | Script Resolve `cloturer_projet.py` : lecture de la timeline (API ou OTIO), filtrage des plans non-rush, fenêtre de clôture | `resolve/` |
| 2.2 | Endpoint `POST /clotures` : reçoit projet, client, liste des plans (ou référence OTIO) | `server/` |
| 2.3 | Résolution `fichier_source` : identifier le disque et le chemin relatif à partir du chemin absolu ; créer le fichier s'il est inconnu ; renseigner le **projet d'origine** (règle de T11/N15, provisoirement = projet courant) | `server/` |
| 2.4 | Création ou **fusion** des plans (règle §1.3 du socle) + enregistrement des `utilisation` | `server/` |
| 2.5 | Création des tâches `proxy` et `vignettes` | `server/` |
| 2.6 | Agent : tâche `proxy` (ffmpeg, découpe ±5 s, LUT Canon → Rec709, 720p, mixage audio N19), envoi sur le NAS | `agent/` |
| 2.7 | Agent : tâche `vignettes` (une image au milieu du plan + 5 images réparties pour le survol) | `agent/` |
| 2.8 | Page minimale « dernières clôtures » pour vérifier le résultat | `server/` |
| 2.9 | Tests automatiques : fusion des plages, filtrage, chemins relatifs | `server/tests` |

## Cas particuliers à traiter
- Rush dont le disque est **déjà débranché** au moment de la clôture : le plan est créé et la tâche proxy attend le disque.
- Même rush utilisé plusieurs fois dans la timeline : un seul plan si les plages se chevauchent, plusieurs sinon.
- Rush déjà présent car utilisé dans un **autre projet** : on ajoute une `utilisation` ; le projet d'origine ne change pas (C13).

## Critères de fin
- [ ] Clôture réelle de **2 projets** en cours, dont un avec plusieurs livrables.
- [ ] 100 % des plans résolus apparaissent avec leur proxy lisible dans la page de vérification.
- [ ] Les plans non résolus sont listés, aucun n'est perdu silencieusement.
- [ ] Temps total de clôture côté monteur : **moins d'une minute**.
