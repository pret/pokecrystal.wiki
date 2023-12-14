## Contents

1. [Force starter pokemon to have 0 DVs](#1-force-starter-pokemon-to-have-0-dvs)
2. [Force regular wild pokemon to have 0 DVs](#2-force-regular-wild-pokemon-to-have-0-dvs)
3. [Force roaming pokemon to have 0 DVs](#3-force-roaming-pokemon-like-entei--raikou-to-have-0-dvs)
4. [Force shiny gyarados to have 0 DVs](#4-force-shiny-gyarados-to-have-0-dvs-eliminates-shininess)

## 1. Force starter pokemon to have 0 DVs

Edit [engine/pokemon/move_mon.asm](../blob/master/engine/pokemon/move_mon.asm):

```diff
GeneratePartyMonStats:
    ...
.registerpokedex
    ld a, [wCurPartySpecies]
    ld [wTempSpecies], a
    push de
    call CheckCaughtMon
    ld a, [wTempSpecies]
    call SetSeenAndCaughtMon
    pop de

    pop hl
    push hl
    ld a, [wBattleMode]
    and a
    jr nz, .copywildmonDVs

-   call Random
-   ld b, a
+   ld b, $00 
-   call Random
-   ld c, a
+   ld c, $00
```

If you want the DVs to be 15 instead, you would put "F" in place of "0".  Incidentally, the two 0s used in "ld b" are for Attack & Defense, while the two used in "ld c" are Speed & Special Attack/Defense" (the same byte is used for those last two).  

In any case, this is needed for the starter specifically.  Most other wild pokemon use the following edits instead...

## 2. Force regular wild pokemon to have 0 DVs

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```diff
.GenerateDVs:
; Generate new random DVs
-	call BattleRandom
-	ld b, a
+	ld b, $00
-	call BattleRandom
-       ld c, a
+	ld c, $00
```

## 3. Force roaming pokemon (like Entei & Raikou) to have 0 DVs

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```diff
; Wild DVs
        ...
; If it hasn't, we need to initialize the DVs
; (HP is initialized at the end of the battle)
	call GetRoamMonDVs
	inc hl
-	call BattleRandom
	ld [hld], a
-	ld c, a
+	ld c, $00
-	call BattleRandom
	ld [hl], a
-       ld b, a
+	ld b, $00
; We're done with DVs
	jr .UpdateDVs
```

And this final one is used purely for the Shiny Gyarados (which uses a different routine from all the others, to ensure shininess).

## 4. Force shiny gyarados to have 0 DVs (eliminates shininess)

Yes, its DVs were always the exact same, even in the original game--that's because a mons DVs were used to determine its skin color.

Edit [constants/battle_constants.asm](../blob/master/constants/battle_constants.asm):

```diff
; shiny dvs
-       DEF ATKDEFDV_SHINY EQU $EA
+       DEF ATKDEFDV_SHINY EQU $00
-       DEF SPDSPCDV_SHINY EQU $AA
+       DEF SPDSPCDV_SHINY EQU $00
```