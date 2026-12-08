Gen 7 introduced *evolution moves*: moves that a Pokémon learns when it evolves, regardless of its level. This is fairly simple to implement in pokecrystal.


## Contents

1. [Define a table of evolution moves](#1-define-a-table-of-evolution-moves)
2. [Revise level-up movesets to match evolution moves](#2-revise-level-up-movesets-to-match-evolution-moves)
3. [Actually learn evolution moves](#3-actually-learn-evolution-moves)


## 1. Define a table of evolution moves

Create **data/pokemon/evolution_moves.asm**:

```diff
+EvolutionMoves::
+	table_width 1, EvolutionMoves
+	db NO_MOVE      ; BULBASAUR
+	db NO_MOVE      ; IVYSAUR
+	db PETAL_DANCE  ; VENUSAUR
+	db NO_MOVE      ; CHARMANDER
+	db NO_MOVE      ; CHARMELEON
+	db WING_ATTACK  ; CHARIZARD
+	db NO_MOVE      ; SQUIRTLE
+	db NO_MOVE      ; WARTORTLE
+	db NO_MOVE      ; BLASTOISE
+	db NO_MOVE      ; CATERPIE
+	db HARDEN       ; METAPOD
+	db CONFUSION    ; BUTTERFREE
+	db NO_MOVE      ; WEEDLE
+	db HARDEN       ; KAKUNA
+	db FURY_ATTACK  ; BEEDRILL
+	db NO_MOVE      ; PIDGEY 
+	db NO_MOVE      ; PIDGEOTTO
+	db NO_MOVE      ; PIDGEOT
+	db NO_MOVE      ; RATTATA 
+	db SCARY_FACE   ; RATICATE
+	db NO_MOVE      ; SPEAROW 
+	db NO_MOVE      ; FEAROW
+	db NO_MOVE      ; EKANS 
+	db CRUNCH       ; ARBOK
+	db NO_MOVE      ; PIKACHU
+	db THUNDERBOLT  ; RAICHU
+	db NO_MOVE      ; SANDSHREW 
+	db NO_MOVE      ; SANDSLASH
+	db NO_MOVE      ; NIDORANF 
+	db NO_MOVE      ; NIDORINA
+	db NO_MOVE      ; NIDOQUEEN
+	db NO_MOVE      ; NIDORANM 
+	db NO_MOVE      ; NIDORINO
+	db NO_MOVE      ; NIDOKING
+	db NO_MOVE      ; CLEFAIRY
+	db NO_MOVE      ; CLEFABLE
+	db NO_MOVE      ; VULPIX 
+	db NO_MOVE      ; NINETALES
+	db NO_MOVE      ; JIGGLYPUFF
+	db NO_MOVE      ; WIGGLYTUFF
+	db NO_MOVE      ; ZUBAT 
+	db NO_MOVE      ; GOLBAT
+	db NO_MOVE      ; ODDISH 
+	db NO_MOVE      ; GLOOM
+	db NO_MOVE      ; VILEPLUME
+	db NO_MOVE      ; PARAS 
+	db NO_MOVE      ; PARASECT
+	db NO_MOVE      ; VENONAT
+	db GUST         ; VENOMOTH
+	db NO_MOVE      ; DIGLETT
+	db TRI_ATTACK   ; DUGTRIO
+	db NO_MOVE      ; MEOWTH
+	db SWIFT        ; PERSIAN
+	db NO_MOVE      ; PSYDUCK 
+	db NO_MOVE      ; GOLDUCK
+	db NO_MOVE      ; MANKEY 
+	db RAGE         ; PRIMEAPE
+	db NO_MOVE      ; GROWLITHE 
+	db NO_MOVE      ; ARCANINE
+	db NO_MOVE      ; POLIWAG 
+	db NO_MOVE      ; POLIWHIRL
+	db SUBMISSION   ; POLIWRATH
+	db NO_MOVE      ; ABRA
+	db KINESIS      ; KADABRA
+	db KINESIS      ; ALAKAZAM
+	db NO_MOVE      ; MACHOP 
+	db NO_MOVE      ; MACHOKE
+	db STRENGTH     ; MACHAMP
+	db NO_MOVE      ; BELLSPROUT 
+	db NO_MOVE      ; WEEPINBELL
+	db NO_MOVE      ; VICTREEBEL
+	db NO_MOVE      ; TENTACOOL
+	db WRAP         ; TENTACRUEL
+	db NO_MOVE      ; GEODUDE 
+	db NO_MOVE      ; GRAVELER
+	db NO_MOVE      ; GOLEM
+	db NO_MOVE      ; PONYTA
+	db FURY_ATTACK  ; RAPIDASH
+	db NO_MOVE      ; SLOWPOKE
+	db WITHDRAW     ; SLOWBRO
+	db NO_MOVE      ; MAGNEMITE 
+	db TRI_ATTACK   ; MAGNETON
+	db NO_MOVE      ; FARFETCHD 
+	db NO_MOVE      ; DODUO
+	db TRI_ATTACK   ; DODRIO
+	db NO_MOVE      ; SEEL 
+	db NO_MOVE      ; DEWGONG
+	db NO_MOVE      ; GRIMER 
+	db NO_MOVE      ; MUK
+	db NO_MOVE      ; SHELLDER 
+	db NO_MOVE      ; CLOYSTER
+	db NO_MOVE      ; GASTLY 
+	db NO_MOVE      ; HAUNTER
+	db NO_MOVE      ; GENGAR
+	db NO_MOVE      ; ONIX 
+	db NO_MOVE      ; DROWZEE 
+	db NO_MOVE      ; HYPNO 
+	db NO_MOVE      ; KRABBY 
+	db NO_MOVE      ; KINGLER
+	db NO_MOVE      ; VOLTORB 
+	db NO_MOVE      ; ELECTRODE
+	db NO_MOVE      ; EXEGGCUTE 
+	db STOMP        ; EXEGGUTOR
+	db NO_MOVE      ; CUBONE 
+	db NO_MOVE      ; MAROWAK
+	db DOUBLE_KICK  ; HITMONLEE
+	db COMET_PUNCH  ; HITMONCHAN
+	db NO_MOVE      ; LICKITUNG 
+	db NO_MOVE      ; KOFFING 
+	db NO_MOVE      ; WEEZING
+	db NO_MOVE      ; RHYHORN 
+	db NO_MOVE      ; RHYDON
+	db NO_MOVE      ; CHANSEY 
+	db NO_MOVE      ; TANGELA 
+	db NO_MOVE      ; KANGASKHAN 
+	db NO_MOVE      ; HORSEA 
+	db NO_MOVE      ; SEADRA
+	db NO_MOVE      ; GOLDEEN 
+	db NO_MOVE      ; SEAKING
+	db NO_MOVE      ; STARYU 
+	db NO_MOVE      ; STARMIE
+	db NO_MOVE      ; MRMIME 
+	db NO_MOVE      ; SCYTHER 
+	db NO_MOVE      ; JYNX
+	db NO_MOVE      ; ELECTABUZZ
+	db NO_MOVE      ; MAGMAR
+	db NO_MOVE      ; PINSIR 
+	db NO_MOVE      ; TAUROS 
+	db NO_MOVE      ; MAGIKARP 
+	db BITE         ; GYARADOS
+	db NO_MOVE      ; LAPRAS 
+	db NO_MOVE      ; DITTO 
+	db NO_MOVE      ; EEVEE 
+	db WATER_GUN    ; VAPOREON
+	db THUNDERSHOCK ; JOLTEON
+	db EMBER        ; FLAREON
+	db NO_MOVE      ; PORYGON 
+	db NO_MOVE      ; OMANYTE 
+	db SPIKE_CANNON ; OMASTAR
+	db NO_MOVE      ; KABUTO 
+	db SLASH        ; KABUTOPS
+	db NO_MOVE      ; AERODACTYL
+	db NO_MOVE      ; SNORLAX 
+	db NO_MOVE      ; ARTICUNO 
+	db NO_MOVE      ; ZAPDOS 
+	db NO_MOVE      ; MOLTRES 
+	db NO_MOVE      ; DRATINI 
+	db NO_MOVE      ; DRAGONAIR
+	db WING_ATTACK  ; DRAGONITE
+	db NO_MOVE      ; MEWTWO 
+	db NO_MOVE      ; MEW
+	db NO_MOVE      ; CHIKORITA 
+	db NO_MOVE      ; BAYLEEF
+	db PETAL_DANCE  ; MEGANIUM
+	db NO_MOVE      ; CYNDAQUIL 
+	db NO_MOVE      ; QUILAVA
+	db NO_MOVE      ; TYPHLOSION
+	db NO_MOVE      ; TOTODILE 
+	db NO_MOVE      ; CROCONAW 
+	db NO_MOVE      ; FERALIGATR
+	db NO_MOVE      ; SENTRET 
+	db AGILITY      ; FURRET
+	db NO_MOVE      ; HOOTHOOT 
+	db NO_MOVE      ; NOCTOWL
+	db NO_MOVE      ; LEDYBA 
+	db NO_MOVE      ; LEDIAN
+	db NO_MOVE      ; SPINARAK 
+	db SWORDS_DANCE ; ARIADOS
+	db NO_MOVE      ; CROBAT
+	db NO_MOVE      ; CHINCHOU 
+	db NO_MOVE      ; LANTURN
+	db NO_MOVE      ; PICHU 
+	db NO_MOVE      ; CLEFFA 
+	db NO_MOVE      ; IGGYBUFF 
+	db NO_MOVE      ; TOGEPI 
+	db NO_MOVE      ; TOGETIC 
+	db NO_MOVE      ; NATU 
+	db NO_MOVE      ; XATU
+	db NO_MOVE      ; MAREEP 
+	db NO_MOVE      ; FLAAFFY
+	db THUNDERPUNCH ; AMPHAROS
+	db NO_MOVE      ; BELLOSSOM
+	db NO_MOVE      ; MARILL 
+	db NO_MOVE      ; AZUMARILL
+	db NO_MOVE      ; SUDOWOODO
+	db PERISH_SONG  ; POLITOED
+	db NO_MOVE      ; HOPPIP 
+	db NO_MOVE      ; SKIPLOOM
+	db NO_MOVE      ; JUMPLUFF
+	db NO_MOVE      ; AIPOM 
+	db NO_MOVE      ; SUNKERN 
+	db NO_MOVE      ; SUNFLORA
+	db NO_MOVE      ; YANMA 
+	db NO_MOVE      ; WOOPER 
+	db NO_MOVE      ; QUAGSIRE
+	db CONFUSION    ; ESPEON
+	db PURSUIT      ; UMBREON
+	db NO_MOVE      ; MURKROW 
+	db NO_MOVE      ; SLOWKING
+	db NO_MOVE      ; MISDREAVUS 
+	db NO_MOVE      ; UNOWN 
+	db NO_MOVE      ; WOBBUFFET 
+	db NO_MOVE      ; GIRAFARIG 
+	db NO_MOVE      ; PINECO 
+	db NO_MOVE      ; FORRETRESS 	
+	db NO_MOVE      ; DUNSPARCE 
+	db NO_MOVE      ; GLIGAR 
+	db IRON_TAIL    ; STEELIX
+	db NO_MOVE      ; SNUBBULL 
+	db NO_MOVE      ; GRANBULL
+	db NO_MOVE      ; QWILFISH 
+	db METAL_CLAW   ; SCIZOR
+	db NO_MOVE      ; SHUCKLE 
+	db NO_MOVE      ; HERACROSS 
+	db NO_MOVE      ; SNEASEL 
+	db NO_MOVE      ; TEDDIURSA 
+	db NO_MOVE      ; URSARING 
+	db NO_MOVE      ; SLUGMA 
+	db NO_MOVE      ; MAGCARGO 
+	db NO_MOVE      ; SWINUB
+	db FURY_ATTACK  ; PILOSWINE
+	db NO_MOVE      ; CORSOLA 
+	db NO_MOVE      ; REMORAID
+	db OCTAZOOKA    ; OCTILLERY
+	db NO_MOVE      ; DELIBIRD
+	db NO_MOVE      ; MANTINE
+	db NO_MOVE      ; SKARMORY
+	db NO_MOVE      ; HOUNDOUR 
+	db NO_MOVE      ; HOUNDOOM
+	db NO_MOVE      ; KINGDRA 
+	db NO_MOVE      ; PHANPY
+	db FURY_ATTACK  ; DONPHAN
+	db NO_MOVE      ; PORYGON2
+	db NO_MOVE      ; STANTLER 
+	db NO_MOVE      ; SMERAGLE 
+	db NO_MOVE      ; TYROUGE	
+	db ROLLING_KICK ; HITMONTOP
+	db NO_MOVE      ; SMOOCHUM 
+	db NO_MOVE      ; ELEKID 
+	db NO_MOVE      ; MAGBY 
+	db NO_MOVE      ; MILTANK 
+	db NO_MOVE      ; BLISSEY
+	db NO_MOVE      ; RAIKOU 
+	db NO_MOVE      ; ENTEI 
+	db NO_MOVE      ; SUICUNE 
+	db NO_MOVE      ; LARVITAR 
+	db NO_MOVE      ; PUPITAR
+	db NO_MOVE      ; TYRANITAR
+	db NO_MOVE      ; LUGIA 
+	db NO_MOVE      ; HOOH
+	db NO_MOVE      ; CELEBI
+	assert_table_length NUM_POKEMON
```

This is simply a table of 251 evolution moves, one for each Pokémon. I've left out the many `NO_MOVE`s, so make sure to complete the table correctly.

Some of the moves here are taken from [the S/M data](https://www.serebii.net/sunmoon/evolutionmoves.shtml) (like Petal Dance for Venusaur); others are moves that G/S/C Pokémon learned at the same level they evolved (like Thunderpunch for Ampharos); and a few are invented to make up for Gen 7 evolution moves that don't exist in Gen 2 (like Iron Tail for Steelix). Of course, feel free to design your own set.


## 2. Revise level-up movesets to match evolution moves

Edit [data/pokemon/evos_attacks.asm](../blob/master/data/pokemon/evos_attacks.asm):

```diff
+INCLUDE "data/pokemon/evolution_moves.asm"
 INCLUDE "data/pokemon/evos_attacks_pointers.asm"

 ...

 MetapodEvosAttacks:
 	...
 	db 1, HARDEN
-	db 7, HARDEN
 	...

 ButterfreeEvosAttacks:
 	...
 	db 1, CONFUSION
-	db 10, CONFUSION
 	...

 KakunaEvosAttacks:
 	...
 	db 1, HARDEN
-	db 7, HARDEN
 	...

 BeedrillEvosAttacks:
 	...
 	db 1, FURY_ATTACK
-	db 10, FURY_ATTACK
 	...

 RaticateEvosAttacks:
 	...
-	db 20, SCARY_FACE
+	db 19, SCARY_FACE
 	...

 VenomothEvosAttacks:
 	...
-	db 31, GUST
+	db 30, GUST
 	...

 PersianEvosAttacks:
 	...
+	db 1, SWIFT
 	...

 PrimeapeEvosAttacks:
 	...
-	db 28, RAGE
+	db 27, RAGE
 	...

 PoliwrathEvosAttacks:
 	...
 	db 1, SUBMISSION
-	db 35, SUBMISSION
 	...

 MachampEvosAttacks:
 	...
+	db 27, STRENGTH
 	...

 TentacruelEvosAttacks:
 	...
-	db 30, WRAP
+	db 29, WRAP
 	...

 RapidashEvosAttacks:
 	...
-	db 40, FURY_ATTACK
+	db 39, FURY_ATTACK
 	...

 SlowbroEvosAttacks:
 	...
-	db 37, WITHDRAW
+	db 36, WITHDRAW
 	...

 MagnetonEvosAttacks:
 	...
-	db 35, TRI_ATTACK
+	db 29, TRI_ATTACK
+	db 35, SWIFT ; from G/S
 	...

 DoduoEvosAttacks:
 	...
-	db 21, TRI_ATTACK
+	db 21, QUICK_ATTACK
 	...

 DodrioEvosAttacks:
 	...
-	db 21, TRI_ATTACK
+	db 21, QUICK_ATTACK
 	db 25, RAGE
+	db 30, TRI_ATTACK
 	...

 ExeggutorEvosAttacks:
 	...
-	db 19, STOMP
+	db 1, STOMP
 	...

 GyaradosEvosAttacks:
 	...
-	db 20, BITE
+	db 1, BITE
 	...

 OmastarEvosAttacks:
 	...
-	db 40, SPIKE_CANNON
+	db 39, SPIKE_CANNON
 	...

 KabutopsEvosAttacks:
 	...
-	db 40, SLASH
+	db 39, SLASH
 	...

 DragoniteEvosAttacks:
 	...
-	db 55, WING_ATTACK
+	db 54, WING_ATTACK
 	...

 FurretEvosAttacks:
 	...
+	db 14, AGILITY
 	...

 AriadosEvosAttacks:
 	...
+	db 21, SWORDS_DANCE
 	...

 AmpharosEvosAttacks:
 	...
-	db 30, THUNDERPUNCH
+	db 29, THUNDERPUNCH
 	...

 PolitoedEvosAttacks:
 	...
-	db 35, PERISH_SONG
+	db 1, PERISH_SONG
 	...

 PiloswineEvosAttacks:
 	...
-	db 33, FURY_ATTACK
+	db 32, FURY_ATTACK
 	...

 OctilleryEvosAttacks:
 	...
-	db 25, OCTAZOOKA
+	db 24, OCTAZOOKA
 	...

 DonphanEvosAttacks:
 	...
-	db 25, FURY_ATTACK
+	db 24, FURY_ATTACK
 	...
```

Here we `INCLUDE` data/pokemon/evolution_moves.asm in the same bank as the level-up movesets.

We've also revised the learnsets somewhat, in order to guarantee two properties:

- One, evolution moves should not also be learned at level-up. Otherwise, you could be prompted to learn the move twice if you stop learning it the first time. (We do need to allow learning evolution moves and level-up moves separately, since, for example, Abra can evolve into Kadabra at level 16, learn Kinesis by evolution, and learn Confusion by level-up.)
- Two, evolution moves should still appear in learnsets, in roughly the same order as before. This is so that wild Pokémon and enemy trainers' Pokémon with default movesets will still know those moves.

My solution here is usually to learn moves one level earlier. For example, if Rattata evolves into Raticate at level 20 and Raticate's evolution move is Scary Face, Raticate should learn Scary Face at level 19 instead of level 20.


## 3. Actually learn evolution moves

Edit [engine/pokemon/evolve.asm](../blob/master/engine/pokemon/evolve.asm):

```diff
 EvolvePokemon:
 	...

 	ld a, [wCurSpecies]
 	ld [wTempSpecies], a
 	xor a
 	ld [wMonType], a
+	call LearnEvolutionMove
 	call LearnLevelMoves
 	ld a, [wTempSpecies]
 	dec a
 	call SetSeenAndCaughtMon

 	...

 .ReturnToMap:
 	...
 	ret
+
+LearnEvolutionMove:
+	ld a, [wTempSpecies]
+	ld [wCurPartySpecies], a
+	dec a
+	ld c, a
+	ld b, 0
+	ld hl, EvolutionMoves
+	add hl, bc
+	ld a, [hl]
+	and a
+	ret z
+
+	push hl
+	ld d, a
+	ld hl, wPartyMon1Moves
+	ld a, [wCurPartyMon]
+	ld bc, PARTYMON_STRUCT_LENGTH
+	call AddNTimes
+
+	ld b, NUM_MOVES
+.check_move
+	ld a, [hli]
+	cp d
+	jr z, .has_move
+	dec b
+	jr nz, .check_move
+
+	ld a, d
+	ld [wPutativeTMHMMove], a
+	ld [wNamedObjectIndex], a
+	call GetMoveName
+	call CopyName1
+	predef LearnMove
+	ld a, [wCurPartySpecies]
+	ld [wTempSpecies], a
+
+.has_move
+	pop hl
+	ret
```

That's it; now Pokémon will try to learn their evolution move, if they have one, before their level-up moves.

![Screenshot](screenshots/evolution-moves.png)
