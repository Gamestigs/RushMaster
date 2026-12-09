# Plan de développement — Vue d'ensemble

> Découpage complet du développement de Rush Master, des tests de faisabilité au portail client.
> Source : `guide-projet.md` (décisions §17, revues §18-19). Rédigé le 9 décembre 2026.

## Les étapes

| # | Fichier | Étape | Taille | Besoins | Bloquée par |
|---|---|---|---|---|---|
| 0 | [01-phase0-tests.md](01-phase0-tests.md) | **Tests de faisabilité** | M | — | prérequis P1-P4 |
| 1 | [02-socle-technique.md](02-socle-technique.md) | Socle : NAS, Docker, base, authentification, agent Mac | M | — | étape 0 (T1, T2, T3) |
| 2 | [03-cloture-projet.md](03-cloture-projet.md) | **MVP 1** : clôture de projet → niveau 2 (proxys) | L | B, C | étape 1 + T4, T5, T6 |
| 3 | [04-plateforme-web.md](04-plateforme-web.md) | **MVP 2** : plateforme web interne + import dans Resolve | L | B | étape 2 + T9 |
| 4 | [05-pepites.md](05-pepites.md) | Pépites : marqueurs verts → natif sur le NAS | M | B | étape 3 + T7, T8 |
| 5 | [06-ia-recherche.md](06-ia-recherche.md) | IA : recherche sémantique + pré-remplissage | M | B | étape 3 + T10 |
| 6 | [07-existant-disques.md](07-existant-disques.md) | Import 2022-2025, catalogue des disques, rapatriement | L | B, C | étapes 2 et 5 + T11, T12 |
| 7 | [08-recherche-capture.md](08-recherche-capture.md) | Recherche par capture d'écran client | S | A | étapes 5 et 6 |
| 8 | [09-portail-client.md](09-portail-client.md) | Portail client séparé et sécurisé | L | A | étape 6 + T13 |
| — | [10-exploitation.md](10-exploitation.md) | Sauvegardes, mises à jour, supervision (en continu) | S | — | dès l'étape 1 |

*Tailles : S = quelques soirées, M = 2 à 4 semaines, L = 1 à 2 mois, en rythme « projet perso hors travail ». Ce sont des ordres de grandeur, pas des engagements.*

## Dépendances

```
                 ┌──────────────────────┐
                 │ 0. Tests (T1 → T13)  │
                 └──────────┬───────────┘
                            ▼
                 ┌──────────────────────┐
                 │ 1. Socle technique   │◀──── 10. Exploitation (en continu)
                 └──────────┬───────────┘
                            ▼
                 ┌──────────────────────┐
                 │ 2. Clôture → niveau 2│   ← premier usage réel
                 └──────────┬───────────┘
                            ▼
                 ┌──────────────────────┐
                 │ 3. Plateforme web    │   ← la démo devient possible
                 └───┬──────────────┬───┘
                     ▼              ▼
          ┌────────────────┐  ┌────────────────┐
          │ 4. Pépites     │  │ 5. IA          │   (ordre interchangeable)
          └───────┬────────┘  └───────┬────────┘
                  └────────┬──────────┘
                           ▼
                 ┌──────────────────────┐
                 │ 6. Existant + disques│
                 └───┬──────────────┬───┘
                     ▼              ▼
          ┌────────────────┐  ┌────────────────┐
          │ 7. Capture     │  │ 8. Portail     │
          └────────────────┘  └────────────────┘
```

## Les tests et ce qu'ils décident

| Test | Ce qu'il tranche | Impacte l'étape |
|---|---|---|
| T1 Accès et inventaire matériel | outils d'authentification et de base de données compatibles avec la RAM du NAS | 1 |
| T2 Base PostgreSQL de Resolve (N21) | lecture directe de la base **ou** export OTIO | 2, 6 |
| T3 Mac fixe : scripting Resolve externe | le Mac peut-il servir d'agent automatique ? | 1, 2 |
| T4 Timeline → rush (N4) | méthode de remontée vers le vrai rush, cas non résolus | 2 |
| T5 Proxy ffmpeg + LUT Canon | chaîne de proxy sans Resolve, temps par plan | 2 |
| T6 Lecture navigateur | format de proxy final (MP4 H.264, débit) | 2, 3 |
| T7 Découpe XF-AVC native (N1) | pépite découpée **ou** fichier entier → budget stockage | 4 |
| T8 Fenêtre de validation dans Resolve | panneau Workflow Integration **ou** fenêtre de script | 4 |
| T9 Import dans Resolve + proxy attaché | parcours « importer dans le projet ouvert » | 3 |
| T10 Benchmark IA sur M2 | modèles retenus, traitement continu ou de nuit | 5 |
| T11 Remapping des chemins anciens (N5) | taux de correspondance automatique, part manuelle | 6 |
| T12 Détection des disques USB | où brancher les disques, comment déclencher le rapatriement | 6 |
| T13 Hébergement OVH + streaming protégé | où vit le portail, quelle protection vidéo | 8 |

T1 à T6 passent **avant** le socle. T7 à T13 peuvent être faits **juste avant** leur étape, pour ne pas bloquer le démarrage.

## Choix techniques de départ (sous réserve des tests)

| Domaine | Choix | Raison |
|---|---|---|
| Langage | **Python** partout (backend, agent Mac, scripts Resolve, IA) | un seul langage à maintenir ; l'API Resolve et MLX sont en Python |
| Backend | FastAPI | simple, documenté, typé |
| Interface | rendu serveur (Jinja) + **HTMX**, sans build JS | proche de la logique WordPress / PHP, rien à compiler, facile à reprendre |
| Base | PostgreSQL + **pgvector**, **instance séparée** de celle de Resolve | recherche vectorielle intégrée, une seule base |
| File de tâches | stockée dans PostgreSQL (pas de Redis) | un composant de moins |
| Déploiement | Docker Compose sur le NAS (Container Manager) | reproductible, sauvegardable |
| Accès distant | VPN (Tailscale ou WireGuard), **NAS jamais exposé** | décision C5 / N2 |
| Authentification | brique éprouvée (Authelia, ou SSO Synology) + passkeys / 2FA | ne jamais coder la sécurité soi-même (R8) |
| Agent Mac | service Python lancé par `launchd` sur le Mac fixe | connexions **sortantes** uniquement vers l'API du NAS |

## Règles transverses (valables à toutes les étapes)

1. **On n'écrit jamais dans la base Resolve.**
2. **Les chemins des fichiers natifs sur le NAS sont immuables** une fois créés.
3. **Chaque étape se termine par un usage réel** (un vrai projet), pas seulement par des tests.
4. Le dépôt contient un `CLAUDE.md` à jour : décisions, commandes, structure. N'importe quelle session de Claude Code doit pouvoir reprendre le projet.
5. Le code est écrit sur le poste Linux ; il est testé sur le Mac fixe et le NAS (via SSH, cf. P1).
