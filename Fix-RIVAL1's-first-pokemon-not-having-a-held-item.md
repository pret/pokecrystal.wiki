# Fix RIVAL1's first pokemon not having a held item

```RIVAL1``` in this generation is hardcoded so that his first pokemon never utilizes the held item it gets. Here's how to fix this;

Go to ```engine/battle/core.asm``` and do this:

```diff
InitEnemyTrainer:
	ld [wTrainerClass], a
	farcall StubbedTrainerRankings_TrainerBattles
	xor a
	ld [wTempEnemyMonSpecies], a
	callfar GetTrainerAttributes
	callfar ReadTrainerParty

	; RIVAL1's first mon has no held item
	ld a, [wTrainerClass]
-       cp RIVAL1
+	cp POKEMON_PROF
	jr nz, .ok
	xor a
	ld [wOTPartyMon1Item], a
```

```POKEMON_PROF``` is an unused trainer class with no appearances and parties at all, so this doesn't have any impact on the actual game.


That's really it. Nothing more here.