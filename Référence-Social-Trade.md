# Référence — Social & échanges (v11)

← [[Référence]]

Source gel : [`SOCIAL_PROTOCOL_FREEZE.md`](https://github.com/Netsuno/MMO_Maker/blob/main/docs/progress/phase-10-beta-release/SOCIAL_PROTOCOL_FREEZE.md).

> **Catch-up tip `d6e59759`.** Opcodes **80–83** livrés + **HUD Amis / Groupe / Guilde** (#27, merge `399ece9`). `FrogWireProtocol.Version = 11`.

## Demande sociale (80)

`SocialRequest` — **livré** (P10-1 + HUD #27)

| | |
| --- | --- |
| **Rôle** | Enveloppe C→S (groupe / guilde / amis / blocage) |
| **Entrées** | `kind` + `action` + `request_id` + payload |
| **Sorties** | Voir résultat / snapshot / événement |
| **Client** | `SendSocialAsync(kind, action, requestId, extra)` |
| **UI** | Dock **Amis / Groupe / Guilde** + overlay `SocialHubPanel` |
| **État** | Livré |

## Résultat social (81)

`SocialResult` — **livré**

| | |
| --- | --- |
| **Rôle** | Réponse à une demande sociale |
| **Sorties** | succès + message borné + ids |
| **État** | Livré |

## Liste sociale (82) / Événement social (83)

| | |
| --- | --- |
| **Rôle** | Snapshot liste **ou** poussée (invite, départ, présence…) |
| **Client** | `ClientSocialRoster.ApplySnapshot` / `ApplyEvent` |
| **État** | Livré |

## Échange joueur (84–86)

`TradeRequest` / `TradeResult` / `TradeSnapshot` — protocole + `TradeForm` / slash `/trade` présents sur tip ; **pas** de guide HUD trade dans ce lot catch-up (#27). Ne pas inventer d’UI trade au-delà du slash + fenêtre existante.

| | |
| --- | --- |
| **Rôle** | Échange P2P objets + or |
| **Entrées** | `action` + `trade_id` + `request_id` |
| **Sorties** | Offre + confirmations |
| **État** | Filaire présent ; doc UI trade **hors périmètre** de ce catch-up |

Boutique / banque ≠ trade.
