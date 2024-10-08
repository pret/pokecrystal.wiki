This tutorial is for adding an NPC that gives you a Pokémon.

## Contents
1. [Adding the required sprite to the overworld](#1-adding-the-required-sprites-to-the-overworld)
2. [Creating the script for the NPC](#2-Creating-the-script-for-the-NPC)
3. [Event Flag to prevent farming](#3-setting-an-Event-flag-to-prevent-farming)

## 1. Adding the required sprite to the overworld

In this tutorial we will add an NPC that gives you a Pokémon of a certain species and level. We will add the NPC at the very beggining of Route 29, though any area will also follow the same steps.

Start by editing `maps/Route29.asm`

```diff
object_const_def
 const ROUTE29_COOLTRAINER_M1
 ...
+const ROUTE29_COOLTRAINER_M3
...
 def_object_events
 object_event 50, 12, SPRITE_COOLTRAINER_M, SPRITEMOVEDATA_SPINRANDOM_SLOW, 0, 0, -1, -1, PAL_NPC_RED, OBJECTTYPE_SCRIPT, 0, CatchingTutorialDudeScript, -1
 ...
+object_event 44,  9, SPRITE_COOLTRAINER_M, SPRITEMOVEDATA_STANDING_RIGHT, 0, 0, -1, -1, PAL_NPC_RED, OBJECTTYPE_SCRIPT, 0, GiftPokemonDudeScript, -1
```

This will add the cool trainer sprite to the beggining of Route 29.


## 2. Creating the script for the NPC
Next, we need to provide contents for `GiftPokemonDudeScript`, which is the script this NPC is assigned. We will use `VAR_PARTYCOUNT` to check if our party is full and `VAR_BOXSPACE` to query if the pokemon box is full.

```diff
+GiftPokemonDudeScript:
+	faceplayer
+	readvar VAR_PARTYCOUNT
+	ifequal PARTY_LENGTH, .PartyFullGift
+	sjump .NotFullGift

+.NotFullGift:
+	opentext
+	writetext GiftPokemonDudeGiftText
+	promptbutton
+	getmonname STRING_BUFFER_3, MEWTWO
+	writetext ReceivedGiftText
+	promptbutton
+	givepoke MEWTWO, 100, BERRY
+	closetext
+	end

+.PartyFullGift:
+	readvar VAR_BOXSPACE
+	ifequal 0, .BoxFullGift
+	sjump .NotFullGift
	
+.BoxFullGift:
+	opentext
+	writetext BoxFullGiftText
+	waitbutton
+	closetext
+	end

+BoxFullGiftText:
+	text "I was going to"
+	line "give you something"

+	para "but your party and"
+	line "box are full."
+	done

+GiftPokemonDudeGiftText:
+	text "I cought so"
+	line "many #MON"

+	para "This guy seems"
+	line "weak though,"
+	cont "you can have it."

+	para "I only collect"
+	line "strong bug types"
+	cont "like Caterpie."
+	done

+ReceivedGiftText:
+	text "<PLAYER> received"
+	line "@"
+	text_ram wStringBuffer3
+	text "!"
+	done
```

Great!!! This code will make the NPC we talk to give us a specified Pokémon at a certain level after checking if we have space somewhere for him (in our case, a level 100 MEWTWO, but you can decide what pokemon to add at what level). However, speaking to them again will give you another Pokémon (of the same species and level), and another for each time you speak to them. To combat this, we need to provide an *EVENT_FLAG*.

# 3. Setting an Event Flag to prevent farming

For this next step, add a new entry to `constants/event_flags.asm`.

```diff
...
; New to Crystal
+const EVENT_GOT_ROUTE_29_GIFT_POKE
...
```

We then need to go back to the NPC we created earlier and add the event to the script, so once the event is set, we don't gift another Pokémon. We could also make the NPC not appear again after the event has been set, by replacing the -1 at the end of their object_event data with EVENT_GOT_ROUTE_29_GIFT_POKE (like in the tutorial for the NPC that gives an item), but we won't be doing that in this tutorial, we want the character to stay there.

```diff

...
GiftPokemonDudeScript:
	faceplayer
+	checkevent EVENT_GOT_ROUTE_29_GIFT_POKE
+	iftrue .AlreadyGotGift
	readvar VAR_PARTYCOUNT
	ifequal PARTY_LENGTH, .PartyFullGift
	sjump .NotFullGift

.NotFullGift:
	opentext
	writetext GiftPokemonDudeGiftText
	promptbutton
	getmonname STRING_BUFFER_3, MEWTWO
	writetext ReceivedGiftText
	promptbutton
	givepoke MEWTWO, 100, BERRY
+	setevent EVENT_GOT_ROUTE_29_GIFT_POKE
	closetext
	end

.PartyFullGift:
	readvar VAR_BOXSPACE
	ifequal 0, .BoxFullGift
	sjump .NotFullGift
	
.BoxFullGift:
	opentext
	writetext BoxFullGiftText
	waitbutton
	closetext
	end

+.AlreadyGotGift:
+	opentext
+	writetext AlreadyGotGiftText
+	waitbutton
+	closetext
+	end

BoxFullGiftText:
	text "I was going to"
	line "give you something"

	para "but your party and"
	line "box are full."
	done

GiftPokemonDudeGiftText:
	text "I cought so"
	line "many #MON"

	para "This guy seems"
	line "weak though,"
	cont "you can have it."

	para "I only collect"
	line "strong bug types"
	cont "like Caterpie."
	done

ReceivedGiftText:
	text "<PLAYER> received"
	line "@"
	text_ram wStringBuffer3
	text "!"
	done

+AlreadyGotGiftText:
+	text "Take good care of"
+	line "that gift #MON"
+	done

...

```
Now we are set! The NPC will check if the event flag has been set or not. If there is space for the gift Pokémon somewhere, be that in your party or the Pokémon boxes, and the event has not been set, then you will recieve the gift Pokémon. Otherwise you get a message telling you to make space for the gift Pokémon, or, if you already got the Pokémon gift, it prints a different message, depending on what text you placed in AlreadyGotGiftText.
