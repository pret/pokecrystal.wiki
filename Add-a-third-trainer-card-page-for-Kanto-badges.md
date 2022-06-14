The engine for the Trainer Card screen has unused (and incomplete) code intended to display a third page for the Kanto Badges. The following tutorial outlines the necessary steps to needed for restoring the feature.

_Note: This tutorial assumes you have **not** implemented either [colored trainer card badges](../wiki/Colored-trainer-card-badges) or [show the tops of leaders heads on the trainer card](../wiki/Show-the-tops-of-leaders-heads-on-the-trainer-card). However, both of those can be implemented by following the steps listed in those tutorials, but substituting the existing Johto relevant code with the new Kanto relevant code from below._

## Table of Contents

1. [Define new SGB and CGB color palette constant](#define-new-sgb-and-cgb-color-palette-constant)
2. [Reuse the SGB palette routine](#reuse-the-sgb-palette-routine)
3. [Create the CGB palette routine](#create-the-cgb-palette-routine)
    * [Change trainer constants](#change-trainer-constants)
    * [Change background palette assignments](#change-background-palette-assignments)
4. [Modify the trainer card engine code](#modify-the-trainer-card-engine-code)
    * [Alter jump table navigation code](#alter-jump-table-navigation-code)
    * [Edit OAM data and include new gfx files](#edit-oam-data-and-include-new-gfx-files)
    * [Load new OAM data](#load-new-oam-data)
    * [Add code to reload palette data](#add-code-to-reload-palette-data)

## Define new SGB and CGB color palette constant

First, define a new constant in [constants/scgb_constants.asm](../../blob/master/constants/scgb_constants.asm#L1):

```diff
    ; CGBLayoutJumptable indexes (see engine/gfx/cgb_layouts.asm)
    ; SGBLayoutJumptable indexes (see engine/gfx/sgb_layouts.asm)
	const_def
 	...
	const SCGB_POKEPIC
	const SCGB_MAGNET_TRAIN
	const SCGB_PACKPALS
	const SCGB_TRAINER_CARD
+	const SCGB_TRAINER_CARD_KANTO
 	const SCGB_POKEDEX_UNOWN_MODE
	const SCGB_BILLS_PC
	const SCGB_UNOWN_PUZZLE
 	...
DEF NUM_SCGB_LAYOUTS EQU const_value
```

## 2. Reuse the SGB palette routine

Open [engine/gfx/sgb_layouts.asm](../../blob/master/engine/gfx/sgb_layouts.asm)

These are the routines for loading palette data when running the game in Super Game Boy mode. We need to associate the new constant with a routine that will load the correct palette. Luckily for us, we can just point to and reuse the existing routine.

Associate a routine pointer for the new constant [here at line 24](../../blob/master/engine/gfx/sgb_layouts.asm#L24):

```diff
    SGBLayoutJumptable:
	table_width 2, SGBLayoutJumptable
 	...
	dw .SGB_Pokepic
	dw .SGB_MagnetTrain
	dw .SGB_PackPals
	dw .SGB_TrainerCard
+	dw .SGB_TrainerCardKanto
	dw .SGB_PokedexUnownMode
	dw .SGB_BillsPC
	dw .SGB_UnownPuzzle
 	...
 	assert_table_length NUM_SCGB_LAYOUTS
```

And then add the new label to the existing routine [here at line 402](../../blob/master/engine/gfx/sgb_layouts.asm#L402):

```diff
    .SGB_Unused0D:
    .SGB_TrainerCard:
+   .SGB_TrainerCardKanto:
	ld hl, PalPacket_Diploma
	ld de, BlkPacket_AllPal0
	ret
```

## Create the CGB palette routine

Open [engine/gfx/cgb_layouts.asm](../../blob/master/engine/gfx/cgb_layouts.asm)

These are the routines for loading palette data when running the game in Color Game Boy mode. Naturally, these functions are quite a degree more complicated. Same as before, we need to associate the new constant with a routine that will load the desired palette.

Associate a routine pointer for the new constant [here at line 31](../../blob/master/engine/gfx/cgb_layouts.asm#L31):

```diff
    CGBLayoutJumptable:
	table_width 2, CGBLayoutJumptable
 	...
	dw _CGB_Pokepic
	dw _CGB_MagnetTrain
	dw _CGB_PackPals
	dw _CGB_TrainerCard
+	dw _CGB_TrainerCardKanto
	dw _CGB_PokedexUnownMode
	dw _CGB_BillsPC
	dw _CGB_UnownPuzzle
 	...
 	assert_table_length NUM_SCGB_LAYOUTS
```

Then create the new routine label `_CGB_TrainerCardKanto:` between the existing routine [at line 617](../../blob/master/engine/gfx/sgb_layouts.asm#L617) and the the routine [at line 722](../../blob/master/engine/gfx/sgb_layouts.asm#L722):

```diff
    _CGB_TrainerCard:
	...
	ret
+
+   _CGB_TrainerCardKanto:
+       < C&P EXISTING CODE HERE >
+
    _CGB_MoveList:
	...
	ret
```

Next, we will be copy & pasting the existing code from `_CGB_TrainerCard:` to our new routine `_CGB_TrainerCardKanto:`, but with the following changes:

### Change trainer constants

In the first half of the code, change all the Johto trainer constants to the corresponding Kanto trainer constants. Note that palettes 0 and 1 are reserved for the male and female player palettes. This only leaves 6 open palettes for 8 gym leaders. In much the same way that the old code reuses the same palette for Kris, Falkner, and Claire; Chris will share a palette with Misty, and Lt.Surge with Erika.

```diff
    _CGB_TrainerCard:
	...
	ret
    
    _CGB_TrainerCardKanto:
	ld de, wBGPals1
	xor a ; CHRIS
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, FALKNER ; KRIS
+	ld a, FALKNER ; KRIS & MISTY
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, BUGSY
+	ld a, BROCK
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, WHITNEY
+	ld a, LT_SURGE ; ERIKA
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, MORTY
+	ld a, JANINE
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, CHUCK
+	ld a, SABRINA
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, JASMINE
+	ld a, BLAINE
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
-	ld a, PRYCE
+	ld a, BLUE
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
	ld a, PREDEFPAL_CGB_BADGE
	call GetPredefPal
	call LoadHLPaletteIntoDE

	...

    _CGB_MoveList:
	...
	ret
```

### Change background palette assignments

In the second half we will keep most of the same code, save for changing the palette $id that we load into each section of the screen. We will also take this moment to refactor a leftover remnant of code from GS that recolors the upper right hand corner by moving that logic to the end. It might not be a bad idea to do the same for the existing code as well.

```diff
    _CGB_TrainerCard:
	...
	ret
    
    _CGB_TrainerCardKanto:

	...

	; fill screen with opposite-gender palette for the card border
	hlcoord 0, 0, wAttrmap
	ld bc, SCREEN_WIDTH * SCREEN_HEIGHT
	ld a, [wPlayerGender]
	and a
	ld a, $1 ; kris
	jr z, .got_gender
	ld a, $0 ; chris
    .got_gender
	call ByteFill
	; fill trainer sprite area with same-gender palette
	hlcoord 14, 1, wAttrmap
	lb bc, 7, 5
	ld a, [wPlayerGender]
	and a
	ld a, $0 ; chris
	jr z, .got_gender2
	ld a, $1 ; kris
    .got_gender2
	call FillBoxCGB
-	; top-right corner still uses the border's palette
-	hlcoord 18, 1, wAttrmap
-	ld [hl], $1
	hlcoord 2, 11, wAttrmap
	lb bc, 2, 4
-	ld a, $1 ; falkner
+	ld a, $2 ; brock
	call FillBoxCGB
	hlcoord 6, 11, wAttrmap
	lb bc, 2, 4
-	ld a, $2 ; bugsy
+	ld a, $0 ; misty / chris
	call FillBoxCGB
	hlcoord 10, 11, wAttrmap
	lb bc, 2, 4
-	ld a, $3 ; whitney
+	ld a, $3 ; lt.surge / erika
	call FillBoxCGB
	hlcoord 14, 11, wAttrmap
	lb bc, 2, 4
-	ld a, $4 ; morty
+	ld a, $3 ; erika / lt.surge
	call FillBoxCGB
	hlcoord 2, 14, wAttrmap
	lb bc, 2, 4
-	ld a, $5 ; chuck
+	ld a, $4 ; janine
	call FillBoxCGB
	hlcoord 6, 14, wAttrmap
	lb bc, 2, 4
-	ld a, $6
+	ld a, $5 ; Sabrina
	call FillBoxCGB
	hlcoord 10, 14, wAttrmap
	lb bc, 2, 4
-	ld a, $7 ; jasmine
+	ld a, $6 ; blaine
	call FillBoxCGB
-	; clair uses kris's palette
-	ld a, [wPlayerGender]
-	and a
-	push af
-	jr z, .got_gender3
	hlcoord 14, 14, wAttrmap
	lb bc, 2, 4
-	ld a, $1
+	ld a, $7 ; Blue
	call FillBoxCGB
+	; top-right corner still uses the border's palette
+	ld a, [wPlayerGender]
+	and a
+	ld a, $1 ; Kris (F)
+	jr z, .got_gender3
+	ld a, $0 ; Chris (M)
    .got_gender3
-	pop af
-	ld c, $0
-	jr nz, .got_gender4
-	inc c
-   .got_gender4
-	ld a, c
	hlcoord 18, 1, wAttrmap
	ld [hl], a
	call ApplyAttrmap
	call ApplyPals
	ld a, TRUE
	ldh [hCGBPalUpdate], a
	ret

    _CGB_MoveList:
	...
	ret
```

## Modify the trainer card engine code

Open [engine/menus/trainer_card.asm](../../blob/master/engine/menus/trainer_card.asm)

### Alter jump table navigation code

First, we can remove this unused Kanto check [at line 131](../../blob/master/engine/menus/trainer_card.asm#L131):

```diff
	...
    .pressed_right_a
	ld a, TRAINERCARDSTATE_PAGE2_LOADGFX
	ld [wJumptableIndex], a
	ret

-   .KantoBadgeCheck: ; unreferenced
-	ld a, [wKantoBadges]
-	and a
-	ret z
-	ld a, TRAINERCARDSTATE_PAGE3_LOADGFX
-	ld [wJumptableIndex], a
-	ret

    TrainerCard_Page2_LoadGFX:
	...
```

Second, alter the navigation code for the Johto page [at line 157](../../blob/master/engine/menus/trainer_card.asm#L157) such that pressing A or Right navigates to the third page when the player has 1 or more Kanto badges:

```diff
	...
    TrainerCard_Page2_Joypad:
	ld hl, TrainerCard_JohtoBadgesOAM
	call TrainerCard_Page2_3_AnimateBadges
	ld hl, hJoyLast
+	ld a, [hl]
+	and D_LEFT
+	jr nz, .pressed_left
+	ld a, [wKantoBadges]
+	and a
+	jr nz, .has_kanto_badges
+	ld a, [hl]
	and A_BUTTON
	jr nz, .quit
-	ld a, [hl]
-	and D_LEFT
-	jr nz, .d_left
	ret
+   .has_kanto_badges
+	ld a, [hl]
+	and D_RIGHT | A_BUTTON
+	jr nz, .pressed_right_a
+	ret
+
+   .quit
+	ld a, TRAINERCARDSTATE_QUIT
+	ld [wJumptableIndex], a
+	ret

-   .d_left
+   .pressed_left
	ld a, TRAINERCARDSTATE_PAGE1_LOADGFX
	ld [wJumptableIndex], a
	ret

-   .KantoBadgeCheck: ; unreferenced
-	ld a, [wKantoBadges]
-	and a
-	ret z
+   .pressed_right_a
	ld a, TRAINERCARDSTATE_PAGE3_LOADGFX
	ld [wJumptableIndex], a
	ret

-   .Quit:
-	ld a, TRAINERCARDSTATE_QUIT
-	ld [wJumptableIndex], a
-	ret

    TrainerCard_Page3_LoadGFX:
	...
```

Third, alter the navigation code for the Kanto page [at line 205](../../blob/master/engine/menus/trainer_card.asm#L205) such that pressing A quits and pressing right does not loop back around to the first page:

```diff
	...
    TrainerCard_Page3_Joypad:
	ld hl, TrainerCard_JohtoBadgesOAM
	call TrainerCard_Page2_3_AnimateBadges
	ld hl, hJoyLast
	ld a, [hl]
	and D_LEFT
-	jr nz, .left
+	jr nz, .pressed_left
	ld a, [hl]
-	and D_RIGHT
-	jr nz, .right
+	and A_BUTTON
+	jr nz, .pressed_a
	ret

-   .left
+   .pressed_left
	ld a, TRAINERCARDSTATE_PAGE2_LOADGFX
	ld [wJumptableIndex], a
	ret

-   .right
-	ld a, TRAINERCARDSTATE_PAGE1_LOADGFX
+   .pressed_a
+	ld a, TRAINERCARDSTATE_QUIT
	ld [wJumptableIndex], a
	ret
```

### Edit OAM data and include new gfx files

Here [at line 562](../../blob/master/engine/menus/trainer_card.asm#L562):

```diff
    TrainerCard_JohtoBadgesOAM:
-   ; Template OAM data for each badge on the trainer card.
+   ; Template OAM data for Johto badges on the trainer card.
    ; Format:
	; y, x, palette
	; cycle 1: face tile, in1 tile, in2 tile, in3 tile
	; cycle 2: face tile, in1 tile, in2 tile, in3 tile

	dw wJohtoBadges

	; Zephyrbadge
	db $68, $18, 0
	db $00, $20, $24, $20 | (1 << 7)
	db $00, $20, $24, $20 | (1 << 7)

	; Hivebadge
	db $68, $38, 0
	db $04, $20, $24, $20 | (1 << 7)
	db $04, $20, $24, $20 | (1 << 7)

	; Plainbadge
	db $68, $58, 0
	db $08, $20, $24, $20 | (1 << 7)
	db $08, $20, $24, $20 | (1 << 7)

	; Fogbadge
+	; X-flips on alternate cycles.
	db $68, $78, 0
-	db $0c, $20, $24, $20 | (1 << 7)
-	db $0c, $20, $24, $20 | (1 << 7)
+	db $0c,            $20, $24, $20 | (1 << 7)
+	db $0c | (1 << 7), $20, $24, $20 | (1 << 7)

	; Mineralbadge
	db $80, $38, 0
	db $10, $20, $24, $20 | (1 << 7)
	db $10, $20, $24, $20 | (1 << 7)

	; Stormbadge
+	; X-flips on alternate cycles.
	db $80, $18, 0
-	db $14, $20, $24, $20 | (1 << 7)
-	db $14, $20, $24, $20 | (1 << 7)
+	db $14,            $20, $24, $20 | (1 << 7)
+	db $14 | (1 << 7), $20, $24, $20 | (1 << 7)

	; Glacierbadge
	db $80, $58, 0
	db $18, $20, $24, $20 | (1 << 7)
	db $18, $20, $24, $20 | (1 << 7)

	; Risingbadge
-	; X-flips on alternate cycles.
	db $80, $78, 0
-	db $1c,            $20, $24, $20 | (1 << 7)
-	db $1c | (1 << 7), $20, $24, $20 | (1 << 7)
+	db $1c, $20, $24, $20 | (1 << 7)
+	db $1c, $20, $24, $20 | (1 << 7)

+   TrainerCard_KantoBadgesOAM:
+   ; Template OAM data for Kanto badges on the trainer card.
+   ; Format:
+	; y, x, palette
+	; cycle 1: face tile, in1 tile, in2 tile, in3 tile
+	; cycle 2: face tile, in1 tile, in2 tile, in3 tile
+
+	dw wKantoBadges
+
+	; Boulderbadge
+	db $68, $18, 0
+	db $00, $20, $24, $20 | (1 << 7)
+	db $00, $20, $24, $20 | (1 << 7)
+
+	; Cascadebadge
+	db $68, $38, 0
+	db $04, $20, $24, $20 | (1 << 7)
+	db $04, $20, $24, $20 | (1 << 7)
+
+	; Thunderbadge
+	db $68, $58, 0
+	db $08, $20, $24, $20 | (1 << 7)
+	db $08, $20, $24, $20 | (1 << 7)
+
+	; Rainbowbadge
+	db $68, $78, 0
+	db $0c, $20, $24, $20 | (1 << 7)
+	db $0c, $20, $24, $20 | (1 << 7)
+
+	; Soulbadge
+	db $80, $18, 0
+	db $10, $20, $24, $20 | (1 << 7)
+	db $10, $20, $24, $20 | (1 << 7)
+
+	; Marshbadge
+	db $80, $38, 0
+	db $14, $20, $24, $20 | (1 << 7)
+	db $14, $20, $24, $20 | (1 << 7)
+
+	; Volcanobadge
+	db $80, $58, 0
+	db $18, $20, $24, $20 | (1 << 7)
+	db $18, $20, $24, $20 | (1 << 7)
+
+	; Earthbadge
+	; X-flips on alternate cycles.
+	db $80, $78, 0
+	db $1c,            $20, $24, $20 | (1 << 7)
+	db $1c | (1 << 7), $20, $24, $20 | (1 << 7)

    CardStatusGFX: INCBIN "gfx/trainer_card/card_status.2bpp"

-   LeaderGFX:  INCBIN "gfx/trainer_card/leaders.2bpp"
-   LeaderGFX2: INCBIN "gfx/trainer_card/leaders.2bpp"
-   BadgeGFX:   INCBIN "gfx/trainer_card/badges.2bpp"
-   BadgeGFX2:  INCBIN "gfx/trainer_card/badges.2bpp"
+   LeaderGFX:  INCBIN "gfx/trainer_card/johto_leaders.2bpp"
+   LeaderGFX2: INCBIN "gfx/trainer_card/kanto_leaders.2bpp"
+   BadgeGFX:   INCBIN "gfx/trainer_card/johto_badges.2bpp"
+   BadgeGFX2:  INCBIN "gfx/trainer_card/kanto_badges.2bpp"

    CardRightCornerGFX: INCBIN "gfx/trainer_card/card_right_corner.2bpp"
```

Add these files to the /gfx/trainer_card directory and rename the existing files accordingly.

![kanto_badges](https://user-images.githubusercontent.com/9028176/173699896-7c40bf3a-c229-4c34-8364-1de8cd387168.png)

![kanto_leaders](https://user-images.githubusercontent.com/9028176/173699897-6c11644d-3f8f-4fc7-97ad-981de541f245.png)


### Load new OAM data

Here [at line 139](../../blob/master/engine/menus/trainer_card.asm#L139):

```diff
    TrainerCard_Page2_LoadGFX:
	...
	call Request2bpp
+	ld hl, TrainerCard_JohtoBadgesOAM
	call TrainerCard_Page2_3_InitObjectsAndStrings
	call TrainerCard_IncrementJumptable
	ret

    TrainerCard_Page2_Joypad:
	ld hl, TrainerCard_JohtoBadgesOAM
	call TrainerCard_Page2_3_AnimateBadges
	...
```

And here [at line 187](../../blob/master/engine/menus/trainer_card.asm#L187):

```diff
    TrainerCard_Page3_LoadGFX:
	...
	call Request2bpp
+	ld hl, TrainerCard_KantoBadgesOAM
	call TrainerCard_Page2_3_InitObjectsAndStrings
	call TrainerCard_IncrementJumptable
	ret

    TrainerCard_Page3_Joypad:
-	ld hl, TrainerCard_JohtoBadgesOAM
+	ld hl, TrainerCard_KantoBadgesOAM
	call TrainerCard_Page2_3_AnimateBadges
	...
```

Then we must change this routine so it works with either OAM data set. Here [at line 308](../../blob/master/engine/menus/trainer_card.asm#L308):

```diff
    TrainerCard_Page2_3_InitObjectsAndStrings:
+	push hl
	hlcoord 2, 8
	ld de, .BadgesTilemap
	call TrainerCardSetup_PlaceTilemapString
	hlcoord 2, 10
	ld a, $29
	ld c, 4
	...
	xor a
	ld [wTrainerCardBadgeFrameCounter], a
-	ld hl, TrainerCard_JohtoBadgesOAM
+	pop hl
	call TrainerCard_Page2_3_OAMUpdate
	ret
```

### Add code to reload palette data

Here [at line 104](../../blob/master/engine/menus/trainer_card.asm#L104):

```diff
    TrainerCard_Page1_LoadGFX:
	call ClearSprites
	hlcoord 0, 8
	ld d, 6
	call TrainerCard_InitBorder
	call WaitBGMap
+	ld b, SCGB_TRAINER_CARD
+	call GetSGBLayout
+	call SetPalettes
+	call WaitBGMap
	ld de, CardStatusGFX
	ld hl, vTiles2 tile $29
	lb bc, BANK(CardStatusGFX), 86
	...
```

Here [at line 139](../../blob/master/engine/menus/trainer_card.asm#L139):

```diff
    TrainerCard_Page2_LoadGFX:
	call ClearSprites
	hlcoord 0, 8
	ld d, 6
	call TrainerCard_InitBorder
	call WaitBGMap
+	ld b, SCGB_TRAINER_CARD
+	call GetSGBLayout
+	call SetPalettes
+	call WaitBGMap
	ld de, LeaderGFX
	ld hl, vTiles2 tile $29
	lb bc, BANK(LeaderGFX), 86
	call Request2bpp
	ld de, BadgeGFX
	ld hl, vTiles0 tile $00
	lb bc, BANK(BadgeGFX), 44
	...
```

And again [at line 187](../../blob/master/engine/menus/trainer_card.asm#L187), this time with our new constant:

```diff
    TrainerCard_Page3_LoadGFX:
	call ClearSprites
	hlcoord 0, 8
	ld d, 6
	call TrainerCard_InitBorder
	call WaitBGMap
+	ld b, SCGB_TRAINER_CARD_KANTO
+	call GetSGBLayout
+	call SetPalettes
+	call WaitBGMap
	ld de, LeaderGFX2
	ld hl, vTiles2 tile $29
	lb bc, BANK(LeaderGFX2), 86
	...
```
