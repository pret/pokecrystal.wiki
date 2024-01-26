This tutorial will present how to the number of level up moves a pokémon can have.

## Contents

1. [The problem](https://github.com/pret/pokecrystal/wiki/Expanding-the-limit-of-evo-attacks#1-the-problem)
2. [The solution](https://github.com/pret/pokecrystal/wiki/Expanding-the-limit-of-evo-attacks#2-the-solution)

## 1. The problem

You can edit the `\data\pokemon\evos_attacks.asm` file to add more moves to a pokémon move pool. For instance, let's take Aerodactyl as example. The following is its move pool in pokémon crystal:


```diff
AerodactylEvosAttacks:
	db 0 ; no more evolutions
	db 1, WING_ATTACK
	db 8, AGILITY
	db 15, BITE
	db 22, SUPERSONIC
	db 29, ANCIENTPOWER
	db 36, SCARY_FACE
	db 43, TAKE_DOWN
	db 50, HYPER_BEAM
	db 0 ; no more level-up moves
```

Although I can add a few more, there's a very limited amount of moves a pokémon can have in its move pool. 

Reaching the limit you'll face a similar message:

```diff
error: layout.link(69): The linker script assigns section "Evolutions and Attacks" to address $661c, but then it would overflow ROMX by a27 bytes`
```

That's because the memory is already full.


## 2. The solution

To increase the number of moves a pokémon can learn by level up, you'll need to make space for new data to be stored. In this case, we'll move the pokédex tored data from `bank10` to `bank11` in `main.asm`.


```diff

SECTION "bank10", ROMX

INCLUDE "data/moves/moves.asm"
INCLUDE "engine/pokemon/evolve.asm"
-INCLUDE "engine/pokedex/pokedex.asm"

SECTION "bank11", ROMX

+INCLUDE "engine/pokedex/pokedex.asm"
INCLUDE "engine/events/fruit_trees.asm"
INCLUDE "engine/battle/ai/move.asm"
INCLUDE "engine/pokedex/pokedex_2.asm"
INCLUDE "engine/pokemon/mail.asm"

```

The same problem for other things can be solved in the same way, but be careful as some data need to be stored together.

Here an example of how many moves my Aerodactyl can now learn by level up:

```diff
AerodactylEvosAttacks:
	db 0 ; no more evolutions
	db 1, ICE_FANG
	db 1, FIRE_FANG
	db 1, THUNDER_FANG
	db 1, BITE
	db 5, SUPERSONIC
	db 15, ANCIENTPOWER
	db 20, WING_ATTACK
	db 24, SCARY_FACE
	db 26, ROAR
	db 28, TAKE_DOWN
	db 30, AGILITY
	db 32, ROCK_SLIDE
	db 34, FLY
	db 36, DRAGONBREATH
	db 38, CRUNCH
	db 40, STEEL_WING
	db 42, AGILITY
	db 44, STONE_EDGE
	db 46, AEROBLAST
	db 48, DRAGON_RUSH
	db 50, HYPER_BEAM
	db 0 ; no more level-up moves
```