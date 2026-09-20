# Joueur

À la fin du quickstart, tu es connecté, tu as un personnage, et tu peux te déplacer, chatter, grouper et échanger.

Guide versionné : [PLAYER_QUICKSTART.md](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-10-beta-release/guides/PLAYER_QUICKSTART.md) (catch-up tip `d6e59759` — Social HUD #27).

Client = **Windows 11 x64**. Playtest GUI manuel : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.**

**Bêta fermée :** compte **provisionné** (pas d’inscription ouverte). Jamais un mot de passe base de données.

> Smoke `--smoke-launch` Windows CI = démarrage du shell, **pas** une partie. Recette 2 PCs : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.** (non rejouée dans cette PR).

## Prérequis

- Archive `client-win-x64.zip` (protocole **v11**, même génération que le serveur)
- Identifiants envoyés par l’opérateur
- Adresse / port (et consigne TLS si fournie)

## Parcours (résumé)

1. Dézipper **hors** dépôt git → `Frog.Client.exe` (SmartScreen possible : binaire non signé).
2. Adresse + port → **Connecter** → **Login** (compte provisionné).
3. **Liste / Créer perso** → **Entrer dans le jeu**.
4. Déplacement AZERTY ZQSD+E ou QWERTY WASD+E (rebind dans **Options**). **F1** = Aide.
5. Chat : Global / Map / Whisper / Party / Guild.
6. **Social HUD (#27)** — dans le dock chat, boutons contraste **Amis** / **Groupe** / **Guilde** ouvrent l’overlay onglet **Social**. Champ bas : Guid personnage / nom guilde / MOTD. Boutons : Ajouter, Inviter, Accepter, Refuser, Retirer, Quitter, Expulser, Chef, Dissoudre, Créer, MOTD (selon onglet). Slash `/friend` `/party` `/guild` `/block` restent secondaires. `/trade` = fenêtre d’échange (hors focus HUD social).

Un redémarrage serveur **dissout les groupes**. Guildes / amis / blocages survivent.

## Tu es prêt si…

- [ ] Personnage visible sur la carte
- [ ] Déplacement OK
- [ ] Chat ouvrable
- [ ] Aide (F1) et Options s’ouvrent
- [ ] Tu ouvres **Amis** ou **Groupe** ou **Guilde** depuis le dock chat

## Et après ?

- [[Bugs]] — modèle sans secret
- [KNOWN_ISSUES](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/KNOWN_ISSUES.md)
- [[Home]]
