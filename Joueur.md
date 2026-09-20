# Joueur

À la fin du quickstart, tu es connecté, tu as un personnage, et tu peux te déplacer, chatter, grouper, régler le **Son**, et voir la **météo** (F8).

Guide versionné (brouillon box → commit produit à venir) : tip `bf1677aa` — #27 Social · #28 Audio · #30 Weather · #31 Maintenance · **#32/#33 échafaudage** (pas gameplay économie/donjon).

Client = **Windows 11 x64**. Playtest GUI manuel : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.**

**Bêta fermée :** compte **provisionné** (pas d’inscription ouverte). Jamais un mot de passe base de données.

> Smoke `--smoke-launch` Windows CI = démarrage du shell, **pas** une partie. Recette 2 PCs : **Accepted / skipped by owner agreement — Netsun (2026-09-19); not re-run in this PR.**

## Prérequis

- Archive `client-win-x64.zip` (protocole **v11**, même génération que le serveur)
- Identifiants envoyés par l’opérateur
- Adresse / port (et consigne TLS si fournie)

## Parcours (résumé)

1. Dézipper **hors** dépôt git → `Frog.Client.exe` (SmartScreen possible : binaire non signé).
2. Adresse + port → **Connecter** → **Login** (compte provisionné). Si message **maintenance** : serveur en maintenance (ops), pas un bug d’auth.
3. **Liste / Créer perso** → **Entrer dans le jeu**.
4. Déplacement AZERTY ZQSD+E ou QWERTY WASD+E (rebind dans **Options**). **F1** = Aide.
5. **Options → Son (#28)** — slider volume ; **Muet (SFX + musique)** ; **Musique (boucle placeholder)** opt-in (défaut off). Persiste dans les settings client.
6. **Météo F8 (#30)** — cycle debug Auto → Clair → Pluie → Brouillard (teinte overlay ; protocole **11**, opcode 74).
7. Chat : Global / Map / Whisper / Party / Guild.
8. **Social HUD (#27)** — dock chat **Amis** / **Groupe** / **Guilde** → overlay Social. Slash `/friend` `/party` `/guild` `/block` secondaires. `/trade` = fenêtre d’échange.

Un redémarrage serveur **dissout les groupes**. Guildes / amis / blocages survivent.


## Échafaudage Social — Courrier / HdV / Coffre / Instance

Sur tip `bf1677aa`, le même overlay **Social** montre aussi :

- **Courrier / HdV / Coffre** (#32) — **Query-only**, listes **vides** (coffre : 8 slots vides si guilde). **Pas** d’achat, d’envoi de courrier, ni de dépôt/retrait.
- **Instance** (#33) — catalogue **Ruines du Marais** / **Crypte du Roi** ; Entrer / Quitter **in-memory**. **Pas** de carte `map_instance` persistée.

Ce n’est **pas** du gameplay économie ou donjon livré. Ne pas cocher comme features joueur complètes.

## Tu es prêt si…

- [ ] Personnage visible sur la carte
- [ ] Déplacement OK
- [ ] Chat ouvrable
- [ ] Aide (F1) et Options → Son s’ouvrent
- [ ] F8 change la teinte météo
- [ ] Tu ouvres **Amis** ou **Groupe** ou **Guilde** depuis le dock chat

## Et après ?

- [[Bugs]] — modèle sans secret
- [KNOWN_ISSUES](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-10-beta-release/KNOWN_ISSUES.md)
- [[Home]]
