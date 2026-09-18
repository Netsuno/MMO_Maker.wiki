# Référence — Actions joueur

← [[Référence]]

## Banque — déposer / retirer (55–58)

| | |
| --- | --- |
| **Rôle** | Déposer ou retirer vers la banque du personnage |
| **Entrées** | Slot / quantité |
| **Sorties** | Résultat + snapshot banque (59) |
| **Erreurs** | Fonds / slot invalide |
| **État** | Disponible |

## Boutique PNJ — acheter / vendre (51–54)

| | |
| --- | --- |
| **Rôle** | Achat / vente chez un PNJ |
| **Entrées** | Boutique / item / quantité |
| **Sorties** | Inventaire / or mis à jour |
| **État** | Disponible — **≠** échange joueur |

## Quêtes — rendre (70 / 71)

| | |
| --- | --- |
| **Rôle** | Rendre une quête (idempotent) |
| **Entrées** | Quête + `requestId` |
| **Sorties** | Résultat + journal (69) |
| **État** | Disponible |

## Craft — fabriquer (72 / 73)

| | |
| --- | --- |
| **Rôle** | Craft une recette (idempotent) |
| **Entrées** | Recette + `requestId` |
| **Sorties** | Résultat + inventaire |
| **État** | Disponible |

## Dialogue — choisir (67 / 68)

| | |
| --- | --- |
| **Rôle** | Choisir une option de dialogue |
| **Entrées** | Token session + index |
| **Sorties** | Nouvel état dialogue |
| **Erreurs** | Token invalide |
| **État** | Disponible |

## À remplir

- Groupes / guildes / amis / blocage — P10-1  
- Échange P2P — P10-2  
