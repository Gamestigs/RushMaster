# Étape 7 — Recherche par capture d'écran client

> **Objectif** : le client envoie des captures par e-mail ; on les glisse dans la plateforme et on obtient pour chacune le plan, le projet et le rush source (besoin A).
> **Prérequis** : étapes 5 (embeddings) et 6 (existant indexé).
> **Taille** : S — l'essentiel de la mécanique existe déjà.

## Fonctionnement
1. Glisser-déposer de **plusieurs captures d'un coup** (grosse commande de fin d'année, Q9.3).
2. Pour chaque capture : embedding de l'image → recherche des plans les plus proches parmi :
   - les **proxys de niveau 2** (image sans sous-titres, mais en Rec709 générique) ;
   - **optionnellement**, les **exports finaux** des films (C6) : le client capture le film livré, sous-titres et étalonnage compris, donc la correspondance y est souvent meilleure. Il faut alors indexer les films livrés (détection de plans + embeddings) et relier chaque timecode au plan grâce aux timelines.
3. Résultat : pour chaque capture, les 5 meilleurs plans avec leur score ; validation d'un clic.
4. Les plans validés sont rassemblés dans une **liste de demande** (première forme des collections) : export en liste, import en lot dans Resolve, rapatriement en lot.

## Tâches de développement
| # | Tâche |
|---|---|
| 7.1 | Écran d'upload multiple + traitement en lot |
| 7.2 | Recherche image → plans (réutilise l'index de l'étape 5) |
| 7.3 | Écran de correspondance (capture à gauche, candidats à droite) |
| 7.4 | Liste de demande : export, import en lot, rapatriement en lot |
| 7.5 | *(si les proxys ne suffisent pas)* indexation des exports finaux + correspondance timecode → plan |

## Critères de fin
- [ ] Sur 20 captures réelles d'anciennes demandes, le bon plan figure dans les 5 premiers résultats dans au moins 80 % des cas.
- [ ] Une demande de 30 captures est traitée en **moins d'une heure**, rapatriement compris (hors temps de copie).
