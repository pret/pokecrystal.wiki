## Contents

1. [Force starter pokemon to have 0 DVs](#1-force-a-battle-style)
2. [Force most wild pokemon to have 0 DVs](#2-forbid-item-usage)
3. [Force roaming pokemon to have 0 DVs](#3-implement-a-new-battle-type-in-a-trainer-battle)
4. [Force shiny gyarados to have 0 DVs ](#4-optional-fix-the-item-prohibition-text)

## 1. Force starter pokemon to have 0 DVs

Edit [engine/pokemon/move_mon.asm](../blob/master/engine/pokemon/move_mon.asm):

```diff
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

    call Random
-   ld b, a
+   ld b, $00 
    call Random
-   ld c, a
+   ld c, $00
```

If you want the DVs to be 15 instead, you would put "F" in place of "0".  Incidentally, the two 0s used in "ld b" are for Attack & Defense, while the two used in "ld c" are Speed & Special Attack/Defense" (the same byte is used for those last two).  

In any case, this is needed for the starter specifically, for whatever reason.  Most wild pokemon use the following edit instead...

## 2. Force most wild pokemon to have 0 DVs

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```diff
.GenerateDVs:
; Generate new random DVs
	call BattleRandom
-	ld b, a
+	ld b, $00
	call BattleRandom
-       ld c, a
+	ld c, $00
```

This 3rd one is then used for Roaming Pokemon like Entei & Raikou...

## 3. Force roaming pokemon to have 0 DVs

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```diff
; If it hasn't, we need to initialize the DVs
; (HP is initialized at the end of the battle)
	call GetRoamMonDVs
	inc hl
	call BattleRandom
	ld [hld], a
-	ld c, a
+	ld c, $00
	call BattleRandom
	ld [hl], a
-       ld b, a
+	ld b, $00
; We're done with DVs
	jr .UpdateDVs
```

And this final one is used purely for the Shiny Gyarados (though it will get rid of its shininess)...

## 4. Force shiny gyarados to have 0 DVs 

Edit [constants/battle_constants.asm](../blob/master/constants/battle_constants.asm):

```diff
; shiny dvs
-       DEF ATKDEFDV_SHINY EQU $EA
+       DEF ATKDEFDV_SHINY EQU $00
-       DEF SPDSPCDV_SHINY EQU $AA
+       DEF SPDSPCDV_SHINY EQU $00
```