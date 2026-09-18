# Bugs — signaler un problème

> **Statut :** modèle provisoire. Le fichier `BUG_REPORT_TEMPLATE` / `BETA_TEST_PLAN` (P10-9) n’est pas encore dans le dépôt. Remplacez cette page dès qu’ils existent.

## Avant d’ouvrir un ticket

1. Notez la **version** affichée dans le client / éditeur (si présente).
2. Notez l’**heure** (fuseau America/Toronto si possible) et le **personnage** concerné.
3. Reproduisez une fois si c’est sûr (pas de spam d’achat / trade).
4. **Expurez** les secrets : pas de DSN, mot de passe, jeton, contenu de `appsettings.Local.json`.

## Informations utiles

```text
Titre court :
Surface : [Client | Éditeur | Serveur | Ops]
Gravité : [Bloquant parcours | Majeur | Mineur | Cosmétique]
Version / build :
OS :
Étapes pour reproduire :
1.
2.
3.
Attendu :
Obtenu :
Fréquence : [Toujours | Parfois | Une fois]
Captures / logs (expurgés) :
```

## Gravité indicative

| Niveau | Exemple |
| --- | --- |
| Bloquant | Impossible de se connecter, perte / duplication d’objets, crash au lancement |
| Majeur | Quête / trade / social inutilisable sur un parcours prévu |
| Mineur | UI trompeuse, texte manquant, contournement existant |
| Cosmétique | Typo, alignement |

## Où déposer

Suivre le canal indiqué par l’opérateur de la bêta (issue GitHub privée, formulaire, ou fil dédié). Ne pas publier de logs complets sur un forum public.

Retour : [[Home]]

## Guide versionné (dépôt)

Brouillon en cours d’intégration sur PR #8 : `docs/progress/phase-10-beta-release/guides/` (PLAYER_QUICKSTART, CREATOR_QUICKSTART, OPERATIONS, BETA_TEST_PLAN, BUG_REPORT_TEMPLATE). Toujours **BROUILLON** — pas une procédure livrée.
