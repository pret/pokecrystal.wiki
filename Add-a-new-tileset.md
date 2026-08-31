This tutorial is for how to add a new tileset. As an example, we'll add Pewter Museum's tileset from [pokered](https://github.com/pret/pokered/) (since its unused palette data already exists in pokecrystal).


## Contents

1. [Define a tileset constant](#1-define-a-tileset-constant)
2. [Point to the tileset's associated data](#2-point-to-the-tilesets-associated-data)
3. [Design its graphics](#3-design-its-graphics)
4. [Design its palette map](#4-design-its-palette-map)
5. [Design its blocks (aka metatiles)](#5-design-its-blocks-aka-metatiles)
6. [Include the new files in the ROM](#6-include-the-new-files-in-the-rom)
7. [Define its animated tiles](#7-define-its-animated-tiles)
8. [Design a custom palette for it](#8-design-a-custom-palette-for-it)
9. [Make a custom palette that changes depending on time of day](#9-make-a-custom-palette-that-changes-depending-on-time-of-day)


## 1. Define a tileset constant

Edit [constants/tileset_constants.asm](../blob/master/constants/tileset_constants.asm):

```diff
 ; Tilesets indexes (see data/tilesets.asm)
 	const_def 1
 	const TILESET_JOHTO                ; 01
 	...
 	const TILESET_AERODACTYL_WORD_ROOM ; 24
+	const TILESET_MUSEUM
 DEF NUM_TILESETS EQU const_value - 1
```


## 2. Point to the tileset's associated data

Edit [data/tilesets.asm](../blob/master/data/tilesets.asm):

```diff
 ; Associated data:
 ; - The *GFX, *Meta, and *Coll are defined in gfx/tilesets.asm
 ; - The *PalMap are defined in gfx/tileset_palette_maps.asm
 ; - The *Anim are defined in engine/tilesets/tileset_anims.asm

 Tilesets::
 ; entries correspond to TILESET_* constants (see constants/tileset_constants.asm)
 	table_width TILESET_LENGTH, Tilesets
 	tileset Tileset0
 	tileset TilesetJohto
 	...
 	tileset TilesetAerodactylWordRoom
+	tileset TilesetMuseum
 	assert_table_length NUM_TILESETS + 1
```

The `tileset` macro simultaneously declares pointers to `Tileset*GFX`, `Tileset*Meta`, `Tileset*Coll`, `Tileset*PalMap`, and `Tileset*Anim`. Those five labels all need to be defined, and their respective data needs to be created.

- `TilesetMuseumGFX` will be the label for **gfx/tilesets/museum.png**
- `TilesetMuseumMeta` will be the label for **data/tilesets/museum_metatiles.bin**
- `TilesetMuseumColl` will be the label for **data/tilesets/museum_collision.asm**
- `TilesetMuseumPalMap` will be the label for **gfx/tilesets/museum_palette_map.asm**
- `TilesetMuseumAnim` will be a label in [engine/tilesets/tileset_anims.asm](../blob/master/engine/tilesets/tileset_anims.asm)


## 3. Design its graphics

Download [gfx/tilesets/gate.png](https://github.com/pret/pokered/blob/master/gfx/tilesets/gate.png) from pokered and save it as **gfx/tilesets/museum.png**:

![gfx/tilesets/museum.png](screenshots/gfx-tilesets-museum.png)

(Of course, if this were an original tileset, you would have to create the file. You *do not* have to design all the tiles at this stage, though; you can just create a blank image and design them later with [Polished Map](https://github.com/Rangi42/polished-map), a map and tileset editor program.)

Tileset graphics can contain up to 192 tiles, each tile being 8x8 pixels. (Although this limit can be [expanded to 255 tiles](Expand-tilesets-from-192-to-255-tiles).) The graphics are four-color grayscale; we'll assign color palettes to the tiles next.


## 4. Design its palette map

The way the GameBoy hardware works, tileset graphics aren't stored as a colored image. Instead the game has a set of grayscale tile graphics, a set of eight tile color palettes, and a way to assign the palettes to the tiles. In pokecrystal, each tile always has the same palette. (Although [this tutorial](Allow-tiles-to-have-different-attributes-in-different-blocks-\(including-X-and-Y-flip\)) explains how to give the same tile different colors in different places.)

Rename [gfx/tilesets/unused_museum_palette_map.asm](../blob/master/unused_museum_palette_map.asm) to **gfx/tilesets/museum_palette_map.asm**. (Again, create the file if you need to, and leave it empty if you want to assign the colors later in Polished Map.)

These are its contents:

```asm
 	tilepal 0, WATER, RED, YELLOW, YELLOW, RED, GREEN, GREEN, BROWN
 	tilepal 0, BROWN, BROWN, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 	tilepal 0, GRAY, GRAY, YELLOW, YELLOW, RED, GREEN, GREEN, BROWN
 	tilepal 0, BROWN, ROOF, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 	tilepal 0, GRAY, GRAY, BROWN, BROWN, GRAY, BROWN, BROWN, ROOF
 	tilepal 0, ROOF, BROWN, BROWN, BROWN, ROOF, ROOF, ROOF, ROOF
 	tilepal 0, ROOF, ROOF, BROWN, BROWN, GRAY, BROWN, BROWN, ROOF
 	tilepal 0, ROOF, GRAY, ROOF, BROWN, ROOF, ROOF, GRAY, GRAY
 	tilepal 0, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, ROOF, ROOF
 	tilepal 0, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, RED, RED
 	tilepal 0, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 	tilepal 0, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 
 rept 16
 	db $ff
 endr
 
 	tilepal 1, WATER, RED, YELLOW, YELLOW, RED, GREEN, GREEN, BROWN
 	tilepal 1, BROWN, BROWN, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 	tilepal 1, GRAY, GRAY, YELLOW, YELLOW, RED, GREEN, GREEN, BROWN
 	tilepal 1, BROWN, ROOF, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 	tilepal 1, GRAY, GRAY, BROWN, BROWN, GRAY, BROWN, BROWN, ROOF
 	tilepal 1, ROOF, BROWN, BROWN, BROWN, ROOF, ROOF, ROOF, ROOF
 	tilepal 1, ROOF, ROOF, BROWN, BROWN, GRAY, BROWN, BROWN, ROOF
 	tilepal 1, ROOF, GRAY, ROOF, BROWN, ROOF, ROOF, GRAY, GRAY
 	tilepal 1, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, ROOF, ROOF
 	tilepal 1, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, RED, RED
 	tilepal 1, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
 	tilepal 1, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY, GRAY
```

There are eight valid tile colors: `GRAY`, `RED`, `GREEN`, `WATER`, `YELLOW`, `BROWN`, `ROOF`, and `TEXT`. Some are special:

- The lightest hue of `WATER` cycles between white, light blue, and dark blue in outdoor maps. This helps make the various water-related tiles look more animated, but it prevents you from using `WATER` for plain blue tiles.
- `YELLOW` appears to glow at night in outdoor maps. This is useful for windows, but it prevents you from using `YELLOW` for plain yellow tiles.
- `ROOF` is a light blue for indoor maps, but varies for outdoor maps depending on which map group they're in. For more information on `ROOF` colors, see the tutorial on [how to add a new map and landmark](Add-a-new-map-and-landmark).
- `TEXT` is reserved for textboxes and Crystal's popup map name signs.

([This tutorial](Allow-map-tiles-to-appear-above-sprites-\(so-NPCs-can-walk-behind-tiles\)-with-PRIORITY-colors) explains how to add `PRIORITY` colors for tiles that appear above sprites.)

Anyway, you can see how the colors pair up with the tile graphics, at least at first. Whenever a tile is drawn, the map engine refers to this list to get its color. There are actually more colors than there are tiles. This is harmless, but not necessary; if you're making a new tileset, you only need enough colors for each tile. (All the pokecrystal tilesets have palette data for every tile ID, even though few of them have that many tiles.)

The `rept 16 \ db $ff \ endr` in the middle is skipping over tile IDs $60 to $7F, which are used for text characters instead of map tiles. ([This tutorial](Expand-tilesets-from-192-to-255-tiles) explains how to reorganize things so you can use all 255 tile IDs for maps.)


## 5. Design its blocks (aka metatiles)

Maps in pokecrystal are designed with blocks, not tiles, where each block (aka "metatile") is a 4x4 square of tiles. Each block also has 2x2 "collision" data describing how NPCs can interact with each quadrant.

Download [gfx/blocksets/gate.bst](https://github.com/pret/pokered/blob/master/gfx/blocksets/gate.bst) from pokered and save it as **data/tilesets/museum_metatiles.bin**. (Yes, the formats are identical from Gen 1 to Gen 2.)

If this were an original tileset, you would have to create the file. You can create an empty file with the extension .bin instead of .txt, or run the command `touch data/tilesets/museum_metatiles.bin` the same way you run `make`.

Then create **data/tilesets/museum_collision.asm**. This should also be an empty file. (The collision system in pokered was very different from pokecrystal, based on tiles instead of blocks, so we can't copy it this time.)

At this point, you *could* design the blocks one by one, using a text editor for museum_collision.asm and a hex editor for museum_metatiles.bin. Just like you could have designed the tiles in a graphics editor, and the palette map in a text editor. But that's tedious and error-prone.

Instead, you can use [Polished Map](https://github.com/Rangi42/polished-map). It's a program for editing maps and tilesets. Just open any of the [maps/\*.blk](../tree/master/maps/) files and pick "museum" as its tileset. As long as the graphics, palette map, metatiles, and collision files exist, this will work. Then click Tools→Resize Blockset… (or the blue **±** button) to add some blocks to the sidebar, and right-click one of them to open the block editor:

![Screenshot](screenshots/polished-map-edit-block.png)

Just place the tiles and type the collision values for each block. Tiles are selected from the tileset, and valid collision values are in [constants/collision_constants.asm](../blob/master/constants/collision_constants.asm).

You can also edit the tileset graphics and palette map from within Polished Map. Just click Tools→Edit Tileset… (or the green puzzle piece button):

![Screenshot](screenshots/polished-map-edit-tile.png)

Note that the first block, with ID 0, is special. Whatever a map's border block is, block #0 will appear as that block. It will also be impassable, no matter what its collision data is, so you can't walk on it. If you know that every map will have the same border block (like the solid blackness surrounding indoor room maps), you can save space by designing that block as #0. But if, for example, some maps are surrounded by trees and others by water, you're better off just not using block #0.

Anyway, once you've designed the blocks (and maybe edited the tiles), save your changes and close Polished Map. If you accidentally changed the map too, just revert the changes to the .blk file. (You *are* using Git to track your changes and frequently committing them, right?)

Here, I downloaded [maps/museum1f.blk](https://github.com/pret/pokered/blob/master/maps/museum1f.blk) from pokered, saved it as **maps/PewterMuseum1F.blk**, and opened it in Polished Map as a 10x4 map with the museum tileset:

![Screenshot](screenshots/polished-map-pewter-museum.png)

Then I swapped block #0 (floor) and block #10 (solid black) and saved that change, so the border block would be #0 and the floor would be walkable.


## 6. Include the new files in the ROM

Edit [gfx/tilesets.asm](../blob/master/gfx/tilesets.asm):

```diff
 SECTION "Tileset Data 8", ROMX

 TilesetHoOhWordRoomMeta::
 INCBIN "data/tilesets/ho_oh_word_room_metatiles.bin"

 TilesetKabutoWordRoomMeta::
 INCBIN "data/tilesets/kabuto_word_room_metatiles.bin"

 TilesetOmanyteWordRoomMeta::
 INCBIN "data/tilesets/omanyte_word_room_metatiles.bin"

 TilesetAerodactylWordRoomMeta::
 INCBIN "data/tilesets/aerodactyl_word_room_metatiles.bin"
+
+TilesetMuseumGFX::
+INCBIN "gfx/tilesets/museum.2bpp.lz"
+
+TilesetMuseumMeta::
+INCBIN "data/tilesets/museum_metatiles.bin"
+
+TilesetMuseumColl::
+INCLUDE "data/tilesets/museum_collision.asm"
```

It doesn't matter which `SECTION` these files go in. You can make new ones to keep them organized, or just keep filling the existing sections until they run out of space. (If `make` gives you a "Section is too big" or "Unable to place section in bank" error, you've overfilled a bank.)

Now edit [gfx/tileset_palette_maps.asm](../blob/master/gfx/tileset_palette_maps.asm):

```diff
-UnusedMuseumPalMap:
-INCLUDE "gfx/tilesets/unused_museum_palette_map.asm"
+TilesetMuseumPalMap:
+INCLUDE "gfx/tilesets/museum_palette_map.asm"
```

These files all go in the same section, so you can't have *too* many tilesets or the bank will overflow. That's unlikely to happen, but if it does, remember that most of the tilesets have excess palette data that can be removed.


## 7. Define its animated tiles

Edit [engine/tilesets/tileset_anims.asm](../blob/master/engine/tilesets/tileset_anims.asm):

```diff
 TilesetBattleTowerOutsideAnim:
 ...
 TilesetAerodactylWordRoomAnim:
+TilesetMuseumAnim:
 	dw NULL,  WaitTileAnimation
 	dw NULL,  WaitTileAnimation
 	dw NULL,  WaitTileAnimation
 	dw NULL,  WaitTileAnimation
 	dw NULL,  DoneTileAnimation
```

This tileset doesn't actually have any animated tiles, so it can share the same data as many other no-animation tilesets. If your tileset *does* have animated tiles—water, flowers, waterfalls, whirlpools, bubbling lava, etc—then look at how other tilesets do theirs. Each one basically has a list of commands that get run in sequence, until `DoneTileAnimation`, but the individual commands are all unique.

Note that you can't animate tiles $80 and above. That's because they exist in VRAM bank 1, and the tile animation engine runs while in bank 0.

Anyway, that's it. Now maps can use `TILESET_MUSEUM` like any other tileset.

![Screenshot](screenshots/museum-tileset.png)


## 8. Design a custom palette for it

A few tilesets in pokecrystal have custom palettes. For example, Ice Path uses an entirely different palette from most caves; and Radio Tower uses a subtly different palette that makes `YELLOW` look green and `GREEN` look green-on-blue, so the tops of potted plants look natural against the blue walls.

Here the yellow seats look kind of bright. We could use a different color like `GRAY` or `BROWN`, but let's instead make a custom palette that changes `YELLOW`.

Create **gfx/tilesets/museum.pal**:

```diff
+; gray
+	RGB 30, 28, 26
+	RGB 19, 19, 19
+	RGB 13, 13, 13
+	RGB 07, 07, 07
+; red
+	RGB 30, 28, 26
+	RGB 31, 19, 24
+	RGB 30, 10, 06
+	RGB 07, 07, 07
+; green
+	RGB 30, 28, 26
+	RGB 15, 20, 01
+	RGB 09, 13, 00
+	RGB 07, 07, 07
+; water (blue)
+	RGB 30, 28, 26
+	RGB 15, 16, 31
+	RGB 09, 09, 31
+	RGB 07, 07, 07
+; yellow
+	RGB 30, 28, 26
+	RGB 28, 22, 03
+	RGB 21, 14, 02
+	RGB 07, 07, 07
+; brown
+	RGB 26, 24, 17
+	RGB 21, 17, 07
+	RGB 16, 13, 03
+	RGB 07, 07, 07
+; roof (glass)
+	RGB 30, 28, 26
+	RGB 17, 19, 31
+	RGB 14, 16, 31
+	RGB 07, 07, 07
+; text
+	RGB 31, 31, 16
+	RGB 31, 31, 16
+	RGB 14, 09, 00
+	RGB 00, 00, 00
```

This is based on [gfx/tilesets/house.pal](../blob/master/gfx/tilesets/house.pal), but with the glass-blue indoor `ROOF` colors from [gfx/tilesets/bg_tiles.pal](../blob/master/gfx/tilesets/bg_tiles.pal), and custom `YELLOW` colors that don't look glowing bright.

Now edit [engine/tilesets/tileset_palettes.asm](../blob/master/engine/tilesets/tileset_palettes.asm):

```diff
 LoadSpecialMapPalette:
 	ld a, [wMapTileset]
 	cp TILESET_POKECOM_CENTER
 	jr z, .pokecom_2f
 	cp TILESET_BATTLE_TOWER
 	jr z, .battle_tower
 	cp TILESET_ICE_PATH
 	jr z, .ice_path
 	cp TILESET_HOUSE
 	jr z, .house
 	cp TILESET_RADIO_TOWER
 	jr z, .radio_tower
 	cp TILESET_MANSION
 	jr z, .mansion_mobile
+	cp TILESET_MUSEUM
+	jr z, .museum
 	jr .do_nothing

 ...

 .mansion_mobile
 	call LoadMansionPalette
 	scf
 	ret
+
+.museum
+	call LoadMuseumPalette
+	scf
+	ret

 .do_nothing
 	and a
 	ret

 ...

+LoadMuseumPalette:
+	ld a, BANK(wBGPals1)
+	ld de, wBGPals1
+	ld hl, MuseumPalette
+	ld bc, 8 palettes
+	jp FarCopyWRAM
+
+MuseumPalette:
+INCLUDE "gfx/tilesets/museum.pal"
```

This calls `LoadMuseumPalette` to, er, load `MuseumPalette`, if `[wMapTileset]` is `TILESET_MUSEUM`.

Now the museum will appear differently:

![Screenshot](screenshots/museum-palette.png)

Note that you can do any sort of condition check in `LoadSpecialMapPalette`, not just for the value of `[wMapTileset]`. You can check for a particular map in `[wMapGroup]` and `[wMapNumber]`; or for the time of day in `[wTimeOfDayPal]`; or so on.

## 9. Make a custom palette that changes depending on time of day

Custom palettes are not meant to just be used for interiors. You can also use them for the overworld and any other map outside. This can give the developer a huge amount of flexibility with regards to how the outside looks like. As an example, we will use the custom palettes made for a few desert maps in my hack (thanks to Sour Apple for the specific palette numbers that were used in their Gold/Silver Reforged).

<img width="780" height="703" alt="cactus" src="https://github.com/user-attachments/assets/c39cb860-bb9c-4204-9184-b2761ead0a74" />

This is how the desert looks like during the day. Below is how it will look like during the night:
<img width="827" height="497" alt="desertnight" src="https://github.com/user-attachments/assets/435a6b9e-bffc-4621-9808-f1a8e5d6321e" />

The steps to add these time of day custom palettes are very similar to those above. First, you will have to create three different palette files for the three times of the day. Create **gfx/tilesets/johto_desert_morn.pal**:

```dif
+; gray
+	RGB 28, 28, 14
+	RGB 19, 19, 19
+	RGB 11, 11, 11
+	RGB 07, 07, 07
+; red
+	RGB 28, 28, 14
+	RGB 31, 19, 24
+	RGB 30, 10, 06
+	RGB 07, 07, 07
+; green
+	RGB 28, 28, 14
+	RGB 18, 25, 00
+	RGB 05, 14, 00
+	RGB 07, 07, 07
+; water
+	RGB 31, 31, 31
+	RGB 08, 12, 31
+	RGB 01, 04, 31
+	RGB 07, 07, 07
+; yellow
+	RGB 28, 28, 14
+	RGB 31, 31, 07
+	RGB 31, 16, 01
+	RGB 07, 07, 07
+; brown
+	RGB 28, 28, 14
+	RGB 26, 20, 00
+	RGB 22, 10, 00
+	RGB 07, 07, 07
+; roof
+	RGB 28, 28, 14 
+	RGB 14, 18, 08
+	RGB 08, 12, 04
+	RGB 07, 07, 07
+; text
+	RGB 31, 31, 16
+	RGB 31, 31, 16
+	RGB 14, 09, 00
+	RGB 00, 00, 00
```

Next, create **gfx/tilesets/johto_desert_day.pal**:

```dif
+; gray
+	RGB 30, 29, 18
+	RGB 19, 19, 19
+	RGB 11, 11, 11
+	RGB 07, 07, 07
+; red
+	RGB 30, 29, 18
+	RGB 31, 19, 24
+	RGB 30, 10, 06
+	RGB 07, 07, 07
+; green
+	RGB 30, 29, 18
+	RGB 18, 25, 00
+	RGB 05, 14, 00
+	RGB 07, 07, 07
+; water
+	RGB 31, 31, 31
+	RGB 08, 12, 31
+	RGB 01, 04, 31
+	RGB 07, 07, 07
+; yellow
+	RGB 30, 29, 18
+	RGB 31, 31, 07
+	RGB 31, 16, 01
+	RGB 07, 07, 07
+; brown
+	RGB 30, 29, 18
+	RGB 27, 22, 00
+	RGB 23, 12, 00
+	RGB 07, 07, 07
+; roof
+	RGB 30, 29, 18
+	RGB 16, 20, 08
+	RGB 09, 14, 05
+	RGB 07, 07, 07
+; text
+	RGB 31, 31, 16
+	RGB 31, 31, 16
+	RGB 14, 09, 00
+	RGB 00, 00, 00
```

Third, create **gfx/tilesets/johto_desert_nite.pal**:

```dif
+; gray
+	RGB 14, 11, 11
+	RGB 08, 08, 16
+	RGB 04, 04, 09
+	RGB 00, 00, 00
+; red
+	RGB 14, 11, 11
+	RGB 14, 07, 17
+	RGB 13, 00, 08
+	RGB 00, 00, 00
+; green
+	RGB 14, 11, 11
+	RGB 08, 10, 00
+	RGB 03, 05, 00
+	RGB 00, 00, 00
+; water
+	RGB 15, 14, 22
+	RGB 05, 05, 17
+	RGB 03, 03, 10
+	RGB 00, 00, 00
+; yellow
+	RGB 30, 30, 11
+	RGB 16, 14, 18
+	RGB 16, 14, 10
+	RGB 00, 00, 00
+; brown
+	RGB 14, 11, 11
+	RGB 11, 07, 00
+	RGB 07, 03, 00
+	RGB 00, 00, 00
+; roof
+	RGB 14, 11, 11
+	RGB 07, 10, 05
+	RGB 04, 06, 03
+	RGB 00, 00, 00
+; text
+	RGB 31, 31, 16
+	RGB 31, 31, 16
+	RGB 14, 09, 00
+	RGB 00, 00, 00
```
And with that, you have your three palette files for each time of the day. Note that if you also have evening as a time of day, you will have to create a fourth palette file for the evening. Note also how in the images, you can see that the cacti in the desert look green, with the surrounding area looking sandy with a few green dots. Under a standard palette, if one makes the cacti green, you would have a green cactus with a green square. With custom palettes, you can make it so that, for example, the lightest color in green is the lightest color you use for your sand, enabling cactus tiles and the rest of the environment to blend in a more natural way.

In the next step, you will edit [engine/tilesets/tileset_palettes.asm](../blob/master/engine/tilesets/tileset_palettes.asm):

```dif
LoadSpecialMapPalette:
	ld a, [wMapTileset]
	cp TILESET_POKECOM_CENTER
	jr z, .pokecom_2f
	cp TILESET_BATTLE_TOWER_INSIDE
	jr z, .battle_tower_inside
	cp TILESET_ICE_PATH
	jr z, .ice_path
	cp TILESET_HOUSE
	jr z, .house
	cp TILESET_RADIO_TOWER
	jr z, .radio_tower
	cp TILESET_MANSION
	jr z, .mansion_mobile
+	cp TILESET_JOHTO_DESERT
+	jr z, .johto_desert
	jr .do_nothing
  ...

+.johto_desert
+	call LoadJohtoDesertPalette
+	scf
+	ret
  ...

+LoadJohtoDesertPalette:
+	ld a, [wTimeOfDay]
+	maskbits NUM_DAYTIMES
+	; Each time group contains 8 palettes (8 * 8 bytes = 64 bytes)
+	ld bc, 8 palettes
+	ld hl, JohtoDesertPalette
+	call AddNTimes ; hl = JohtoDesertPalette + (wTimeOfDay * 64)
+
+	ld a, BANK(wBGPals1)
+	ld de, wBGPals1
+	ld bc, 8 palettes
+	call FarCopyWRAM
+	scf ; Set carry flag to signal a special palette was loaded
+	ret
+
+JohtoDesertPalette:
+; Morn (8 palettes)
+INCLUDE "gfx/tilesets/johto_desert_morn.pal"
+; Day (8 palettes)
+INCLUDE "gfx/tilesets/johto_desert_day.pal"
+; Nite (8 palettes)
+INCLUDE "gfx/tilesets/johto_desert_nite.pal"
```

Now, when you go to Polishedmap, and open your .blk file, you may find your map has altered colors, and perhaps not the colors you want. To be able to see your map on Polishedmap with the custom palettes you made so that you can verify things, you must click on the "Load Palettes" button on the top menu:

<img width="33" height="35" alt="image" src="https://github.com/user-attachments/assets/f7045012-e267-407d-9c00-c81eee7a1175" />

When you click there, you will have to navigate to the folder where you see your custom palette files, and then you will select the one that you want to see, whether morning, day, or night. Once you verify that the palettes look like what you want, you can compile and play your game and enjoy your dynamic custom palettes!



