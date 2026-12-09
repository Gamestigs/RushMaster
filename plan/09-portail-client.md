# Étape 8 — Portail client

> **Objectif** : chaque client consulte en ligne les rushs **des tournages qu'il a commandés**, sans pouvoir télécharger les vidéos, et peut compléter certaines métadonnées.
> **Prérequis** : étape 6 (existant intégré) + test T13.
> **Taille** : L — l'étape la plus sensible en matière de sécurité.

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T13 | VPS OVH disponible et prototype OK | portail sur VPS, sous-domaine dédié (ex. `clients.<domaine>`) |
| T13 | site sur hébergement mutualisé | commander un petit VPS (le mutualisé ne peut pas faire tourner l'application) |
| T13 | protection jugée insuffisante | service vidéo avec DRM, ou portail limité aux vignettes |

## Architecture (décision C5 / N2)
```
NAS (LAN, jamais exposé) ──push chiffré──▶ VPS OVH (portail public)
   données complètes                         • métadonnées autorisées
                                             • vidéos HLS 540p filigranées
                                             • vignettes
                                             • aucune pépite native, aucun chemin, aucun nom de disque
```
- Le NAS **pousse** les données ; le VPS n'a **aucun** accès entrant au NAS.
- Les modifications faites par les clients sont **récupérées par le NAS** (qui interroge le VPS) et passent dans le `journal`.

## Règles de visibilité
| Règle | Source |
|---|---|
| Un client ne voit **que** les plans dont le **projet d'origine** est un de ses projets | C13, N12 |
| Pépites et plans de niveau 2 sont présentés de la même façon | C3 |
| Un plan réutilisé chez un autre client reste invisible pour cet autre client | C13 |
| Le client peut modifier : projet, contexte, commentaire. **Jamais** la note interne ni les droits | C4 |
| Chaque plan porte un champ « droits / restrictions » ; un plan restreint n'est pas publié | §12 |

## Protection des vidéos (C5, R3)
- Streaming **HLS segmenté**, segments chiffrés, **liens signés valables quelques minutes**, liés à la session.
- Basse définition (540p) et **filigrane incrusté au nom du client** (une fuite est traçable).
- Aucun fichier vidéo complet accessible, ni dans le code source ni dans les DevTools.
- Limite assumée : un enregistrement d'écran reste toujours possible. Seul un DRM l'empêcherait, et il est jugé disproportionné à ce stade.

## Sécurité
- Comptes clients créés par l'équipe uniquement (pas d'inscription libre), passkeys ou 2FA.
- Limitation des tentatives de connexion, journal des accès, alertes.
- Mises à jour automatiques du système du VPS, pare-feu minimal (HTTPS seulement).
- **Audit de sécurité** avant ouverture : revue complète + test d'intrusion basique (outils automatiques), corrections, puis ouverture à **un client pilote**.

## Tâches de développement
| # | Tâche |
|---|---|
| 8.1 | Application portail (sous-ensemble en lecture de l'interface interne) |
| 8.2 | Export sélectif NAS → VPS (métadonnées autorisées, HLS, vignettes) |
| 8.3 | Agent : génération HLS 540p + filigrane par client |
| 8.4 | Comptes clients, cloisonnement, tests automatiques de non-fuite entre clients |
| 8.5 | Modifications client → retour vers le NAS + journal |
| 8.6 | Durcissement du VPS, supervision, audit |
| 8.7 | Ouverture à un client pilote, retours, puis généralisation |

*(Les demandes de rushs par le client, avec panier, restent hors périmètre : Q12.2.)*

## Critères de fin
- [ ] Un test automatique prouve qu'un client A ne peut accéder à **aucune** donnée du client B (pages, API, liens vidéo).
- [ ] Aucun fichier vidéo complet récupérable depuis le navigateur.
- [ ] Le client pilote retrouve un plan de son tournage et le signale à l'équipe.
