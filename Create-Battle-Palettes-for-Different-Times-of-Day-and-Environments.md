In Generation II, the color palette of the overworld changes depending on the time of day, but this is not reflected in Battles. Here, we will learn how to make a Battle Palette for Night Battles, as well as provide the foundation for further Battle Palettes for environments such as Caves and Forests. Furthermore, this will allow the move Sunny Day to alter the current battle Palette to the Day Palette.

1. [Create some new wRAM Labels](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#1-create-some-new-wram-labels)

2. [Load the Time or Environment Value into wBattleTimeOfDay](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#2-load-the-time-or-environment-value-into-wbattletimeofday)

3. [Back up the Time and Weather values when activating the Stats Screen and display the correct palette.](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#3-back-up-the-time-and-weather-values-when-activating-the-stats-screen-and-display-the-correct-palette)

4. [Add a check to to reload the appropriate battle palette when weather fades](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#4-add-a-check-to-reload-the-appropriate-battle-palette-when-weather-fades)

5. [Create PALRGB constants](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#5-create-palrgb-constants)

6. [Edit LoadPalette_White_Col1_Col2_Black](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#6-edit-loadpalette_white_col1_col2_black)

7. [Mask Out R, G, and B and Edit Colors](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#7-mask-out-r-g-and-b-and-edit-colors)

8a. [Apply Palette to entire Battle Screen](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#8a-apply-palette-to-entire-battle-screen)

8b. [Retain the White Palette for Battle Textboxes](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#8b-retain-the-white-palette-for-battle-textboxes)

9. [Alter the Weather Move code to farcall _CGB_BattleColors](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#9-alter-the-weather-move-code-to-farcall-_cgb_battlecolors)

10. [Apply Palette Fix for Trainer Card screen, Pokemon PC, and Pokedex](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#10-apply-palette-fix-for-trainer-card-screen-pokemon-pc-and-pokedex)

11. [Move some wRAM Pack labels around](https://github.com/pret/pokecrystal/wiki/Create-Battle-Palettes-for-Different-Times-of-Day-and-Environments#11-move-some-wram-pack-labels-around)


## 1. Create some new wRAM Labels

Edit [ram/wram.asm](https://github.com/pret/pokecrystal/blob/master/ram/wram.asm):

```diff
 wMapTimeOfDay:: db
+wBattleTimeOfDay:: db
+wBattleTimeOfDayBackup:: db

-	ds 3
+       ds 1
```

Edit [ram/wram.asm](https://github.com/pret/pokecrystal/blob/master/ram/wram.asm) again, adding wBattleWeatherBackup below wBattleWeather. 

```diff
wBattleWeather::
; 00 normal
; 01 rain
; 02 sun
; 03 sandstorm
; 04 rain stopped
; 05 sunliight faded
; 06 sandstorm subsided
db

+wBattleWeatherBackup::
+   db 
```

We need these backup values to avoid even longer branching value checks. Ultimately these values will be used to return us to the correct battle palettes
for the corresponding time, environment or weather after returning from the Stats Screen when accessed in battle.

## 2. Load the Time or Environment Value into wBattleTimeOfDay

Edit [engine/battle/start_battle.asm](https://github.com/pret/pokecrystal/blob/master/engine/battle/start_battle.asm):

```diff
FindFirstAliveMonAndStartBattle:
+; First we do environment checks. Adapt this however you want. Since both Forests and Caves use the "CAVE" environment,
+; we'll do a check for the forest environment first. In this case, it's using Ilex Forest.
+
+	ld a, [wMapGroup]
+	ld b, a	
+	ld a, [wMapNumber]
+	ld c, a
+      call GetWorldMapLocation
+       cp LANDMARK_ILEX_FOREST
+       jr z, .forestpal
+
+      call GetMapEnvironment
+       cp DUNGEON
+       jr z, .indoorpal
+
+      call GetMapEnvironment  
+      cp INDOOR
+      jr z, .indoorpal
+
+      call GetMapEnvironment	  
+      cp CAVE
+      jr z, .cavepal
+	  
+ ; Now we check for the Time of Day 
+    ld a, [wTimeOfDay]
+	cp DAY_F
+    jr z, .daypal
+
+   ld a, [wTimeOfDay]
+	cp MORN_F
+    jr z, .daypal
+	
+    ld a, [wTimeOfDay]
+	cp NITE_F
+    jr z, .nightpal
+
+
+.indoorpal
+       ld a, 0
+	ld [wBattleTimeOfDay], a
+       jr .timeofdaypalset 
+	
+.cavepal
+     ld a, 2
+	ld [wBattleTimeOfDay], a	
+	jr .timeofdaypalset 
+
+.forestpal
+     ld a, 3
+	ld [wBattleTimeOfDay], a	
+	jr .timeofdaypalset 
+
+.daypal
+    ld a, 0
+	ld [wBattleTimeOfDay], a
+       jr .timeofdaypalset
+	   
+
+.nightpal
+    ld a, 1
+	ld [wBattleTimeOfDay], a
+	jr .timeofdaypalset 
+
+.timeofdaypalset
+	xor a
+	ldh [hMapAnims], a
+	call DelayFrame
+	ld b, PARTY_LENGTH
+	ld hl, wPartyMon1HP
+	ld de, PARTYMON_STRUCT_LENGTH - 1	
```

Then edit [engine/battle/core.asm](https://github.com/pret/pokecrystal/blob/master/engine/battle/core.asm):

```diff
 CleanUpBattleRAM:
	call BattleEnd_HandleRoamMons
	xor a
+       ld [wStatsScreenFlags], a
+	ld [wBattleTimeOfDay], a
+	ld [wBattleWeather], a
	ld [wLowHealthAlarm], a
```

Here, we are setting up for the Time of Day to be read at the start of battle, and loaded into our label. Day = 0, and Night = 1 in this example, with 2 and 3 being used for Cave and Forest palettes, and 0 being re-used for indoor maps. We also want to make sure the label is cleared at the end of the battle, as well as the Stats Screen Flags.


## 3. Back up the Time and Weather values when activating the Stats Screen and display the correct palette.

Go to [engine/pokemon/stats_screen.asm](https://github.com/pret/pokecrystal/blob/master/engine/pokemon/stats_screen.asm) and edit BattleStatsScreenInit and StatsScreenInit:

```diff
BattleStatsScreenInit:
+ ; Load current Battle Time of Day into Backup
+       ld a, [wBattleTimeOfDay] 
+	ld [wBattleTimeOfDayBackup], a
+
+ ; Load current Weather into Backup, 
+       ld a, [wBattleWeather]
+	ld [wBattleWeatherBackup], a
+	
+ ; Clear Weather and Time to 0, giving the stats screen the day palette.
+	ld a, 0
+	ld [wBattleTimeOfDay], a
+	
+	ld a, 0
+	ld [wBattleWeather], a
+		
	ld a, [wLinkMode]
	cp LINK_MOBILE
	jr nz, StatsScreenInit

	ld a, [wBattleMode]
	and a
	jr z, StatsScreenInit
	jr _MobileStatsScreenInit

StatsScreenInit:
+        xor a
+        ld [wBattleTimeOfDay], a
+        ld [wBattleWeather], a 
+	farcall _CGB_BattleColors
	ld hl, StatsScreenMain
	jr StatsScreenInit_gotaddress
```

Now edit `StatsScreen_Exit` in the same file, to call the appropriate palettes back from the backup upon exiting the menu.

```diff
StatsScreen_Exit:
	ld hl, wJumptableIndex
	set 7, [hl]
+        jp StatsScreen_Exit2
	ret

+StatsScreen_Exit2:
+  ld a, [wBattleTimeOfDayBackup]
+  ld [wBattleTimeOfDay], a
+
+  ld a, [wBattleWeatherBackup]
+  ld [wBattleWeather], a
```


## 4. Add a check to to reload the appropriate battle palette when weather fades.
Edit [engine/battle/core.asm](https://github.com/pret/pokecrystal/blob/master/engine/battle/core.asm):

First, edit `HandleWeather:`

```diff
HandleWeather:

		ld a, [wBattleWeather]
		cp WEATHER_NONE
		ret z
		
		ld hl, wWeatherCount
		dec [hl]
		jr nz, .continues
		jr z, .ended
		 
	.ended
		ld hl, .WeatherEndedMessages
		call .PrintWeatherMessage
		
+		farcall _CGB_BattleColors
+		ld a, 1
+		ld [hCGBPalUpdate], a
		
	xor a
	ld [wBattleWeather], a	
	ret
```

Then edit `HandleBetweenTurnEffects:` and `.CheckEnemyFirst`

```diff
	ldh a, [hSerialConnectionStatus]
	cp USING_EXTERNAL_CLOCK
	jr z, .CheckEnemyFirst
	call CheckFaint_PlayerThenEnemy
	ret c
	call HandleFutureSight
	call CheckFaint_PlayerThenEnemy
	ret c
	call HandleWeather
+	farcall _CGB_BattleColors
	call CheckFaint_PlayerThenEnemy
	ret c
	call HandleWrap
	call CheckFaint_PlayerThenEnemy
	ret c
	call HandlePerishSong
	call CheckFaint_PlayerThenEnemy
	ret c
	jr .NoMoreFaintingConditions

.CheckEnemyFirst:
	call CheckFaint_EnemyThenPlayer
	ret c
	call HandleFutureSight
	call CheckFaint_EnemyThenPlayer
	ret c
	call HandleWeather
+	farcall _CGB_BattleColors
	call CheckFaint_EnemyThenPlayer
	ret c
	call HandleWrap
	call CheckFaint_EnemyThenPlayer
	ret c
	call HandlePerishSong
	call CheckFaint_EnemyThenPlayer
	ret c
```
 NOTE: `farcall _CGB_BattleColors` doesn't request attrmap/pals update, only prepares them. You have to make sure to signal update by setting hCGBPalUpdate to 1 


## 5. Create new PALRGB_ constants
Create the desired battle background color palettes in [constants/gfx_constants.asm](https://github.com/pret/pokecrystal/blob/master/constants/gfx_constants.asm):

```diff
  DEF PALRGB_WHITE EQU palred 31 + palgreen 31 + palblue 31 ; $7fff
+ DEF PALRGB_NIGHT EQU palred 20 + palgreen 20 + palblue 31
+ DEF PALRGB_CAVE EQU palred 31 + palgreen 20 + palblue 20
+ DEF PALRGB_FOREST EQU palred 9 + palgreen 18 + palblue 20
```

This is the color that will replace the normal 'white' battle BG color. For night colors, we are taking half from red and green, and a bit less from blue. For Forest and Cave colors, I just fiddled with them for an approximate palette for proof of concept. Feel free to change these to whatever you like.

Remember! The white of your Pokemon and Trainer Sprites is transparent! Thus it will appear as whatever your background color is. Therefore, I recommend that you err on the lighter side of the shades you want. A light brown for caves, a light green/teal for forests, etc.  Then it will still be a visibly different palette without destroying the four-tone shading of your sprites.

In this way, the palette "suggests" an environment. 


## 6. Edit LoadPalette_White_Col1_Col2_Black

Edit LoadPalette_White_Col1_Col2_Black in [engine/gfx/color.asm](https://github.com/pret/pokecrystal/blob/master/engine/gfx/color.asm):

```diff
 LoadPalette_White_Col1_Col2_Black:
	ldh a, [rSVBK]
	push af
	ld a, BANK(wBGPals1)
	ldh [rSVBK], a

+; A double-check to see whether Stat Pages 1, 2 or 3 are active, to make sure that palettes stay consistent when switching between pages and Pokemon, 
+ set them to day palette to avoid graphical error. Assuming you added a fourth stats page, we skip the 0 check here due to the value's default state
+ being 0, which causes inconsistent battle palette loading when on particular tiles due to memory overlap, but that's handled by the Stats Screen 
+ initialization in the prior steps.
+
+ .StatsFlags
+        ld a, [wStatsScreenFlags]
+	cp 1
+	  jr z, .day
+	cp 2
+	  jr z, .day
+	cp 3
+         jr z, .day
+
+ ; Check whether the weather is Sunny (re: Sunny Day), set to day palette.	
+
+	ld a, [wBattleWeather]
+	cp WEATHER_SUN
+	jr z, .day
+
+	ld a, [wBattleTimeOfDay]
+       and a
+	jr z, .day
+	
+	ld a, [wBattleTimeOfDay]
+       cp 1
+	jr z, .night
+	
+	ld a, [wBattleTimeOfDay]
+       cp 2
+	jr z, .cave
+	
+	ld a, [wBattleTimeOfDay]
+       cp 3
+	jr z, .forest
+
+
+ ;  Below are the sections which call the correct colors, formatted into easily marked commented blocks, for easy recognition amongst the extended code, 
+ ;  which can be easily copy+pasted for your own custom palettes.
+
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;	NIGHT START
+.night
+;call background colors
+   ld a, LOW(PALRGB_NIGHT)
+	ld [de], a
+	inc de
+	ld a, HIGH(PALRGB_NIGHT)
+	ld [de], a
+	inc de
+	
+
+;call sprite colors
+	call .CheckBarPalette
+	jr z, .OriginalColors
+     call NightColors
+	ld c, 2 * PAL_COLOR_SIZE
+
+	jr .black
+	
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; NIGHT END
+
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; CAVE START
+.cave
+;call background colors
+   ld a, LOW(PALRGB_CAVE)
+	ld [de], a
+	inc de
+	ld a, HIGH(PALRGB_CAVE)
+	ld [de], a
+	inc de
+	
+
+;call sprite colors
+	call .CheckBarPalette
+	jr z, .OriginalColors
+       call CaveColors
+	ld c, 2 * PAL_COLOR_SIZE
+
+	jr .black
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; CAVE END
+
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; FOREST START
+.forest
+;call background colors
+   ld a, LOW(PALRGB_FOREST)
+	ld [de], a
+	inc de
+	ld a, HIGH(PALRGB_FOREST)
+	ld [de], a
+	inc de
+	
+
+;call sprite colors
+	call .CheckBarPalette
+	jr z, .OriginalColors
+       call ForestColors
+	ld c, 2 * PAL_COLOR_SIZE
+
+	jr .black
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; FOREST END
+
+;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; DAY START
+.day
+;call background colors
+	ld a, LOW(PALRGB_WHITE)
+	ld [de], a
+	inc de
+	ld a, HIGH(PALRGB_WHITE)
+	ld [de], a
+	inc de
+;call sprite colors    
+	ld c, 2 * PAL_COLOR_SIZE
+ 
+.OriginalColors
+	ld c, 2 * PAL_COLOR_SIZE
+
+.loop
+	ld a, [hli]
+	ld [de], a
+	inc de
+	dec c
+	jr nz, .loop
+
+.black
+	xor a
+	ld [de], a
+	inc de
+	ld [de], a
+	inc de
+
+	pop af
+	ldh [rSVBK], a
+	ret
+
+.CheckBarPalette
+	ld a, d
+	cp HIGH(wBGPals1 palette PAL_BATTLE_BG_ENEMY_HP color 1)
+	jr nz, .not_bar
+
+	ld a, e
+	cp LOW(wBGPals1 palette PAL_BATTLE_BG_ENEMY_HP color 1)
+	ret z
+	cp LOW(wBGPals1 palette PAL_BATTLE_BG_PLAYER_HP color 1)
+	ret z
+	cp LOW(wBGPals1 palette PAL_BATTLE_BG_EXP color 1)
+	ret

+.not_bar
+	or 1
+	ret

FillBoxCGB:
.row
	push bc
	push hl
```

Now, we are editing the function that loads the palettes. Add a check for our label, and if it does not pass the day check, it will fall through and begin to load our night, cave, forest color modifications. We also add a function CheckBarPalette to make sure the HP/EXP Bar palettes aren't affected by the environment change.

 Now comes the tricky part; dissecting and modifying the middle colors.


## 7. Mask Out R, G, and B and Edit Colors
Edit [engine/gfx/color.asm](https://github.com/pret/pokecrystal/blob/master/engine/gfx/color.asm) again to create NightColors: & NightColorSwap at the end of the file.

```diff
+NightColors:
+	call NightColorSwap
+	
+; b = gggrrrrr, c = 0bbbbbGG	
+.loop
+	ld a, b
+	ld [de], a
+	inc de
+	inc hl
+	
+	ld a, c
+       ld [de], a
+	inc de
+	inc hl
+	
+	call NightColorSwap
+	
+; b = gggrrrrr, c = 0bbbbbGG
+.loop2
+	ld a, b
+	ld [de], a
+	inc hl
+	inc de
+	
+	ld a, c
+	ld [de], a
+	inc hl
+	inc de
+	
+	ret
+	
+NightColorSwap:
+	push de
+	
+; red
+	ld a, [hl] ; gggrrrrr
+	and $1f ; 00011111 -> 000rrrrr
+	
+	ld e, a ; red in e
+	
+;green
+	ld a, [hli] ; gggrrrrr
+	and $e0 ; 11100000 -> ggg00000
+	ld b, a 
+	ld a, [hl] ; 0bbbbbGG
+	and 3 ; 00000011 -> 000000GG
+	or b ; 000000GG + ggg00000
+	swap a ; ggg0 00GG -> 00GGggg0
+	rrca ; 000GGggg
+	
+	ld d, a ; green in d
+
+;blue
+	ld a, [hld] ; 0bbbbbGG
+	and $7c ; 1111100 -> 0bbbbb00
+	
+	ld c, a ; blue in c
+
+;modify colors here
+	srl e ; 1/2 red
+	srl d ; 1/2 green
+
+; 3/4 blue	
+	ld a, c
+	rrca ; 1/2
+	ld b, a
+	rrca ; 1/4
+	add b ; 2/4 + 1/4 = 3/4
+	and %01111100 ; mask the blue bits
+	ld c, a
+
+;reassemble green
+	ld a, d
+	rlca ; 00GGggg0
+	swap a ; 00GG ggg0 -> ggg000GG
+	and $e0 ; 11100000 -> ggg00000
+	ld b, a
+	ld a, d
+	rlca ; 00GGggg0
+	swap a ; 00GG ggg0 -> ggg000GG
+	and 3 ; 00000011 -> 000000GG
+	ld d, a
+	
+;red in e, low green in b, high green in d, blue in c
+	ld a, e 
+	or b ; 000rrrrr + ggg00000
+	ld b, a ; gggrrrrr
+	ld a, d
+	or c ; 0bbbbb00 + 000000GG
+	ld c, a ; 0bbbbbGG
+	pop de
+	ret
```
Add Duplicate Checks for Cave Colors and Forest Colors:

```diff
CaveColors:
	call CaveColorSwap
	
; b = gggrrrrr, c = 0bbbbbGG	
.loop
	ld a, b
	ld [de], a
	inc de
	inc hl
	
	ld a, c
       ld [de], a
	inc de
	inc hl
	
	call CaveColorSwap
	
; b = gggrrrrr, c = 0bbbbbGG
.loop2
	ld a, b
	ld [de], a
	inc hl
	inc de
	
	ld a, c
	ld [de], a
	inc hl
	inc de
	
	ret
	
CaveColorSwap:   
	push de
	
; red
	ld a, [hl] ; gggrrrrr
	and $1f ; 00011111 -> 000rrrrr
	
	ld e, a ; red in e
	
;green
	ld a, [hli] ; gggrrrrr
	and $e0 ; 11100000 -> ggg00000
	ld b, a 
	ld a, [hl] ; 0bbbbbGG
	and 3 ; 00000011 -> 000000GG
	or b ; 000000GG + ggg00000
	swap a ; ggg0 00GG -> 00GGggg0+	rrca ; 000GGggg
	
	ld d, a ; green in d

;blue
	ld a, [hld] ; 0bbbbbGG
	and $7c ; 1111100 -> 0bbbbb00
	
	ld c, a ; blue in c

;modify colors here

    
	srl e ; 1/2 red
	srl d ; 1/2 green
        srl d ; 1/2 green
   
; 3/4 blue	
	ld a, c
	rrca ; 1/2
	ld b, a
	rrca ; 1/4
	add b ; 2/4 + 1/4 = 3/4
	and %01111100 ; mask the blue bits
	ld c, a

;reassemble green
	ld a, d
	rlca ; 00GGggg0
	swap a ; 00GG ggg0 -> ggg000GG
	and $e0 ; 11100000 -> ggg00000
	ld b, a
	ld a, d
	rlca ; 00GGggg0
	swap a ; 00GG ggg0 -> ggg000GG
	and 3 ; 00000011 -> 000000GG
	ld d, a
	
;red in e, low green in b, high green in d, blue in c
	ld a, e 
	or b ; 000rrrrr + ggg00000
	ld b, a ; gggrrrrr
	ld a, d
	or c ; 0bbbbb00 + 000000GG
	ld c, a ; 0bbbbbGG
	pop de
	ret
```


```diff
ForestColors:
	call ForestColorSwap
	
; b = gggrrrrr, c = 0bbbbbGG	
.loop
	ld a, b
	ld [de], a
	inc de
	inc hl
	
	ld a, c
       ld [de], a
	inc de
	inc hl
	
	call ForestColorSwap
	
; b = gggrrrrr, c = 0bbbbbGG
.loop2
	ld a, b
	ld [de], a
	inc hl
	inc de
	
	ld a, c
	ld [de], a
	inc hl
	inc de
	
	ret
	
ForestColorSwap: 
	push de
	
; red
	ld a, [hl] ; gggrrrrr
	and $1f ; 00011111 -> 000rrrrr
	
	ld e, a ; red in e
	
;green
	ld a, [hli] ; gggrrrrr
	and $e0 ; 11100000 -> ggg00000
	ld b, a 
	ld a, [hl] ; 0bbbbbGG
	and 3 ; 00000011 -> 000000GG
	or b ; 000000GG + ggg00000
	swap a ; ggg0 00GG -> 00GGggg0+	rrca ; 000GGggg
	
	ld d, a ; green in d

;blue
	ld a, [hld] ; 0bbbbbGG
	and $7c ; 1111100 -> 0bbbbb00
	
	ld c, a ; blue in c

;modify colors here

    
	srl e ; 1/2 red
	srl d ; 1/2 green
        srl d ; 1/2 green
   
	
; 3/4 blue	
	ld a, c
	rrca ; 1/2
	ld b, a
	rrca ; 1/4
	add b ; 2/4 + 1/4 = 3/4
	and %01111100 ; mask the blue bits
	ld c, a

;reassemble green
	ld a, d
	rlca ; 00GGggg0
	swap a ; 00GG ggg0 -> ggg000GG
	and $e0 ; 11100000 -> ggg00000
	ld b, a
	ld a, d
	rlca ; 00GGggg0
	swap a ; 00GG ggg0 -> ggg000GG
	and 3 ; 00000011 -> 000000GG
	ld d, a
	
;red in e, low green in b, high green in d, blue in c
	ld a, e 
	or b ; 000rrrrr + ggg00000
	ld b, a ; gggrrrrr
	ld a, d
	or c ; 0bbbbb00 + 000000GG
	ld c, a ; 0bbbbbGG
	pop de
	ret
```	

Each color is stored in two pairs, gggrrrrr and 0bbbbbGG. Since we want to modify the 3 RGB values individually, we need to mask out each color and store them in e, d, and c before we can adjust them. Then we must reassemble them before we finish.



## 8a. Apply Palette to Entire Battle Screen

Now you have multiple battle palettes for night, day, and environments -- but they only apply to the upper battle section of the screen! The lower text boxes still appear with a normal white palette. If you would rather the entire battle screen, including the Move Info textbox, use the new environmental palette, this can be achieved with the following changes.

Alter the file - [engine/gfx/cgb_layouts.asm](https://github.com/pret/pokecrystal/blob/master/engine/gfx/cgb_layouts.asm)

```diff
_CGB_FinishBattleScreenLayout:
       ....
       call FillBoxCGB
       hlcoord 0, 12, wAttrmap
       ld bc, 6 * SCREEN_WIDTH
-      ld a, PAL_BATTLE_BG_TEXT
+      ld a, PAL_BATTLE_BG_PLAYER
       call ByteFill
```

This assigns the player's battle palette to the bottom six rows of the screen, matching the environmental palette used above them.

And also the file - [home/text.asm](https://github.com/pret/pokecrystal/blob/master/home/text.asm)

```diff
TextboxPalette::
; Fill text box width c height b at hl with pal 7
	ld de, wAttrmap - wTilemap
	add hl, de
	inc b
	inc b
	inc c
	inc c
+	ld a, [wBattleMode]
+	and a
+	jr nz, .battle
 	ld a, PAL_BG_TEXT
+	jr .col
+.battle
+	ld a, PAL_BATTLE_BG_PLAYER
.col
	push bc
	push hl
```

This assigns the player's battle palette to textboxes drawn during battle, whilst retaining the normal text palette outside of battle. The Move Info textbox will also blend in with the environmental colours when selecting a move.


## 8b. Retain the White Palette for Battle Textboxes

Now you have multiple battle palettes for night, day, and environments -- but what if you would rather retain the original white palette for the battle textboxes? The lower textboxes already use the normal white palette, however, the Move Info textbox, YES/NO menus and level-up stats window appear on different areas of the screen and consequently take on the environmental palettes assigned to those areas.

This can be resolved by temporarily assigning the white palette to these areas when the respective windows are displayed, and restoring the environmental palettes when they are closed.

This is an alternative to applying the environmental palette to the entire battle screen. You do not need to make the changes to `TextboxPalette` in `home/text.asm` described in that method. If you have already made those changes, revert them so that `TextboxPalette` simply loads `PAL_BG_TEXT`.

### 1. Retain the White Palette for the Lower Textboxes

In the file - [engine/gfx/cgb_layouts.asm](https://github.com/pret/pokecrystal/blob/master/engine/gfx/cgb_layouts.asm)

Ensure that the bottom six rows of the battle screen are still assigned `PAL_BATTLE_BG_TEXT`. If you have already applied the environmental palette to the entire battle screen, revert the following change:

```diff
_CGB_FinishBattleScreenLayout:
       ....
       call FillBoxCGB
       hlcoord 0, 12, wAttrmap
       ld bc, 6 * SCREEN_WIDTH
-      ld a, PAL_BATTLE_BG_PLAYER
+      ld a, PAL_BATTLE_BG_TEXT
       call ByteFill
```

At the end of `_CGB_FinishBattleScreenLayout`, replace the call to `ApplyAttrmap` with the following:

```diff
-      call ApplyAttrmap
+      farcall HDMATransferAttrmapAndTilemapToWRAMBank3
       ret
```

This allows both the tilemap and attribute map to be updated together, rather than applying the palette independently of the graphics.

### 2. Apply the White Palette to the Move Info Textbox

In the same file, add the following routine immediately after `_CGB_FinishBattleScreenLayout`, following its `ret` instruction:

```asm
ApplyMoveInfoPalette:
	hlcoord 0, 8, wAttrmap
	lb bc, 5, 11
	ld a, PAL_BATTLE_BG_TEXT
	call FillBoxCGB
	farcall HDMATransferAttrmapAndTilemapToWRAMBank3
	ret
```

Much like the palette assignment for the bottom six rows, this assigns the white palette to a specific portion of the battle screen. The Move Info textbox begins at coordinates (0, 8) and occupies a rectangle 5 tiles high and 11 tiles wide, including its borders.

`FillBoxCGB` allows us to fill this rectangle without affecting the remainder of the screen, whilst `HDMATransferAttrmapAndTilemapToWRAMBank3` updates both the textbox graphics and their palette assignments.

### 3. Apply and Restore the Palette When Selecting FIGHT

Alter the file - [engine/battle/core.asm](https://github.com/pret/pokecrystal/blob/master/engine/battle/core.asm)

Within `MoveSelectionScreen`, locate `.battle_player_moves` and add the following:

```diff
.battle_player_moves
       call MoveInfoBox
+      farcall ApplyMoveInfoPalette
       ld a, [wSwappingMove]
```

By applying the palette after `MoveInfoBox` has drawn the textbox, we avoid temporarily discolouring the player's Pokémon before the textbox appears.

Next, find the following call to `MoveSelectionScreen` in the player's battle action handling code:

```diff
       call MoveSelectionScreen
       push af
       call SafeLoadTempTilemapToTilemap
+      farcall _CGB_FinishBattleScreenLayout
       call UpdateBattleHuds
```

Once a move has been selected, or the B button has been pressed to return to the battle menu, `_CGB_FinishBattleScreenLayout` restores the original battle screen palette assignments alongside the restored tilemap.

The Move Info textbox will now appear with the normal white palette whilst the FIGHT menu is open, without permanently altering the environmental palette of the player's Pokémon or the surrounding battle screen.

<img width="402" height="400" alt="image" src="https://github.com/user-attachments/assets/91aac807-4a8c-462d-9483-1f037fcbe475" />

### 4. Retain the White Palette for YES/NO Menus

You may have noticed that the YES/NO menus displayed during battle, such as when prompted to change Pokémon after defeating an opponent's Pokémon, also take on the environmental palette.

Unlike the Move Info textbox, these menus already utilise a window backup system which preserves both the tilemap and attribute map of the area occupied by the menu. As such, we do not need to specify any additional coordinates or manually restore the environmental palette.

Alter the file - [home/menu.asm](https://github.com/pret/pokecrystal/blob/master/home/menu.asm)

First, add the following routine:

```asm
ApplyMenuTilemap:
	ld a, [wBattleMode]
	and a
	jp z, ApplyTilemap
	farcall HDMATransferAttrmapAndTilemapToWRAMBank3
	ret
```

This routine checks whether a battle is currently taking place by using the existing `wBattleMode` variable.

Outside of battle, the routine jumps directly to `ApplyTilemap`, retaining the original behaviour of the menu system. During battle, it instead updates both the tilemap and attribute map, allowing the white palette to be displayed alongside the menu graphics.

Next, locate `VerticalMenu` and make the following change:

```diff
VerticalMenu::
	xor a
	ldh [hBGMapMode], a
	call MenuBox
	call UpdateSprites
	call PlaceVerticalMenuItems
-	call ApplyTilemap
+	call ApplyMenuTilemap
	call CopyMenuData
	ld a, [wMenuDataFlags]
```

`MenuBox` already assigns the normal text palette to the area occupied by the menu. By updating both maps during battle, these palette assignments are reflected on the screen alongside the menu graphics.

Next, locate `CloseWindow` in the same file and make the following change:

```diff
CloseWindow::
	push af
	call ExitMenu
-	call ApplyTilemap
+	call ApplyMenuTilemap
	call UpdateSprites
	pop af
	ret
```

When the menu is closed, `ExitMenu` restores the original tiles and palette assignments from the window backup. Calling `ApplyMenuTilemap` ensures that both are updated during battle, restoring the environmental palette alongside the original battle graphics.

#### Conserving Space in ROM0

As space in ROM0 is limited, we use a shared routine to avoid duplicating the battle mode check and HDMA call in both `VerticalMenu` and `CloseWindow`.

Replacing the existing calls to `ApplyTilemap` with calls to `ApplyMenuTilemap` does not increase the size of either routine. The additional logic is stored only once, reducing the overall space required.

This preserves the original menu functionality outside of battle, whilst ensuring that both the tilemap and attribute map are updated during battle, without requiring any additional WRAM variables.

<img width="402" height="400" alt="image" src="https://github.com/user-attachments/assets/ee7b6294-1e7b-48c4-bb83-b2bd8beb86c8" />

### 5. Retain the White Palette for the Level-Up Stats Window

The stats window displayed when a Pokémon levels up also occupies an area of the battle screen assigned to the environmental palettes.

Much like the YES/NO menus, the `Textbox` routine already assigns the normal text palette to the area occupied by the window. However, we need to update both the tilemap and attribute map when displaying the window, and restore the original battle screen palette assignments when it is closed.

As space within Battle Core is limited, we can relocate the existing code responsible for displaying the stats window into a separate routine, incorporating the necessary palette updates whilst freeing up additional space within Battle Core.

In the file - [engine/gfx/cgb_layouts.asm](https://github.com/pret/pokecrystal/blob/master/engine/gfx/cgb_layouts.asm)

Add the following routine immediately after `ApplyMoveInfoPalette`, following its `ret` instruction:

```asm
DisplayLevelUpStatsWindow:
	xor a ; PARTYMON
	ld [wMonType], a
	predef CopyMonToTempMon
	hlcoord 9, 0
	ld b, 10
	ld c, 9
	call Textbox
	hlcoord 11, 1
	ld bc, 4
	predef PrintTempMonStats
	farcall HDMATransferAttrmapAndTilemapToWRAMBank3
	ld c, 30
	call DelayFrames
	call WaitPressAorB_BlinkCursor
	call SafeLoadTempTilemapToTilemap
	jp _CGB_FinishBattleScreenLayout
```

Once the textbox and its contents have been drawn, `HDMATransferAttrmapAndTilemapToWRAMBank3` updates both maps, allowing the stats window to appear with the normal white palette.

When the player dismisses the window, `SafeLoadTempTilemapToTilemap` restores the original battle graphics, whilst `_CGB_FinishBattleScreenLayout` restores the original battle screen palette assignments.

Next, alter the file - [engine/battle/core.asm](https://github.com/pret/pokecrystal/blob/master/engine/battle/core.asm)

Locate `.skip_exp_bar_animation` and make the following changes:

```diff
.skip_exp_bar_animation
-	xor a ; PARTYMON
-	ld [wMonType], a
-	predef CopyMonToTempMon
-	hlcoord 9, 0
-	ld b, 10
-	ld c, 9
-	call Textbox
-	hlcoord 11, 1
-	ld bc, 4
-	predef PrintTempMonStats
-	ld c, 30
-	call DelayFrames
-	call WaitPressAorB_BlinkCursor
-	call SafeLoadTempTilemapToTilemap
+	farcall DisplayLevelUpStatsWindow
	xor a ; PARTYMON
	ld [wMonType], a
```

By replacing the original sequence with a single `farcall`, we reduce the amount of space required within Battle Core, whilst incorporating the additional palette updates without consuming any additional space in ROM0 or requiring any new WRAM variables.

You should now have environmental palettes throughout the battle screen whilst retaining the original white palette for the battle textboxes, Move Info textbox, YES/NO menus and level-up stats window.

<img width="402" height="400" alt="image" src="https://github.com/user-attachments/assets/509d8bf7-cc5e-43c5-a2a2-747202ffaadd" />


## 9. Alter the Weather Move code to farcall _CGB_BattleColors
Go to [engine/battle/move_effects](https://github.com/pret/pokecrystal/blob/master/engine/battle/move_effects) and find 'sunny_day.asm', 'sandstorm.asm', and 'rain_dance.asm' (as well as the files for any custom weather effects you've added), and simply add `farcall _CGB_BattleColors` just before `call AnimateCurrentMove` as seen below in the example for Sunny Day:

```diff
BattleCommand_StartSun:
	ld a, WEATHER_SUN
	ld [wBattleWeather], a
	ld a, 5
	ld [wWeatherCount], a
+	farcall _CGB_BattleColors
	call AnimateCurrentMove
	ld hl, SunGotBrightText
	jp StdBattleTextbox
```
This simply makes sure that the correct battle palette is refreshed when you use a weather move, which in this case due to weather checks shown previously in this tutorial, is the usual white Day palette used for normal day battles. 

Thus, if you use the move Sunny Day in a cave, a forest, or at night-time, the palette will transition to white as the move Sunny Day animates.

Likewise, when Sunny Day fades, or a different weather move is used that cancels out Sunny Day, the battle palette will return to whatever palette is appropriate for the environment, be that day, night, cave or forest.


## 10. Apply Palette Fix for Trainer Card screen, Pokemon PC, and Pokedex:

This is similar to what we did in Step 3. When accessing the Pokémon PC to deposit/withdraw Pokemon, and the Trainer Card page, we clear the current wBattleWeather and wBattleTimeOfDay. This ensures that it doesn't ever accidentally load an incorrect battle palette in place of the standard white one. This doesn't really have any negative effects, since wBattleWeather and wBattleTimeOfDay should be 0 anyway when outside of battle. The reason it may not be, is due to shared values in wRAM somewhere being impacted by an unrelated value, but this will fix that.

First, open [engine/gfx/cgb_layouts.asm](https://github.com/pret/pokecrystal/blob/master/engine/gfx/cgb_layouts.asm). Find `_CGB_TrainerCard:` and make the following changes:

```diff
_CGB_TrainerCard:
+       xor a
+	ld [wBattleWeather], a
+	ld [wBattleTimeOfDay], a
	ld de, wBGPals1
	xor a ; CHRIS
	call GetTrainerPalettePointer
	call LoadPalette_White_Col1_Col2_Black
	ld a, FALKNER ; KRIS
	call GetTrainerPalettePointer
        ...
```

In the same file, find `_CGB_BillsPC` and go down to `.GetMonPalette`. Make the following changes.

```diff
.GetMonPalette:
	ld bc, wTempMonDVs
	call GetPlayerOrMonPalettePointer
+	xor a
+       ld [wBattleWeather], a
+	ld [wBattleTimeOfDay], a
	call LoadPalette_White_Col1_Col2_Black
```

Now open [engine/pokedex/new_pokedex_entry.asm](https://github.com/pret/pokecrystal/blob/master/engine/pokedex/new_pokedex_entry.asm) and just add the same thing to the start of the file:

```diff
NewPokedexEntry:
+	xor a
+	ld [wBattleWeather], a
+	ld [wBattleTimeOfDay], a
	ldh a, [hMapAnims]
	push af
	xor a
	ldh [hMapAnims], a
	call LowVolume
        ...
```

## 11. Move some wRAM Pack labels around:

If you've built your ROM already, you may have noticed that exiting the Pack Menu in battle on certain pages will seemingly fail the Battle Palette check, while exiting on other pages will correctly restore it. This is a side effect of `wStatsScreenFlags` being in the same UNION in WRAM0 as `wPackJumptableIndex`, `wCurPocket`, and `wPackUsedItem`, meaning it shares the same initial address as other labels, so the game misreads the value and sets the palette to the white Day palette as if you were on the Stats Screen.

So, we just move those three labels to a different location outside of that UNION. Depending on how much you've added to your hack, you might need to do some experimenting with the best location to move them to, lest you overflow WRAM0, but I don't see any issue so far of just moving those three labels to WRAM1 instead.

Go to [ram/wram.asm](https://github.com/pret/pokecrystal/blob/master/ram/wram.asm), find `SECTION "WRAM 1", WRAMX`, and just add your three labels below it, making sure to remove them from their original UNION.

```diff
SECTION "WRAM 1", WRAMX
+ ; pack
+ wPackJumptableIndex:: db
+ wCurPocket:: db
+ wPackUsedItem:: db
```


There! Now you should have a functional and modular battle palette system which doesn't impact displaying correct palettes elsewhere.


![Screenshot from 2024-02-26 21-20-51](https://github.com/pret/pokecrystal/assets/86215864/5b7cf42f-89e7-490e-aec9-0b7f69571459)
![Screenshot from 2024-02-26 21-26-45](https://github.com/pret/pokecrystal/assets/86215864/a18b653d-f319-4c67-856d-d01c6b13d296)
<img width="402" height="400" alt="image" src="https://github.com/user-attachments/assets/f2ecaae8-79c5-48af-a083-2f77d364a206" />
<img width="402" height="400" alt="image" src="https://github.com/user-attachments/assets/45f7ed07-6115-49b4-b10b-e3669af55095" />



