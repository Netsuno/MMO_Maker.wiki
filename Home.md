# MMO Maker — Documentation

Miroir léger des guides versionnés sur PR [#8](https://github.com/Netsuno/MMO_Maker/pull/8) (`cursor/phase10-beta-release`). Source de vérité = `docs/` dans le dépôt.

> **Bêta — P10-9 docs candidate** (tip `f58ec7b`, 2026-09-19). Aucune sortie « prête » n’est annoncée ici. Phrase de gate **non écrite** (Orchestrator uniquement, après CI du tip exact).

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
| P10-8 25×60 machine dédiée | **accepted by owner Marc Giroux on 2026-09-19** — non rejouée dans la PR ; **pas** de métriques inventées ; harness CI = **5 s** / in-memory **45 s** seulement |
| P10-4 recette 2 PCs (WAN / éditeur distant / stabilité) | **accepted by owner Marc Giroux on 2026-09-19** — non rejouée dans la PR |
| Harness charge CI | hosted packaged+PG **5 s** (`mandateDurationMet=false`) |
| Playtest GUI WinForms | *not proven on Linux agents* (hors gate ; mandat = Windows 11 x64) |
| Phrase de gate | **non écrite** |

BETA_TEST_PLAN rétablit explicitement que les **étapes 2, 5 (WAN), 9 (éditeur distant) et 12 exigent 2 machines physiques**. Elles restent **closes par acceptation propriétaire de Marc Giroux le 2026-09-19**, pas par replay agent.

## Guides versionnés (PR #8)

- [PLAYER_QUICKSTART](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/PLAYER_QUICKSTART.md)
- [CREATOR_QUICKSTART](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/CREATOR_QUICKSTART.md)
- [OPERATIONS](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/OPERATIONS.md)
- [BETA_TEST_PLAN](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/BETA_TEST_PLAN.md)
- [BUG_REPORT_TEMPLATE](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/BUG_REPORT_TEMPLATE.md)

## Pied

- Journal : [docs/STATUS.md](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/STATUS.md)
- Lots P10 : [STATUS](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/STATUS.md) · [KNOWN_ISSUES](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/KNOWN_ISSUES.md) · [LOAD_REPORT](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/LOAD_REPORT.md)
- Tip wiki aligné sur tip docs : `f58ec7b830c2e066e16e1e31dacc3f2773367f3b`
