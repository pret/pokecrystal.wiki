# Converting Imperial to Metric Units

This guide explains how to convert the Pokédex height and weight display from imperial units (feet/inches, pounds) to metric units (meters, kilograms).

## Overview

| Attribute | Original (English) | Converted (Metric) | Storage Format |
|-----------|-------------------|-------------------|----------------|
| Height | Feet and inches (e.g., 5'07") | Meters (e.g., 1.7m) | Decimeters (÷10 = meters) |
| Weight | Pounds (e.g., 200 lbs) | Kilograms (e.g., 90.5kg) | Hectograms (÷10 = kilograms) |
---


### 1. Update Pokédex Data Entries
Location: `data/pokemon/dex_entries/*.asm` (all 251 files)
Each PokéDEX entry stores height and weight as a `dw` (define word) directive. Convert the values:

```diff
-	db "MOUSE@" ; species name
-	dw 104, 132 ; height (1'04" = 1*12+4 = 16 inches), weight (13.2 lbs * 10)
+	db "MOUSE@" ; species name
+	dw 4, 60 ; height (0.4m = 4 decimeters), weight (6.0kg = 60 hectograms)
```

Conversion formulas:

- Height: inches × 0.254 = decimeters (round to nearest integer)
- Weight: pounds × 0.453592 = kilograms, then × 10 = hectograms (round to nearest integer)

Examples:
| Pokémon | Imperial | Metric | Stored Value |
|---------|----------|--------|--------------|
| Pikachu | 1'04" / 13 lbs | 0.4m / 6kg | dw 4, 60 |
| Charizard | 5'07" / 200 lbs | 1.7m / 90.5kg | dw 17, 905 |
| Snorlax | 6'11" / 1014 lbs | 2.1m / 460kg | dw 21, 4600 |
| Onix | 28'10" / 463 lbs | 8.8m / 210kg | dw 88, 2100 |
---

### 2. Update Display Labels
Location: `engine/pokedex/pokedex.asm` (around line 1173-1176)
Original:

```diff
.Height:
-	db "HT    ′  ″", -1
.Weight:
-	db "WT      lb", -1
.Height:
+	db "HT    . ", $5e, -1 ; HT X.Xm (metric) - $5e is "m" glyph
.Weight:
+	db "WT    . ", $5f, -1 ; WT XXX.Xkg (metric) - $5f is "kg" glyph
```

Notes:
- `$5e` displays the "m" (meter) unit glyph
- `$5f` displays the "kg" (kilogram) unit glyph
- The `.` is the decimal point position
- Spaces reserve room for the numeric digits
---

### 3. Update Number Printing Format
Location: `engine/pokedex/pokedex_2.asm` (around line 100-170)
This code handles displaying height and weight values with proper decimal formatting.
Original (Imperial - feet/inches):

```asm
; Height printing (feet'inches" format)
	hlcoord 12, 7
	lb bc, 1, 2
	call PrintNum
	...
; Weight printing (pounds format)
	hlcoord 11, 9
	lb bc, 2, 5
	call PrintNum
```

Converted (Metric):

```asm
.caught
; Get the height of the Pokemon.
	ld a, [wCurPartySpecies]
	ld [wCurSpecies], a
	inc hl
	ld a, b
	push af
	push hl
	call GetFarWord
	ld d, l
	ld e, h
	pop hl
	inc hl
	inc hl
	ld a, d
	or e
	jr z, .skip_height
	push hl
	push de
; Print the height in metric (decimeters), with 1 digit before decimal point
	ld hl, sp+0
	ld d, h
	ld e, l
	hlcoord 14, 7
	lb bc, 2, (1 << 4) | 2   ; 2-byte value, 1 digit before decimal, 2 total digits
	call PrintNum
	pop af
	pop hl
.skip_height
	pop af
	push af
	inc hl
	push hl
	dec hl
	call GetFarWord
	ld d, l
	ld e, h
	ld a, e
	or d
	jr z, .skip_weight
	push de
; Print the weight in metric (hectograms), with 3 digits before decimal point
	ld hl, sp+0
	ld d, h
	ld e, l
	hlcoord 12, 9
	lb bc, 2, (3 << 4) | 4   ; 2-byte value, 3 digits before decimal, 4 total digits
	call PrintNum
	pop de
.skip_weight
```

`PrintNum` format parameter:

- `lb bc, 2, (X << 4) | Y` where:
  - `2` = 2-byte (word) value
  - `X` = digits before decimal point
  - `Y` = total digits to display

For "not caught" placeholder:

```asm
; Not caught - display ?.? for height and weight
	ld a, '?'
	hlcoord 14, 7  ; height: X.X format, position before dot
	ld [hli], a
	inc hl ; skip the dot at position 15
	ld [hl], a    ; position after dot
	hlcoord 13, 9  ; weight: XXX.X format
	ld [hli], a
	ld [hli], a
	inc hl ; skip the dot at position 15
	ld [hl], a
	ret
```

---

### 4. Update Unit Graphics
Location: `gfx/pokedex/pokedex.png`
Edit this PNG file to replace the imperial unit glyphs with metric ones:
| Tile Position | Original | Replacement |
|---------------|----------|-------------|
| $5e | ft or ′″ | m (meter) |
| $5f | lb | kg (kilogram) |

Imperial

<img width="128" height="32" alt="pokedex orig" src="https://github.com/user-attachments/assets/3181a2d5-1ca1-4411-8e49-41db8a334ac6" />

Metric

<img width="128" height="32" alt="pokedex new" src="https://github.com/user-attachments/assets/1e5aff7a-4c20-4682-8157-1d89d1311b61" />


---

### 5. Heavy Ball Weight Thresholds (Optional)
Location: `engine/items/item_effects.asm` (around line 779-877)
The Heavy Ball catch rate bonus uses weight thresholds. Update the comments to reflect metric units:

```asm
HeavyBallMultiplier:
; subtract 20 from catch rate if weight < 102.4 kg
; else add 0 to catch rate if weight < 204.8 kg
; else add 20 to catch rate if weight < 307.2 kg
; else add 30 to catch rate if weight < 409.6 kg
; else add 40 to catch rate
...
.compare
	ld c, a
	cp HIGH(1024) ; 102.4 kg
	jr c, .lightmon
	...
.WeightsTable:
; weight factor, boost
	db HIGH(2048),   0    ; 204.8 kg
	db HIGH(3072),  20    ; 307.2 kg
	db HIGH(4096),  30    ; 409.6 kg
	db HIGH(65280), 40
```

Note: The actual threshold values don't change—only the comments. The code operates on the raw hectogram values stored in the dex entries.
---
### Summary
| File | Change |
|------|--------|
| data/pokemon/dex_entries/*.asm | Convert height/weight values to decimeters/hectograms |
| engine/pokedex/pokedex.asm | Update label strings with metric format |
| engine/pokedex/pokedex_2.asm | Update PrintNum format for decimal display |
| gfx/pokedex/pokedex.png | Replace ft/lb glyphs with m/kg |
---
### Testing
After making changes, build the ROM and verify:
1. Pokédex entries display height as `X.Xm` format
2. Pokédex entries display weight as `XXX.Xkg` format
3. Uncaught Pokémon show `?.?m` and `???.?kg`
4. Heavy Ball still works correctly for heavy Pokémon