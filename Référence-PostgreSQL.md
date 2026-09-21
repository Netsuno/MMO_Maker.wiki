# Référence — PostgreSQL

← [[Référence]]

Repositories PG, A–Z (1 fichier / fonction). Chaque fiche a un **Exemple** C#. Tip : `ea116afa`.

## Index

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| [accountfindbyusernameasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/accountfindbyusernameasync.md) | `accountfindbyusernameasync(username)` | Cherche un compte |
| [accounttrycreateasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/accounttrycreateasync.md) | `accounttrycreateasync(username, password)` | Crée un compte |
| [charactercreateasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/charactercreateasync.md) | `charactercreateasync(accountId, displayName, classId, stats, maxHp, maxMp, startingSpellId, mapId, pixelX, pixelY)` | Crée un personnage |
| [characterlistbyaccountasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/characterlistbyaccountasync.md) | `characterlistbyaccountasync(accountId)` | Liste les persos |
| [charactersaveasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/charactersaveasync.md) | `charactersaveasync(character)` | Sauve un perso |
| [inventorygetasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/inventorygetasync.md) | `inventorygetasync(characterId)` | Snapshot inventaire |
| [inventorytryaddasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/inventorytryaddasync.md) | `inventorytryaddasync(characterId, itemId, quantity, maxStack)` | Ajoute des items |
| [inventorytryremoveasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/inventorytryremoveasync.md) | `inventorytryremoveasync(characterId, slotIndex, quantity)` | Retire des items |
| [maploadbyidasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/maploadbyidasync.md) | `maploadbyidasync(mapId)` | Charge une carte stockée |
| [maploadpublishedbyidasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/maploadpublishedbyidasync.md) | `maploadpublishedbyidasync(mapId)` | Charge révision publiée |
| [mapsaveasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/mapsaveasync.md) | `mapsaveasync(request)` | Sauve / publie carte |
| [questtryturninasync](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/reference/postgresql/questtryturninasync.md) | `questtryturninasync(characterId, questId, requestId)` | Turn-in quête transactionnel |

> Fiches détaillées : dossier `docs/reference/postgresql/` (1 fichier / fonction) sur PR #8.
