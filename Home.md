# MMO Maker — Wiki bêta

Bienvenue. Ce wiki est un **miroir lisible** des guides versionnés dans le dépôt [Netsuno/MMO_Maker](https://github.com/Netsuno/MMO_Maker). La **source de vérité** reste les fichiers sous `docs/` (et les guides Phase 10 quand ils existent). En cas d’écart, le dépôt gagne.

## État actuel

| Phase | Statut |
| --- | --- |
| Phases 7–9 | Acceptées et fusionnées dans `main` |
| **Phase 10** | En cours sur la branche `cursor/phase10-beta-release` (PR draft [#8](https://github.com/Netsuno/MMO_Maker/pull/8)). **Pas prête** pour diffusion large. |

Aucun « READY » / gate Phase 10 n’est revendiqué ici tant qu’Orchestrator / Marc ne l’ont pas validé.

## Sections

- [[Joueur]] — installer le client, se connecter, jouer (guide rapide à venir)
- [[Auteur]] — éditeur, création et publication de contenu (guide rapide à venir)
- [[Ops]] — serveur, PostgreSQL, sauvegarde / restauration (référence Phase 9 + extensions Phase 10)
- [[Bugs]] — comment signaler un problème pendant la bêta


## Guide versionné (dépôt)

Brouillon en cours d’intégration sur PR #8 : `docs/progress/phase-10-beta-release/guides/` (PLAYER_QUICKSTART, CREATOR_QUICKSTART, OPERATIONS, BETA_TEST_PLAN, BUG_REPORT_TEMPLATE). Toujours **BROUILLON** — pas une procédure livrée.

## Liens dépôt utiles

- [STATUS.md](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/STATUS.md) — journal actif
- [Périmètre bêta Phase 10](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/BETA_SCOPE.md)
- [Runbook ops Phase 9](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/OPERATIONS_RUNBOOK.md)
- [Guide packaging Phase 9](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/PACKAGING_GUIDE.md)

## Profils

| Profil | Reçoit | Ne reçoit jamais |
| --- | --- | --- |
| Joueur testeur | Client Windows | Secret base de données, accès SQL |
| Auteur de confiance | Éditeur + procédure d’accès protégée au monde | Secrets joueurs / DB en clair dans le wiki |

Mises à jour : ce wiki est synchronisé au fil de l’eau quand des guides utiles atterrissent dans le dépôt.
