You can add more moves to a pokémon movepool in the file `\data\pokemon\evos_attacks.asm`. However, there's a limited amount of moves a pokémon can have in it. Reaching the limit you'll face a similar message:

```diff
error: layout.link(69): The linker script assigns section "Evolutions and Attacks" to address $661c, but then it would overflow ROMX by a27 bytes`
```

That's because the memory is already full. To solve that you need to make space for new data. In this case, just move the pokédex from bank10 to bank11 in `main.asm`.

```diff
...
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
...
```

The same problem for other things can be solved in the same way, but be careful as some data need to be stored together.