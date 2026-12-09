# Étape 5 — IA : recherche sémantique et pré-remplissage

> **Objectif** : chercher « une femme qui rit » sans avoir tagué ; pré-remplir descriptions et mots-clés pour que l'humain ne fasse que valider.
> **Prérequis** : étape 3 + test T10. (Peut se faire avant l'étape 4.)
> **Taille** : M

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T10 | modèle multilingue suffisant | requête FR envoyée telle quelle |
| T10 | anglais nettement meilleur | traduction FR → EN de la requête avant recherche |
| T10 | VLM rapide (≤ 10 s par plan) | descriptions générées dès la clôture ou l'envoi de pépites |
| T10 | VLM lent | traitement de nuit (fenêtre horaire réglable sur l'agent) |
| T10 | RAM serrée sur le Mac | modèle plus petit, ou embeddings seuls de jour et VLM la nuit |

## Fonctionnement
1. Pour chaque plan : échantillonnage de quelques images (ex. 1 par seconde, plafonné) à partir du **proxy** (pas besoin du natif ni du disque).
2. **Embeddings** de chaque image → table `embedding` (pgvector).
3. **Description VLM** en anglais → traduction en français (Q5.2) → champs `description_en` / `description_fr` ; mots-clés proposés, rapprochés de la liste existante (semi-contrôle).
4. Recherche : la requête texte est transformée en embedding, puis on cherche les images les plus proches → regroupées par plan → **combinées aux filtres** de l'étape 3.

Exclus (décisions Q5.3, Q5.4) : reconnaissance faciale, transcription audio.

## Tâches de développement
| # | Tâche |
|---|---|
| 5.1 | Agent : tâche `ia_embedding` (MLX ou PyTorch MPS selon T10) |
| 5.2 | Agent : tâche `ia_description` + traduction + rapprochement des mots-clés |
| 5.3 | Index pgvector + endpoint de recherche hybride (vecteur + filtres SQL + texte) |
| 5.4 | Interface : champ de recherche « en langage naturel », score de pertinence, « plans similaires » sur la fiche |
| 5.5 | Marquage « proposé par l'IA » / « validé par un humain » sur les descriptions et mots-clés |
| 5.6 | Traitement rétroactif de tous les plans existants |
| 5.7 | Jeu de 20 requêtes de référence pour mesurer la qualité à chaque changement de modèle |

## Critères de fin
- [ ] Sur les 20 requêtes de référence, le bon plan figure dans les **10 premiers résultats** dans au moins 80 % des cas.
- [ ] Toutes les descriptions IA sont marquées comme telles jusqu'à validation.
- [ ] Le traitement n'empêche pas de monter sur le Mac fixe pendant la journée.
