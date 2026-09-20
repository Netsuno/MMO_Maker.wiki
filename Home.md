# MMO Maker — Documentation

Miroir léger des guides versionnés sur PR [#8](https://github.com/Netsuno/MMO_Maker/pull/8) (`cursor/phase10-beta-release`). Source de vérité = `docs/` dans le dépôt.

> **Bêta — P10-9 docs candidate** (tip docs historique `853776e0` ; catch-up courant `d6e59759`, 2026-09-19). Aucune sortie « prête » n’est annoncée ici. Phrase de gate **non écrite** (Orchestrator uniquement, après CI du tip exact).

> **Catch-up docs batch 3 (tip `d6e59759`)** — #32 Auction/mail/guild bank (**scaffolding Query-only**) · #33 Dungeons/instances (**scaffolding in-memory**) · #29 Movement fluidity (**Référence-Core only**, MEASURE-BASELINE before-only). Batch 2 reste : #27 Social · #28 Audio · #30 Weather · #31 Maintenance. Aucune phrase READY / gate ici.

| Je veux jouer | Je veux créer |
| --- | --- |
| [[Joueur]] — client Windows 11 x64, compte provisionné | [[Auteur]] — éditeur Windows 11 x64, publish PG |

## Par où commencer

1. [[Joueur]] *ou* [[Auteur]]
2. [[Bugs]] — signaler sans secret
3. [[Ops]] — démarrer / sauvegarder / charge (opérateur)
4. [[Référence]] — API A–Z (Client / Server / Editor / Core / PostgreSQL)

## Statut Phase 10 (honnête)

| Signal | État (tip docs) |
| --- | --- |
| P10-8 25×60 machine dédiée | **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** — **pas** de métriques inventées ; harness CI = **5 s** / in-memory **45 s** seulement |
| P10-4 recette 2 PCs (WAN / éditeur distant / stabilité) | **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** |
| Menu Playtest WinForms manuel (PC Windows local) | **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** — CI Windows = `--smoke-launch` seulement |
| Harness charge CI | hosted packaged+PG **5 s** (`mandateDurationMet=false`) |
| Phrase de gate | **non écrite** |

BETA_TEST_PLAN : **Deux machines physiques sont obligatoires pour les étapes 2, 5 (WAN), 9 (éditeur livré → joueur distant), 12.** Un agent Linux unique ne peut pas les cocher. **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.**

## Guides versionnés (PR #8)

- [PLAYER_QUICKSTART](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/PLAYER_QUICKSTART.md)
- [CREATOR_QUICKSTART](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/CREATOR_QUICKSTART.md)
- [OPERATIONS](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/OPERATIONS.md)
- [BETA_TEST_PLAN](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/BETA_TEST_PLAN.md)
- [BUG_REPORT_TEMPLATE](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/BUG_REPORT_TEMPLATE.md)

## Pied

- Journal : [docs/STATUS.md](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/STATUS.md)
- Lots P10 : [STATUS](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/STATUS.md) · [KNOWN_ISSUES](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/KNOWN_ISSUES.md) · [LOAD_REPORT](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/LOAD_REPORT.md)
- Tip wiki aligné sur tip docs : `d6e59759dada9ef24849b9b985838b459c7f55b1`
