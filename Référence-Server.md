# Référence — Server

← [[Référence]]

Fonctions Server, A–Z (1 fichier / fonction). Tip miroir : `d6e59759` (#31 MaintenanceService).

## Index

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| [isblocked](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/isblocked.md) | `isblocked(mapId, x, y)` | Tuile bloquante ? |
| [loadpublishedworld](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/loadpublishedworld.md) | `loadpublishedworld(maps, catalog)` | Charge le monde publié |
| [moderationexecuteasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/moderationexecuteasync.md) | `moderationexecuteasync(actorAccountId, action, targetUsername, reason)` | Mute/kick/ban |
| [registeraccountasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/registeraccountasync.md) | `registeraccountasync(username, password)` | Crée un compte |
| [registerreconnectfailure](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/registerreconnectfailure.md) | `registerreconnectfailure(rateLimitKey)` | Échec reconnect (rate) |
| [registerreconnectsuccess](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/registerreconnectsuccess.md) | `registerreconnectsuccess(rateLimitKey)` | Succès reconnect (rate) |
| [tryallowreconnect](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/tryallowreconnect.md) | `tryallowreconnect(rateLimitKey)` | Autorise une tentative reconnect |
| [tryapplymove](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/tryapplymove.md) | `tryapplymove(session, deltaX, deltaY)` | Applique un pas grille |
| [tryapplyreportedpixelposition](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/tryapplyreportedpixelposition.md) | `tryapplyreportedpixelposition(session, x, y)` | Valide sync pixel |
| [tryauthenticateasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/tryauthenticateasync.md) | `tryauthenticateasync(username, password, rateLimitKey)` | Auth compte |
| [trygetwarpdestination](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/server/trygetwarpdestination.md) | `trygetwarpdestination(mapId, tileX, tileY)` | Destination warp |
| [tryteleporttotile](https://github.com/Netsuno/MMO_Maker/blob/main/docs/reference/server/tryteleporttotile.md) | `tryteleporttotile(session, targetMapId, tileX, tileY)` | Téléporte sur tuile |
| shouldrejectloginasync | `shouldrejectloginasync(accountId?)` | Refus login si maintenance |
| setenabledoverride | `setenabledoverride(enabled?)` | Override in-process |



> Fiches détaillées : dossier `docs/reference/server/` (1 fichier / fonction) sur PR #8.
