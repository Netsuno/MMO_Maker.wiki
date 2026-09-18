# Ops — exploitation

> **Statut :** miroir d’orientation. Les runbooks **Phase 9** sur `main` sont la référence opérationnelle actuelle. Les guides `OPERATIONS` / `BACKUP_RESTORE` **Phase 10** (P10-7 / P10-9) les étendront — ils ne sont pas encore complets.

## Documents source (dépôt)

| Document | Lien |
| --- | --- |
| OPERATIONS_RUNBOOK (Phase 9) | [fichier](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/OPERATIONS_RUNBOOK.md) |
| BACKUP_RESTORE_RUNBOOK (Phase 9) | [fichier](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/BACKUP_RESTORE_RUNBOOK.md) |
| PACKAGING_GUIDE (Phase 9) | [fichier](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/PACKAGING_GUIDE.md) |
| SECURITY_MODEL (Phase 9) | [fichier](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/SECURITY_MODEL.md) |

## Rappels non négociables

- PostgreSQL 16 = source de vérité. MariaDB n’est **pas** requis (`MariaDb:enabled=false`).
- Ne jamais committer `appsettings.Local.json` ni coller un DSN / secret de production dans ce wiki.
- Les placeholders du type `NOT_A_PRODUCTION_SECRET` dans les fichiers commités ne sont **pas** des mots de passe réels.
- Bind public : seulement avec `allowNonLoopbackBind=true` et une config réelle (voir runbook).
- TLS sur le parcours externe est un objectif **Phase 10** (P10-5) — ne pas revendiquer un transport chiffré « livré » tant que les docs / preuves P10 ne le disent pas.

## Phase 10 (à venir)

P10-7 : ops / restore (sanctions, procédures bêta). P10-8 : charge 25×60. P10-9 : guides de sortie + plan de test.

Retour : [[Home]]

## Guide versionné (dépôt)

Brouillon en cours d’intégration sur PR #8 : `docs/progress/phase-10-beta-release/guides/` (PLAYER_QUICKSTART, CREATOR_QUICKSTART, OPERATIONS, BETA_TEST_PLAN, BUG_REPORT_TEMPLATE). Toujours **BROUILLON** — pas une procédure livrée.
