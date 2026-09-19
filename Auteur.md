# Auteur

À la fin du quickstart, tu as une carte enregistrée, publiée, et un joueur du même build peut la voir.

Guide versionné : [CREATOR_QUICKSTART.md](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/CREATOR_QUICKSTART.md) (tip `853776e0`).

Éditeur = **Windows 11 x64**. Menu Playtest WinForms manuel : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** (`--smoke-launch` Windows CI distinct).

Accès monde **protégé** — jamais le secret PostgreSQL aux joueurs.

> Recette éditeur distant 2 PCs : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** (non rejouée dans cette PR). Deadlock d’ouverture carte (`LoadPlacementsForMap`) **corrigé**.

## Prérequis

- Archive `editor-win-x64.zip` (protocole **v11**)
- Layouts frères recommandés : `../client-win-x64`, `../server-win-x64`
- Accès workspace / publication fourni par l’opérateur

## Parcours (résumé)

1. Dézipper hors git → `Frog.Editor.exe`.
2. **Fichier** → **Nouvelle carte** → peindre sol / collisions / warps / NPC via formulaires (pas de JSON/SQL obligatoire).
3. **Enregistrer**, fermer, rouvrir.
4. Publier vers PostgreSQL (`SaveAsync` / `Intent=Publish`). Masquer toute chaîne de connexion.
5. Playtest : Hello zip + READY headless **prouvés CI** ; menu Playtest WinForms manuel = **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.**

Le monde démo (3 cartes) est une **fixture**, pas ton contenu final.

## Tu es prêt si…

- [ ] Carte nommée s’ouvre après fermeture
- [ ] Tuiles peintes
- [ ] Publish sans éditer SQL / JSON à la main
- [ ] Un client du même build voit le contenu publié (loopback CI **ou** recette 2 PCs acceptée propriétaire)

## Et après ?

- [[Ops]] (publication / monde — opérateur)
- [BETA_TEST_PLAN](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/guides/BETA_TEST_PLAN.md)
- [[Home]]
