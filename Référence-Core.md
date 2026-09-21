# Référence — Core

← [[Référence]]

Fonctions Core, A–Z. Style `nom(args)`. Chaque fiche a un **Exemple** C#. Tip miroir : `bf1677aa` (#27 · #28 · #30 · #31 · #32 Economy · #33 Instance · #29 MovementFluidity).

## Index

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| [meleedamage](#meleedamage) | `meleedamage(attackerStr, weaponPower, targetVit)` | Dégâts mêlée |
| [monsterexperience](#monsterexperience) | `monsterexperience(level)` | XP monstre |
| [monstermaxhp](#monstermaxhp) | `monstermaxhp(level)` | PV max monstre |
| [socialwirebuildrequest](#socialwirebuildrequest) | `socialwirebuildrequest(kind, action, requestId, extra)` | Corps SocialRequest |
| [socialwiretryparserequest](#socialwiretryparserequest) | `socialwiretryparserequest(payload)` | Parse SocialRequest |
| [spelldamage](#spelldamage) | `spelldamage(attackerInt, spellPower, targetVit)` | Dégâts sort |
| [spellpowerfrommanacost](#spellpowerfrommanacost) | `spellpowerfrommanacost(manaCost)` | Puissance depuis mana |
| [wireprotocolversion](#wireprotocolversion) | `wireprotocolversion()` | Version TCP Hello |


## AudioMixer (#28)

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| apply | `apply(volumePercent, muted, musicEnabled)` | Applique Son |
| play / shouldplay | `play(cue)` / `shouldplay(cue)` | Lecture / audible |
| setvolume / setmuted / setmusicenabled | setters | Volume / mute / musique |

Fiches box : `docs/reference/core/audiomixer-*.md`.

## Weather (#30)

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| WeatherResolver.resolve | `resolve(…, publishedKind?, debug)` | Plan overlay |
| WeatherResolver.cycle | `cycle(current)` | F8 Auto→Clair→Pluie→Brouillard |
| WeatherCatalog.ForKind | `forkind(kind?)` | clear / rain / fog |
| WeatherAudio.ShouldPlayAmbience | `shouldplayambience(plan, mixer)` | Mute gate |

## Maintenance / launcher stub (#31)

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| ClientVersionManifest.Parse / Compare | fichiers VERSION | **Launcher stub** (pas HTTP / pas installateur) |
| MaintenanceMessages.ToPlayerFacing | `toplayerfacing(raw?)` | Libellé joueur |

## ClientSocialRoster (HUD #27)

État client opcodes 80–83. Fiches 1 fichier / méthode dans le dépôt (`docs/reference/core/clientsocialroster-*.md`, brouillon box — commit produit à venir).

| Fonction | Signature | Une ligne |
| --- | --- | --- |
| applysnapshot | `applysnapshot(snapshot)` | Applique snapshot 82 |
| applyevent | `applyevent(ev)` | Applique event 83 |
| applyresult | `applyresult(result)` | Applique result 81 |
| buildrows | `buildrows(kind)` | Lignes UI |
| invite / accept / decline / leave / kick / transferleader / disband | builders requête | Actions HUD |
| friendremove / tryguildcreate / tryguildsetmotd | builders ami/guilde | Actions HUD |
| tryparsetargetguid / accepttarget | helpers champ Guid | Saisie HUD |

Aussi : `socialwirebuildrequest` / `socialwiretryparserequest` (ci-dessous). Wire version = **11** (weather trailer 74 additif ; pas de bump).

## EconomyHub / InstanceHub (#32 / #33 scaffolding)

| Groupe | Une ligne |
| --- | --- |
| EconomyHubWire / ClientEconomyHub | Codec 87–89 + état client Query-only |
| InstanceHubWire / ClientInstanceHub | Codec 90–92 + état client |
| DungeonCatalog | Ruines du Marais / Crypte du Roi |
| ProceduralDungeonGenerator | Stub seedé 2–4 salles (**pas** un moteur procgen) |

Fiches box : `docs/reference/core/economyhubwire.md`, `clienteconomyhub.md`, `instancehubwire.md`, `clientinstancehub.md`, `dungeoncatalog.md`, `proceduraldungeongenerator.md`.

## MovementFluidity (#29) — Référence only

| Groupe | Une ligne |
| --- | --- |
| MovementFluidity | Cap visual dt 48 ms, reject stale local ack — **MEASURE-BASELINE before-only** (pas de métriques after inventées) |
| MapViewportCamera.DampFocus | Camera expo 16/s |

**Pas** de page guide joueur / wiki Joueur « fluidité ». Fiches box : `movementfluidity.md`, `mapviewportcamera-dampfocus.md`.



---

### meleedamage

Calcule les dégâts d’une attaque mêlée.

**Signature :** `meleedamage(attackerStr, weaponPower, targetVit)`

**Entrées :**
- `attackerStr` (`int`) — force de l’attaquant
- `weaponPower` (`int`) — puissance de l’arme
- `targetVit` (`int`) — vitalité de la cible

**Sorties :**
- (`int`) — points de dégâts

*Source : `CombatFormulas.MeleeDamage`.*

---

### monsterexperience

XP accordée pour un monstre tué.

**Signature :** `monsterexperience(level)`

**Entrées :**
- `level` (`int`) — niveau du monstre

**Sorties :**
- (`long`) — expérience

*Source : `CombatFormulas.MonsterExperienceReward`.*

---

### monstermaxhp

PV maximum d’un monstre selon le niveau.

**Signature :** `monstermaxhp(level)`

**Entrées :**
- `level` (`int`) — niveau

**Sorties :**
- (`int`) — PV max

*Source : `CombatFormulas.MonsterMaxHp`.*

---

### socialwirebuildrequest

Construit le corps binaire d’une demande sociale (opcode 80).

**Signature :** `socialwirebuildrequest(kind, action, requestId, extra)`

**Entrées :**
- `kind` (`SocialKind`) — Party / Guild / Friend / Block
- `action` (`byte`) — action dans la famille
- `requestId` (`Guid`) — corrélation requête
- `extra` (`ReadOnlySpan<byte>`) — payload typé

**Sorties :**
- (`byte[]`) — octets du corps de paquet

*Source : `SocialWire.BuildRequest`.*

---

### socialwiretryparserequest

Parse le corps d’une SocialRequest.

**Signature :** `socialwiretryparserequest(payload)`

**Entrées :**
- `payload` (`ReadOnlySpan<byte>`) — corps reçu

**Sorties :**
- `ok` (`bool`) — parse réussi
- `kind` (`SocialKind`) — famille
- `action` (`byte`) — action
- `requestId` (`Guid`) — id
- `extra` (`ReadOnlySpan<byte>`) — reste

**Refus :**
- payload trop court / kind inconnu

*Source : `SocialWire.TryParseRequest`.*

---

### spelldamage

Calcule les dégâts d’un sort.

**Signature :** `spelldamage(attackerInt, spellPower, targetVit)`

**Entrées :**
- `attackerInt` (`int`) — intelligence
- `spellPower` (`int`) — puissance du sort
- `targetVit` (`int`) — vitalité cible

**Sorties :**
- (`int`) — dégâts

*Source : `CombatFormulas.SpellDamage`.*

---

### spellpowerfrommanacost

Dérive une puissance de sort depuis le coût mana.

**Signature :** `spellpowerfrommanacost(manaCost)`

**Entrées :**
- `manaCost` (`int`) — coût mana

**Sorties :**
- (`int`) — puissance

*Source : `CombatFormulas.SpellPowerFromManaCost`.*

---

### wireprotocolversion

Version incompatible du contrat TCP (champ Hello).

**Signature :** `wireprotocolversion()`

**Entrées :** —
*(constante)*

**Sorties :**
- (`ushort`) — `11` sur le tip actuel

*Source : `FrogWireProtocol.Version`. Wire v11 ; social 80–83 livrés ; HUD #27.*
