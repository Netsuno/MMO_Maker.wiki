# Référence — Protocole filaire (v11)

← [[Référence]]

**Version wire :** `FrogWireProtocol.Version = 11`  
**Source :** `Frog.Core/Enums/PacketId.cs`

> Détail binaire = code + tests. Ici : rôle + entrées/sorties utiles.

## Index opcodes

| Opcode | Nom humain | État |
| --- | --- | --- |
| 1 | Hello | Disponible |
| 2–3 | Connexion compte | Disponible |
| 6–7 | Création de compte | Disponible (bêta fermée absente) |
| 8 / 33 / 9 | Déplacement / sync position | Disponible |
| 15–16 | Chat | Disponible (canaux Global/Map/Whisper + Party/Guild si appartenance) |
| 21–26 | Personnages | Disponible |
| 31–32 | Interaction tuile | Disponible |
| 34 | Patch drapeaux monde | Rejeté en prod PG |
| 38–76 | Inventaire, combat, boutique, banque, quêtes, craft, **environnement**… | Disponible — voir [[Référence-Actions-joueur]] |
| 74 | EnvironmentStatePush | Disponible — cœur 38 octets + trailer optionnel `weatherKind` (u8 len + UTF-8 ≤32) ; **version reste 11** |
| 78–79 | Modération | Disponible |
| 80–83 | Social | **Livré** (+ HUD #27) — [[Référence-Social-Trade]] |
| 84–86 | Trade | Filaire présent ; doc UI trade hors catch-up #27 — [[Référence-Social-Trade]] |
| 87–89 | EconomyHub Request / Result / Snapshot (#32) | **Scaffolding Query-only** — listes vides ; pas buy/send/deposit ; pas PG |
| 90–92 | InstanceHub Request / Result / Snapshot (#33) | **Scaffolding in-memory** — catalogue Ruines/Crypte ; Enter/Leave ; pas `map_instance` PG |

## Hello (1)

| | |
| --- | --- |
| **Rôle** | Annonce serveur + version protocole |
| **Entrées** | (S→C) message UTF-8 + version u16 |
| **Sorties** | Client aligne sa version |
| **Erreurs** | Version incompatible → pas de session utile |
| **État** | Disponible |

## Connexion compte (2 / 3)

`LoginRequest` / `LoginResult`

| | |
| --- | --- |
| **Rôle** | Authentifier un compte |
| **Entrées** | Identifiants (jamais d’exemple de secret ici) |
| **Sorties** | Succès/échec + session si OK |
| **Erreurs** | Identifiants invalides ; rate-limit (IP:port) |
| **État** | Disponible |

## Création de compte (6 / 7)

`RegisterRequest` / `RegisterResult`

| | |
| --- | --- |
| **Rôle** | Créer un compte |
| **Entrées** | Données d’inscription |
| **Sorties** | Succès/échec |
| **État** | Disponible — invitations fermées = **Non livré** (P10-5) |

## Personnages (21–26)

| | |
| --- | --- |
| **Rôle** | Lister, choisir ou créer un personnage |
| **Entrées** | Session authentifiée ; nom / id |
| **Sorties** | Liste `{ id, name }` ; perso actif |
| **État** | Disponible |

## Déplacement (8 / 33 / 9)

| | |
| --- | --- |
| **Rôle** | Déplacer le perso ; sync pixel validée serveur |
| **Entrées** | Direction ou centre pixel |
| **Sorties** | `PositionUpdate` si valide |
| **Erreurs** | Vitesse / collisions refusées |
| **État** | Disponible |

## Interaction tuile (31 / 32)

| | |
| --- | --- |
| **Rôle** | Déclencher l’événement sur la tuile courante |
| **Entrées** | Guid `activationId` (v10) |
| **Sorties** | Résultat corrélé + effets |
| **État** | Disponible |

## Chat (15 / 16)

| | |
| --- | --- |
| **Rôle** | Envoyer / recevoir du chat |
| **Entrées** | Canal 0 Global / 1 Map / 2 Whisper + texte |
| **Sorties** | Message aux destinataires |
| **Erreurs** | Autre canal **rejeté** ; mute |
| **État** | Disponible — Party/Guild = Non livré |

## Modération (78 / 79)

| | |
| --- | --- |
| **Rôle** | Mute / kick / ban (opérateur) |
| **Entrées** | Cible + action |
| **Sorties** | Effet session |
| **Erreurs** | Pas opérateur |
| **État** | Disponible |

## Patch drapeaux monde (34)

| | |
| --- | --- |
| **Rôle** | Patch drapeaux côté wire |
| **Erreurs** | **Rejeté** en production PostgreSQL |
| **État** | Rejet volontaire |

## Environnement (74) — weatherKind

`EnvironmentStatePush`

| | |
| --- | --- |
| **Rôle** | Publie carte / région / profil météo / éclairage ; kind additif optionnel |
| **Entrées** | Cœur historique 38 octets ; trailer optionnel `u8 length + UTF-8 WeatherKind` (plafond 32) |
| **Sorties** | Client → `WeatherResolver` → overlay teinte / pluie |
| **Compat** | Parseurs 4-champs ignorent le surplus ; **pas de bump** `FrogWireProtocol.Version` (reste **11**) |
| **Debug** | F8 client : Auto → Clair → Pluie → Brouillard |
| **État** | Disponible (#30) |

## EconomyHub (87–89) — scaffolding #32

`EconomyHubRequest` / `Result` / `Snapshot` — **Query-only** (Auction / Mail / GuildBank). Client : `SendEconomyHubAsync`. Serveur : `EconomyHubService.ExecuteAsync` in-memory. UI : onglets Courrier / HdV / Coffre. **Pas** d’économie joueur livrée.

## InstanceHub (90–92) — scaffolding #33

`InstanceHubRequest` / `Result` / `Snapshot` — Query / Enter / Leave (Dungeon / Raid). Client : `SendInstanceHubAsync`. Serveur : `InstanceHubService.Execute` in-memory. Catalogue : Ruines du Marais / Crypte du Roi. **Pas** de donjon persisté.
