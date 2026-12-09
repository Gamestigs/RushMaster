# Rush Master — Guide de projet

> Document de travail : il décompose le projet en briques et liste les questions encore ouvertes.
> Statut : **cadrage** — réponses aux questions reçues, revues de cohérence faites (§18, §19). Décisions actées : §17.
> Dernière mise à jour : 5 décembre 2026 (2e revue)
> **Plan de développement détaillé : dossier [`plan/`](plan/00-vue-ensemble.md)** (un fichier par étape).

---

## Sommaire

1. [Vision et objectifs](#0-vision-et-objectifs)
2. [Modèle de stockage à 3 niveaux](#1-modèle-de-stockage-à-3-niveaux)
3. [Capture dans DaVinci Resolve](#2-capture-dans-davinci-resolve)
4. [Extraction et transcodage](#3-extraction-et-transcodage)
5. [Catalogue des disques et rapatriement](#4-catalogue-des-disques-et-rapatriement)
6. [Indexation IA](#5-indexation-ia)
7. [Plateforme web : recherche et visionnage](#6-plateforme-web--recherche-et-visionnage)
8. [Retour vers Resolve et le Finder](#7-retour-vers-resolve-et-le-finder)
9. [Import de l'existant](#8-import-de-lexistant)
10. [Recherche par capture d'écran client](#9-recherche-par-capture-décran-client)
11. [Infrastructure et architecture](#10-infrastructure-et-architecture)
12. [Modèle de données](#11-modèle-de-données)
13. [Portail client](#12-portail-client-long-terme)
14. [Adoption et process d'équipe](#13-adoption-et-process-déquipe)
15. [Solutions existantes à évaluer](#14-solutions-existantes-à-évaluer)
16. [Feuille de route](#15-feuille-de-route)
17. [Récapitulatif des questions en suspens](#16-récapitulatif-des-questions-en-suspens)
18. [Journal des décisions](#17-journal-des-décisions)
19. [Revue de cohérence et nouveaux points bloquants](#18-revue-de-cohérence-et-nouveaux-points-bloquants)
20. [Deuxième revue : état des lieux et points restants](#19-deuxième-revue--état-des-lieux-et-points-restants)

---

## 0. Vision et objectifs

### Le problème

- Les clients ne savent pas quels rushs l'entreprise possède. Ils envoient des captures d'écran de films déjà livrés, et il faut fouiller les disques pour retrouver l'année, le projet puis le rush.
- Préparer la démo annuelle oblige à revisionner tous les films pour trouver de beaux plans, puis à retourner dans chaque projet récupérer le rush.
- Le volume annuel de rushs dépasse la capacité du NAS. Il faut brancher et débrancher des disques, et par flemme certains fichiers sont oubliés.

### Les trois besoins


| Code  | Besoin                       | Point de départ                 | Résultat attendu                                           |
| ----- | ---------------------------- | ------------------------------- | ---------------------------------------------------------- |
| **A** | Demande client               | une capture d'écran             | film → timecode → rush source                              |
| **B** | Démo / réutilisation interne | « je cherche un beau plan de… » | une sélection de plans visionnables et cherchables         |
| **C** | Stockage éclaté              | des disques hors ligne          | savoir où se trouve chaque rush et le récupérer facilement |


### Principes directeurs

1. **Friction minimale** : le geste d'archivage doit tenir en quelques secondes, sinon personne ne le fera.
2. **Local d'abord** : tout tourne en LAN (NAS + Mac M2), sans dépendre du cloud.
3. **L'automatique d'abord, le manuel ensuite** : indexer automatiquement tout ce qui peut l'être, et réserver l'humain à la sélection et à la note.
4. **Ne jamais perdre la trace** : même un rush hors ligne reste visible et localisable.

### ❓ Questions en suspens

- **Q0.1** — Parmi A, B et C, quel besoin est prioritaire ? Il détermine le MVP. B
- **Q0.2** — Combien d'utilisateurs internes, et avec quels rôles (monteurs, chefs de projet, direction) ? 1 monteur - 1 chef de projet qui fait la passerel avec les clients et n'est pas toujours conscient des fichiers que l'on a
- **Q0.3** — Combien d'années d'archives faut-il couvrir ? 5 ans passé, en moyenne 50-60 films de 2-5min par ans

---

## 1. Modèle de stockage à 3 niveaux


| Niveau                              | Quels rushs                              | Stocké sur le NAS                                                                                           | Alimentation                       |
| ----------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **1. Pépites**                      | rushs **marqués** par un monteur         | **extrait natif** (in/out + marges) en qualité master, plus proxy, vignettes et métadonnées                 | marqueur dans Resolve + validation |
| **2. Utilisés**                     | tous les clips de la **timeline finale** | **proxy lisible** (720p H.264), vignettes, analyse IA, référence vers l'original (disque, chemin, timecode) | automatique à la clôture du projet |
| **3. Tous les rushs** *(optionnel)* | tout le contenu des disques              | quelques vignettes, disque et chemin                                                                        | scan quand un disque est branché   |


- **Promotion** : un rush de niveau 2 ou 3 peut devenir une pépite (« rapatrier en natif ») ; voir §4.
- **Ordres de grandeur estimés** :
  - Niveau 1 : environ 200 pépites × 15 s ≈ 50 min/an, soit **environ 250 Go/an** en ProRes 422 HQ UHD.
  - Niveau 2 : **1 à 2 Go par heure de rush** en proxy 720p.
  - Niveau 3 : négligeable.

### ❓ Questions en suspens

- **Q1.1** — Volume réel de rushs tourné par an, et volume réellement utilisé dans les montages ? la totalité de nos projets annuels utilisent environ 3to incluant les prérendus les motions et chaques versions exportés, également des podcasts ou interview longues qui ne seront pas inclu dans ces rushs.
- **Q1.2** — Pour les pépites, faut-il garder le **codec d'origine** (BRAW, etc.) ou passer en **ProRes** ? Le codec d'origine garde la latitude d'étalonnage ; le ProRes est plus simple à relire. On garde l'original, en XFAVC 422 10bit avec log canon
- **Q1.3** — Durée des **marges** autour du in/out (2 s ? 5 s ? le rush entier si court ?). 2s
- **Q1.4** — Niveau 2 : proxy du **rush entier** (recommandé) ou seulement de la partie montée ? 5s autour du rush monté
- **Q1.5** — Le niveau 3 est-il utile dès le départ, ou à ajouter plus tard ? totalement inutile tant qu'on a le reste le client ne doit pas savoir tout ce qui a été filmé, juste ce qui est monté.
- **Q1.6** — Quelle capacité du NAS peut être réservée à la plateforme ? On a un disque de 3to qui actuellement sert aux sauvegarde de l'année précédente (au cas ou des rushs serait utile) la plateforme vise a remplacer ce besoin, donc environ 3to

---

## 2. Capture dans DaVinci Resolve

### Contraintes connues

- L'API de Resolve **ne permet pas d'ajouter une entrée au clic droit** et ne prévient d'aucun événement (pas de « ping » automatique).
- **Scripts externes et panneaux d'intégration (Workflow Integration) : Resolve Studio uniquement.** La version gratuite n'exécute que les scripts lancés depuis son menu.
- L'API permet de lire les timelines, les clips, les chemins de fichiers, les timecodes et les **marqueurs** (couleur, nom, note, durée), et de lancer des **rendus**.

### Fonctionnement proposé

1. Pendant le dérush, le monteur pose un **marqueur d'une couleur réservée** (ex. violet = bibliothèque).
   - **Marqueur avec durée** = in/out du meilleur moment.
   - **Nom / note** = mots-clés et description libre.
2. En fin de session : *Workspace → Scripts → « Envoyer à la bibliothèque »*.
3. Une **fenêtre de validation** liste les plans trouvés, avec la description pré-remplie par l'IA (§5) : le monteur corrige et valide.
4. Le script envoie les infos à l'API du NAS, qui met en file l'extraction (§3) et l'analyse (§5).

**Variante Studio** : un **panneau d'intégration** (HTML/JS) dans Resolve, avec aperçu, formulaire et historique des envois.

### Métadonnées saisies


| Champ                            | Source                                           |
| -------------------------------- | ------------------------------------------------ |
| Projet, client, date             | automatique (projet Resolve et date de tournage) |
| Fichier source, timecodes in/out | automatique (API)                                |
| Mots-clés                        | note du marqueur + suggestions IA                |
| Description visuelle             | pré-remplie par l'IA, corrigée par l'humain      |
| Note (1–5)                       | humain                                           |
| Droits / restrictions            | humain (cf. §12)                                 |


### ❓ Questions en suspens

- **Q2.1** — **Resolve Studio ou gratuit**, sur chaque poste ? Resolve studio
- **Q2.2** — Quelle(s) version(s) de Resolve, et l'équipe met-elle à jour en même temps ? Toujours, resolve force les deux version a etre égale pour continuer d'utiliser un serveur de bdd commun
- **Q2.3** — Dérush dans une timeline, dans le media pool, ou les deux ? Il faudra peut-être aussi gérer les marqueurs posés sur les clips du media pool. uniquement en timeline car on execute ça après un derush complet
- **Q2.4** — Choix de la couleur réservée, et conflit éventuel avec un code couleur déjà utilisé ? j'utilise deja le vert pour les meilleurs rushs dans un film
- **Q2.5** — Faut-il pouvoir envoyer un plan **sans in/out** (rush entier) ? oui
- **Q2.6** — La fenêtre de validation est-elle obligatoire, ou peut-on envoyer « en silencieux » et compléter plus tard sur la plateforme ? Validation obligatoire tant qu'on est pas en version assez évoluée
- **Q2.7** — Une liste de mots-clés **contrôlée** (thésaurus) ou libre ? Libre = rapide mais doublons (« rire », « rit », « sourire »). semi controlée si possible, afin d'ajouter des nouveaux dynamiquement, et de voir si celui ajouté n'existe pas déja

---

## 3. Extraction et transcodage

### Tâches


| Tâche                                    | Outil probable                                                                                     | Où                     |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------- |
| Extraire l'extrait natif in/out + marges | **rendu Resolve** via l'API (nécessaire pour BRAW/R3D), ou copie / ffmpeg pour les formats simples | Mac M2 avec Resolve    |
| Générer le proxy 720p H.264              | Resolve, ou ffmpeg si le codec est lisible                                                         | Mac M2 (VideoToolbox)  |
| Générer les vignettes / planche contact  | ffmpeg                                                                                             | Mac M2 ou NAS          |
| Vérifier l'intégrité (checksum)          | xxHash / MD5                                                                                       | là où se fait la copie |


### Points d'attention

- **Les formats RAW** (BRAW, R3D, ARRIRAW, ProRes RAW) ne sont pas tous décodables par ffmpeg, d'où l'intérêt de passer par Resolve pour le rendu.
- **Le rendu bloque Resolve** sur le poste qui l'exécute. Un **Mac dédié** (ou une file de rendu la nuit) serait plus confortable.
- **Étalonnage** : faut-il extraire le rush brut, ou avec une LUT / un étalonnage appliqué pour le proxy ?
- **Nommage** : convention à définir, par exemple `AAAA_Client_Projet_NomRush_TCin.ext`.

### ❓ Questions en suspens

- **Q3.1** — Quels **formats de tournage** sont utilisés (BRAW, ProRes, H.265, R3D, smartphone, drone…) ? XFAVC 422 10bit avec log canon
- **Q3.2** — Un Mac peut-il être **dédié** aux tâches lourdes (rendu, IA), ou faut-il partager les postes de montage ? idéalement partagé
- **Q3.3** — Proxy en log brut, ou avec une LUT de visionnage ? CST rec709 préférable,  mais ne doit pas dupliquer le rush uniquement pour la visionneuse (sauf si obligatoire au vu du format) 
- **Q3.4** — Convention de nommage et arborescence des pépites sur le NAS ? aucune idée
- **Q3.5** — Que faire des **fichiers audio séparés** (son double) liés aux rushs ? liés

---

## 4. Catalogue des disques et rapatriement

### Principe

- Chaque disque est identifié par son **UUID de volume** (fiable) et par un **nom humain** (ex. `ARCHIVE_2023_B`), idéalement inscrit sur une étiquette physique.
- La base stocke les **chemins relatifs au disque**, jamais des chemins absolus (`/Volumes/...` change selon les Mac).
- Un **agent de surveillance** (petit service sur le Mac ou le NAS) détecte le branchement d'un disque connu :
  1. il met à jour son statut « en ligne » ;
  2. il exécute les **rapatriements en attente** (promotion en pépite) ;
  3. ~~il scanne les nouveaux fichiers (niveau 3)~~ — *abandonné (modèle à 2 niveaux)* ; il vérifie les empreintes des fichiers référencés (doublons, intégrité) ;
  4. il notifie : « 3 rapatriements terminés depuis ARCHIVE_2022_A ».

### Parcours utilisateur « rapatrier »

1. Sur la plateforme, l'utilisateur clique sur **« Rapatrier en natif »** sur un rush de niveau 2.
2. La plateforme affiche **« À brancher : ARCHIVE_2022_A (étagère 3) »**.
3. Dès que quelqu'un branche le disque, l'extraction se fait automatiquement.

### ❓ Questions en suspens

- **Q4.1** — Combien de disques d'archive existent aujourd'hui, et sont-ils nommés ou étiquetés ? un disque pour chacune des 5 dernieres années
- **Q4.2** — Où les branche-t-on : directement sur un Mac, sur le NAS (USB), sur une station d'accueil ?  connectable en USB amovible par manque de baie disponible
- **Q4.3** — Existe-t-il des **doublons** (même rush sur plusieurs disques) ? Il faut alors une détection par empreinte (checksum). Actuellement oui, la plateforme doit remédier a cela en évitant que cela se reproduise sur le long terme
- **Q4.4** — Faut-il gérer la **localisation physique** (étagère, boîte) dans la plateforme ? non
- **Q4.5** — Y a-t-il une stratégie de sauvegarde des disques d'archive (deuxième copie, LTO, cloud) ? La plateforme pourrait signaler les rushs qui n'existent qu'en un seul exemplaire. non

---

## 5. Indexation IA

### Deux usages complémentaires


| Usage                                        | Technologie                                                                               | Rôle                                                |
| -------------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **Recherche sémantique** (« femme qui rit ») | embeddings image-texte (famille CLIP / SigLIP), plusieurs images échantillonnées par plan | trouver sans connaître les mots-clés                |
| **Pré-remplissage de la description**        | VLM local (ex. famille Qwen-VL via MLX sur Apple Silicon)                                 | faire gagner du temps à l'humain, produire des tags |
| *(optionnel)* Transcription audio            | Whisper (MLX)                                                                             | chercher dans ce qui est dit (interviews)           |
| *(optionnel)* Détection de plans             | détection de changement de plan (PySceneDetect)                                           | découper les films livrés (§9)                      |


### Points d'attention

- **Langue** : les modèles d'embeddings sont meilleurs en anglais. Il faudra peut-être traduire la requête, ou choisir un modèle multilingue.
- **Échantillonnage** : combien d'images par plan (1 par seconde ? 1 par changement visuel ?). C'est un compromis entre précision et coût.
- **Reconnaissance faciale** : utile (« tous les plans avec le PDG du client ») mais sensible au regard du RGPD, cf. §12.
- **Performances** : à mesurer sur un M2 (temps par heure de rush).

### ❓ Questions en suspens

- **Q5.1** — Quels Mac M2 exactement (modèle, RAM) ? La RAM limite la taille du VLM. entre 24 et 64Go de ram
- **Q5.2** — Les descriptions doivent-elles être en **français**, en anglais, ou dans les deux langues ? anglais traduite, la qualité de la traduction n'est pas fondamentalement problématique 
- **Q5.3** — La transcription audio est-elle utile (interviews, témoignages) ? non
- **Q5.4** — La reconnaissance de personnes : souhaitée, acceptable, ou exclue ? exclue (rgpd)
- **Q5.5** — L'IA tourne-t-elle **en continu** (dès qu'un Mac est libre) ou **la nuit** ? a définir avec les premiers tests pour calculer le temps nécéssaires par plans, la nuit si trop long.

---

## 6. Plateforme web : recherche et visionnage

### Fonctions

- **Grille de résultats** avec vignettes animées au survol.
- **Lecteur** : lecture du proxy, saut au in/out, image par image, affichage du timecode.
- **Recherche** :
  - texte libre sémantique (« femme qui rit en extérieur ») ;
  - filtres : client, projet, année, note, niveau (pépite / utilisé), disque, en ligne / hors ligne, orientation, durée ;
  - recherche par image (§9).
- **Fiche rush** : métadonnées, projet d'origine, autres plans du même projet, statut de disponibilité, historique (qui l'a utilisé, dans quel projet).
- **Collections / paniers** : « Démo 2026 », « Proposition client X », partageables en interne.
- **Actions** : importer dans Resolve, afficher dans le Finder, rapatrier en natif, télécharger le proxy.

### ❓ Questions en suspens

- **Q6.1** — Faut-il une **authentification** en interne, ou le LAN suffit-il ? authentification obligatoire et de haut niveau (hebergement d'image pouvant etre sensibles)
- **Q6.2** — Les **collections** sont-elles un besoin dès le MVP (préparation de la démo) ? non
- **Q6.3** — Doit-on pouvoir **éditer** les métadonnées depuis la plateforme (qui en a le droit) ? oui et le client peut le faire car il peut plus etre a même d'identifier le projet exact
- **Q6.4** — Un suivi de **réutilisation** (où un rush a été réemployé) est-il utile ? pas au MVP
- **Q6.5** — Accès hors bureau (VPN) nécessaire ? on a un nom de domaine rataché a notre site web, qui tourne chez ovh, on pourrais lié l'app a un sous domaine



---

## 7. Retour vers Resolve et le Finder

### Le problème

Un navigateur web **ne peut pas ouvrir le Finder** ni piloter Resolve.

### Solutions


| Solution                             | Description                                                                                                                 | Complexité                     |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| **Lien SMB**                         | le lien ouvre le dossier partagé sur le NAS                                                                                 | faible, mais peu précis        |
| **Mini-app de barre de menus** (Mac) | gère un lien `rushmaster://reveal/<id>` → ouvre le Finder sur le fichier                                                    | moyenne                        |
| **Import direct dans Resolve**       | via la même mini-app ou le panneau Studio : ajoute le clip au media pool du **projet ouvert**, dans un bac « Bibliothèque » | moyenne, mais **meilleure UX** |


### ❓ Questions en suspens

- **Q7.1** — Le partage NAS est-il monté de la même façon sur tous les Mac ? oui
- **Q7.2** — L'import direct dans Resolve est-il prioritaire par rapport à « Afficher dans le Finder » ? oui
- **Q7.3** — À l'import, faut-il **copier** le rush dans le dossier du nouveau projet, ou le référencer depuis le NAS ? non

---

## 8. Import de l'existant

### Idée clé

**Les timelines finales des anciens projets sont déjà une sélection de beaux plans.** Elles permettent de remplir automatiquement le niveau 2 pour toutes les années passées.

### Procédé

1. Lister les projets Resolve archivés (base de données Resolve, fichiers `.drp`).
2. Pour chaque projet : un script ouvre la timeline finale et extrait les clips utilisés (fichier, in/out, ordre).
3. Disque par disque : générer les proxys et vignettes, puis lancer l'analyse IA.
4. Optionnel : faire marquer les meilleurs plans par un humain (un tri de « pépites » rétroactif).

### Points d'attention

- Projets dont les médias sont **déconnectés**, renommés ou déplacés.
- Projets sous **d'anciennes versions** de Resolve, ou montés sur un autre logiciel (Premiere, FCP).
- Volume de travail : c'est une **campagne** sur plusieurs semaines, disque par disque.

### ❓ Questions en suspens

- **Q8.1** — Où sont stockés les anciens projets Resolve (base locale, base partagée PostgreSQL, exports `.drp`) ? base en postgresql qui tourne via docker sur le nas, seul les fichiers n'auront plus la meme racine depuis tant d'années mais les projets s'ouvrent encore
- **Q8.2** — Y a-t-il des projets montés sur **d'autres logiciels** ? non
- **Q8.3** — Jusqu'à quelle année remonter ? 2022
- **Q8.4** — Les noms de timeline finale sont-ils standardisés (ex. « MASTER », « V_FINALE ») ? Souvent la final contient Vx ou x est le nombre de versions réalisée donc le nombre le plus haut est la finale

---

## 9. Recherche par capture d'écran client

### Procédé

1. **Indexer les films livrés** : découpage en plans, puis embeddings de chaque plan.
2. Le client envoie une capture : on la glisse dans la plateforme, qui trouve le **film + timecode** le plus proche (similarité d'images, robuste au recadrage et à la compression).
3. Grâce à l'import des timelines (§8), on passe du timecode du film au **rush source exact**.

### Points d'attention

- Les captures client sont souvent de mauvaise qualité (photo d'écran, recadrées, avec texte incrusté).
- Il faut l'export final de chaque film (« master ») : sont-ils tous archivés ?

### ❓ Questions en suspens

- **Q9.1** — Les **exports finaux** de tous les films sont-ils accessibles quelque part ? oui mais souvent avec sous titre et motion donc inexploitable en l'état
- **Q9.2** — Comment arrivent les captures client : mail, PDF, messagerie ? Un simple glisser-déposer suffit-il ? mail
- **Q9.3** — À quelle fréquence ce cas se présente-t-il ? Il conditionne sa priorité. 2-3 fois par ans et souvent 1 très grosse commande en fin d'année avec beaucoup de capture d'un coup

---

## 10. Infrastructure et architecture

```
┌────────────────────┐        ┌─────────────────────────────────────┐
│ Mac de montage     │        │ NAS (Docker)                        │
│ - Resolve + script │──API──▶│ - API + interface web               │
│ - mini-app barre   │        │ - Base de données (Postgres+pgvector│
│   de menus         │◀─liens─│   ou SQLite + index vectoriel)      │
└────────────────────┘        │ - Stockage : pépites, proxys,       │
                              │   vignettes                         │
┌────────────────────┐        │ - File de tâches                    │
│ Mac M2 « worker »  │◀─tâches┤                                     │
│ - Resolve (rendu)  │        └─────────────────────────────────────┘
│ - IA (MLX)         │
│ - ffmpeg           │        Disques d'archive ──▶ branchés sur Mac/NAS
└────────────────────┘
```

### Choix à faire


| Sujet              | Options                                                    |
| ------------------ | ---------------------------------------------------------- |
| Langage du backend | Python (cohérent avec l'API Resolve et l'IA) — *pressenti* |
| Base de données    | PostgreSQL + pgvector (robuste) / SQLite (simple)          |
| Interface web      | application web légère (React/Svelte) ou rendu serveur     |
| File de tâches     | Redis + worker, ou file en base                            |
| Déploiement        | Docker sur le NAS                                          |


### ❓ Questions en suspens

- **Q10.1** — **Modèle du NAS** (marque, processeur, RAM, support Docker) ? synology dsxxx+
- **Q10.2** — Débit réseau : 1 GbE, 10 GbE ? 2 ports 2.5gbe vers un répartiteur 10gbe
- **Q10.3** — Qui assurera la **maintenance** une fois l'outil en place ? Quelles compétences techniques en interne ? moi
- **Q10.4** — Sauvegarde de la base et des pépites (le NAS est-il lui-même sauvegardé) ? on peu stocker la bdd en cloud, de toute manière les datas sans les rushs sont inutiles
- **Q10.5** — Le développement est-il fait en interne, avec de l'aide (IA, freelance), ou externalisé ? opus 5.5

---

## 11. Modèle de données

Ébauche des entités principales :


| Entité             | Champs principaux                                                               |
| ------------------ | ------------------------------------------------------------------------------- |
| **Client**         | nom, contacts, droits d'accès au portail                                        |
| **Projet**         | nom, client, année, chemin du projet Resolve, film livré                        |
| **Disque**         | UUID, nom, emplacement physique, capacité, statut en ligne                      |
| **Fichier source** | disque, chemin relatif, checksum, codec, résolution, durée, date de tournage    |
| **Plan** (clip)    | fichier source, TC in/out, niveau (1/2/3), note, description, mots-clés, droits |
| **Média dérivé**   | plan, type (natif / proxy / vignette), chemin NAS                               |
| **Embedding**      | plan, image échantillonnée, vecteur                                             |
| **Collection**     | nom, propriétaire, liste de plans                                               |
| **Tâche**          | type (extraction, proxy, IA, rapatriement), statut, disque requis               |
| **Utilisation**    | plan, projet où il a été réutilisé, date                                        |


### ❓ Questions en suspens

- **Q11.1** — Un même rush peut-il appartenir à **plusieurs projets ou clients** ? généralement il a un projet initial et il se retrouve dans d'autres projet car il plait au client
- **Q11.2** — Faut-il gérer les **versions** des métadonnées (qui a modifié quoi) ? non

---

## 12. Portail client (long terme)

### Idée

Le client se connecte et voit **uniquement les rushs de ses projets**, pour pouvoir demander ceux qui l'intéressent.

### Obstacles et précautions

- **Confidentialité entre clients** : cloisonnement strict.
- **Droits** : droit à l'image des personnes filmées, musique, lieux, figurants. Chaque plan doit porter un champ « droits / restrictions ».
- **Protection** : proxys basse définition uniquement, **filigrane**, pas de téléchargement direct.
- **Exposition réseau** : sortir du LAN implique un reverse proxy, HTTPS, une authentification solide, voire un hébergement séparé du NAS.
- **Modèle commercial** : les rushs sont-ils vendus, inclus, ou sur devis ?
- **RGPD** : surtout en cas de reconnaissance faciale.

### ❓ Questions en suspens

- **Q12.1** — Que disent les **contrats clients** sur la propriété des rushs ? nous sommes propriétaire des rushs, mais le client peux nous en faire la demande, d'ou l'interet de lui permettre de voir ce que l'on a et pouvons leur fournir
- **Q12.2** — Les clients doivent-ils pouvoir **demander** un rush (panier, puis demande envoyée à l'équipe) ? pas dans un premier temps
- **Q12.3** — Ouvrir le NAS à Internet est-il acceptable, ou faut-il une instance séparée avec seulement les proxys ? La cybersécu devra etre la plus propre possible, on ne veux pas que le client pense que nous prenons a la légère la protection de leurs fichiers

---

## 13. Adoption et process d'équipe

**C'est le premier risque du projet** : un outil parfait que personne ne nourrit ne sert à rien.

### Leviers

- Un geste d'archivage **minuscule** (un marqueur) et intégré au dérush existant.
- Une IA qui **pré-remplit**, pour que l'humain ne fasse que valider.
- Un niveau 2 **automatique**, pour que la plateforme soit utile même sans discipline.
- Une **étape de clôture de projet** formalisée (lancer le script, vérifier l'envoi).
- Une **valeur visible vite** : la première démo préparée en une heure au lieu de deux jours.

### ❓ Questions en suspens

- **Q13.1** — Qui est le **référent** du projet en interne ? je suis le monteur et ce projet a pour but de me faire gagner un temps monstrueux que je perd a chercher des rushs, donc je suis référents et principal utilisateur de la partie resolve, le réal sera plus utilisateur de la plateforme
- **Q13.2** — Existe-t-il déjà une procédure de clôture / archivage de projet ? plus ou moins a chaque trimestre nous copions les exports de chaques projets dans un dossier de sauvegarde précis, il me faut simplement ajouter cette nouvelle procédure a mes habitude
- **Q13.3** — Qui fait le dérush : toujours la même personne, ou plusieurs ? moi ou le réalisateur, mais je paufine toujours son dérush, donc je reste le majoritaire sauvegardeur



---

## 14. Solutions existantes à évaluer

À tester **avant** de développer, pour savoir ce qu'on gagne à faire sur mesure.


| Outil                                                                      | Ce qu'il fait                                             | À vérifier                                            |
| -------------------------------------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------- |
| **Fonctions IA récentes de Resolve Studio** (recherche dans le media pool) | recherche par contenu dans le media pool                  | limitée au projet ou base en cours ?                  |
| **Jumper**                                                                 | recherche visuelle locale par IA, extension pour monteurs | compatibilité Resolve, coût, rushs hors ligne         |
| **Kyno**                                                                   | catalogue de médias, dérush, gestion hors ligne           | état du développement                                 |
| **NeoFinder**                                                              | catalogue de disques hors ligne                           | pas de lien avec Resolve                              |
| **iconik / CatDV / Axle.ai**                                               | MAM (gestion de médias) professionnels                    | coût, cloud ou local, poids pour une petite structure |


**Notre valeur ajoutée potentielle** : le lien **rush ↔ projet ↔ client ↔ disque**, les niveaux de stockage, le rapatriement automatique, le tout en local et adapté au workflow maison.

### ❓ Questions en suspens

- **Q14.1** — Un de ces outils a-t-il déjà été testé ? Qu'est-ce qui manquait ? aucun ne propose réellement un fonctionnement aussi seamless que ce que nous avons besoin, nous avons un systeme de stockage atypique et une quantité qui nous implique de ne pas pouvoir tout noter sur une app externe car doublons avec le derushage
- **Q14.2** — Quel budget pour un logiciel du commerce, comparé au temps de développement interne ? on est pas préssé et je vais travailler ce projet en dehors de mon travail donc cela prendra le temps qu'il faut

---

## 15. Feuille de route

> Révisée le 5 décembre après les réponses : priorité **B**, modèle à **2 niveaux**, Resolve **Studio**.


| Phase                            | Contenu                                                                                                                                                                                                                                                | Besoins couverts |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| **0. Tests de faisabilité**      | lever les blocages N1 à N5 (§18.3) et N21 (§19.6) sur 2-3 projets réels : extraction XF-AVC, remontée timeline → rush, chemins anciens, NAS                                                                                                                           | —                |
| **1. MVP « clôture de projet »** | script Resolve sur la timeline finale → **niveau 2** (proxy CST Rec709 + 5 s de marge, vignettes, référence disque) ; plateforme interne : liste, lecteur, filtres, édition des métadonnées, authentification forte ; bouton « importer dans Resolve » | B, C             |
| **2. Pépites**                   | marqueurs dans le dérush → fenêtre de validation (panneau Studio) → copie native **niveau 1** ; mots-clés semi-contrôlés                                                                                                                               | B                |
| **3. Intelligence**              | embeddings + recherche sémantique (requête FR traduite), pré-remplissage par VLM (EN → FR)                                                                                                                                                             | B                |
| **4. Import de l'existant**      | 2022 → aujourd'hui, un disque par an ; remapping des chemins, détection des doublons, file de rapatriement                                                                                                                                             | B, C             |
| **5. Recherche par capture**     | glisser-déposer de plusieurs captures d'un coup (commande de fin d'année), comparaison aux proxys du niveau 2 et/ou aux exports finaux                                                                                                                 | A                |
| **6. Portail client**            | instance séparée, cloisonnée, filigrane, édition limitée des métadonnées par le client                                                                                                                                                                 | A (en autonomie) |


> Pourquoi le **niveau 2 avant les pépites** : il est automatique, il réutilise la même mécanique que l'import de l'existant, et il rend la plateforme utile pour la démo dès le premier projet clôturé. Les pépites partent de zéro.

---

## 16. Récapitulatif des questions en suspens

*Mis à jour lors de la 2e revue (§19). Les questions Q0.1 à Q14.2 et C1 à C15 ont toutes une réponse.*

### 🔴 Bloquants restants

| # | Sujet | Type |
|---|---|---|
| N1 | Découpe XF-AVC sans ré-encodage | test sur Mac |
| N2 | Architecture de sécurité + **type d'hébergement OVH** (mutualisé ou VPS) | réponse attendue |
| N3 | **Modèle exact du NAS** (CPU, RAM, espace libre) | réponse attendue |
| N4 | Remontée timeline → rush (prérendus, clips composés, multicam) | test sur Mac |
| N5 | Remapping des chemins des anciens projets | test sur Mac + disque |
| N15 | Déterminer automatiquement le **projet / client d'origine** d'un rush | réponse attendue |
| N21 | Lecture **directe de la base PostgreSQL** de Resolve, ou export OTIO ? (§19.6) | test sur le NAS |

### 🟠 Clarifications restantes
N6bis, N16, N17, N18, N19, N20 — voir §19.4

---

## 17. Journal des décisions


| Date       | Décision                                                                                                     | Raison                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| 2026-12-04 | ~~Modèle de stockage à 3 niveaux (hypothèse de travail)~~ → remplacé le 05/12 par le modèle à 2 niveaux      | résout la contrainte de capacité du NAS sans perdre la trace des rushs                   |
| 2026-12-05 | **Modèle à 2 niveaux** : pépites natives (niveau 1) + rushs utilisés en proxy (niveau 2). Niveau 3 abandonné | les rushs non montés n'ont pas à être catalogués, et le client ne doit voir que le monté |
| 2026-12-05 | Besoin **B** (démo / réutilisation) prioritaire                                                              | Q0.1                                                                                     |
| 2026-12-05 | **Resolve Studio** → panneau Workflow Integration envisageable ; capture **depuis la timeline uniquement**   | Q2.1, Q2.3                                                                               |
| 2026-12-05 | Pépites conservées en **codec d'origine (XF-AVC)**, marges de 2 s, envoi possible sans in/out                | Q1.2, Q1.3, Q2.5 — *sous réserve de N1*                                                  |
| 2026-12-05 | Niveau 2 : proxy **CST → Rec709**, 5 s de marge autour de la partie montée                                   | Q1.4, Q3.3                                                                               |
| 2026-12-05 | Proxy **obligatoire** pour la visionneuse (XF-AVC/MXF illisible dans un navigateur)                          | conforme à « sauf si obligatoire » (Q3.3)                                                |
| 2026-12-05 | Fenêtre de validation obligatoire ; mots-clés semi-contrôlés (suggestion + détection de doublons)            | Q2.6, Q2.7                                                                               |
| 2026-12-05 | IA : descriptions en anglais traduites en français ; **pas** de reconnaissance faciale ni de transcription   | Q5.2–Q5.4 (RGPD)                                                                         |
| 2026-12-05 | **Import direct dans Resolve** prioritaire sur « Afficher dans le Finder »                                   | Q7.2                                                                                     |
| 2026-12-05 | Import de l'existant depuis **2022** ; timeline finale = numéro de version `Vx` le plus élevé                | Q8.3, Q8.4 — *heuristique à fiabiliser (C12)*                                            |
| 2026-12-05 | **Authentification forte** obligatoire, même en interne                                                      | Q6.1                                                                                     |
| 2026-12-05 | Collections, suivi de réutilisation et demandes client : **hors MVP**                                        | Q6.2, Q6.4, Q12.2                                                                        |
| 2026-12-05 | Budget stockage plateforme : **\~3 To** sur le NAS (remplace la sauvegarde de l'année N-1)                   | Q1.6                                                                                     |
| 2026-12-05 | **Marqueur vert = pépite** (réutilisation du code couleur existant) | C10, N9 — aucun geste nouveau |
| 2026-12-05 | ~~Timeline finale = `Vx` le plus élevé~~ → **la timeline finale est celle sur laquelle on lance le script** | C12 — plus simple et sans heuristique (sauf pour l'import de l'existant, cf. §19.3) |
| 2026-12-05 | Plusieurs livrables d'un même projet : **pas de doublon** dans la plateforme (fusion des plages d'un même rush) | N11 |
| 2026-12-05 | Pas de détection de doublons **sur les disques** : hors périmètre | C9 |
| 2026-12-05 | Les fichiers du NAS sont **référencés** (non copiés) dans les nouveaux projets Resolve → chemins **immuables** | C11, N10 |
| 2026-12-05 | Côté client, pépites et rushs utilisés sont **visibles et indiscernables** | C3 |
| 2026-12-05 | Un rush n'est visible **que du client qui a commandé le tournage**, même s'il est réutilisé ailleurs | C13, N12 |
| 2026-12-05 | Édition client limitée à certains champs + journal « modifié par / le » | C4 |
| 2026-12-05 | Portail client : **aucun fichier vidéo brut téléchargeable** (pas de MP4 dans le code source) | C5 — cf. §19.3 sur les limites |
| 2026-12-05 | Proxys générés **hors Resolve** (ffmpeg + LUT Canon) sur **le Mac fixe**, qui sert de worker | C7, N8 |
| 2026-12-05 | Sauvegarde : base + proxys + vignettes en cloud chiffré ; disques d'archive gérés hors plateforme | C8 |
| 2026-12-05 | Audio : **4 pistes intégrées** au rush, pas de son double à gérer | N13 |
| 2026-12-05 | **2 utilisateurs internes** (monteur, réalisateur), **mêmes droits** | C15, N14 |
| 2026-12-05 | Développement piloté par **Claude Code** ; le porteur du projet valide et teste | N7 |


---

## 18. Revue de cohérence et nouveaux points bloquants

*Revue du 5 décembre 2026, faite après les réponses aux questions Q0.1 à Q14.2.*

### 18.1 Volumes recalculés avec les réponses

Ce sont des **estimations**, à confirmer avec les débits réels de la caméra (XF-AVC Intra ou Long GOP, cf. N6).


| Poste                                   | Hypothèse                                                   | Volume estimé                                        |
| --------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------- |
| Films livrés                            | 50-60 films × \~3,5 min                                     | \~200 min de film par an                             |
| Plans montés                            | \~3 s par plan                                              | **\~4 000 plans par an**, \~20 000 sur 2022-2026     |
| Niveau 2 (proxys)                       | 3 s + 2 × 5 s de marge ≈ 13 s par plan, en 720p             | \~15 h/an → **\~35 Go/an**, \~175 Go pour l'existant |
| Niveau 1, pépites découpées             | 200 × (15 s + 2 × 2 s), 160 à 800 Mb/s selon le mode XF-AVC | **\~75 à 380 Go/an**                                 |
| Niveau 1, fichier entier (si N1 échoue) | 200 fichiers d'1 min en moyenne                             | **\~240 Go à 1,2 To/an**                             |
| IA sur l'existant                       | 20 000 plans × 5 à 15 s de VLM par plan sur M2              | **\~30 à 80 h** de calcul → plusieurs nuits          |


**Conclusion :** le niveau 2 tient sans difficulté. Pour le niveau 1, le budget de 3 To dure de 3 à plus de 10 ans **selon la réponse à N1 et le mode d'enregistrement**. C'est le chiffre à surveiller.

### 18.2 Incohérences et tensions relevées


| #       | Constat                                                                                                                                      | Pourquoi ça coince                                                                                                                                                                                                                                                | Proposition                                                                                                                                                                                                                                                                                                              | Réponse                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **C1**  | Pépites en **codec d'origine** avec **2 s de marge** (Q1.2, Q1.3)                                                                            | Resolve **lit** le XF-AVC mais **ne sait pas l'encoder** : impossible de « rendre » un extrait en XF-AVC. Il reste le découpage sans ré-encodage (Media Management « Trim », ou ffmpeg en copie de flux, coupé sur les images-clés) ou la copie du fichier entier | Test **N1**. Plan B : copier le **fichier entier** (les clips Canon sont souvent courts) et stocker le in/out en métadonnée                                                                                                                                                                                              | OK                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C2**  | « Ne pas dupliquer le rush pour la visionneuse » (Q3.3)                                                                                      | Un navigateur ne lit ni le MXF ni le H.264 4:2:2 10 bits, et le Canon Log est illisible sans conversion                                                                                                                                                           | Proxy 720p **obligatoire**, CST Rec709 intégré. ✅ Cohérent avec ta réserve « sauf si obligatoire »                                                                                                                                                                                                                       | OK                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C3**  | Une pépite peut venir du **dérush** sans être montée, mais « le client ne doit voir que le monté » (Q1.5)                                    | Une pépite non montée montrerait au client un plan qu'il n'a jamais vu                                                                                                                                                                                            | Le client ne voit **que le niveau 2** ; une pépite ne lui est visible que si elle est aussi montée, ou si un champ « visible client » est coché à la main                                                                                                                                                                | Toujours visible, on inclu très souvent les pépite dans les montages, il faut simplement les rendres indissociable aux yeux des clients                                                                                                                                                                                                                                                                     |
| **C4**  | Le client peut **éditer les métadonnées** (Q6.3), mais il n'y a **pas d'historique** (Q11.2) et le portail n'est prévu qu'à long terme (Q12) | Un client pourrait écraser une description sans laisser de trace ; et l'édition client suppose un portail, donc une exposition à Internet                                                                                                                         | Garder un journal minimal **« modifié par / le »** (sans versions complètes) ; le client ne modifie que certains champs (projet, contexte, commentaire), jamais la note ni les droits ; fonction réservée au portail (phase 6)                                                                                           | ok                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C5**  | **Cybersécurité maximale** (Q6.1, Q12.3) **et** accès via un sous-domaine du site OVH (Q6.5)                                                 | Faire pointer un sous-domaine sur le NAS l'expose à Internet. Or le NAS contient **tous les rushs et la base Resolve**, et les NAS Synology/QNAP sont des cibles régulières de rançongiciels                                                                      | Voir **N2** : NAS **jamais exposé** ; équipe via VPN ; portail client sur une **instance séparée** qui ne contient que des proxys filigranés, alimentée **par envoi depuis le NAS**                                                                                                                                      | l'instance séparée ne doit jamais laisser le mp4 même filigramé, en brut dans le code source, afin d'éviter une copie de fichier par le devtool                                                                                                                                                                                                                                                             |
| **C6**  | Exports finaux « inexploitables » car sous-titrés et avec motion design (Q9.1)                                                               | C'est l'inverse : le client capture **le film livré**, sous-titres compris. L'export final est donc la **meilleure référence** pour retrouver sa capture                                                                                                          | Phase 5 : comparer la capture aux exports finaux (→ film + timecode → rush via la timeline) **et** aux proxys du niveau 2. Les deux se complètent                                                                                                                                                                        | ok                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C7**  | Mac **partagés** pour les tâches lourdes (Q3.2)                                                                                              | Un rendu Resolve **bloque le poste** de montage                                                                                                                                                                                                                   | Générer les proxys **sans Resolve** (ffmpeg + LUT officielle Canon Log → Rec709) ; n'utiliser Resolve que pour lire les timelines via l'API. Tâches lourdes la nuit ou quand le Mac est inactif                                                                                                                          | ok                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C8**  | « Les données sans les rushs sont inutiles » (Q10.4) et **aucune sauvegarde des disques** (Q4.5)                                             | **Un disque par an = un point de défaillance unique.** Si un disque meurt, les proxys et métadonnées de la plateforme deviennent la **seule trace** de cette année                                                                                                | Sauvegarder base **+ proxys + vignettes** (petits volumes) en cloud chiffré (Hyper Backup) ; la plateforme peut aussi signaler les disques non vérifiés depuis longtemps. La sauvegarde des disques reste à traiter, hors plateforme                                                                                     | on s'occupe des disques nous même, la solution n'est pas encore trouvée de notre cote mais nous somment conscient de cette lacune                                                                                                                                                                                                                                                                           |
| **C9**  | La plateforme doit « remédier aux doublons » (Q4.3)                                                                                          | Elle peut **détecter** les doublons (empreinte), mais pas empêcher qu'on les crée sur les disques : c'est le process d'archivage qui en décide                                                                                                                    | Empreinte rapide (taille + hash partiel) ; une **copie de référence** par fichier ; rapport « doublons détectés » lors du branchement d'un disque                                                                                                                                                                        | je n'ai pas besoin qu'elle pointe les doublons pour moi, la plateforme me permet surtout de retrouver les fichiers et d'avoir un repertoire de rushs toujours sous la main, ces rushs seront les plus utilisé donc on aura plus besoin de les copier de projets en projets, car toujours sur un disque du NAS, plutot que devoir en brancher un autre pour copier le rush dans le dossier du nouveau projet |
| **C10** | Le **vert** sert déjà aux « meilleurs rushs d'un film » (Q2.4)                                                                               | Est-ce la même notion que la pépite ?                                                                                                                                                                                                                             | Si oui, **réutiliser le vert** : aucun geste nouveau, c'est la friction minimale. Sinon, une couleur dédiée (cf. N9)                                                                                                                                                                                                     | oui c'est parfaitement naturel dans mon process                                                                                                                                                                                                                                                                                                                                                             |
| **C11** | Q7.3 répond « non » à une question à deux options (copier **ou** référencer)                                                                 | Réponse ambiguë                                                                                                                                                                                                                                                   | Interprétation retenue : **référencer depuis le NAS sans copier**. Conséquence : les chemins des pépites deviennent **immuables** (jamais renommés ni déplacés). Pour un plan de niveau 2, importer le clip original hors ligne avec son **proxy attaché**, puis relinker quand le disque est branché. À confirmer (N10) | ok                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C12** | Timeline finale = `Vx` le plus élevé (Q8.4)                                                                                                  | Fragile : tri V10 / V9, déclinaisons (16:9, 9:16, version courte), suffixes (« V3\_ST »). Plusieurs livrables peuvent être « finaux »                                                                                                                             | Tri numérique + **confirmation dans la fenêtre de clôture** ; gérer **plusieurs timelines finales** par projet (cf. N11)                                                                                                                                                                                                 | plus simplement, si j'execute le script sur la timeline que je souhaite sauvegarder ça veut dire que c'est celle qui contient les rushs validés                                                                                                                                                                                                                                                             |
| **C13** | Un rush est réutilisé dans d'autres projets (Q11.1) **et** cloisonnement strict entre clients (§12)                                          | Si un plan tourné pour le client A est réutilisé chez le client B, B le voit-il ?                                                                                                                                                                                 | Un plan appartient à un **projet d'origine** ; il est visible des clients des projets où il est **monté**. À confirmer (N12)                                                                                                                                                                                             | non, seul le client qui a commandé le tournage donc la création du rush peut voir le rush, nous sommes propriétaire des rushs donc on peut les proposer a d'autres clients mais ils ne doivent pas pouvoir le garder dans leur plateforme                                                                                                                                                                   |
| **C14** | Priorité B (démo) mais **collections hors MVP** (Q6.2)                                                                                       | Préparer une démo, c'est faire une sélection                                                                                                                                                                                                                      | Pour le MVP : filtre par note + « afficher dans Resolve » ; les collections arrivent juste après si le besoin se fait sentir                                                                                                                                                                                             | ok                                                                                                                                                                                                                                                                                                                                                                                                          |
| **C15** | Rôles internes : « chef de projet » (Q0.2) et « réalisateur » (Q13.1, Q13.3)                                                                 | S'agit-il de la même personne ?                                                                                                                                                                                                                                   | À confirmer : on part sur **2 comptes internes** (monteur = admin, réalisateur / chef de projet = utilisateur)                                                                                                                                                                                                           | Nous sommes 2 dans l'entreprise (1 monteur et 1 réalisateur) avec le même niveau d'accès                                                                                                                                                                                                                                                                                                                    |


### 18.3 Nouveaux points bloquants (à lever pendant la phase 0)


| #      | Point                                  | Pourquoi c'est bloquant                                                                                                                                                                                                        | Test proposé                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Réponse |
| ------ | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| **N1** | **Extraction XF-AVC sans ré-encodage** | Conditionne le format des pépites et le budget de stockage (×1 à ×5)                                                                                                                                                           | Sur 3 clips réels : (a) Media Management → Trim avec 2 s de marge ; (b) ffmpeg en copie de flux vers MXF et vers MOV. Vérifier que Resolve relit le résultat et que les **métadonnées Canon** (Canon Log, gamut) sont conservées. Sinon : fichier entier                                                                                                                                                                                                                                       |         |
| **N2** | **Architecture de sécurité**           | Décide de l'emplacement de chaque composant et des flux de données : à trancher **avant d'écrire du code**                                                                                                                     | Proposition : (1) plateforme interne sur le NAS, accessible **uniquement en LAN + VPN** (WireGuard/Tailscale), avec 2FA ou passkeys ; (2) portail client (plus tard) sur un **serveur séparé** (VPS OVH) sous `clients.ton-domaine.fr`, ne contenant que des proxys filigranés, alimenté **par envoi depuis le NAS** (aucune connexion entrante vers le NAS). **Question : le site actuel est-il sur un hébergement mutualisé ou sur un VPS ?** (un mutualisé ne peut pas faire tourner l'app) |         |
| **N3** | **Modèle exact du NAS** (CPU, RAM)     | Il faut faire cohabiter la base Resolve existante, une seconde base PostgreSQL + pgvector, l'API et l'interface web. Beaucoup de DS+ sont livrés avec 2 à 8 Go de RAM                                                          | Relever modèle, CPU, RAM, espace libre. Règle : **ne jamais toucher la base Resolve en SQL**, seulement via l'API Resolve ; instance ou base séparée pour la plateforme                                                                                                                                                                                                                                                                                                                        |         |
| **N4** | **De la timeline finale au vrai rush** | Tu mentionnes des **prérendus** (Q1.1) : si la timeline finale utilise un fichier prérendu, un clip composé, un multicam, une composition Fusion ou une timeline imbriquée, l'API renvoie ce fichier-là, **pas le rush Canon** | Lancer un script de lecture sur 3 projets variés et lister ce qu'il remonte. Prévoir une résolution récursive (clips composés, timelines imbriquées) et une liste « plans non résolus » à traiter à la main                                                                                                                                                                                                                                                                                    |         |
| **N5** | **Remapping des chemins anciens**      | Les projets 2022-2025 pointent vers des racines qui n'existent plus ; il faut retrouver chaque fichier sur le bon disque annuel                                                                                                | Les noms de fichiers Canon contiennent une date et sont quasi uniques : tester sur une année une correspondance **nom + taille (+ date)** entre la base Resolve et le scan du disque. Mesurer le taux de correspondance                                                                                                                                                                                                                                                                        |         |


### 18.4 Clarifications attendues


| #       | Question                                                                                                                                                                        | reponse                                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **N6**  | XF-AVC **Intra** ou **Long GOP** ? En quelle résolution et à quelle cadence ? Ça change le débit d'un facteur 2 à 4                                                             | 4K25 ou 4K50 les rushs en 120fps sont extrêmement rare                                                               |
| **N7**  | Quelles sont tes **compétences techniques** (Python, Docker, JS, réseau) ? Ça oriente la stack pour qu'elle reste maintenable par toi seul                                      | Claude code a la manoeuvre, je suis un ancien dev wordpress qui a perdu la main                                      |
| **N8**  | Les Mac « worker » sont-ils **fixes ou portables** ? Peuvent-ils rester allumés la nuit ?                                                                                       | 1 fixe                                                                                                               |
| **N9**  | Le marqueur **vert** = pépite (on le réutilise) ou notion différente (nouvelle couleur) ? Marqueurs **de timeline** ou **de clip** ?                                            | a réutiliser                                                                                                         |
| **N10** | Confirmer Q7.3 : on **référence** les fichiers depuis le NAS sans les copier dans le nouveau projet ?                                                                           | oui car les proxys et version stockée servent a alimenter les nouveaux films                                         |
| **N11** | Un projet a-t-il souvent **plusieurs livrables finaux** (formats, versions courtes, réseaux sociaux) ?                                                                          | oui mais rarement et les rushs sont de toute manière les meme donc on ne les stocks pas en double dans la plateforme |
| **N12** | Un rush réutilisé l'est-il **chez le même client** ou parfois **chez un autre client** ?                                                                                        | parfois chez plusieurs clients mais suel le client originel peut voir le rush                                        |
| **N13** | Le son double : il concerne surtout les interviews, qui sont exclues (Q1.1). Est-il encore utile de le gérer ? (L'API Resolve expose mal l'audio synchronisé ; à tester si oui) | le son est de toute manière en 4 pistes intégrés dans le rush d'origine                                              |
| **N14** | Chef de projet et réalisateur : une seule personne ou deux ?                                                                                                                    | oui                                                                                                                  |



---

## 19. Deuxième revue : état des lieux et points restants

*Revue du 5 décembre 2026, faite après les réponses à C1–C15 et N6–N14. Les décisions qui en découlent sont dans le journal (§17).*

### 19.1 Synthèse : le projet tient debout

Tous les grands choix sont faits : besoin B prioritaire, modèle à 2 niveaux, Resolve Studio, marqueur vert, script lancé sur la timeline choisie, Mac fixe comme worker, deux utilisateurs avec les mêmes droits. **Aucune incohérence de fond ne subsiste.** Il reste des tests techniques (N1, N4, N5), deux informations matérielles (N2, N3) et quelques conséquences des dernières réponses, détaillées ci-dessous.

### 19.2 Volumes mis à jour (4K25 / 4K50)

Mode Intra ou Long GOP toujours inconnu (N6bis). Fourchettes **estimées** pour du XF-AVC 4K 4:2:2 10 bits :

| Poste | Long GOP (~150-260 Mb/s) | Intra (~400-810 Mb/s) |
|---|---|---|
| Pépites découpées, 200 × 19 s par an | ~70-125 Go/an | ~190-385 Go/an |
| Pépites en fichier entier, 200 × 1 min par an | ~225-390 Go/an | ~0,6-1,2 To/an |
| Niveau 2 (proxys 720p) | ~35 Go/an | ~35 Go/an |

➡️ Seul le cas **Intra 4K50 + fichier entier** fait tenir moins de 3 ans dans les 3 To. Tous les autres cas tiennent largement.

### 19.3 Conséquences des dernières réponses

| # | Réponse | Conséquence | Proposition |
|---|---|---|---|
| **R1** | Les fichiers stockés « servent à alimenter les nouveaux films » (N10) | Un rush de **niveau 2** n'existe sur le NAS qu'en **proxy 720p Rec709** : inutilisable pour une livraison | **Importer un rush = le promouvoir** : dès qu'un plan de niveau 2 est importé dans un nouveau projet, son rapatriement en natif est mis en file. Le proxy permet de monter tout de suite, puis on relinke l'original quand il est arrivé sur le NAS |
| **R2** | Le NAS devient la **source de travail** de plusieurs projets Resolve (N10) | Renommer ou déplacer une pépite casse tous les projets qui l'utilisent | Arborescence **définie une fois pour toutes** (cf. N17), jamais réorganisée ; la plateforme ne supprime jamais un fichier natif sans confirmation |
| **R3** | « Pas de MP4 dans le code source » (C5) | Il est **impossible d'empêcher complètement la copie** d'une vidéo affichée dans un navigateur : un enregistrement d'écran suffit toujours. Le seul verrou fort est le DRM (Widevine / FairPlay), coûteux et complexe pour un projet de cette taille | Protection **raisonnable et visible** : streaming segmenté (HLS) avec **liens signés à durée courte**, aucun fichier entier exposé, basse définition (540p), **filigrane au nom du client** incrusté. Ça empêche le téléchargement en un clic via les DevTools et rend toute fuite traçable. À valider (N18) |
| **R4** | Seul le **client d'origine** voit un rush (C13) | Il faut savoir, pour chaque rush, **quel projet l'a créé**. Ce n'est pas forcément le projet dans lequel on lance le script (un rush réutilisé chez B appartient à A) | Champ « projet d'origine » obligatoire dès le modèle de données. Détermination automatique à définir (N15), avec correction possible dans la fenêtre de validation |
| **R5** | Script lancé sur la timeline choisie (C12) | Pour **l'import de l'existant** (~250 projets de 2022 à 2025), choisir à la main une timeline par projet est long | Pré-sélection automatique (le `Vx` le plus élevé), puis **validation par lot** : la liste « projet → timeline proposée » est à cocher en une fois |
| **R6** | Rushs avec **4 pistes audio intégrées** (N13) | La découpe native doit conserver les 4 pistes ; le proxy de visionnage doit en choisir une ou faire un mixage | Découpe : toutes les pistes ; proxy : un mixage stéréo des pistes à préciser (N19) |
| **R7** | Développement piloté par Claude Code depuis **ce poste Linux** (N7) | L'API Resolve, le rendu et les tests N1, N4 et N5 se font **sur un Mac** ; la plateforme tourne **sur le NAS** | Le code s'écrit ici ; les tests se lancent sur le Mac fixe et le NAS. Prévoir un accès SSH au Mac fixe et au NAS, ou un dépôt Git synchronisé (N20) |
| **R8** | Mainteneur unique sans pratique récente du développement (N7) + sécurité maximale | Le code d'authentification ou d'exposition écrit à la main est le plus gros risque | **Ne jamais coder soi-même la sécurité** : briques éprouvées (VPN WireGuard/Tailscale, fournisseur d'identité type Authelia/Authentik ou SSO Synology, passkeys/2FA) ; stack **tout Python** (API Resolve, IA et backend dans le même langage) ; tout en Docker Compose, avec un `CLAUDE.md` et des tests pour que Claude Code puisse reprendre le projet à tout moment |

### 19.4 Points encore ouverts

| # | Question | Bloquant ? |
|---|---|---|
| **N2** | Ton site OVH est-il sur un **hébergement mutualisé** ou sur un **VPS** ? (pour le futur portail client) | 🔴 avant la phase 6, mais il oriente l'architecture dès maintenant |
| **N3** | **Modèle exact du NAS** (Panneau de configuration → Centre d'infos) : CPU, RAM, espace libre | 🔴 avant le MVP |
| **N6bis** | **Intra ou Long GOP ?** Dans Resolve, regarde le champ « Codec » des propriétés d'un clip, ou divise la taille d'un fichier par sa durée (> 50 Mo/s = Intra) | 🟠 budget stockage |
| **N15** | Comment déterminer le **projet d'origine** d'un rush ? Les rushs sont-ils rangés **par projet** sur les disques (ex. `2024/Client_Projet/Rushs/`) ? | 🔴 conditionne la visibilité client |
| **N16** | Marqueurs verts : posés **sur la règle de la timeline** ou **sur les clips** ? (le script peut gérer les deux, mais autant savoir) | 🟡 |
| **N17** | Arborescence des pépites sur le NAS : par **année / client / projet** ? Proposition : `Pepites/AAAA/Client/Projet/<nom_rush_original>` | 🟠 immuable une fois choisie |
| **N18** | Le niveau de protection proposé en R3 (streaming segmenté + filigrane, sans DRM) te convient-il ? | 🟡 phase 6 |
| **N19** | Quelles pistes audio pour le proxy de visionnage (1-2 ? mixage des 4 ?) | 🟡 |
| **N20** | Comment Claude Code accédera-t-il au Mac fixe et au NAS pour les tests (SSH, dépôt Git partagé) ? | 🟠 avant la phase 0 |

### 19.5 Prochaine étape proposée : phase 0

Une fois N3, N15 et N20 réglés, on peut lancer les tests de faisabilité sur le Mac fixe :
1. **N4** : script qui lit une timeline finale et liste les rushs trouvés (lecture seule, sans risque).
2. **N1** : découpe de 3 clips XF-AVC (Trim Resolve, puis ffmpeg) et vérification de la relecture dans Resolve.
3. **N5** : correspondance entre les chemins d'un ancien projet et le scan d'un disque annuel.
4. Génération d'un proxy ffmpeg + LUT Canon, et mesure du temps par plan sur le Mac fixe.
5. **N21** : lecture de la base PostgreSQL de Resolve en lecture seule (§19.6). Ce test peut passer **en premier**, car il ne demande que l'accès au NAS.

### 19.6 Test N21 : la plateforme peut-elle se passer de l'API Resolve ?

*Ajouté le 9 décembre 2026.*

**Question.** Le NAS ne fait jamais tourner Resolve, mais la plateforme passe par l'API Resolve (donc par un Mac avec Resolve ouvert) pour lire les timelines. Pourrait-elle lire **directement la base PostgreSQL** des projets Resolve, déjà hébergée sur le NAS ?

**Enjeu.** Si oui, la clôture de projet et surtout **l'import des ~250 anciens projets** se feraient sur le NAS, sans ouvrir chaque projet dans Resolve. Resolve ne resterait nécessaire que pour le geste du monteur (marqueur vert + fenêtre de validation) et pour l'import d'un rush dans un projet.

**Risques connus.**
- La structure de la base **n'est pas documentée** par Blackmagic et peut changer à chaque mise à jour de Resolve.
- Une partie des timelines (plans, in/out, marqueurs, clips composés, multicam) est **probablement stockée en données binaires** internes, illisibles en SQL. À vérifier.
- Une écriture accidentelle peut **corrompre tous les projets** : le test se fait **uniquement avec un compte en lecture seule**.

**Protocole.**
1. Créer un rôle PostgreSQL **en lecture seule** (`SELECT` uniquement) sur la base Resolve. Faire avant une **sauvegarde de la base** par précaution.
2. Lister les tables et leurs colonnes, puis repérer celles qui concernent les projets, les timelines, les clips du media pool et les marqueurs.
3. Sur **un projet connu**, essayer de retrouver en SQL :
   - a. la liste des projets et de leurs timelines (noms `Vx`) ;
   - b. les **chemins des fichiers** des clips du media pool ;
   - c. les **plans de la timeline finale** avec leurs in/out source ;
   - d. les **marqueurs verts** (couleur, durée, note).
4. Comparer avec ce que montre Resolve pour le même projet.

**Critères de décision.**

| Résultat | Décision |
|---|---|
| a, b, c et d lisibles en clair | **Lecture directe** de la base (en lecture seule) pour la clôture et l'import de l'existant. L'API Resolve ne sert plus qu'au geste du monteur et à l'import dans un projet |
| Seulement a et b lisibles (timelines en binaire) | **Solution hybride** : la base sert à l'inventaire (projets, timelines, chemins → aide au remapping N5) ; les timelines sont **exportées en OpenTimelineIO** (OTIO) par un script sur le Mac fixe, lancé une fois la nuit pour l'existant puis à chaque clôture. La plateforme lit les fichiers OTIO sur le NAS |
| Rien d'exploitable | **Export OTIO** par l'API pour tout ; la base n'est pas utilisée |

**Dans tous les cas** : la plateforme n'écrit **jamais** dans la base Resolve, et son code d'accès à cette base reste isolé dans un seul module, pour limiter les dégâts si une mise à jour de Resolve change la structure.

**Prérequis** : accès au NAS (cf. N20) et identifiants d'administration de la base PostgreSQL de Resolve.
