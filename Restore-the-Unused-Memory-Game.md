Crystal Version had hidden within its code an unused memory card game that wasn't quite finished. Luckily it is close enough to finished that we can fix it up and use it in our games!

## Contents

* [1. Make the game playable](#1-Make-the-game-playable)
  * [1.1. Make the game accessible](#11-make-the-game-accessible)
  * [1.2. Make the game work](#12-make-the-game-work)
  * [1.3. Make the game quittable](#13-make-the-game-quittable)
* [2. Cleaning things up](#2-cleaning-things-up)
  * [2.1. Untranslated text](#21-untranslated-text)
  * [2.1. Fixing the cursor](#22-fixing-the-cursor)


***

## 1. Make the game playable
### 1.1. Make the game accessible
The first step is to give the developer (and eventually the player) a way to access the game. Let's add it into the Goldenrod Game Corner for now.

Edit [maps/GoldenrodGameCorner.asm](../blob/master/maps/GoldenrodGameCorner.asm):

```diff
...
GoldenrodGameCornerCardFlipMachineScript:
	...
	end

+GoldenrodGameCornerMemoryGameScript:
+	reanchormap
+	special UnusedMemoryGame
+	closetext
+	end

GoldenrodGameCornerPrizeVendorIntroText:
	text "Welcome!"
...
GoldenrodGameCorner_MapEvents:
...
	def_coord_events

	def_bg_events
+	bg_event  0, 11, BGEVENT_READ, GoldenrodGameCornerMemoryGameScript
	bg_event  6,  6, BGEVENT_READ, GoldenrodGameCornerSlotsMachineScript
...
```

Now you can access the minigame by interacting with this plant here! Aweso- ... Oh, dear.

<img width="320" height="144" alt="image" src="https://github.com/user-attachments/assets/354d5720-3897-4bc0-b2a2-1be96ac86b63" />

***
### 1.2. Make the game work
Well, it looks like we have more work to do. There's a mistake in the routine responsible for setting up the game.

Edit [engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
MemoryGame_SampleTilePlacement:
...
	jr nz, .loop
	ld [hl], c
-	dec b
+	dec c
	jr nz, .loop
	pop hl
	inc hl
	ret
...
```
<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/b9c73b04-7fa3-4f43-93fe-d2e4820a1a1f" />

Ah, that's better. The game is now playable.

***
### 1.3. Make the game quittable
But there's no way to exit. The player is stuck playing forever. A routine exists to ask the player if they'd like to continue, but the code for it is missing and just restarts the game instead. Let's fix that. We can make use of some of the strings from the other Game Corner games to help us.

Edit [engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
.AskPlayAgain:
-	call UnusedCursor_InterpretJoypad_AnimateCursor
+	ld hl, .SlotsPlayAgainText
+	call PrintText
+	call YesNoBox
	jr nc, .restart
	ld hl, wJumptableIndex
	set JUMPTABLE_EXIT_F, [hl]
	ret

.restart
	xor a
	ld [wJumptableIndex], a
	ret

+.SlotsPlayAgainText
+	text_far _SlotsPlayAgainText
+	text_end
...
```
And now the player can exit after they run out of turns! Technically the minigame is ready to be added to your game without causing any issues. But it looks terrible and doesn't play very well.

<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/3c6e2223-1b2c-4b0f-8fbc-7633b456ff8b" />

***
## 2. Cleaning things up
Now we have a working game, let's smooth out some of the rough parts.

***
### 2.1. Untranslated text
The most obvious thing upon opening the game is the glitched text in the top corners. The text in the top left indicates that any cards that appear next to it are matches you've made. This is pretty obvious and probably doesn't need a label. The text in the top right is a counter for how many turns you have left. There's also that awkward empty text box at the bottom. Let's fix this up.


Again edit [engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
.CheckTriesRemaining:
-	ld a, [wMemoryGameNumberTriesRemaining]
-	hlcoord 17, 0
-	add '0'
-	ld [hl], a
	ld hl, wMemoryGameNumberTriesRemaining
	ld a, [hl]
	and a
	jr nz, .next_try
...
.next_try
+	push hl
+	ld hl, CardFlipChooseACardText
+	call PrintText
+	call MemoryGame_PrintTries
+	pop hl
	dec [hl]
...
MemoryGame_CheckMatch:
...
.find_empty_slot
	ld a, [hli]
	...
	inc [hl]
	inc [hl]
	ld d, 0
-	hlcoord 5, 0
+	hlcoord 0, 0
	add hl, de
	call MemoryGame_PlaceCard
	ld hl, .VictoryText
	call PrintText
+	call MemoryGame_PrintTries
+	call WaitPressAorB_BlinkCursor
	ret

.no_match
	xor a
	...
	ld hl, MemoryGameDarnText
	call PrintText
+	call MemoryGame_PrintTries
+	call WaitPressAorB_BlinkCursor
	ret
...

MemoryGame_InitStrings:
	hlcoord 0, 0
	ld bc, SCREEN_AREA
	ld a, $1
	call ByteFill
-	hlcoord 0, 0
-	ld de, .japstr1
-	call PlaceString
-	hlcoord 15, 0
-	ld de, .japstr2
-	call PlaceString
-	ld hl, .dummy_text
-	call PrintText
	ret

-.dummy_text
-	db "@"
-.japstr1
-	db "とったもの@"
-.japstr2
-	db "あと　かい@"
+CardFlipChooseACardText:
+	text_far _CardFlipChooseACardText
+	text_end
+
+MemoryGame_PrintTries:
+	hlcoord 9, 15
+	lb bc, 1, 9
+	call Textbox
+	hlcoord 10, 16
+	ld de, .turns_text
+	call PlaceString
+	hlcoord 17, 16
+	ld de, wMemoryGameNumberTriesRemaining
+	lb bc, PRINTNUM_LEADINGZEROS | 1, 2
+	call PrintNum
+	ret
+
+.turns_text:
+	db "TRIES@"
...
```
<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/0eec19ed-29a9-4c0f-8e5f-b860bd58b211" />

Much better. `MemoryGame_PrintTries` is intended to look like the "COIN" indicator box from the card flip game.

***
### 2.2. Fixing the cursor
Now it's time to fix that glitchy blob that's supposed to be a cursor. The problem is the memory being used for the graphic isn't graphical data, it's reading the card flip game's code and interpreting it as a graphic, so it's a glitchy mess. We'll borrow the arrow graphic from the PokéGear.

Again edit [engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
.LoadGFXAndPals:
	...
	call Decompress
-	ld hl, MemoryGameGFX
+	ld hl, MemoryGameCursorLZ
	ld de, vTiles0 tile $00
	ld bc, 4 tiles
-	ld a, BANK(MemoryGameGFX)
-	call FarCopyBytes
+	ld a, BANK(MemoryGameCursorLZ)
+	call Decompress
	ld a, SPRITE_ANIM_DICT_ARROW_CURSOR
...
MemoryGameLZ:
INCBIN "gfx/memory_game/memory_game.2bpp.lz"
+
+MemoryGameCursorLZ:
+INCBIN "gfx/pokegear/pokegear_sprites.2bpp.lz"
```
<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/8094e0f5-64d0-4700-b80f-3d8dec4c150d" />

Now we've got a nice pretty arrow.

TODO: Polishing up gameplay and setting up rewards for winning