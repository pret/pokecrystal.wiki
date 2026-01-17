Crystal Version had hidden within its code an unused memory card game that wasn't quite finished. Luckily it is close enough to finished that we can fix it up and use it in our games!

## Contents

* [1. Make the game playable](#1-Make-the-game-playable)
  * [1.1. Make the game accessible](#11-make-the-game-accessible)
  * [1.2. Make the game work](#12-make-the-game-work)
  * [1.3. Make the game quittable](#13-make-the-game-quittable)
* [2. Cleaning things up](#2-cleaning-things-up)
  * [2.1. Untranslated text](#21-untranslated-text)
  * [2.1. Fixing the cursor](#22-fixing-the-cursor)
* [3. Improving the Gameplay](#3-improving-the-gameplay)
  * [3.1. Player can move the cursor at the wrong times](#31-player-can-move-the-cursor-at-the-wrong-times)
  * [3.2. Don't Hide Cards After a Try](#32-Dont-hide-cards-after-a-try)
  * [3.3. Don't Deduct a Try For a Match](#33-dont-deduct-a-try-for-a-match)
  * [3.4. Add a "Game Over" Message](#34-add-a-game-over-message)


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
And now the player can exit after they run out of tries! Technically the minigame is ready to be added to your game without causing any issues. But it looks terrible and doesn't play very well.

<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/3c6e2223-1b2c-4b0f-8fbc-7633b456ff8b" />

***
## 2. Cleaning things up
Now we have a working game, let's make it look pretty.

***
### 2.1. Untranslated text
The most obvious thing upon opening the game is the glitched text in the top corners. The text in the top left indicates that any cards that appear next to it are matches you've made. This is pretty obvious and probably doesn't need a label. The text in the top right is a counter for how many tries you have left. There's also that awkward empty text box at the bottom. Let's fix this up.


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
+	ld de, .tries_text
+	call PlaceString
+	hlcoord 17, 16
+	ld de, wMemoryGameNumberTriesRemaining
+	lb bc, PRINTNUM_LEADINGZEROS | 1, 2
+	call PrintNum
+	ret
+
+.tries_text:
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

***
## 3. Improving the Gameplay
We've taken care of the problems with untranslated strings and cleaned up the interface. Now it's time for some quality of life improvements.

Unless otherwise noted, anything in this list is totally optional and it is up to you as a developer if you want to implement it.

***
### 3.1. Player can move the cursor at the wrong times
The player moves the cursor to select a card, but there are times when the player shouldn't be able to move it (like after two cards are selected). There is only one time when the player should be able to move it, when they're selecting a card. Luckily, we can deal with this by disallowing cursor movement based on what phase the game is in, which is determined by the jumptable value. The cursor movement logic already partially handles this, but it is incomplete. Let's fix it.

[engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
MemoryGame_InterpretJoypad_AnimateCursor:
	ld a, [wJumptableIndex]
+	cp $3
+	jr c, .quit
+	cp $6
+	ret z
	cp $7
	jr nc, .quit
	call JoyTextDelay
...
```
This will ensure the cursor does not move if we're in a state when they player cannot select a card.

***
### 3.2. Don't Hide Cards After a Try
This is a minor complaint, but after you fail to find a match, the game hides the two cards and prints "Darn". We can make the game show the cards until the player presses "A" to proceed to the next try instead.

[engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
.no_match
+	ld hl, MemoryGameDarnText
+	call PrintText
+	call MemoryGame_PrintTries
+	call WaitPressAorB_BlinkCursor
+
	xor a
	ld [wMemoryGameLastCardPicked], a

	ld a, [wMemoryGameCard1Location]
	call MemoryGame_Card2Coord
	call MemoryGame_PlaceCard

	ld a, [wMemoryGameCard2Location]
	call MemoryGame_Card2Coord
	call MemoryGame_PlaceCard
-
-	ld hl, MemoryGameDarnText
-	call PrintText
-	call MemoryGame_PrintTries
-	call WaitPressAorB_BlinkCursor
	ret
...
```
<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/3dcddccf-7325-4888-8277-db7c8cd25d02" />

Now we see a bit longer what the cards are. They will be hidden again after the player proceeds.

***
### 3.3. Don't Deduct a Try For a Match
Five tries isn't a lot, and there are 45 cards on the board. Let's give the player more time to clear some cards! We'll do this by rewarding good gameplay and not using up a try when a match is found.

[engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
MemoryGame_CheckMatch:
	ld hl, wMemoryGameCard1
	ld a, [hli]
	cp [hl]
	jr nz, .no_match
+
+	ld hl, wMemoryGameNumberTriesRemaining
+	inc [hl]

	ld a, [wMemoryGameCard1Location]
...
MemoryGame_CheckMatch:
...
.find_empty_slot
	ld a, [hli]
	...
	inc [hl]
-	inc [hl]
	ld d, 0
	hlcoord 0, 0
...
```
Since the player might now be able to make more than five matches (or in fact 10 matches), we'll increase the space at the top of the screen from 10 matches to 19. This is fine because it looks like the cards are simply lying on top of each other.

<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/745d63d6-576e-4cc0-8158-a97254c6f51f" />


***
### 3.4. Add a "Game Over" Message
Let's let the player know specifically when the game has finished. This will also remove an unnecessary "A press" required before revealing all the cards.

[data/text/common_2.asm](../blob/master/data/text/common_2.asm):
```diff
...
_MemoryGameDarnText::
	text "Darn…"
	done

+_MemoryGameGameOverText::
+	text "Game over!"
+	done
+
_StartMenuContestEndText::
...
```

[engine/games/memory_game.asm](../blob/master/engine/games/memory_game.asm):
```diff
...
.CheckTriesRemaining:
	ld hl, wMemoryGameNumberTriesRemaining
	ld a, [hl]
	and a
	jr nz, .next_try
+	ld hl, MemoryGameGameOverText
+	call PrintText
	ld a, $7
	ld [wJumptableIndex], a
	ret
...
.RevealAll:
-	ldh a, [hJoypadPressed]
-	and PAD_A
-	ret z
	xor a
	ld [wMemoryGameCounter], a
.RevelationLoop:
...
MemoryGameDarnText:
	text_far _MemoryGameDarnText
	text_end

+MemoryGameGameOverText:
+	text_far _MemoryGameGameOverText
+	text_end
+
MemoryGame_InitBoard:
...
```
<img width="160" height="144" alt="image" src="https://github.com/user-attachments/assets/1e48ed84-0511-4e03-a1f9-0f2f25bcf96f" />

TODO: Set up rewards