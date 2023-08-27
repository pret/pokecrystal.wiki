This tutorial is for adding an NPC that gives you an item. 

## Contents
1. [Adding the required sprite to the overworld](#1-adding-the-required-sprites-to-the-overworld)
2. [Creating the script for the NPC](#2-Creating-the-script-for-the-NPC)
3. [Event Flag to prevent farming](#3-setting-an-Event-flag-to-prevent-farming)

## 1. Adding the required sprite to the overworld

For this tutorial we will add an NPC that grants you an item, if you have the required number of Pokémon caught, replicating Oak's Aide from Gen 1.

We will do this at the gate between Ecruteak City and Route 42, however any area will also follow the same steps.

First, we need to add the Scientist Sprite to the GateHouse. The Gatehouse is located in the `MahoganyGroupSprites` group in `data/maps/outdoor_sprites.asm`:

```diff
MahoganyGroupSprites:
; Route42, Route44, MahoganyTown
	db SPRITE_GRAMPS
	db SPRITE_YOUNGSTER
	db SPRITE_LASS
	db SPRITE_SUPER_NERD
	db SPRITE_COOLTRAINER_M
	db SPRITE_POKEFAN_M
	db SPRITE_COOLTRAINER_F
	db SPRITE_FISHER
+	db SPRITE_SCIENTIST
	; 8 of max 9 walking sprites
	db SPRITE_FRUIT_TREE
	db SPRITE_POKE_BALL
	db SPRITE_SUICUNE
	db 0 ; end
```

Next edit maps/Route42EcruteakGate.asm:

```diff
 object_const_def
 const ROUTE42ECRUTEAKGATE_OFFICER
+const ROUTE42ECRUTEAKGATE_ELMS_AIDE
...
 def_object_events
 object_event  5,  2, SPRITE_OFFICER, SPRITEMOVEDATA_STANDING_DOWN, 0, 0, -1, -1, PAL_NPC_RED, OBJECTTYPE_SCRIPT, 0, Route42EcruteakGateOfficerScript, -1
+object_event  2,  4, SPRITE_SCIENTIST, SPRITEMOVEDATA_SPINRANDOM_SLOW, 0, 0, -1, -1, PAL_NPC_BLUE, OBJECTTYPE_SCRIPT, 0, Route42EcruteakAideDexCheckScript, -1
```

![scientist](https://github.com/pret/pokecrystal/assets/78283874/4fd926cd-6afc-4a96-a53b-4d5948699c39)

This will initialize the scientist sprite used from Elm's Lab into the GateHouse. 

## 2. Creating the script for the NPC
Next, we need to provide contents for the `Route42EcruteakAideDexCheckScript` Script that we specified for the NPC to use. We will use `VAR_DEXCAUGHT` to query the current Pokedex caught value, and if above 20 provide the specified item.

```diff
+Route42EcruteakAideDexCheckScript:
+	faceplayer
+	opentext
+	readvar VAR_DEXCAUGHT
+	ifgreater 20, .Aide20Caught
+	writetext AideTextFailure
+	waitbutton
+	closetext
+	end

+.Aide20Caught
+	writetext AideTextSuccess
+	giveitem PRZCUREBERRY
+	closetext
+	end

+AideTextFailure:
+	text "You do not have"
+	line "enough #MON."

+	para "No berry for you"
+	done

+AideTextSuccess:
+	text "You do have"
+	line "enough #MON."

+	para "berry for you"
+	done
```

![berry](https://github.com/pret/pokecrystal/assets/78283874/b6730564-1449-4391-a6be-fffae22982d7)
![noberry](https://github.com/pret/pokecrystal/assets/78283874/bd54b287-0edb-4ec2-8239-088a0b261869)

Great! We now have an NPC that will give you a PRZCUREBERRY if you have more that 20 Pokémon in your Pokédex, and will give you nothing if not. However, speaking to them again will give you another berry, and another for each time you speak to them. To combat this, we need to provide an *EVENT_FLAG*.

# 3. Setting an Event Flag to prevent farming

This step is optional, however we will be a new entry to `constants/event_flags.asm`. 

```diff
...
; New to Crystal
+const EVENT_ECRUTEAK_GATE_AIDE
...
```

We then need to go back to the Aide NPC, and add this event to their sprite. Edit: `maps/Route42EcruteakGate.asm`

```diff

... 
Route42EcruteakAideDexCheckScript:
	faceplayer
	opentext
+	checkevent EVENT_ECRUTEAK_GATE_AIDE
+	iftrue .no
	readvar VAR_DEXCAUGHT
	ifgreater 20, .Aide20Caught
	writetext AideTextFailure
	waitbutton
	closetext
	end

+.no:
+	writetext AideGotText
+	waitbutton
+	closetext
+	end

+.Aide20Caught
+	writetext AideTextSuccess
+	giveitem PRZCUREBERRY
+	setevent EVENT_ECRUTEAK_GATE_AIDE
+	waitbutton
+	closetext
+	end

AideTextFailure:
	text "You do not have"
	line "enough #MON."

	para "No berry for you."
	done

AideTextSuccess:
	text "You do have"
	line "enough #MON."

	para "berry for you."
	done

+AideGotText:
+	text "I will head back"
+	line "to the lab soon."
+	done

...

-object_event  2,  4, SPRITE_SCIENTIST, SPRITEMOVEDATA_SPINRANDOM_SLOW, 0, 0, -1, -1, PAL_NPC_BLUE, OBJECTTYPE_SCRIPT, 0, Route42EcruteakAideDexCheckScript, -1 
+object_event  2,  4, SPRITE_SCIENTIST, SPRITEMOVEDATA_SPINRANDOM_SLOW, 0, 0, -1, -1, PAL_NPC_BLUE, OBJECTTYPE_SCRIPT, 0, Route42EcruteakAideDexCheckScript, EVENT_ECRUTEAK_GATE_AIDE
```

![headback](https://github.com/pret/pokecrystal/assets/78283874/29cbde36-483b-4623-8757-ef62bc869b35)

Now we are set! The NPC will check if the event flag has been set or not. If it has not been set it will check the Pokedex, and if you have enough to satisfy the condition (in this case 20 Pokémon) you will be given the itemfinder. The NPC will then change their message when you speak with them, and depart the gatehouse when the area is reloaded.

There is more to do, we will need to remove the ITEMFINDER condition from the house in Ecruteak to ensure we don't end up with two in the inventory, and update the text that Elm's Aide says about the berry, but we will leave those for extra credit.
