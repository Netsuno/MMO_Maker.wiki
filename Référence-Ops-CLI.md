# Référence — Ops / CLI

← [[Référence]]

## Publier les layouts (`publish-frog`)

| | |
| --- | --- |
| **Rôle** | Produire server / client / editor publish |
| **Entrées** | `--target` ; SDK 8.0.424 |
| **Sorties** | Arbres `artifacts/publish/…` |
| **Guide** | [PACKAGING_GUIDE](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-09-distribution-admin-hardening/PACKAGING_GUIDE.md) |
| **État** | Scripts oui · client/éditeur autonomes non prouvés |

## Lancer le serveur packagé

`scripts/run-packaged-server.sh`

| | |
| --- | --- |
| **Rôle** | Démarrer l’hôte depuis un dossier publish |
| **Entrées** | Répertoire publish + overlay local |
| **État** | Serveur Linux prouvé |

## Overlay de configuration

| | |
| --- | --- |
| **Rôle** | Activer PostgreSQL / bind sans commit de secrets |
| **Entrées** | Fichier local gitignoré **ou** variable d’env (noms seulement ici) |
| **Guide** | [OPERATIONS_RUNBOOK](https://github.com/Netsuno/MMO_Maker/blob/cursor/phase10-beta-release/docs/progress/phase-09-distribution-admin-hardening/OPERATIONS_RUNBOOK.md) |
| **État** | Disponible Phase 9 |

## Sauvegarde / restauration

| | |
| --- | --- |
| **Rôle** | Dump / restore PG + vérif login |
| **État** | Partiel — sanctions/social/trade = P10-7 |
