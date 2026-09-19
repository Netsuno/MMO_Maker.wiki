# Ops

Pour qui **lance** le stack bêta — pas le joueur casual.

Guide versionné : [OPERATIONS.md](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/OPERATIONS.md) (tip `853776e0`).

## Références

| Doc | Lien |
| --- | --- |
| Runbook Phase 9 | [OPERATIONS_RUNBOOK](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/OPERATIONS_RUNBOOK.md) |
| Backup / restore | [BACKUP_RESTORE](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-09-distribution-admin-hardening/BACKUP_RESTORE_RUNBOOK.md) |
| Rôles PG | [POSTGRES_ROLES](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/POSTGRES_ROLES.md) |
| Bêta comptes | [CLOSED_BETA](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/CLOSED_BETA.md) |
| Restore preuve | [RESTORE_REPORT](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/RESTORE_REPORT.md) |
| Charge | [LOAD_REPORT](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/LOAD_REPORT.md) |

## Rappels

- PostgreSQL 16 = source de vérité. Hébergé : rôle **`frog_runtime`** NOSUPERUSER DML-only (compose `frog` = démo locale seulement).
- Overlay `appsettings.Local.json` gitignoré — **jamais** coller secrets dans le wiki ou un ticket.
- Bêta : `Registration:Mode=ProvisionedOnly`. Comptes via `tools/Frog.OpsCli` (create ≠ grant GM).
- TLS externe : `Server:Tls:Mode=Required` + cert — pas de repli clair silencieux.

## Charge — ne pas confondre les profils

| Profil | Hold | Où |
| --- | --- | --- |
| `ci` | 5 s | CI hosted packaged+PG |
| `cloud` | 45 s | Script documenté |
| `dedicated` | 3600 s | **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** — **pas** un job CI ; **pas** de métriques inventées ici |

## Limites honnêtes (après 2026-09-19)

- Menu Playtest WinForms manuel : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** CI Windows = `--smoke-launch` seulement.
- Chiffrement dumps / rétention 7 / drain maintenance : incomplets, **non bloqueurs gate**.
- Recette 2 PCs : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** **Deux machines physiques sont obligatoires** pour les étapes **2, 5 (WAN), 9 (éditeur distant) et 12** ; closes par cette acceptation, pas par replay agent.

## Et après ?

- [[Home]]
- [KNOWN_ISSUES](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/KNOWN_ISSUES.md)
- [CANDIDATE_CHECKLIST](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/CANDIDATE_CHECKLIST.md)
