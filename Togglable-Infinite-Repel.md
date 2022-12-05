Inspired by Radical Red's Infinite Repel system, I decided to try and implement it in Crystal.

## Contents

1. [Change Repel to a Key Item](#1-chanage-repel-to-a-key-item)
2. [Modify Repel Functions](#2-modify-repel-functions)
3. [Addendum: Make Repel an Option in the Options Menu](#3-addendum-make-repel-an-option-in-the-options-menu)

## Change Repel to a Key Item

First make the proper edits to the base Repel item in [data/items/attributes.asm](../blob/data/items/attributes.asm), as well as [data/items/descriptions.asm](../blob/data/items/descriptions.asm).

```diff
- item_attribute 350, HELD_NONE, 0, CANT_SELECT, ITEM, ITEMMENU_CURRENT, ITEMMENU_NOUSE
+ item_attribute 0, HELD_NONE, 0, CANT_SELECT | CANT_TOSS, KEY_ITEM, ITEMMENU_CURRENT, ITEMMENU_NOUSE
```

```diff
RepelDesc:
	db   "Repels weak #-"
-	next "MON for 100 steps.@"
+	next "MON.@"
```

## Modify Repel Functions

Now that the Repel is properly a Key Item, we'll need to modify its behavior. First let's open [engine/items/item_effects.asm](../blob/engine/items/item_effects.asm) and remove Super Repel and Max Repel effects. 

```diff
  dw GuardSpecEffect     ; GUARD_SPEC
- dw SuperRepelEffect    ; SUPER_REPEL
- dw MaxRepelEffect      ; MAX_REPEL
+ dw NoEffect            ; SUPER_REPEL
+ dw NoEffect            ; MAX_REPEL
  dw DireHitEffect       ; DIRE_HIT
  dw NoEffect            ; ITEM_2D
```

```diff
- SuperRepelEffect:
-	ld b, 200
-	jr UseRepel

- MaxRepelEffect:
-	ld b, 250
-	jr UseRepel
```

Now we'll change up `RepelEffect` function a bit.

```diff
RepelEffect:
-	ld b, 100

-UseRepel:
+	ld b, 1
	ld a, [wRepelEffect]
	and a
-	ld hl, RepelUsedEarlierIsStillInEffectText
-	jp nz, PrintText
-
+	jr nz, .RepelisOn
	ld a, b
	ld [wRepelEffect], a
-	jp UseItemText
+	ld hl, RepelTurnOnText
+	jp PrintText

-RepelUsedEarlierIsStillInEffectText:
-	text_far _RepelUsedEarlierIsStillInEffectText
+.RepelisOn
+	xor a
+	ld [wRepelEffect], a
+	ld hl, RepelTurnOffText
+	jp PrintText
+
+RepelTurnOffText:
+	text_far _RepelTurnOffText
+	text_end
+	
+RepelTurnOnText:
+	text_far _RepelTurnOnText
	text_end
```

So the way the Repel items worked was they would take however many steps needed, load it into `b` check that number against the wram address: `wRepelEffect`, then if any steps are left, leave, or if that value is 0, load what's in `b` into that ram address. What we've done here is load `b` with 1, check it against `wRepelEffect`, if `wRepelEffect` is 0, load it with 1, if its already 1, clear it to 0, and print the appropriate messages. Finally go to [data/items/common_3.asm](../blob/data/items/common_3.asm) edit a proper message:

```diff
-_RepelUsedEarlierIsStillInEffectText::
-	text "The REPEL used"
-	line "earlier is still"
-	cont "in effect."
+_RepelTurnOffText::
+	text "The REPEL is off."
	prompt
+	
+_RepelTurnOnText::
+	text "The REPEL is on."
+	prompt	
```

Now the issue is that the function for subtracting steps from Repel still exists, so next we'll head over to [engine/overworld/events.asm](../blob/engine/overworld/events.asm) and make these edits:

```diff
	farcall CheckSpecialPhoneCall
	jr c, .doscript

-	; If Repel wore off, don't count the step.
-	call DoRepelStep
-	jr c, .doscript
-
	; Count the step for poison and total steps
	ld hl, wPoisonStepCount
	inc [hl]
```

and

```diff
-DoRepelStep:
-	ld a, [wRepelEffect]
-	and a
-	ret z
-
-	dec a
-	ld [wRepelEffect], a
-	ret nz
-
-	ld a, BANK(RepelWoreOffScript)
-	ld hl, RepelWoreOffScript
-	call CallScript
-	scf
-	ret
-
DoPlayerEvent:
	ld a, [wScriptRunning]
	and a
```

Finally we can delete [engine/events/repel.asm](../blob/engine/events/repel.asm) and remove it from [main.asm](../blob/main.asm)

```diff
INCLUDE "engine/events/elevator.asm"
INCLUDE "engine/events/bug_contest/contest.asm"
-INCLUDE "engine/events/repel.asm"
INCLUDE "engine/events/hidden_item.asm"
INCLUDE "engine/events/std_collision.asm"
```

That's it! Its now togglable from the Items menu.

![Screenshot](https://i.imgur.com/HCgyciq.png)![Screenshot](https://i.imgur.com/GfBMii4.png)![Screenshot](https://i.imgur.com/cMlWrDT.png)

## Addendum: Make Repel an Option in the Options Menu

As a fun extra, I also figured out how to simply add an infinite repel to the options menu. This will remove the often unused Printer function from the options menu. 

First we'll add a new constant in [constants/wram_constants.asm](../blob/engine/events/repel.asm)

```diff
; wOptions2::
	const_def
	const MENU_ACCOUNT ; 0
+	const REPEL_OPTION ; 1

; wWalkingDirection::
	const_def -1
```

and [ram/wram.asm](../blob/ram/wram.asm)

```diff
wOptions2::
; bit 1: menu account off/on
+; bit 2: repel off/on
	db
	ds 2
wOptionsEnd::
```

`wOptions2` is a byte that holds the on/off bits for options. Notice its named 2, this is because there are 2 bytes for options, and `wOptions` is full. `wOptions2`, however, only holds the bit for Menu Account, so we can purpose the next bit for Repel.

Next we'll modify [engine/menus/options_menu.asm](../blob/engine/menus/options_meun.asm).

```diff
const OPT_BATTLE_SCENE  ; 1
	const OPT_BATTLE_STYLE  ; 2
	const OPT_SOUND         ; 3
-	const OPT_PRINT         ; 4
+	const OPT_REPEL         ; 4
	const OPT_MENU_ACCOUNT  ; 5
	const OPT_FRAME         ; 6
	const OPT_CANCEL        ; 7
```
```diff
        db "        :<LF>"
	db "SOUND<LF>"
	db "        :<LF>"
-	db "PRINT<LF>"
+	db "REPEL<LF>"
	db "        :<LF>"
	db "MENU ACCOUNT<LF>"
	db "        :<LF>"
```
```diff
        dw Options_BattleScene
	dw Options_BattleStyle
	dw Options_Sound
-	dw Options_Print
+	dw Options_Repel
	dw Options_MenuAccount
	dw Options_Frame
	dw Options_Cancel
```

Next copy the below function underneath `Options_MenuAccount`.

```asm
Options_Repel:
	ld hl, wOptions2
	ldh a, [hJoyPressed]
	bit D_LEFT_F, a
	jr nz, .LeftPressed
	bit D_RIGHT_F, a
	jr z, .NonePressed
	bit REPEL_OPTION, [hl]
	jr nz, .ToggleOff
	jr .ToggleOn

.LeftPressed:
	bit REPEL_OPTION, [hl]
	jr z, .ToggleOn
	jr .ToggleOff

.NonePressed:
	bit REPEL_OPTION, [hl]
	jr nz, .ToggleOn

.ToggleOff:
	res REPEL_OPTION, [hl]
	ld de, .Off
	jr .Display

.ToggleOn:
	set REPEL_OPTION, [hl]
	ld de, .On

.Display:
	hlcoord 11, 11
	call PlaceString
	and a
	ret

.Off: db "OFF@"
.On:  db "ON @"
```

This is a copy of `Options_MenuAccount` but modified to toggle the Repel bit we added earlier.

Next we need to have the Repel function that is called when we actually do the Repel effect check for this bit, instead of `wRepelEffect`.

```diff
CheckRepelEffect::
-; If there is no active Repel, there's no need to be here.
-	ld a, [wRepelEffect]
-	and a
+; Repel option is set to Off, there's no need to be here.
+	ld a, [wOptions2]
+	and 1 << REPEL_OPTION
	jr z, .encounter
; Get the first Pokemon in your party that isn't fainted.
	ld hl, wPartyMon1HP
```

![Screenshot](https://i.imgur.com/bwXIZlf.png)![Screenshot](https://i.imgur.com/lf87wUD.png)

And that's it! Now we'll have the option in the Menu to toggle Repel's effect on or off. I would recommend doing one or the other, simply because of redundancy. Also as a bit of clean up, if you go with the Repel in Options Menu, you can now safely remove the `Options_Print` function from [engine/menus/options_menu.asm](../blob/engine/menus/options_meun.asm), as well as repurpose `wRepelEffect` for something else as it'll be unused.