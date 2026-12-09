# Étape 1 — Socle technique

> **Objectif** : une plateforme « vide » mais complète, sécurisée et déployée sur le NAS : base de données, API, page de connexion, agent du Mac fixe relié à l'API, sauvegardes.
> **Prérequis** : étape 0, tests T1, T2 et T3 terminés.
> **Taille** : M

## Ce qui dépend des tests

| Test | Si… | Alors dans cette étape… |
|---|---|---|
| T1 | RAM du NAS suffisante | tout le Docker Compose tourne sur le NAS |
| T1 | RAM insuffisante | ajouter de la RAM avant de continuer, ou héberger la base sur le Mac fixe |
| T2 | base Resolve lisible | ajouter le module `resolve_db` (connexion en lecture seule) au socle |
| T3 | scripting externe OK | l'agent Mac embarque un module `resolve_bridge` |

## Livrables

### 1.1 Dépôt et outillage
- Arborescence du dépôt :
  ```
  rushmaster/
  ├── server/        API FastAPI + interface (Jinja/HTMX) + tâches
  ├── agent/         agent du Mac fixe (proxys, IA, disques, pont Resolve)
  ├── resolve/       scripts à installer dans Resolve
  ├── deploy/        docker-compose.yml, config Authelia, sauvegardes
  ├── spikes/        scripts jetables de l'étape 0
  └── CLAUDE.md      décisions, commandes, conventions
  ```
- Outils : `uv` (environnements Python), `ruff` (formatage), `pytest`, migrations de base avec Alembic.
- Script `deploy.sh` : envoi sur le NAS par SSH et `docker compose up -d`.

### 1.2 Docker Compose sur le NAS
| Service | Rôle |
|---|---|
| `db` | PostgreSQL 16 + pgvector — **instance distincte** de celle de Resolve |
| `api` | FastAPI : API REST pour l'agent et les scripts + pages web |
| `auth` | Authelia (ou SSO Synology selon T1) : connexion, passkeys / TOTP |
| `proxy` | Caddy ou le reverse proxy DSM : HTTPS interne, redirection vers `auth` |

### 1.3 Modèle de données (première version)
| Table | Champs principaux |
|---|---|
| `client` | nom |
| `projet` | nom, client, année, nom du projet Resolve |
| `disque` | UUID, nom humain (`ARCHIVE_2024`), statut (en ligne / hors ligne), dernière vue |
| `fichier_source` | disque, chemin relatif, nom, taille, empreinte partielle, codec, cadence, TC de début, **projet d'origine** |
| `plan` | fichier source, TC in/out, **niveau** (1 pépite / 2 utilisé), note, description EN / FR, statut |
| `utilisation` | plan, projet, timeline, TC dans la timeline |
| `media_derive` | plan, type (natif / proxy / vignette), chemin NAS, taille |
| `mot_cle`, `mot_cle_alias`, `plan_mot_cle` | mots-clés semi-contrôlés + synonymes |
| `embedding` | plan, instant échantillonné, vecteur (pgvector) — rempli à l'étape 5 |
| `tache` | type, statut, priorité, disque requis, nombre d'essais, erreur |
| `journal` | qui, quoi, quand (modifications de métadonnées, décision C4) |
| `utilisateur` | les 2 comptes internes (mêmes droits) ; plus tard, comptes clients |

Règle de fusion (N11) : même `fichier_source` + plages qui se chevauchent → **un seul plan** (union des plages, niveau le plus élevé conservé).

### 1.4 Arborescence de stockage sur le NAS (immuable)
```
/volume1/RushMaster/
├── pepites/AAAA/Client/Projet/<nom_original_canon>     ← N17, à confirmer
├── proxys/<id_plan>.mp4
├── vignettes/<id_plan>/
├── timelines/            exports OTIO (si T2 ne suffit pas)
└── sauvegardes/
```

### 1.5 File de tâches
- Table `tache` dans PostgreSQL ; l'agent du Mac **réclame** les tâches par l'API (connexion sortante uniquement).
- Types prévus : `proxy`, `vignettes`, `extraction_native`, `ia_embedding`, `ia_description`, `export_timeline`, `rapatriement`.
- Une tâche qui demande un disque reste « en attente du disque X » tant qu'il n'est pas branché.

### 1.6 Agent du Mac fixe (squelette)
- Service Python lancé par `launchd` au démarrage.
- S'authentifie auprès de l'API avec un **jeton propre à l'agent** (pas un compte humain).
- Boucle : signaler sa présence → réclamer une tâche → l'exécuter → rendre le résultat.
- Ne fait encore aucune tâche réelle : une tâche `ping` de test.

### 1.7 Accès et sécurité
- Accès hors bureau : **VPN uniquement** (Tailscale ou WireGuard). Aucun port du NAS ouvert sur Internet.
- 2 comptes humains + 1 jeton d'agent ; passkeys ou TOTP obligatoires.
- Le compte qui lit la base Resolve (si T2 positif) est **en lecture seule**.

## Critères de fin
- [ ] `https://rushmaster.local` (ou équivalent) accessible en LAN et via VPN, avec une connexion forte.
- [ ] L'agent du Mac exécute une tâche `ping` mise en file depuis l'interface.
- [ ] Sauvegarde automatique de la base en place (cf. `10-exploitation.md`) et **restauration testée une fois**.
- [ ] `CLAUDE.md` rédigé.
