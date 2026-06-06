Much of the game logic can be changed via the files in [data/](../blob/master/data/), but some things are hard-coded and can be tricky to find. This page lists things that may trip you up when hacking.


## Contents

- [Tilesets that have per-mapgroup roofs](#tilesets-that-have-per-mapgroup-roofs)
- [Maps that don't display a location sign](#maps-that-dont-display-a-location-sign)
- [Outdoor maps within indoor maps don't confuse Dig or Escape Rope](#outdoor-maps-within-indoor-maps-dont-confuse-dig-or-escape-rope)
- [Spawn points when you start and finish the game](#spawn-points-when-you-start-and-finish-the-game)
- [Trainer classes with different battle music](#trainer-classes-with-different-battle-music)
- [Trainer classes with different victory music](#trainer-classes-with-different-victory-music)
- [`RIVAL1`'s first Pokémon has no held item](#rival1s-first-pokémon-has-no-held-item)
- [`RIVAL1` and `RIVAL2` don't print their trainer class in battle](#rival1-and-rival2-dont-print-their-trainer-class-in-battle)
- [Vital Throw always goes last](#vital-throw-always-goes-last)
- [Flame Wheel and Sacred Fire always defrost the user](#flame-wheel-and-sacred-fire-always-defrost-the-user)
- [Rest uses the same move effect as other healing moves](#rest-uses-the-same-move-effect-as-other-healing-moves)
- [TREEMON_SET_CITY won't spawn encounters](#treemon_set_city-wont-spawn-encounters)
- [Card Flip's coin counter shifts digits up by one pixel](#card-flips-coin-counter-shifts-digits-up-by-one-pixel)
- [Battle Tower reward items](#battle-tower-reward-items)


## Tilesets that have per-mapgroup roofs

This is caused by `LoadTilesetGFX` in [home/map.asm](../blob/master/home/map.asm):

```asm
 ; These tilesets support dynamic per-mapgroup roof tiles.
 	ld a, [wTileset]
 	cp TILESET_JOHTO
 	jr z, .load_roof
 	cp TILESET_JOHTO_MODERN
 	jr z, .load_roof
 	cp TILESET_BATTLE_TOWER_OUTSIDE
 	jr z, .load_roof
 	jr .skip_roof
 
 .load_roof
 	farcall LoadMapGroupRoof
 
 .skip_roof
```


## Maps that don't display a location sign

This is caused by `ReturnFromMapSetupScript.CheckSpecialMap` in [engine/events/map_name_sign.asm](../blob/master/engine/events/map_name_sign.asm):

```asm
 .CheckSpecialMap:
 ; These landmarks do not get pop-up signs.
 	cp -1
 	ret z
 	cp LANDMARK_SPECIAL ; redundant check
 	ret z
 	cp LANDMARK_RADIO_TOWER
 	ret z
 	cp LANDMARK_LAV_RADIO_TOWER
 	ret z
 	cp LANDMARK_UNDERGROUND_PATH
 	ret z
 	cp LANDMARK_INDIGO_PLATEAU
 	ret z
 	cp LANDMARK_POWER_PLANT
 	ret z
 	ld a, 1
 	and a
 	ret
```


## Outdoor maps within indoor maps don't confuse Dig or Escape Rope

Dig and Escape Rope take you out of a dungeon and back to the entrance you used. However, some dungeons are designed with an enclosed outdoor portion, and it would be bad if visiting those portions made Dig or Escape Rope take you back to *them* instead of properly outside the dungeon.

There's no "outdoor-within-indoor" map environment, so the few maps in this situation have to be hard-coded. It's caused by `LoadWarpData.SaveDigWarp` in [engine/overworld/warp_connection.asm](../blob/master/engine/overworld/warp_connection.asm):

```asm
 ; MOUNT_MOON_SQUARE and TIN_TOWER_ROOF are outdoor maps within indoor maps.
 ; Dig and Escape Rope should not take you to them.
 	ld a, [wPrevMapGroup]
 	cp GROUP_MOUNT_MOON_SQUARE
 	jr nz, .not_mt_moon_square_or_tin_tower_roof
 	assert GROUP_MOUNT_MOON_SQUARE == GROUP_TIN_TOWER_ROOF
 	ld a, [wPrevMapNumber]
 	cp MAP_MOUNT_MOON_SQUARE
 	ret z
 	cp MAP_TIN_TOWER_ROOF
 	ret z
 .not_mt_moon_square_or_tin_tower_roof
```


## Spawn points when you start and finish the game

These are defined in [engine/menus/intro_menu.asm](../blob/master/engine/menus/intro_menu.asm):

```asm
 	ld a, LANDMARK_NEW_BARK_TOWN
 	ld [wPrevLandmark], a
 
 	ld a, SPAWN_HOME
 	ld [wDefaultSpawnpoint], a
```

```asm
 .SpawnAfterE4:
 	ld a, SPAWN_NEW_BARK
 	ld [wDefaultSpawnpoint], a
 	call PostCreditsSpawn
 	jp FinishContinueFunction
 
 SpawnAfterRed:
 	ld a, SPAWN_MT_SILVER
 	ld [wDefaultSpawnpoint], a
```

(The maps and coordinates that correspond to those spawn points are not hard-coded; they're in the `SpawnPoints` table in [data/maps/spawn_points.asm](../blob/master/data/maps/spawn_points.asm).)


## `RIVAL1`'s first Pokémon has no held item

This is caused by `InitEnemyTrainer` in [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```asm
 	; RIVAL1's first mon has no held item
 	ld a, [wTrainerClass]
 	cp RIVAL1
 	jr nz, .ok
 	xor a
 	ld [wOTPartyMon1Item], a
 .ok
```


## Trainer classes with different battle music

This is caused by `PlayBattleMusic` in [engine/battle/start_battle.asm](../blob/master/engine/battle/start_battle.asm). The routine's logic is:

1. If `[wBattleType]` is `BATTLETYPE_SUICUNE` or `BATTLETYPE_ROAMING`, play `MUSIC_SUICUNE_BATTLE`.
2. If it's a wild battle, check the region and time.
   1. If we're in Kanto, play `MUSIC_KANTO_WILD_BATTLE`.
   2. If it's night (and we must be in Johto), play `MUSIC_JOHTO_WILD_BATTLE_NIGHT`.
   3. We must be in Johto during morning or day; play `MUSIC_JOHTO_WILD_BATTLE`.
3. It must be a trainer battle; check the values of `[wOtherTrainerClass]` and `[wOtherTrainerID]`:
   1. If `[wOtherTrainerClass]` is `CHAMPION` or `RED`, play `MUSIC_CHAMPION_BATTLE`.
   2. If `[wOtherTrainerClass]` is `GRUNTM` or `GRUNTF`, play `MUSIC_ROCKET_BATTLE`. (They should have included `EXECUTIVEM`, `EXECUTIVEF`, and `SCIENTIST` too…)
   3. If `[wOtherTrainerClass]` is listed under `KantoGymLeaders` in [data/trainers/leaders.asm](../blob/master/data/trainers/leaders.asm), play `MUSIC_KANTO_GYM_LEADER_BATTLE`.
   4. If `[wOtherTrainerClass]` is listed under `GymLeaders` in [data/trainers/leaders.asm](../blob/master/data/trainers/leaders.asm), play `MUSIC_JOHTO_GYM_LEADER_BATTLE`. (`CHAMPION`, `RED`, and the Kanto Gym leaders are listed but were already handled in step 3.i.)
   5. If `[wOtherTrainerClass]` is `RIVAL2` and `[wOtherTrainerID]` is at least `RIVAL2_2_CHIKORITA` (i.e. we're battling our rival in Indigo Plateau), play `MUSIC_CHAMPION_BATTLE`.
   6. If `[wOtherTrainerClass]` is `RIVAL1` or `RIVAL2`, play `MUSIC_RIVAL_BATTLE`.
4. If it's a link battle, play `MUSIC_JOHTO_TRAINER_BATTLE`.
5. If we're in Kanto, play `MUSIC_KANTO_TRAINER_BATTLE`.
6. We must be in Johto; play `MUSIC_JOHTO_TRAINER_BATTLE`.


## Trainer classes with different victory music

This is caused by `PlayVictoryMusic` in [engine/battle/core.asm](../blob/master/engine/battle/core.asm). The routine's logic is:

1. Play `MUSIC_NONE`, silencing the battle music.
2. If `[wBattleMode]` is not `WILD_BATTLE` (and so must be `TRAINER_BATTLE`):
   1. If `[wOtherTrainerClass]` is listed under `GymLeaders` in [data/trainers/leaders.asm](../blob/master/data/trainers/leaders.asm), play `MUSIC_GYM_VICTORY`.
   2. It must be a regular trainer battle; play `MUSIC_TRAINER_VICTORY`.
3. It must a wild battle. If any mon is holding an Exp. Share, or we collect money from Pay Day, or we have not lost the battle, play `MUSIC_WILD_VICTORY`.
4. Do not play any victory music.


## `RIVAL1` and `RIVAL2` don't print their trainer class in battle

Both of these classes are named "RIVAL", but battles just print "SILVER wants to battle!", not "RIVAL SILVER wants to battle!"

This is caused by `PlaceEnemysName` in [home/text.asm](../blob/master/home/text.asm):

```asm
 	ld a, [wTrainerClass]
 	cp RIVAL1
 	jr z, .rival
 	cp RIVAL2
 	jr z, .rival
```


## Vital Throw always goes last

Most move effects' priorities are specified in `MoveEffectPriorities` in [data/moves/effects_priorities.asm](../blob/master/data/moves/effects_priorities.asm).
...except for Vital Throw. This move shares its effect with a lot of other moves, and they couldn't be bothered to make a new move effect ID for it like `EFFECT_PRIORITY_HIT`, so they hard-coded this case, in `GetMovePriority` of [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```asm
 GetMovePriority:
 ; Return the priority (0-3) of move a.
 
 	ld b, a
 
 	; Vital Throw goes last.
 	cp VITAL_THROW
 	ld a, 0
 	ret z
```

## Flame Wheel and Sacred Fire always defrost the user

These two moves allow the user to attack and defrost if they were frozen. While both their effects do indeed call `Defrost` as seen in [data/moves/effects.asm #1482](../blob/master/data/moves/effects.asm#L1482) and [data/moves/effects.asm #1693](../blob/master/data/moves/effects.asm#L1693), there is actually hard-coded logic dictating which moves can defrost the user. This logic resides in two places: `BattleCommand_CheckTurn` and `CheckEnemyTurn`; in [engine/battle/effect_commands.asm (BattleCommand_CheckTurn)](../blob/master/engine/battle/effect_commands.asm#L191C1-L208C12) and [engine/battle/effect_commands.asm (CheckEnemyTurn)](../blob/master/engine/battle/effect_commands.asm#L418C9-L418C9):

```asm
 .not_asleep
 
 	ld hl, wBattleMonStatus
 	bit FRZ, [hl]
 	jr z, .not_frozen
 
 	; Flame Wheel and Sacred Fire thaw the user.
 	ld a, [wCurPlayerMove]
 	cp FLAME_WHEEL
 	jr z, .not_frozen
 	cp SACRED_FIRE
 	jr z, .not_frozen
 
 	ld hl, FrozenSolidText
 	call StdBattleTextbox
 
 	call CantMove
 	jp EndTurn
```


## Rest uses the same move effect as other healing moves

`BattleCommand_Heal` checks specifically if the move being used is Rest, and then heals full HP and status instead of just healing half HP as it does for other healing moves. This is in contrast to Synthesis, Morning Sun, and Moonlight, which have their own separate move effects.

In [engine/battle/effect_commands.asm](../blob/master/engine/battle/effect_commands.asm):

```asm
BattleCommand_Heal:
	...
	ld a, BATTLE_VARS_MOVE_ANIM
	call GetBattleVar
	ld b, a
	push hl
	push de
	push bc
	ld c, 2
	call CompareBytes
	pop bc
	pop de
	pop hl
	jp z, .hp_full
	ld a, b
	cp REST
	jr nz, .not_rest

	push hl
	push de
	push af
	call BattleCommand_MoveDelay
	ld a, BATTLE_VARS_SUBSTATUS5
	call GetBattleVarAddr
	res SUBSTATUS_TOXIC, [hl]
	ld a, BATTLE_VARS_STATUS
	call GetBattleVarAddr
	ld a, [hl]
	and a
	ld [hl], REST_SLEEP_TURNS + 1
	ld hl, WentToSleepText
	jr z, .no_status_to_heal
	ld hl, RestedText
.no_status_to_heal
	call StdBattleTextbox
	ldh a, [hBattleTurn]
	and a
	jr nz, .calc_enemy_stats
	call CalcPlayerStats
	jr .got_stats

.calc_enemy_stats
	call CalcEnemyStats
.got_stats
	pop af
	pop de
	pop hl

.not_rest
	...
```


## TREEMON_SET_CITY won't spawn encounters

This is caused by `GetTreeMons` in [engine/events/treemons.asm](../blob/master/engine/events/treemons.asm):

```asm
GetTreeMons:
; Return the address of TreeMon table a in hl.
; Return nc if table a doesn't exist.

	cp NUM_TREEMON_SETS
	jr nc, .quit

	assert TREEMON_SET_CITY == 0
	and a
	jr z, .quit

	ld e, a
	ld d, 0
	ld hl, TreeMons
	add hl, de
	add hl, de

	ld a, [hli]
	ld h, [hl]
	ld l, a

	scf
	ret

.quit
	xor a
	ret
```

Delete the block starting with `assert` to make these encounters function normally.

## Pokemon encountered by surfing always vary in level

in [engine/overworld/wildmons.asm](../blob/master/engine/overworld/wildmons.asm), under `.watermon`, the game will generate a random number and increase the level of the wild Pokémon based on the number.  

```asm
	ld b, a
; If the Pokemon is encountered by surfing, we need to give the levels some variety.
	call CheckOnWater
	jr nz, .ok
; Check if we buff the wild mon, and by how much.
	call Random
	cp 35 percent
	jr c, .ok
	inc b
	cp 65 percent
	jr c, .ok
	inc b
	cp 85 percent
	jr c, .ok
	inc b
	cp 95 percent
	jr c, .ok
	inc b
; Store the level
.ok
; BUG: ChooseWildEncounter doesn't really validate the wild Pokemon species (see docs/bugs_and_glitches.md)
	ld a, b
```

To remove this logic, you can remove all of these lines excluding the [BUG] comment unless you fixed the ChooseWildEncounter bug.

## Card Flip's coin counter shifts digits up by one pixel

This is caused by `CardFlip_ShiftDigitsUpOnePixel` in [engine/games/card_flip.asm](../blob/master/engine/games/card_flip.asm):

```asm
CardFlip_ShiftDigitsUpOnePixel:
; The top rows of digits 1-9 become the bottom rows of 0-8,
; so this routine relies on the top rows being blank.
	ld de, vTiles0 tile '0'
	ld hl, vTiles0 tile '0' + 2
	ld bc, 10 tiles - 2
	call CopyBytes
	ld hl, vTiles0 tile '9' + 1 tiles - 2
	xor a
	ld [hli], a
	ld [hl], a
	ret
```

This function and the single `call` to it in the same file can be safely removed if you don't like the look, if it interferes with altered font graphics, etc.

## Battle Tower reward items

The kind of item is chosen by `BattleTower_RandomlyChooseReward` in [engine/events/battle_tower/battle_tower.asm](../blob/master/engine/events/battle_tower/battle_tower.asm):

```asm
BattleTower_RandomlyChooseReward:
; Generate a random stat boosting item.
.loop
	call Random
	ldh a, [hRandomAdd]
	and $7
	cp 6
	jr c, .okay
	sub 6
.okay
	add HP_UP
	cp LUCKY_PUNCH
	jr z, .loop
	push af
	ld a, BANK(sBattleTowerReward)
	call OpenSRAM
	pop af
	ld [sBattleTowerReward], a
	call CloseSRAM
	ret
```

It assumes that `HP_UP` is the first of 6 stat-boosting item, with `LUCKY_PUNCH` being a non-stat-boosting item in-between the first and last one.

The quantity of reward is assumed to be 5 by `Script_GivePlayerHisPrize` in [maps/BattleTower1F.asm](../blob/master/maps/BattleTower1F.asm):

```asm
Script_GivePlayerHisPrize:
	setval BATTLETOWERACTION_1C
	special BattleTowerAction
	setval BATTLETOWERACTION_GIVEREWARD
	special BattleTowerAction
	ifequal POTION, Script_YourPackIsStuffedFull
	getitemname STRING_BUFFER_4, USE_SCRIPT_VAR
	giveitem ITEM_FROM_MEM, 5
	writetext Text_PlayerGotFive
	setval BATTLETOWERACTION_1D
	special BattleTowerAction
	closetext
	end
```

It's also assumed to be 5 by `BattleTower_GiveReward` in [engine/events/battle_tower/battle_tower.asm](../blob/master/engine/events/battle_tower/battle_tower.asm), which checks that the player does not already have 95 or more, and just gives them a `POTION` if there's no room for the chosen reward:

```asm
BattleTower_GiveReward:
	...
	ld a, [hl]
	cp 95
	ret c
.next
	inc hl
	dec b
	jr nz, .loop
	ld a, POTION
	ld [wScriptVar], a
	ret
```
