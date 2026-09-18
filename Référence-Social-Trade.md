# Référence — Social & échanges (v11 prévu)

← [[Référence]]

Source gel : [`../progress/phase-10-beta-release/SOCIAL_PROTOCOL_FREEZE.md`](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-10-beta-release/SOCIAL_PROTOCOL_FREEZE.md).

> **Non livré.** Premier commit produit 80–86 ⇒ `FrogWireProtocol.Version = 11`.

## Demande sociale (80)

`SocialRequest` — prévu P10-1

| | |
| --- | --- |
| **Rôle** | Enveloppe C→S (groupe / guilde / amis / blocage) |
| **Entrées** | `kind` + `action` + `request_id` + payload |
| **Sorties** | Voir résultat / snapshot / événement |
| **État** | Non livré |

## Résultat social (81)

`SocialResult` — prévu P10-1

| | |
| --- | --- |
| **Rôle** | Réponse à une demande sociale |
| **Sorties** | succès + message borné + ids |
| **État** | Non livré |

## Liste sociale (82) / Événement social (83)

| | |
| --- | --- |
| **Rôle** | Snapshot liste **ou** poussée (invite, départ, présence…) |
| **État** | Non livré |

## Échange joueur (84–86)

`TradeRequest` / `TradeResult` / `TradeSnapshot` — prévu P10-2

| | |
| --- | --- |
| **Rôle** | Échange P2P objets + or |
| **Entrées** | `action` + `trade_id` + `request_id` |
| **Sorties** | Offre + confirmations |
| **État** | Non livré (boutique/banque ≠ trade) |
