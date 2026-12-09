# Étape 0 — Tests de faisabilité

> **Objectif** : lever chaque incertitude technique **avant** d'écrire le code qui en dépend. Chaque test se termine par une **décision écrite** dans le journal (`guide-projet.md` §17), qui oriente l'étape suivante.
> **Règle** : les tests produisent des scripts jetables, rangés dans `spikes/`. Rien de ce code n'est réutilisé tel quel, seules les conclusions comptent.

---

## Prérequis (à régler avant de commencer)

| # | Prérequis | Qui | Lié à |
|---|---|---|---|
| **P1** | Accès SSH depuis le poste Linux au **Mac fixe** et au **NAS** (clé SSH, compte dédié) ; dépôt Git partagé | toi | N20 |
| **P2** | Fiche du NAS : modèle, CPU, RAM, espace libre, version DSM, Container Manager installé | toi | N3 |
| **P3** | **Sauvegarde** de la base PostgreSQL de Resolve, puis identifiants d'administration de cette base | toi | N21 |
| **P4** | Corpus de test : **3 projets récents** variés (dont un avec prérendus, clips composés ou multicam), **5 clips XF-AVC** (4K25 et 4K50), **1 ancien projet** (2022 ou 2023) et son disque annuel | toi | T4, T7, T11 |
| **P5** | Réponses : N15 (rangement des rushs sur les disques), N6bis (Intra ou Long GOP), N16 (marqueurs sur la règle ou sur les clips), N17 (arborescence des pépites), N19 (pistes audio du proxy), N2 (offre OVH) | toi | divers |

---

## Ordre d'exécution

```
P1–P5 ─▶ T1 ─▶ T2 ─▶ T3 ─▶ T4 ─▶ T5 ─▶ T6     ⇒ feu vert étape 1 (socle) et étape 2
                                    puis, juste avant leur étape :
           T7, T8 (étape 4) · T9 (étape 3) · T10 (étape 5) · T11, T12 (étape 6) · T13 (étape 8)
```

---

## T1 — Accès et inventaire matériel

**But** : vérifier que le NAS peut accueillir la plateforme à côté de la base Resolve.

**Protocole**
1. Par SSH, relever : RAM totale et libre, charge CPU, espace libre par volume, version de Docker.
2. Lancer un conteneur PostgreSQL 16 + pgvector de test, mesurer la RAM consommée au repos.
3. Mesurer le débit réseau NAS ↔ Mac fixe (copie d'un gros fichier, `iperf3` si possible).

| Résultat | Implication pour l'étape 1 |
|---|---|
| RAM ≥ 8 Go et au moins 2 Go libres | Tout tourne sur le NAS : API, base, interface, authentification (Authelia) |
| RAM < 8 Go ou déjà saturée | Ajouter de la RAM (souvent possible sur les DS+), **ou** déplacer la base de la plateforme sur le Mac fixe (moins robuste : le Mac doit rester allumé) |
| CPU faible (Celeron / Atom) | Confirmé : aucun transcodage ni IA sur le NAS, tout part sur le Mac fixe |

---

## T2 — Base PostgreSQL de Resolve (N21)

**But** : savoir si la plateforme peut lire les projets **sans Resolve**. Protocole détaillé dans `guide-projet.md` §19.6.

**Résumé du protocole** : rôle en lecture seule → lister les tables → sur un projet connu, retrouver (a) projets et timelines, (b) chemins des médias, (c) plans de timeline avec in/out source, (d) marqueurs.

| Résultat | Implication |
|---|---|
| a + b + c + d lisibles | **Étape 2** : la clôture lit la base directement depuis le NAS. **Étape 6** : l'import de l'existant se fait entièrement sur le NAS, sans Resolve. Module `resolve_db` isolé |
| a + b seulement | **Hybride** : la base sert à l'inventaire (liste des projets, chemins → aide à T11) ; les timelines passent par un **export OTIO** depuis Resolve (T3, T4) |
| Rien d'exploitable | Tout passe par l'API Resolve + export OTIO |

---

## T3 — Scripting Resolve depuis l'extérieur (Mac fixe)

**But** : vérifier qu'un programme Python lancé hors de Resolve (par l'agent du Mac) peut piloter Resolve Studio : ouvrir un projet, lister les timelines, exporter en OTIO.

**Protocole**
1. Activer « External scripting : Local » dans les préférences de Resolve sur le Mac fixe.
2. Script : se connecter à Resolve, lister les projets de la base partagée, ouvrir un projet, exporter sa timeline en OTIO **et** en FCPXML.
3. Mesurer le temps d'ouverture d'un projet et vérifier que rien n'est modifié (aucune sauvegarde déclenchée).

| Résultat | Implication |
|---|---|
| OK | L'agent Mac peut lancer des exports de nuit (utile pour l'étape 6 si T2 ne suffit pas) |
| Ouverture de projet lente ou instable | L'import de l'existant se fera par **lots de nuit**, avec reprise sur erreur |
| L'export OTIO est absent ou incomplet dans la version installée | Repli sur FCPXML (lu par la bibliothèque OTIO via un adaptateur) |

---

## T4 — De la timeline au vrai rush (N4)

**But** : sur les 3 projets du corpus, obtenir pour chaque plan de la timeline finale : **fichier source réel**, **in/out source**, piste. Le tout via la source retenue en T2 (base ou OTIO).

**Protocole**
1. Lister tous les plans de la timeline finale de chaque projet.
2. Classer chaque plan : rush Canon / prérendu / clip composé / multicam / composition Fusion / titre ou générateur / image fixe / autre.
3. Pour les clips composés et timelines imbriquées : tester la résolution récursive.
4. Pour les prérendus : chercher s'il reste un moyen de remonter au rush (nom, timeline d'origine).

| Résultat | Implication pour l'étape 2 |
|---|---|
| ≥ 90 % des plans « rush » résolus automatiquement | Clôture entièrement automatique + liste « non résolus » affichée dans la fenêtre de clôture |
| Prérendus fréquents et non résolubles | Règle de travail : **lancer la clôture sur une timeline sans prérendus**, ou décocher « utiliser les prérendus » avant clôture. Ajouter une alerte dans le script |
| Multicam ou clips composés mal exposés | Résolution manuelle dans la fenêtre de clôture (choix de l'angle ou du clip source) |

Filtres à prévoir dans tous les cas : ignorer titres, générateurs, images fixes, fichiers audio seuls, et tout ce qui n'est pas un rush caméra (par extension, codec, chemin).

---

## T5 — Proxy sans Resolve (ffmpeg + LUT Canon)

**But** : produire sur le Mac fixe un proxy 720p Rec709 à partir d'un extrait XF-AVC, sans Resolve.

**Protocole**
1. Télécharger la LUT officielle Canon (Canon Log 2 ou 3 → BT.709, selon ce que filme la caméra).
2. ffmpeg : découpe `[in − 5 s ; out + 5 s]` → LUT → 1280×720 → H.264 (VideoToolbox) + AAC stéréo (mixage des pistes choisies en N19).
3. Comparer visuellement à l'image de Resolve avec CST. Mesurer le temps par plan (4K25 et 4K50).
4. Vérifier le timecode d'origine (stocké en métadonnée ou en base).

| Résultat | Implication |
|---|---|
| Rendu correct, ≤ 10 s par plan | Proxys générés à la clôture, dans la foulée |
| Rendu correct, mais lent | Proxys générés **la nuit** par l'agent |
| Couleurs trop différentes de Resolve | Ajuster la LUT, ou faire générer les proxys par Resolve (rendu par lot de nuit sur le Mac fixe) |
| ffmpeg ne lit pas le XF-AVC du corpus | Proxys par rendu Resolve (plus lent, nécessite Resolve ouvert la nuit) |

---

## T6 — Lecture dans le navigateur

**But** : figer le format du proxy.

**Protocole** : lire les proxys de T5 dans Safari, Chrome et Firefox (macOS) ; tester l'avance image par image et le saut au timecode ; mesurer la taille par minute.

| Résultat | Implication |
|---|---|
| MP4 H.264 + `faststart` OK partout | Format retenu pour l'interne (étape 3) |
| Problème d'image par image ou de timecode | Ajouter une piste de timecode dans l'interface (calcul à partir de l'in source stocké en base) |

---

## T7 — Découpe XF-AVC native (N1) — *avant l'étape 4*

**But** : savoir si une pépite peut être un **extrait natif** (in/out + 2 s) ou doit être le **fichier entier**.

**Protocole** sur 5 clips :
1. Resolve → Media Management → *Trim* avec 2 s de marge.
2. ffmpeg en copie de flux (`-c copy`) vers MXF, puis vers MOV, toutes pistes audio conservées.
3. Pour chaque sortie : Resolve la relit-il ? Les métadonnées Canon (Canon Log, gamut, timecode, 4 pistes) sont-elles intactes ? La coupe tombe-t-elle bien sur une image-clé (Long GOP) ?

| Résultat | Implication pour l'étape 4 |
|---|---|
| Trim Resolve OK | Découpe par l'agent Mac via Resolve (Resolve ouvert) |
| ffmpeg OK (MXF ou MOV) | Découpe par l'agent Mac **sans Resolve** : solution préférée |
| Aucun des deux | **Fichier entier** copié ; in/out stockés en base ; surveiller le budget de 3 To (cf. §19.2) |

---

## T8 — Fenêtre de validation dans Resolve — *avant l'étape 4*

**But** : choisir comment afficher la fenêtre de validation des pépites.

**Protocole**
1. Script dans *Workspace → Scripts* avec une fenêtre native (UIManager de Fusion) : liste des marqueurs verts, champs éditables, bouton « Envoyer ».
2. Plugin **Workflow Integration** (panneau HTML/JS) avec la même liste et un aperçu vignette.
3. Comparer : confort, possibilité d'afficher une image, autocomplétion des mots-clés (appel à l'API du NAS).

| Résultat | Implication |
|---|---|
| Le panneau Workflow Integration fonctionne | Panneau permanent, plus confortable : solution préférée |
| Seul UIManager est fiable | Fenêtre de script, plus sobre ; autocomplétion par liste déroulante |

---

## T9 — Import dans Resolve avec proxy attaché — *avant l'étape 3*

**But** : valider le bouton « Importer dans le projet ouvert ».

**Protocole**
1. Importer une pépite (fichier sur le NAS) dans un bac « Bibliothèque » du projet ouvert, via l'API.
2. Importer un rush de niveau 2 **hors ligne** (disque débranché) en lui attachant son proxy 720p, puis le relinker quand le disque revient.
3. Déclencher l'import depuis le navigateur : lien `rushmaster://import/<id>` géré par une petite app sur le Mac, **ou** file de commandes lue par un script dans Resolve.

| Résultat | Implication pour l'étape 3 |
|---|---|
| Import + proxy attaché OK | Bouton complet : pépites et niveau 2 importables |
| Proxy attaché impossible pour un clip hors ligne | Pour le niveau 2 : importer le proxy comme un clip normal, avec un nom explicite (`PROXY_…`), et rapatrier l'original |
| Le lien `rushmaster://` pose problème | Bouton « copier le chemin » + script Resolve « importer depuis la bibliothèque » |

---

## T10 — Benchmark IA sur M2 — *avant l'étape 5*

**But** : choisir les modèles et le rythme de traitement.

**Protocole**
1. Embeddings : 2 ou 3 modèles image-texte (famille SigLIP / CLIP, dont un multilingue) sur ~200 plans du corpus ; 20 requêtes de test en français (« femme qui rit », « drone mer »…) ; noter la pertinence du top 10.
2. VLM (famille Qwen-VL via MLX) : description de 50 plans en anglais, puis traduction en français ; noter la qualité et le temps.
3. Mesurer la RAM utilisée et le temps par plan.

| Résultat | Implication pour l'étape 5 |
|---|---|
| Modèle multilingue aussi bon que l'anglais | Pas de traduction de la requête |
| L'anglais est nettement meilleur | Traduction automatique de la requête FR → EN avant recherche |
| VLM ≤ 10 s par plan | Pré-remplissage en direct, pendant la fenêtre de validation des pépites |
| VLM plus lent | Pré-remplissage de nuit ; la fenêtre de validation n'affiche que les mots-clés |

---

## T11 — Remapping des chemins anciens (N5) — *avant l'étape 6*

**But** : retrouver automatiquement, sur le disque annuel, les fichiers référencés par un ancien projet.

**Protocole**
1. Extraire les chemins d'un ancien projet (via T2 ou T4).
2. Scanner le disque de l'année (nom, taille, date, structure de dossiers).
3. Faire correspondre par **nom + taille** (+ date) ; mesurer le taux de réussite et les cas ambigus (doublons).
4. En profiter pour répondre à **N15** : la structure des dossiers permet-elle de déduire le projet d'origine ?

| Résultat | Implication pour l'étape 6 |
|---|---|
| ≥ 95 % de correspondances uniques | Import automatique, liste d'exceptions à traiter à la main |
| Beaucoup d'ambiguïtés | Ajouter une empreinte partielle (hash des premiers et derniers Mo) pour départager |
| Structure par projet présente | Projet d'origine déduit automatiquement du chemin (N15 résolu) |
| Pas de structure exploitable | Projet d'origine = **premier projet chronologique** utilisant le rush, corrigeable à la main |

---

## T12 — Détection des disques USB — *avant l'étape 6*

**But** : déclencher automatiquement le rapatriement quand un disque annuel est branché.

**Protocole**
1. Brancher un disque annuel **sur le Mac fixe** : récupérer son UUID (`diskutil info`), détecter le montage (surveillance de `/Volumes` par l'agent).
2. Variante : disque branché **sur le NAS** (USB) ; détection par script DSM.
3. Mesurer le débit de copie USB → NAS dans chaque cas.

| Résultat | Implication |
|---|---|
| Mac fixe OK | Règle : **les disques se branchent sur le Mac fixe** ; l'agent gère rapatriement et proxys |
| NAS plus rapide ou plus pratique | Détection côté NAS ; copie native sur le NAS, mais proxys toujours générés par le Mac |

---

## T13 — Hébergement et streaming protégé — *avant l'étape 8*

**But** : valider l'architecture du portail client.

**Protocole**
1. Vérifier l'offre OVH (mutualisé ou VPS) ; si mutualisé, chiffrer un petit VPS.
2. Prototype : vidéo en HLS chiffré (AES-128), liens signés valables quelques minutes, filigrane incrusté au nom du client ; vérifier qu'aucun fichier vidéo complet n'apparaît dans les DevTools.
3. Tester l'envoi NAS → VPS (le NAS pousse, le VPS n'a aucun accès au NAS).

| Résultat | Implication pour l'étape 8 |
|---|---|
| VPS disponible + prototype OK | Portail sur VPS OVH, sous-domaine dédié |
| Protection jugée insuffisante | Étudier un service vidéo avec DRM, ou limiter le portail aux vignettes + demande par e-mail |

---

## Fin de l'étape 0

- [ ] T1 à T6 faits, décisions inscrites dans le journal.
- [ ] `guide-projet.md` mis à jour (questions fermées).
- [ ] Format du proxy, source des timelines (base ou OTIO) et rôle du Mac fixe **figés**.
- [ ] Feu vert pour l'étape 1.
