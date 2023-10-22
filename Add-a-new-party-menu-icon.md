This tutorial is for how to add a new party menu icon (the same icons are used outside the Day-Care). As an example, we'll add one for Celebi.

## Contents

1. [Define an icon constant](#1-define-an-icon-constant)
2. [Design its graphics](#2-design-its-graphics)
3. [Include and point to the graphics](#3-include-and-point-to-the-graphics)
4. [Use the icon for a Pokémon](#4-use-the-icon-for-a-pokémon)
5. [How to add a unique icon for each Pokémon](#5-how-to-add-a-unique-icon-for-each-pokémon)


## 1. Define an icon constant

Edit [constants/icon_constants.asm](../blob/master/constants/icon_constants.asm):

```diff
 ; IconPointers indexes (see data/icon_pointers.asm)
 	const_def
 	const ICON_NULL
 	const ICON_POLIWAG
 	...
 	const ICON_BIGMON
+	const ICON_CELEBI
 DEF NUM_ICONS EQU const_value - 1
```


## 2. Design its graphics

Create **gfx/icons/celebi.png**:

![gfx/icons/celebi.png](screenshots/gfx-icons-celebi.png)

It needs to have two frames stacked vertically, each 16x16 pixels, and use four colors: black, white, light gray (#AAAAAA), and dark gray (#555555).

The example graphics are based on [gfx/overworld/celebi.png](../blob/master/gfx/overworld/celebi.png), which is used for the Japanese- and Virtual Console–exclusive GS Ball event.


## 3. Include and point to the graphics

Edit [data/icon_pointers.asm](../blob/master/data/icon_pointers.asm):

```diff
 IconPointers:
 ; entries correspond to ICON_* constants
 	table_width 2, IconPointers
 	dw NullIcon
 	dw PoliwagIcon
 	...
 	dw BigmonIcon
+	dw CelebiIcon
 	assert_table_length NUM_ICONS + 1
```

***

And edit [gfx/icons.asm](../blob/master/gfx/icons.asm):

```diff
 Icons: ; used only for BANK(Icons)
 
 NullIcon:
 PoliwagIcon:      INCBIN "gfx/icons/poliwag.2bpp"
 ...
 BigmonIcon:       INCBIN "gfx/icons/bigmon.2bpp"
+CelebiIcon:       INCBIN "gfx/icons/celebi.2bpp"
```


## 4. Use the icon for a Pokémon

Edit [data/pokemon/menu_icons.asm](../blob/master/data/pokemon/menu_icons.asm):

```diff
 MonMenuIcons:
 	table_width 1, MonMenuIcons
 	...
-	db ICON_HUMANSHAPE  ; CELEBI
+	db ICON_CELEBI      ; CELEBI
 	assert_table_length NUM_POKEMON
```

That's all!

![Screenshots](screenshots/celebi-icon.png)


## 5. How to add a unique icon for each Pokémon

It's common to want a unique icon for each Pokémon, like the ones from this set ([here are its still frames](screenshots/minidex.png)):

![Screenshot](screenshots/minidex.gif)

Or [this set](https://twitter.com/emimonserrate/status/861218520184623105) of the original 151 (plus Missingno!) by Emi Monserrate ([here are its still frames](screenshots/pokemon-rb-emi-party-icons.png)). (Found via [Eevee's proof of concept](https://github.com/eevee/pokered/tree/new-icons).) Or [this full 251 set](https://twitter.com/LuigiTKO/status/1510013769094729734) (plus some extras!) by LuigiTKO ([here are its still frames](https://user-images.githubusercontent.com/64930003/220241272-8dcc220a-6eca-44eb-88f4-0a748f06f72b.png)). Or, of course, your own custom icons. :)

First, add an icon for every Pokémon.

Edit [gfx/icons.asm](../blob/master/gfx/icons.asm):

<details> 
  <summary><b>Click here to view code</b></summary>

```diff
Icons: ; used only for BANK(Icons)

NullIcon:
-PoliwagIcon:      INCBIN "gfx/icons/poliwag.2bpp"
-JigglypuffIcon:   INCBIN "gfx/icons/jigglypuff.2bpp"
-DiglettIcon:      INCBIN "gfx/icons/diglett.2bpp"
-PikachuIcon:      INCBIN "gfx/icons/pikachu.2bpp"
-StaryuIcon:       INCBIN "gfx/icons/staryu.2bpp"
-FishIcon:         INCBIN "gfx/icons/fish.2bpp"
-BirdIcon:         INCBIN "gfx/icons/bird.2bpp"
-MonsterIcon:      INCBIN "gfx/icons/monster.2bpp"
-ClefairyIcon:     INCBIN "gfx/icons/clefairy.2bpp"
-OddishIcon:       INCBIN "gfx/icons/oddish.2bpp"
-BugIcon:          INCBIN "gfx/icons/bug.2bpp"
-GhostIcon:        INCBIN "gfx/icons/ghost.2bpp"
-LaprasIcon:       INCBIN "gfx/icons/lapras.2bpp"
-HumanshapeIcon:   INCBIN "gfx/icons/humanshape.2bpp"
-FoxIcon:          INCBIN "gfx/icons/fox.2bpp"
-EquineIcon:       INCBIN "gfx/icons/equine.2bpp"
-ShellIcon:        INCBIN "gfx/icons/shell.2bpp"
-BlobIcon:         INCBIN "gfx/icons/blob.2bpp"
-SerpentIcon:      INCBIN "gfx/icons/serpent.2bpp"
-VoltorbIcon:      INCBIN "gfx/icons/voltorb.2bpp"
-SquirtleIcon:     INCBIN "gfx/icons/squirtle.2bpp"
-BulbasaurIcon:    INCBIN "gfx/icons/bulbasaur.2bpp"
-CharmanderIcon:   INCBIN "gfx/icons/charmander.2bpp"
-CaterpillarIcon:  INCBIN "gfx/icons/caterpillar.2bpp"
-UnownIcon:        INCBIN "gfx/icons/unown.2bpp"
-GeodudeIcon:      INCBIN "gfx/icons/geodude.2bpp"
-FighterIcon:      INCBIN "gfx/icons/fighter.2bpp"
-EggIcon:          INCBIN "gfx/icons/egg.2bpp"
-JellyfishIcon:    INCBIN "gfx/icons/jellyfish.2bpp"
-MothIcon:         INCBIN "gfx/icons/moth.2bpp"
-BatIcon:          INCBIN "gfx/icons/bat.2bpp"
-SnorlaxIcon:      INCBIN "gfx/icons/snorlax.2bpp"
-HoOhIcon:         INCBIN "gfx/icons/ho_oh.2bpp"
-LugiaIcon:        INCBIN "gfx/icons/lugia.2bpp"
-GyaradosIcon:     INCBIN "gfx/icons/gyarados.2bpp"
-SlowpokeIcon:     INCBIN "gfx/icons/slowpoke.2bpp"
-SudowoodoIcon:    INCBIN "gfx/icons/sudowoodo.2bpp"
-BigmonIcon:       INCBIN "gfx/icons/bigmon.2bpp"
+BulbasaurIcon:    INCBIN "gfx/icons/bulbasaur.2bpp"
+IvysaurIcon:      INCBIN "gfx/icons/ivysaur.2bpp"
+VenusaurIcon:     INCBIN "gfx/icons/venusaur.2bpp"
+CharmanderIcon:   INCBIN "gfx/icons/charmander.2bpp"
+CharmeleonIcon:   INCBIN "gfx/icons/charmeleon.2bpp"
+CharizardIcon:    INCBIN "gfx/icons/charizard.2bpp"
+SquirtleIcon:     INCBIN "gfx/icons/squirtle.2bpp"
+WartortleIcon:    INCBIN "gfx/icons/wartortle.2bpp"
+BlastoiseIcon:    INCBIN "gfx/icons/blastoise.2bpp"
+CaterpieIcon:     INCBIN "gfx/icons/caterpie.2bpp"
+MetapodIcon:      INCBIN "gfx/icons/metapod.2bpp"
+ButterfreeIcon:   INCBIN "gfx/icons/butterfree.2bpp"
+WeedleIcon:       INCBIN "gfx/icons/weedle.2bpp"
+KakunaIcon:       INCBIN "gfx/icons/kakuna.2bpp"
+BeedrillIcon:     INCBIN "gfx/icons/beedrill.2bpp"
+PidgeyIcon:       INCBIN "gfx/icons/pidgey.2bpp"
+PidgeottoIcon:    INCBIN "gfx/icons/pidgeotto.2bpp"
+PidgeotIcon:      INCBIN "gfx/icons/pidgeot.2bpp"
+RattataIcon:      INCBIN "gfx/icons/rattata.2bpp"
+RaticateIcon:     INCBIN "gfx/icons/raticate.2bpp"
+SpearowIcon:      INCBIN "gfx/icons/spearow.2bpp"
+FearowIcon:       INCBIN "gfx/icons/fearow.2bpp"
+EkansIcon:        INCBIN "gfx/icons/ekans.2bpp"
+ArbokIcon:        INCBIN "gfx/icons/arbok.2bpp"
+PikachuIcon:      INCBIN "gfx/icons/pikachu.2bpp"
+RaichuIcon:       INCBIN "gfx/icons/raichu.2bpp"
+SandshrewIcon:    INCBIN "gfx/icons/sandshrew.2bpp"
+SandslashIcon:    INCBIN "gfx/icons/sandslash.2bpp"
+NidoranFIcon:     INCBIN "gfx/icons/nidoranf.2bpp"
+NidorinaIcon:     INCBIN "gfx/icons/nidorina.2bpp"
+NidoqueenIcon:    INCBIN "gfx/icons/nidoqueen.2bpp"
+NidoranMIcon:     INCBIN "gfx/icons/nidoranm.2bpp"
+NidorinoIcon:     INCBIN "gfx/icons/nidorino.2bpp"
+NidokingIcon:     INCBIN "gfx/icons/nidoking.2bpp"
+ClefairyIcon:     INCBIN "gfx/icons/clefairy.2bpp"
+ClefableIcon:     INCBIN "gfx/icons/clefable.2bpp"
+VulpixIcon:       INCBIN "gfx/icons/vulpix.2bpp"
+NinetalesIcon:    INCBIN "gfx/icons/ninetales.2bpp"
+JigglypuffIcon:   INCBIN "gfx/icons/jigglypuff.2bpp"
+WigglytuffIcon:   INCBIN "gfx/icons/wigglytuff.2bpp"
+ZubatIcon:        INCBIN "gfx/icons/zubat.2bpp"
+GolbatIcon:       INCBIN "gfx/icons/golbat.2bpp"
+OddishIcon:       INCBIN "gfx/icons/oddish.2bpp"
+GloomIcon:        INCBIN "gfx/icons/gloom.2bpp"
+VileplumeIcon:    INCBIN "gfx/icons/vileplume.2bpp"
+ParasIcon:        INCBIN "gfx/icons/paras.2bpp"
+ParasectIcon:     INCBIN "gfx/icons/parasect.2bpp"
+VenonatIcon:      INCBIN "gfx/icons/venonat.2bpp"
+VenomothIcon:     INCBIN "gfx/icons/venomoth.2bpp"
+DiglettIcon:      INCBIN "gfx/icons/diglett.2bpp"
+DugtrioIcon:      INCBIN "gfx/icons/dugtrio.2bpp"
+MeowthIcon:       INCBIN "gfx/icons/meowth.2bpp"
+PersianIcon:      INCBIN "gfx/icons/persian.2bpp"
+PsyduckIcon:      INCBIN "gfx/icons/psyduck.2bpp"
+GolduckIcon:      INCBIN "gfx/icons/golduck.2bpp"
+MankeyIcon:       INCBIN "gfx/icons/mankey.2bpp"
+PrimeapeIcon:     INCBIN "gfx/icons/primeape.2bpp"
+GrowlitheIcon:    INCBIN "gfx/icons/growlithe.2bpp"
+ArcanineIcon:     INCBIN "gfx/icons/arcanine.2bpp"
+PoliwagIcon:      INCBIN "gfx/icons/poliwag.2bpp"
+PoliwhirlIcon:    INCBIN "gfx/icons/poliwhirl.2bpp"
+PoliwrathIcon:    INCBIN "gfx/icons/poliwrath.2bpp"
+AbraIcon:         INCBIN "gfx/icons/abra.2bpp"
+KadabraIcon:      INCBIN "gfx/icons/kadabra.2bpp"
+AlakazamIcon:     INCBIN "gfx/icons/alakazam.2bpp"
+MachopIcon:       INCBIN "gfx/icons/machop.2bpp"
+MachokeIcon:      INCBIN "gfx/icons/machoke.2bpp"
+MachampIcon:      INCBIN "gfx/icons/machamp.2bpp"
+BellsproutIcon:   INCBIN "gfx/icons/bellsprout.2bpp"
+WeepinbellIcon:   INCBIN "gfx/icons/weepinbell.2bpp"
+VictreebelIcon:   INCBIN "gfx/icons/victreebel.2bpp"
+TentacoolIcon:    INCBIN "gfx/icons/tentacool.2bpp"
+TentacruelIcon:   INCBIN "gfx/icons/tentacruel.2bpp"
+GeodudeIcon:      INCBIN "gfx/icons/geodude.2bpp"
+GravelerIcon:     INCBIN "gfx/icons/graveler.2bpp"
+GolemIcon:        INCBIN "gfx/icons/golem.2bpp"
+PonytaIcon:       INCBIN "gfx/icons/ponyta.2bpp"
+RapidashIcon:     INCBIN "gfx/icons/rapidash.2bpp"
+SlowpokeIcon:     INCBIN "gfx/icons/slowpoke.2bpp"
+SlowbroIcon:      INCBIN "gfx/icons/slowbro.2bpp"
+MagnemiteIcon:    INCBIN "gfx/icons/magnemite.2bpp"
+MagnetonIcon:     INCBIN "gfx/icons/magneton.2bpp"
+FarfetchDIcon:    INCBIN "gfx/icons/farfetch_d.2bpp"
+DoduoIcon:        INCBIN "gfx/icons/doduo.2bpp"
+DodrioIcon:       INCBIN "gfx/icons/dodrio.2bpp"
+SeelIcon:         INCBIN "gfx/icons/seel.2bpp"
+DewgongIcon:      INCBIN "gfx/icons/dewgong.2bpp"
+GrimerIcon:       INCBIN "gfx/icons/grimer.2bpp"
+MukIcon:          INCBIN "gfx/icons/muk.2bpp"
+ShellderIcon:     INCBIN "gfx/icons/shellder.2bpp"
+CloysterIcon:     INCBIN "gfx/icons/cloyster.2bpp"
+GastlyIcon:       INCBIN "gfx/icons/gastly.2bpp"
+HaunterIcon:      INCBIN "gfx/icons/haunter.2bpp"
+GengarIcon:       INCBIN "gfx/icons/gengar.2bpp"
+OnixIcon:         INCBIN "gfx/icons/onix.2bpp"
+DrowzeeIcon:      INCBIN "gfx/icons/drowzee.2bpp"
+HypnoIcon:        INCBIN "gfx/icons/hypno.2bpp"
+KrabbyIcon:       INCBIN "gfx/icons/krabby.2bpp"
+KinglerIcon:      INCBIN "gfx/icons/kingler.2bpp"
+VoltorbIcon:      INCBIN "gfx/icons/voltorb.2bpp"
+ElectrodeIcon:    INCBIN "gfx/icons/electrode.2bpp"
+ExeggcuteIcon:    INCBIN "gfx/icons/exeggcute.2bpp"
+ExeggutorIcon:    INCBIN "gfx/icons/exeggutor.2bpp"
+CuboneIcon:       INCBIN "gfx/icons/cubone.2bpp"
+MarowakIcon:      INCBIN "gfx/icons/marowak.2bpp"
+HitmonleeIcon:    INCBIN "gfx/icons/hitmonlee.2bpp"
+HitmonchanIcon:   INCBIN "gfx/icons/hitmonchan.2bpp"
+LickitungIcon:    INCBIN "gfx/icons/lickitung.2bpp"
+KoffingIcon:      INCBIN "gfx/icons/koffing.2bpp"
+WeezingIcon:      INCBIN "gfx/icons/weezing.2bpp"
+RhyhornIcon:      INCBIN "gfx/icons/rhyhorn.2bpp"
+RhydonIcon:       INCBIN "gfx/icons/rhydon.2bpp"
+ChanseyIcon:      INCBIN "gfx/icons/chansey.2bpp"
+TangelaIcon:      INCBIN "gfx/icons/tangela.2bpp"
+KangaskhanIcon:   INCBIN "gfx/icons/kangaskhan.2bpp"
+HorseaIcon:       INCBIN "gfx/icons/horsea.2bpp"
+SeadraIcon:       INCBIN "gfx/icons/seadra.2bpp"
+GoldeenIcon:      INCBIN "gfx/icons/goldeen.2bpp"
+SeakingIcon:      INCBIN "gfx/icons/seaking.2bpp"
+StaryuIcon:       INCBIN "gfx/icons/staryu.2bpp"
+StarmieIcon:      INCBIN "gfx/icons/starmie.2bpp"
+MrMimeIcon:       INCBIN "gfx/icons/mrmime.2bpp"
+ScytherIcon:      INCBIN "gfx/icons/scyther.2bpp"
+JynxIcon:         INCBIN "gfx/icons/jynx.2bpp"
+ElectabuzzIcon:   INCBIN "gfx/icons/electabuzz.2bpp"
+MagmarIcon:       INCBIN "gfx/icons/magmar.2bpp"
+PinsirIcon:       INCBIN "gfx/icons/pinsir.2bpp"
+TaurosIcon:       INCBIN "gfx/icons/tauros.2bpp"
+MagikarpIcon:     INCBIN "gfx/icons/magikarp.2bpp"
+GyaradosIcon:     INCBIN "gfx/icons/gyarados.2bpp"
+LaprasIcon:       INCBIN "gfx/icons/lapras.2bpp"
+DittoIcon:        INCBIN "gfx/icons/ditto.2bpp"
+EeveeIcon:        INCBIN "gfx/icons/eevee.2bpp"
+VaporeonIcon:     INCBIN "gfx/icons/vaporeon.2bpp"
+JolteonIcon:      INCBIN "gfx/icons/jolteon.2bpp"
+FlareonIcon:      INCBIN "gfx/icons/flareon.2bpp"
+PorygonIcon:      INCBIN "gfx/icons/porygon.2bpp"
+OmanyteIcon:      INCBIN "gfx/icons/omanyte.2bpp"
+OmastarIcon:      INCBIN "gfx/icons/omastar.2bpp"
+KabutoIcon:       INCBIN "gfx/icons/kabuto.2bpp"
+KabutopsIcon:     INCBIN "gfx/icons/kabutops.2bpp"
+AerodactylIcon:   INCBIN "gfx/icons/aerodactyl.2bpp"
+SnorlaxIcon:      INCBIN "gfx/icons/snorlax.2bpp"
+ArticunoIcon:     INCBIN "gfx/icons/articuno.2bpp"
+ZapdosIcon:       INCBIN "gfx/icons/zapdos.2bpp"
+MoltresIcon:      INCBIN "gfx/icons/moltres.2bpp"
+DratiniIcon:      INCBIN "gfx/icons/dratini.2bpp"
+DragonairIcon:    INCBIN "gfx/icons/dragonair.2bpp"
+DragoniteIcon:    INCBIN "gfx/icons/dragonite.2bpp"
+MewtwoIcon:       INCBIN "gfx/icons/mewtwo.2bpp"
+MewIcon:          INCBIN "gfx/icons/mew.2bpp"
+ChikoritaIcon:    INCBIN "gfx/icons/chikorita.2bpp"
+BayleefIcon:      INCBIN "gfx/icons/bayleef.2bpp"
+MeganiumIcon:     INCBIN "gfx/icons/meganium.2bpp"
+CyndaquilIcon:    INCBIN "gfx/icons/cyndaquil.2bpp"
+QuilavaIcon:      INCBIN "gfx/icons/quilava.2bpp"
+TyphlosionIcon:   INCBIN "gfx/icons/typhlosion.2bpp"
+TotodileIcon:     INCBIN "gfx/icons/totodile.2bpp"
+CroconawIcon:     INCBIN "gfx/icons/croconaw.2bpp"
+FeraligatrIcon:   INCBIN "gfx/icons/feraligatr.2bpp"
+SentretIcon:      INCBIN "gfx/icons/sentret.2bpp"
+FurretIcon:       INCBIN "gfx/icons/furret.2bpp"
+HoothootIcon:     INCBIN "gfx/icons/hoothoot.2bpp"
+NoctowlIcon:      INCBIN "gfx/icons/noctowl.2bpp"
+LedybaIcon:       INCBIN "gfx/icons/ledyba.2bpp"
+LedianIcon:       INCBIN "gfx/icons/ledian.2bpp"
+SpinarakIcon:     INCBIN "gfx/icons/spinarak.2bpp"
+AriadosIcon:      INCBIN "gfx/icons/ariados.2bpp"
+CrobatIcon:       INCBIN "gfx/icons/crobat.2bpp"
+ChinchouIcon:     INCBIN "gfx/icons/chinchou.2bpp"
+LanturnIcon:      INCBIN "gfx/icons/lanturn.2bpp"
+PichuIcon:        INCBIN "gfx/icons/pichu.2bpp"
+CleffaIcon:       INCBIN "gfx/icons/cleffa.2bpp"
+IgglybuffIcon:    INCBIN "gfx/icons/igglybuff.2bpp"
+TogepiIcon:       INCBIN "gfx/icons/togepi.2bpp"
+TogeticIcon:      INCBIN "gfx/icons/togetic.2bpp"
+NatuIcon:         INCBIN "gfx/icons/natu.2bpp"
+XatuIcon:         INCBIN "gfx/icons/xatu.2bpp"
+MareepIcon:       INCBIN "gfx/icons/mareep.2bpp"
+FlaaffyIcon:      INCBIN "gfx/icons/flaaffy.2bpp"
+AmpharosIcon:     INCBIN "gfx/icons/ampharos.2bpp"
+BellossomIcon:    INCBIN "gfx/icons/bellossom.2bpp"
+MarillIcon:       INCBIN "gfx/icons/marill.2bpp"
+AzumarillIcon:    INCBIN "gfx/icons/azumarill.2bpp"
+SudowoodoIcon:    INCBIN "gfx/icons/sudowoodo.2bpp"
+PolitoedIcon:     INCBIN "gfx/icons/politoed.2bpp"
+HoppipIcon:       INCBIN "gfx/icons/hoppip.2bpp"
+SkiploomIcon:     INCBIN "gfx/icons/skiploom.2bpp"
+JumpluffIcon:     INCBIN "gfx/icons/jumpluff.2bpp"
+AipomIcon:        INCBIN "gfx/icons/aipom.2bpp"
+SunkernIcon:      INCBIN "gfx/icons/sunkern.2bpp"
+SunfloraIcon:     INCBIN "gfx/icons/sunflora.2bpp"
+YanmaIcon:        INCBIN "gfx/icons/yanma.2bpp"
+WooperIcon:       INCBIN "gfx/icons/wooper.2bpp"
+QuagsireIcon:     INCBIN "gfx/icons/quagsire.2bpp"
+EspeonIcon:       INCBIN "gfx/icons/espeon.2bpp"
+UmbreonIcon:      INCBIN "gfx/icons/umbreon.2bpp"
+MurkrowIcon:      INCBIN "gfx/icons/murkrow.2bpp"
+SlowkingIcon:     INCBIN "gfx/icons/slowking.2bpp"
+MisdreavusIcon:   INCBIN "gfx/icons/misdreavus.2bpp"
+UnownIcon:        INCBIN "gfx/icons/unown.2bpp"
+WobbuffetIcon:    INCBIN "gfx/icons/wobbuffet.2bpp"
+GirafarigIcon:    INCBIN "gfx/icons/girafarig.2bpp"
+PinecoIcon:       INCBIN "gfx/icons/pineco.2bpp"
+ForretressIcon:   INCBIN "gfx/icons/forretress.2bpp"
+DunsparceIcon:    INCBIN "gfx/icons/dunsparce.2bpp"
+GligarIcon:       INCBIN "gfx/icons/gligar.2bpp"
+SteelixIcon:      INCBIN "gfx/icons/steelix.2bpp"
+SnubbullIcon:     INCBIN "gfx/icons/snubbull.2bpp"
+GranbullIcon:     INCBIN "gfx/icons/granbull.2bpp"
+QwilfishIcon:     INCBIN "gfx/icons/qwilfish.2bpp"
+ScizorIcon:       INCBIN "gfx/icons/scizor.2bpp"
+ShuckleIcon:      INCBIN "gfx/icons/shuckle.2bpp"
+HeracrossIcon:    INCBIN "gfx/icons/heracross.2bpp"
+SneaselIcon:      INCBIN "gfx/icons/sneasel.2bpp"
+TeddiursaIcon:    INCBIN "gfx/icons/teddiursa.2bpp"
+UrsaringIcon:     INCBIN "gfx/icons/ursaring.2bpp"
+SlugmaIcon:       INCBIN "gfx/icons/slugma.2bpp"
+MagcargoIcon:     INCBIN "gfx/icons/magcargo.2bpp"
+SwinubIcon:       INCBIN "gfx/icons/swinub.2bpp"
+PiloswineIcon:    INCBIN "gfx/icons/piloswine.2bpp"
+CorsolaIcon:      INCBIN "gfx/icons/corsola.2bpp"
+RemoraidIcon:     INCBIN "gfx/icons/remoraid.2bpp"
+OctilleryIcon:    INCBIN "gfx/icons/octillery.2bpp"
+DelibirdIcon:     INCBIN "gfx/icons/delibird.2bpp"
+MantineIcon:      INCBIN "gfx/icons/mantine.2bpp"
+SkarmoryIcon:     INCBIN "gfx/icons/skarmory.2bpp"
+HoundourIcon:     INCBIN "gfx/icons/houndour.2bpp"
+HoundoomIcon:     INCBIN "gfx/icons/houndoom.2bpp"
+KingdraIcon:      INCBIN "gfx/icons/kingdra.2bpp"
+PhanpyIcon:       INCBIN "gfx/icons/phanpy.2bpp"
+DonphanIcon:      INCBIN "gfx/icons/donphan.2bpp"
+Porygon2Icon:     INCBIN "gfx/icons/porygon2.2bpp"
+StantlerIcon:     INCBIN "gfx/icons/stantler.2bpp"
+SmeargleIcon:     INCBIN "gfx/icons/smeargle.2bpp"
+TyrogueIcon:      INCBIN "gfx/icons/tyrogue.2bpp"
+HitmontopIcon:    INCBIN "gfx/icons/hitmontop.2bpp"
+SmoochumIcon:     INCBIN "gfx/icons/smoochum.2bpp"
+ElekidIcon:       INCBIN "gfx/icons/elekid.2bpp"
+MagbyIcon:        INCBIN "gfx/icons/magby.2bpp"
+MiltankIcon:      INCBIN "gfx/icons/miltank.2bpp"
+BlisseyIcon:      INCBIN "gfx/icons/blissey.2bpp"
+RaikouIcon:       INCBIN "gfx/icons/raikou.2bpp"
+EnteiIcon:        INCBIN "gfx/icons/entei.2bpp"
+SuicuneIcon:      INCBIN "gfx/icons/suicune.2bpp"
+LarvitarIcon:     INCBIN "gfx/icons/larvitar.2bpp"
+PupitarIcon:      INCBIN "gfx/icons/pupitar.2bpp"
+TyranitarIcon:    INCBIN "gfx/icons/tyranitar.2bpp"
+LugiaIcon:        INCBIN "gfx/icons/lugia.2bpp"
+HoOhIcon:         INCBIN "gfx/icons/ho_oh.2bpp"
+CelebiIcon:       INCBIN "gfx/icons/celebi.2bpp"
+EggIcon:          INCBIN "gfx/icons/egg.2bpp"
+
```
</details>

***

Add icon constants for every Pokémon.

Edit [constants/icons_constants.asm](../blob/master/constants/icons_constants.asm):

<details> 
  <summary><b>Click here to view code</b></summary>

```diff
; IconPointers indexes (see data/icon_pointers.asm)
	const_def
	const ICON_NULL
-	const ICON_POLIWAG
-	const ICON_JIGGLYPUFF
-	const ICON_DIGLETT
-	const ICON_PIKACHU
-	const ICON_STARYU
-	const ICON_FISH
-	const ICON_BIRD
-	const ICON_MONSTER
-	const ICON_CLEFAIRY
-	const ICON_ODDISH
-	const ICON_BUG
-	const ICON_GHOST
-	const ICON_LAPRAS
-	const ICON_HUMANSHAPE
-	const ICON_FOX
-	const ICON_EQUINE
-	const ICON_SHELL
-	const ICON_BLOB
-	const ICON_SERPENT
-	const ICON_VOLTORB
-	const ICON_SQUIRTLE
-	const ICON_BULBASAUR
-	const ICON_CHARMANDER
-	const ICON_CATERPILLAR
-	const ICON_UNOWN
-	const ICON_GEODUDE
-	const ICON_FIGHTER
-	const ICON_EGG
-	const ICON_JELLYFISH
-	const ICON_MOTH
-	const ICON_BAT
-	const ICON_SNORLAX
-	const ICON_HO_OH
-	const ICON_LUGIA
-	const ICON_GYARADOS
-	const ICON_SLOWPOKE
-	const ICON_SUDOWOODO
-	const ICON_BIGMON
+	const ICON_BULBASAUR
+	const ICON_IVYSAUR
+	const ICON_VENUSAUR
+	const ICON_CHARMANDER
+	const ICON_CHARMELEON
+	const ICON_CHARIZARD
+	const ICON_SQUIRTLE
+	const ICON_WARTORTLE
+	const ICON_BLASTOISE
+	const ICON_CATERPIE
+	const ICON_METAPOD
+	const ICON_BUTTERFREE
+	const ICON_WEEDLE
+	const ICON_KAKUNA
+	const ICON_BEEDRILL
+	const ICON_PIDGEY
+	const ICON_PIDGEOTTO
+	const ICON_PIDGEOT
+	const ICON_RATTATA
+	const ICON_RATICATE
+	const ICON_SPEAROW
+	const ICON_FEAROW
+	const ICON_EKANS
+	const ICON_ARBOK
+	const ICON_PIKACHU
+	const ICON_RAICHU
+	const ICON_SANDSHREW
+	const ICON_SANDSLASH
+	const ICON_NIDORAN_F
+	const ICON_NIDORINA
+	const ICON_NIDOQUEEN
+	const ICON_NIDORAN_M
+	const ICON_NIDORINO
+	const ICON_NIDOKING
+	const ICON_CLEFAIRY
+	const ICON_CLEFABLE
+	const ICON_VULPIX
+	const ICON_NINETALES
+	const ICON_JIGGLYPUFF
+	const ICON_WIGGLYTUFF
+	const ICON_ZUBAT
+	const ICON_GOLBAT
+	const ICON_ODDISH
+	const ICON_GLOOM
+	const ICON_VILEPLUME
+	const ICON_PARAS
+	const ICON_PARASECT
+	const ICON_VENONAT
+	const ICON_VENOMOTH
+	const ICON_DIGLETT
+	const ICON_DUGTRIO
+	const ICON_MEOWTH
+	const ICON_PERSIAN
+	const ICON_PSYDUCK
+	const ICON_GOLDUCK
+	const ICON_MANKEY
+	const ICON_PRIMEAPE
+	const ICON_GROWLITHE
+	const ICON_ARCANINE
+	const ICON_POLIWAG
+	const ICON_POLIWHIRL
+	const ICON_POLIWRATH
+	const ICON_ABRA
+	const ICON_KADABRA
+	const ICON_ALAKAZAM
+	const ICON_MACHOP
+	const ICON_MACHOKE
+	const ICON_MACHAMP
+	const ICON_BELLSPROUT
+	const ICON_WEEPINBELL
+	const ICON_VICTREEBEL
+	const ICON_TENTACOOL
+	const ICON_TENTACRUEL
+	const ICON_GEODUDE
+	const ICON_GRAVELER
+	const ICON_GOLEM
+	const ICON_PONYTA
+	const ICON_RAPIDASH
+	const ICON_SLOWPOKE
+	const ICON_SLOWBRO
+	const ICON_MAGNEMITE
+	const ICON_MAGNETON
+	const ICON_FARFETCHD
+	const ICON_DODUO
+	const ICON_DODRIO
+	const ICON_SEEL
+	const ICON_DEWGONG
+	const ICON_GRIMER
+	const ICON_MUK
+	const ICON_SHELLDER
+	const ICON_CLOYSTER
+	const ICON_GASTLY
+	const ICON_HAUNTER
+	const ICON_GENGAR
+	const ICON_ONIX
+	const ICON_DROWZEE
+	const ICON_HYPNO
+	const ICON_KRABBY
+	const ICON_KINGLER
+	const ICON_VOLTORB
+	const ICON_ELECTRODE
+	const ICON_EXEGGCUTE
+	const ICON_EXEGGUTOR
+	const ICON_CUBONE
+	const ICON_MAROWAK
+	const ICON_HITMONLEE
+	const ICON_HITMONCHAN
+	const ICON_LICKITUNG
+	const ICON_KOFFING
+	const ICON_WEEZING
+	const ICON_RHYHORN
+	const ICON_RHYDON
+	const ICON_CHANSEY
+	const ICON_TANGELA
+	const ICON_KANGASKHAN
+	const ICON_HORSEA
+	const ICON_SEADRA
+	const ICON_GOLDEEN
+	const ICON_SEAKING
+	const ICON_STARYU
+	const ICON_STARMIE
+	const ICON_MRMIME
+	const ICON_SCYTHER
+	const ICON_JYNX
+	const ICON_ELECTABUZZ
+	const ICON_MAGMAR
+	const ICON_PINSIR
+	const ICON_TAUROS
+	const ICON_MAGIKARP
+	const ICON_GYARADOS
+	const ICON_LAPRAS
+	const ICON_DITTO
+	const ICON_EEVEE
+	const ICON_VAPOREON
+	const ICON_JOLTEON
+	const ICON_FLAREON
+	const ICON_PORYGON
+	const ICON_OMANYTE
+	const ICON_OMASTAR
+	const ICON_KABUTO
+	const ICON_KABUTOPS
+	const ICON_AERODACTYL
+	const ICON_SNORLAX
+	const ICON_ARTICUNO
+	const ICON_ZAPDOS
+	const ICON_MOLTRES
+	const ICON_DRATINI
+	const ICON_DRAGONAIR
+	const ICON_DRAGONITE
+	const ICON_MEWTWO
+	const ICON_MEW
+	const ICON_CHIKORITA
+	const ICON_BAYLEEF
+	const ICON_MEGANIUM
+	const ICON_CYNDAQUIL
+	const ICON_QUILAVA
+	const ICON_TYPHLOSION
+	const ICON_TOTODILE
+	const ICON_CROCONAW
+	const ICON_FERALIGATR
+	const ICON_SENTRET
+	const ICON_FURRET
+	const ICON_HOOTHOOT
+	const ICON_NOCTOWL
+	const ICON_LEDYBA
+	const ICON_LEDIAN
+	const ICON_SPINARAK
+	const ICON_ARIADOS
+	const ICON_CROBAT
+	const ICON_CHINCHOU
+	const ICON_LANTURN
+	const ICON_PICHU
+	const ICON_CLEFFA
+	const ICON_IGGLYBUFF
+	const ICON_TOGEPI
+	const ICON_TOGETIC
+	const ICON_NATU
+	const ICON_XATU
+	const ICON_MAREEP
+	const ICON_FLAAFFY
+	const ICON_AMPHAROS
+	const ICON_BELLOSSOM
+	const ICON_MARILL
+	const ICON_AZUMARILL
+	const ICON_SUDOWOODO
+	const ICON_POLITOED
+	const ICON_HOPPIP
+	const ICON_SKIPLOOM
+	const ICON_JUMPLUFF
+	const ICON_AIPOM
+	const ICON_SUNKERN
+	const ICON_SUNFLORA
+	const ICON_YANMA
+	const ICON_WOOPER
+	const ICON_QUAGSIRE
+	const ICON_ESPEON
+	const ICON_UMBREON
+	const ICON_MURKROW
+	const ICON_SLOWKING
+	const ICON_MISDREAVUS
+	const ICON_UNOWN
+	const ICON_WOBBUFFET
+	const ICON_GIRAFARIG
+	const ICON_PINECO
+	const ICON_FORRETRESS
+	const ICON_DUNSPARCE
+	const ICON_GLIGAR
+	const ICON_STEELIX
+	const ICON_SNUBBULL
+	const ICON_GRANBULL
+	const ICON_QWILFISH
+	const ICON_SCIZOR
+	const ICON_SHUCKLE
+	const ICON_HERACROSS
+	const ICON_SNEASEL
+	const ICON_TEDDIURSA
+	const ICON_URSARING
+	const ICON_SLUGMA
+	const ICON_MAGCARGO
+	const ICON_SWINUB
+	const ICON_PILOSWINE
+	const ICON_CORSOLA
+	const ICON_REMORAID
+	const ICON_OCTILLERY
+	const ICON_DELIBIRD
+	const ICON_MANTINE
+	const ICON_SKARMORY
+	const ICON_HOUNDOUR
+	const ICON_HOUNDOOM
+	const ICON_KINGDRA
+	const ICON_PHANPY
+	const ICON_DONPHAN
+	const ICON_PORYGON2
+	const ICON_STANTLER
+	const ICON_SMEARGLE
+	const ICON_TYROGUE
+	const ICON_HITMONTOP
+	const ICON_SMOOCHUM
+	const ICON_ELEKID
+	const ICON_MAGBY
+	const ICON_MILTANK
+	const ICON_BLISSEY
+	const ICON_RAIKOU
+	const ICON_ENTEI
+	const ICON_SUICUNE
+	const ICON_LARVITAR
+	const ICON_PUPITAR
+	const ICON_TYRANITAR
+	const ICON_LUGIA
+	const ICON_HOOH
+	const ICON_CELEBI
+	const ICON_EGG
DEF NUM_ICONS EQU const_value - 1
```
</details>

***

Add icon pointers for every Pokémon.

Edit [data/icons_pointers.asm](../blob/master/data/icons_pointers.asm):

<details> 
  <summary><b>Click here to view code</b></summary>

```diff
IconPointers:
; entries correspond to ICON_* constants (see constants/icon_constants.asm)
	table_width 2, IconPointers
	dw NullIcon
-	dw PoliwagIcon
-	dw JigglypuffIcon
-	dw DiglettIcon
-	dw PikachuIcon
-	dw StaryuIcon
-	dw FishIcon
-	dw BirdIcon
-	dw MonsterIcon
-	dw ClefairyIcon
-	dw OddishIcon
-	dw BugIcon
-	dw GhostIcon
-	dw LaprasIcon
-	dw HumanshapeIcon
-	dw FoxIcon
-	dw EquineIcon
-	dw ShellIcon
-	dw BlobIcon
-	dw SerpentIcon
-	dw VoltorbIcon
-	dw SquirtleIcon
-	dw BulbasaurIcon
-	dw CharmanderIcon
-	dw CaterpillarIcon
-	dw UnownIcon
-	dw GeodudeIcon
-	dw FighterIcon
-	dw EggIcon
-	dw JellyfishIcon
-	dw MothIcon
-	dw BatIcon
-	dw SnorlaxIcon
-	dw HoOhIcon
-	dw LugiaIcon
-	dw GyaradosIcon
-	dw SlowpokeIcon
-	dw SudowoodoIcon
-	dw BigmonIcon
-	dw CelebiIcon
+	dw BulbasaurIcon
+	dw IvysaurIcon
+	dw VenusaurIcon
+	dw CharmanderIcon
+	dw CharmeleonIcon
+	dw CharizardIcon
+	dw SquirtleIcon
+	dw WartortleIcon
+	dw BlastoiseIcon
+	dw CaterpieIcon
+	dw MetapodIcon
+	dw ButterfreeIcon
+	dw WeedleIcon
+	dw KakunaIcon
+	dw BeedrillIcon
+	dw PidgeyIcon
+	dw PidgeottoIcon
+	dw PidgeotIcon
+	dw RattataIcon
+	dw RaticateIcon
+	dw SpearowIcon
+	dw FearowIcon
+	dw EkansIcon
+	dw ArbokIcon
+	dw PikachuIcon
+	dw RaichuIcon
+	dw SandshrewIcon
+	dw SandslashIcon
+	dw NidoranFIcon
+	dw NidorinaIcon
+	dw NidoqueenIcon
+	dw NidoranMIcon
+	dw NidorinoIcon
+	dw NidokingIcon
+	dw ClefairyIcon
+	dw ClefableIcon
+	dw VulpixIcon
+	dw NinetalesIcon
+	dw JigglypuffIcon
+	dw WigglytuffIcon
+	dw ZubatIcon
+	dw GolbatIcon
+	dw OddishIcon
+	dw GloomIcon
+	dw VileplumeIcon
+	dw ParasIcon
+	dw ParasectIcon
+	dw VenonatIcon
+	dw VenomothIcon
+	dw DiglettIcon
+	dw DugtrioIcon
+	dw MeowthIcon
+	dw PersianIcon
+	dw PsyduckIcon
+	dw GolduckIcon
+	dw MankeyIcon
+	dw PrimeapeIcon
+	dw GrowlitheIcon
+	dw ArcanineIcon
+	dw PoliwagIcon
+	dw PoliwhirlIcon
+	dw PoliwrathIcon
+	dw AbraIcon
+	dw KadabraIcon
+	dw AlakazamIcon
+	dw MachopIcon
+	dw MachokeIcon
+	dw MachampIcon
+	dw BellsproutIcon
+	dw WeepinbellIcon
+	dw VictreebelIcon
+	dw TentacoolIcon
+	dw TentacruelIcon
+	dw GeodudeIcon
+	dw GravelerIcon
+	dw GolemIcon
+	dw PonytaIcon
+	dw RapidashIcon
+	dw SlowpokeIcon
+	dw SlowbroIcon
+	dw MagnemiteIcon
+	dw MagnetonIcon
+	dw FarfetchDIcon
+	dw DoduoIcon
+	dw DodrioIcon
+	dw SeelIcon
+	dw DewgongIcon
+	dw GrimerIcon
+	dw MukIcon
+	dw ShellderIcon
+	dw CloysterIcon
+	dw GastlyIcon
+	dw HaunterIcon
+	dw GengarIcon
+	dw OnixIcon
+	dw DrowzeeIcon
+	dw HypnoIcon
+	dw KrabbyIcon
+	dw KinglerIcon
+	dw VoltorbIcon
+	dw ElectrodeIcon
+	dw ExeggcuteIcon
+	dw ExeggutorIcon
+	dw CuboneIcon
+	dw MarowakIcon
+	dw HitmonleeIcon
+	dw HitmonchanIcon
+	dw LickitungIcon
+	dw KoffingIcon
+	dw WeezingIcon
+	dw RhyhornIcon
+	dw RhydonIcon
+	dw ChanseyIcon
+	dw TangelaIcon
+	dw KangaskhanIcon
+	dw HorseaIcon
+	dw SeadraIcon
+	dw GoldeenIcon
+	dw SeakingIcon
+	dw StaryuIcon
+	dw StarmieIcon
+	dw MrMimeIcon
+	dw ScytherIcon
+	dw JynxIcon
+	dw ElectabuzzIcon
+	dw MagmarIcon
+	dw PinsirIcon
+	dw TaurosIcon
+	dw MagikarpIcon
+	dw GyaradosIcon
+	dw LaprasIcon
+	dw DittoIcon
+	dw EeveeIcon
+	dw VaporeonIcon
+	dw JolteonIcon
+	dw FlareonIcon
+	dw PorygonIcon
+	dw OmanyteIcon
+	dw OmastarIcon
+	dw KabutoIcon
+	dw KabutopsIcon
+	dw AerodactylIcon
+	dw SnorlaxIcon
+	dw ArticunoIcon
+	dw ZapdosIcon
+	dw MoltresIcon
+	dw DratiniIcon
+	dw DragonairIcon
+	dw DragoniteIcon
+	dw MewtwoIcon
+	dw MewIcon
+	dw ChikoritaIcon
+	dw BayleefIcon
+	dw MeganiumIcon
+	dw CyndaquilIcon
+	dw QuilavaIcon
+	dw TyphlosionIcon
+	dw TotodileIcon
+	dw CroconawIcon
+	dw FeraligatrIcon
+	dw SentretIcon
+	dw FurretIcon
+	dw HoothootIcon
+	dw NoctowlIcon
+	dw LedybaIcon
+	dw LedianIcon
+	dw SpinarakIcon
+	dw AriadosIcon
+	dw CrobatIcon
+	dw ChinchouIcon
+	dw LanturnIcon
+	dw PichuIcon
+	dw CleffaIcon
+	dw IgglybuffIcon
+	dw TogepiIcon
+	dw TogeticIcon
+	dw NatuIcon
+	dw XatuIcon
+	dw MareepIcon
+	dw FlaaffyIcon
+	dw AmpharosIcon
+	dw BellossomIcon
+	dw MarillIcon
+	dw AzumarillIcon
+	dw SudowoodoIcon
+	dw PolitoedIcon
+	dw HoppipIcon
+	dw SkiploomIcon
+	dw JumpluffIcon
+	dw AipomIcon
+	dw SunkernIcon
+	dw SunfloraIcon
+	dw YanmaIcon
+	dw WooperIcon
+	dw QuagsireIcon
+	dw EspeonIcon
+	dw UmbreonIcon
+	dw MurkrowIcon
+	dw SlowkingIcon
+	dw MisdreavusIcon
+	dw UnownIcon
+	dw WobbuffetIcon
+	dw GirafarigIcon
+	dw PinecoIcon
+	dw ForretressIcon
+	dw DunsparceIcon
+	dw GligarIcon
+	dw SteelixIcon
+	dw SnubbullIcon
+	dw GranbullIcon
+	dw QwilfishIcon
+	dw ScizorIcon
+	dw ShuckleIcon
+	dw HeracrossIcon
+	dw SneaselIcon
+	dw TeddiursaIcon
+	dw UrsaringIcon
+	dw SlugmaIcon
+	dw MagcargoIcon
+	dw SwinubIcon
+	dw PiloswineIcon
+	dw CorsolaIcon
+	dw RemoraidIcon
+	dw OctilleryIcon
+	dw DelibirdIcon
+	dw MantineIcon
+	dw SkarmoryIcon
+	dw HoundourIcon
+	dw HoundoomIcon
+	dw KingdraIcon
+	dw PhanpyIcon
+	dw DonphanIcon
+	dw Porygon2Icon
+	dw StantlerIcon
+	dw SmeargleIcon
+	dw TyrogueIcon
+	dw HitmontopIcon
+	dw SmoochumIcon
+	dw ElekidIcon
+	dw MagbyIcon
+	dw MiltankIcon
+	dw BlisseyIcon
+	dw RaikouIcon
+	dw EnteiIcon
+	dw SuicuneIcon
+	dw LarvitarIcon
+	dw PupitarIcon
+	dw TyranitarIcon
+	dw LugiaIcon
+	dw HoOhIcon
+	dw CelebiIcon
+	dw EggIcon
	assert_table_length NUM_ICONS + 1

```
</details>

***

Give individual menu icons for every Pokémon.

Edit [data/pokemon/menu_icons.asm](../blob/master/data/pokemon/menu_icons.asm):

<details> 
  <summary><b>Click here to view code</b></summary>

```diff
; party menu icons

MonMenuIcons:
	table_width 1, MonMenuIcons
	db ICON_BULBASAUR   ; BULBASAUR
-	db ICON_BULBASAUR   ; IVYSAUR
-	db ICON_BULBASAUR   ; VENUSAUR
+	db ICON_IVYSAUR     ; IVYSAUR
+	db ICON_VENUSAUR    ; VENUSAUR
	db ICON_CHARMANDER  ; CHARMANDER
-	db ICON_CHARMANDER  ; CHARMELEON
-	db ICON_BIGMON      ; CHARIZARD
+	db ICON_CHARMELEON  ; CHARMELEONN
+	db ICON_CHARIZARD   ; CHARIZARD
	db ICON_SQUIRTLE    ; SQUIRTLE
-	db ICON_SQUIRTLE    ; WARTORTLE
-	db ICON_SQUIRTLE    ; BLASTOISE
-	db ICON_CATERPILLAR ; CATERPIE
-	db ICON_CATERPILLAR ; METAPOD
-	db ICON_MOTH        ; BUTTERFREE
-	db ICON_CATERPILLAR ; WEEDLE
-	db ICON_CATERPILLAR ; KAKUNA
-	db ICON_BUG         ; BEEDRILL
-	db ICON_BIRD        ; PIDGEY
-	db ICON_BIRD        ; PIDGEOTTO
-	db ICON_BIRD        ; PIDGEOT
-	db ICON_FOX         ; RATTATA
-	db ICON_FOX         ; RATICATE
-	db ICON_BIRD        ; SPEAROW
-	db ICON_BIRD        ; FEAROW
-	db ICON_SERPENT     ; EKANS
-	db ICON_SERPENT     ; ARBOK
+	db ICON_WARTORTLE   ; WARTORTLE
+	db ICON_BLASTOISE   ; BLASTOISE
+	db ICON_CATERPIE    ; CATERPIE
+	db ICON_METAPOD     ; METAPOD
+	db ICON_BUTTERFREE  ; BUTTERFREEE
+	db ICON_WEEDLE      ; WEEDLE
+	db ICON_KAKUNA      ; KAKUNA
+	db ICON_BEEDRILL    ; BEEDRILL
+	db ICON_PIDGEY      ; PIDGEY
+	db ICON_PIDGEOTTO   ; PIDGEOTTO
+	db ICON_PIDGEOT     ; PIDGEOT
+	db ICON_RATTATA     ; RATTATA
+	db ICON_RATICATE    ; RATICATE
+	db ICON_SPEAROW     ; SPEAROW
+	db ICON_FEAROW      ; FEAROW
+	db ICON_EKANS       ; EKANS
+	db ICON_ARBOK       ; ARBOK
	db ICON_PIKACHU     ; PIKACHU
-	db ICON_PIKACHU     ; RAICHU
-	db ICON_MONSTER     ; SANDSHREW
-	db ICON_MONSTER     ; SANDSLASH
-	db ICON_FOX         ; NIDORAN_F
-	db ICON_FOX         ; NIDORINA
-	db ICON_MONSTER     ; NIDOQUEEN
-	db ICON_FOX         ; NIDORAN_M
-	db ICON_FOX         ; NIDORINO
-	db ICON_MONSTER     ; NIDOKING
+	db ICON_RAICHU      ; RAICHU
+	db ICON_SANDSHREW   ; SANDSHREW
+	db ICON_SANDSLASH   ; SANDSLASH
+	db ICON_NIDORAN_F   ; NIDORAN_F
+	db ICON_NIDORINA    ; NIDORINA
+	db ICON_NIDOQUEEN   ; NIDOQUEEN
+	db ICON_NIDORAN_M   ; NIDORAN_M
+	db ICON_NIDORINO    ; NIDORINO
+	db ICON_NIDOKING    ; NIDOKING
	db ICON_CLEFAIRY    ; CLEFAIRY
-	db ICON_CLEFAIRY    ; CLEFABLE
-	db ICON_FOX         ; VULPIX
-	db ICON_FOX         ; NINETALES
+	db ICON_CLEFABLE    ; CLEFABLE
+	db ICON_VULPIX      ; VULPIX
+	db ICON_NINETALES   ; NINETALES
	db ICON_JIGGLYPUFF  ; JIGGLYPUFF
-	db ICON_JIGGLYPUFF  ; WIGGLYTUFF
-	db ICON_BAT         ; ZUBAT
-	db ICON_BAT         ; GOLBAT
+	db ICON_WIGGLYTUFF  ; WIGGLYTUFFF
+	db ICON_ZUBAT       ; ZUBAT
+	db ICON_GOLBAT      ; GOLBAT
	db ICON_ODDISH      ; ODDISH
-	db ICON_ODDISH      ; GLOOM
-	db ICON_ODDISH      ; VILEPLUME
-	db ICON_BUG         ; PARAS
-	db ICON_BUG         ; PARASECT
-	db ICON_CATERPILLAR ; VENONAT
-	db ICON_MOTH        ; VENOMOTH
+	db ICON_GLOOM       ; GLOOM
+	db ICON_VILEPLUME   ; VILEPLUME
+	db ICON_PARAS       ; PARAS
+	db ICON_PARASECT    ; PARASECT
+	db ICON_VENONAT     ; VENONAT
+	db ICON_VENOMOTH    ; VENOMOTH
	db ICON_DIGLETT     ; DIGLETT
-	db ICON_DIGLETT     ; DUGTRIO
-	db ICON_FOX         ; MEOWTH
-	db ICON_FOX         ; PERSIAN
-	db ICON_MONSTER     ; PSYDUCK
-	db ICON_MONSTER     ; GOLDUCK
-	db ICON_FIGHTER     ; MANKEY
-	db ICON_FIGHTER     ; PRIMEAPE
-	db ICON_FOX         ; GROWLITHE
-	db ICON_FOX         ; ARCANINE
+	db ICON_DUGTRIO     ; DUGTRIO
+	db ICON_MEOWTH      ; MEOWTH
+	db ICON_PERSIAN     ; PERSIAN
+	db ICON_PSYDUCK     ; PSYDUCK
+	db ICON_GOLDUCK     ; GOLDUCK
+	db ICON_MANKEY      ; MANKEY
+	db ICON_PRIMEAPE    ; PRIMEAPE
+	db ICON_GROWLITHE   ; GROWLITHE
+	db ICON_ARCANINE    ; ARCANINE
	db ICON_POLIWAG     ; POLIWAG
-	db ICON_POLIWAG     ; POLIWHIRL
-	db ICON_POLIWAG     ; POLIWRATH
-	db ICON_HUMANSHAPE  ; ABRA
-	db ICON_HUMANSHAPE  ; KADABRA
-	db ICON_HUMANSHAPE  ; ALAKAZAM
-	db ICON_FIGHTER     ; MACHOP
-	db ICON_FIGHTER     ; MACHOKE
-	db ICON_FIGHTER     ; MACHAMP
-	db ICON_ODDISH      ; BELLSPROUT
-	db ICON_ODDISH      ; WEEPINBELL
-	db ICON_ODDISH      ; VICTREEBEL
-	db ICON_JELLYFISH   ; TENTACOOL
-	db ICON_JELLYFISH   ; TENTACRUEL
+	db ICON_POLIWHIRL   ; POLIWHIRL
+	db ICON_POLIWRATH   ; POLIWRATH
+	db ICON_ABRA        ; ABRA
+	db ICON_KADABRA     ; KADABRA
+	db ICON_ALAKAZAM    ; ALAKAZAM
+	db ICON_MACHOP      ; MACHOP
+	db ICON_MACHOKE     ; MACHOKE
+	db ICON_MACHAMP     ; MACHAMP
+	db ICON_BELLSPROUT  ; BELLSPROUTT
+	db ICON_WEEPINBELL  ; WEEPINBELL
+	db ICON_VICTREEBEL  ; VICTREEBEL
+	db ICON_TENTACOOL   ; TENTACOOL
+	db ICON_TENTACRUEL  ; TENTACRUEL
	db ICON_GEODUDE     ; GEODUDE
-	db ICON_GEODUDE     ; GRAVELER
-	db ICON_GEODUDE     ; GOLEM
-	db ICON_EQUINE      ; PONYTA
-	db ICON_EQUINE      ; RAPIDASH
+	db ICON_GRAVELER    ; GRAVELER
+	db ICON_GOLEM       ; GOLEM
+	db ICON_PONYTA      ; PONYTA
+	db ICON_RAPIDASH    ; RAPIDASH
	db ICON_SLOWPOKE    ; SLOWPOKE
-	db ICON_SLOWPOKE    ; SLOWBRO
-	db ICON_VOLTORB     ; MAGNEMITE
-	db ICON_VOLTORB     ; MAGNETON
-	db ICON_BIRD        ; FARFETCH_D
-	db ICON_BIRD        ; DODUO
-	db ICON_BIRD        ; DODRIO
-	db ICON_LAPRAS      ; SEEL
-	db ICON_LAPRAS      ; DEWGONG
-	db ICON_BLOB        ; GRIMER
-	db ICON_BLOB        ; MUK
-	db ICON_SHELL       ; SHELLDER
-	db ICON_SHELL       ; CLOYSTER
-	db ICON_GHOST       ; GASTLY
-	db ICON_GHOST       ; HAUNTER
-	db ICON_GHOST       ; GENGAR
-	db ICON_SERPENT     ; ONIX
-	db ICON_HUMANSHAPE  ; DROWZEE
-	db ICON_HUMANSHAPE  ; HYPNO
-	db ICON_SHELL       ; KRABBY
-	db ICON_SHELL       ; KINGLER
+	db ICON_SLOWBRO     ; SLOWBRO
+	db ICON_MAGNEMITE   ; MAGNEMITE
+	db ICON_MAGNETON    ; MAGNETON
+	db ICON_FARFETCHD   ; FARFETCH_D
+	db ICON_DODUO       ; DODUO
+	db ICON_DODRIO      ; DODRIO
+	db ICON_SEEL        ; SEEL
+	db ICON_DEWGONG     ; DEWGONG
+	db ICON_GRIMER      ; GRIMER
+	db ICON_MUK         ; MUK
+	db ICON_SHELLDER    ; SHELLDER
+	db ICON_CLOYSTER    ; CLOYSTER
+	db ICON_GASTLY      ; GASTLY
+	db ICON_HAUNTER     ; HAUNTER
+	db ICON_GENGAR      ; GENGAR
+	db ICON_ONIX        ; ONIX
+	db ICON_DROWZEE     ; DROWZEE
+	db ICON_HYPNO       ; HYPNO
+	db ICON_KRABBY      ; KRABBY
+	db ICON_KINGLER     ; KINGLER
	db ICON_VOLTORB     ; VOLTORB
-	db ICON_VOLTORB     ; ELECTRODE
-	db ICON_ODDISH      ; EXEGGCUTE
-	db ICON_ODDISH      ; EXEGGUTOR
-	db ICON_MONSTER     ; CUBONE
-	db ICON_MONSTER     ; MAROWAK
-	db ICON_FIGHTER     ; HITMONLEE
-	db ICON_FIGHTER     ; HITMONCHAN
-	db ICON_MONSTER     ; LICKITUNG
-	db ICON_BLOB        ; KOFFING
-	db ICON_BLOB        ; WEEZING
-	db ICON_EQUINE      ; RHYHORN
-	db ICON_MONSTER     ; RHYDON
-	db ICON_CLEFAIRY    ; CHANSEY
-	db ICON_ODDISH      ; TANGELA
-	db ICON_MONSTER     ; KANGASKHAN
-	db ICON_FISH        ; HORSEA
-	db ICON_FISH        ; SEADRA
-	db ICON_FISH        ; GOLDEEN
-	db ICON_FISH        ; SEAKING
+	db ICON_ELECTRODE   ; ELECTRODE
+	db ICON_EXEGGCUTE   ; EXEGGCUTE
+	db ICON_EXEGGUTOR   ; EXEGGUTOR
+	db ICON_CUBONE      ; CUBONE
+	db ICON_MAROWAK     ; MAROWAK
+	db ICON_HITMONLEE   ; HITMONLEE
+	db ICON_HITMONCHAN  ; HITMONCHAN
+	db ICON_LICKITUNG   ; LICKITUNG
+	db ICON_KOFFING     ; KOFFING
+	db ICON_WEEZING     ; WEEZING
+	db ICON_RHYHORN     ; RHYHORN
+	db ICON_RHYDON      ; RHYDON
+	db ICON_CHANSEY     ; CHANSEY
+	db ICON_TANGELA     ; TANGELA
+	db ICON_KANGASKHAN  ; KANGASKHAN
+	db ICON_HORSEA      ; HORSEA
+	db ICON_SEADRA      ; SEADRA
+	db ICON_GOLDEEN     ; GOLDEEN
+	db ICON_SEAKING     ; SEAKING
	db ICON_STARYU      ; STARYU
-	db ICON_STARYU      ; STARMIE
-	db ICON_HUMANSHAPE  ; MR__MIME
-	db ICON_BUG         ; SCYTHER
-	db ICON_HUMANSHAPE  ; JYNX
-	db ICON_HUMANSHAPE  ; ELECTABUZZ
-	db ICON_HUMANSHAPE  ; MAGMAR
-	db ICON_BUG         ; PINSIR
-	db ICON_EQUINE      ; TAUROS
-	db ICON_FISH        ; MAGIKARP
+	db ICON_STARMIE     ; STARMIE
+	db ICON_MRMIME      ; MR__MIME
+	db ICON_SCYTHER     ; SCYTHER
+	db ICON_JYNX        ; JYNX
+	db ICON_ELECTABUZZ  ; ELECTABUZZZ
+	db ICON_MAGMAR      ; MAGMAR
+	db ICON_PINSIR      ; PINSIR
+	db ICON_TAUROS      ; TAUROS
+	db ICON_MAGIKARP    ; MAGIKARP
	db ICON_GYARADOS    ; GYARADOS
	db ICON_LAPRAS      ; LAPRAS
-	db ICON_BLOB        ; DITTO
-	db ICON_FOX         ; EEVEE
-	db ICON_FOX         ; VAPOREON
-	db ICON_FOX         ; JOLTEON
-	db ICON_FOX         ; FLAREON
-	db ICON_VOLTORB     ; PORYGON
-	db ICON_SHELL       ; OMANYTE
-	db ICON_SHELL       ; OMASTAR
-	db ICON_SHELL       ; KABUTO
-	db ICON_SHELL       ; KABUTOPS
-	db ICON_BIRD        ; AERODACTYL
+	db ICON_DITTO       ; DITTO
+	db ICON_EEVEE       ; EEVEE
+	db ICON_VAPOREON    ; VAPOREON
+	db ICON_JOLTEON     ; JOLTEON
+	db ICON_FLAREON     ; FLAREON
+	db ICON_PORYGON     ; PORYGON
+	db ICON_OMANYTE     ; OMANYTE
+	db ICON_OMASTAR     ; OMASTAR
+	db ICON_KABUTO      ; KABUTO
+	db ICON_KABUTOPS    ; KABUTOPS
+	db ICON_AERODACTYL  ; AERODACTYL
	db ICON_SNORLAX     ; SNORLAX
-	db ICON_BIRD        ; ARTICUNO
-	db ICON_BIRD        ; ZAPDOS
-	db ICON_BIRD        ; MOLTRES
-	db ICON_SERPENT     ; DRATINI
-	db ICON_SERPENT     ; DRAGONAIR
-	db ICON_BIGMON      ; DRAGONITE
-	db ICON_HUMANSHAPE  ; MEWTWO
-	db ICON_HUMANSHAPE  ; MEW
-	db ICON_ODDISH      ; CHIKORITA
-	db ICON_ODDISH      ; BAYLEEF
-	db ICON_ODDISH      ; MEGANIUM
-	db ICON_FOX         ; CYNDAQUIL
-	db ICON_FOX         ; QUILAVA
-	db ICON_FOX         ; TYPHLOSION
-	db ICON_MONSTER     ; TOTODILE
-	db ICON_MONSTER     ; CROCONAW
-	db ICON_MONSTER     ; FERALIGATR
-	db ICON_FOX         ; SENTRET
-	db ICON_FOX         ; FURRET
-	db ICON_BIRD        ; HOOTHOOT
-	db ICON_BIRD        ; NOCTOWL
-	db ICON_BUG         ; LEDYBA
-	db ICON_BUG         ; LEDIAN
-	db ICON_BUG         ; SPINARAK
-	db ICON_BUG         ; ARIADOS
-	db ICON_BAT         ; CROBAT
-	db ICON_FISH        ; CHINCHOU
-	db ICON_FISH        ; LANTURN
-	db ICON_PIKACHU     ; PICHU
-	db ICON_CLEFAIRY    ; CLEFFA
-	db ICON_JIGGLYPUFF  ; IGGLYBUFF
-	db ICON_CLEFAIRY    ; TOGEPI
-	db ICON_BIRD        ; TOGETIC
-	db ICON_BIRD        ; NATU
-	db ICON_BIRD        ; XATU
-	db ICON_FOX         ; MAREEP
-	db ICON_MONSTER     ; FLAAFFY
-	db ICON_MONSTER     ; AMPHAROS
-	db ICON_ODDISH      ; BELLOSSOM
-	db ICON_JIGGLYPUFF  ; MARILL
-	db ICON_JIGGLYPUFF  ; AZUMARILL
+	db ICON_ARTICUNO    ; ARTICUNO
+	db ICON_ZAPDOS      ; ZAPDOS
+	db ICON_MOLTRES     ; MOLTRES
+	db ICON_DRATINI     ; DRATINI
+	db ICON_DRAGONAIR   ; DRAGONAIR
+	db ICON_DRAGONITE   ; DRAGONITE
+	db ICON_MEWTWO      ; MEWTWO
+	db ICON_MEW         ; MEW
+	db ICON_CHIKORITA   ; CHIKORITA
+	db ICON_BAYLEEF     ; BAYLEEF
+	db ICON_MEGANIUM    ; MEGANIUM
+	db ICON_CYNDAQUIL   ; CYNDAQUIL
+	db ICON_QUILAVA     ; QUILAVA
+	db ICON_TYPHLOSION  ; TYPHLOSION
+	db ICON_TOTODILE    ; TOTODILE
+	db ICON_CROCONAW    ; CROCONAW
+	db ICON_FERALIGATR  ; FERALIGATR
+	db ICON_SENTRET     ; SENTRET
+	db ICON_FURRET      ; FURRET
+	db ICON_HOOTHOOT    ; HOOTHOOT
+	db ICON_NOCTOWL     ; NOCTOWL
+	db ICON_LEDYBA      ; LEDYBA
+	db ICON_LEDIAN      ; LEDIAN
+	db ICON_SPINARAK    ; SPINARAK
+	db ICON_ARIADOS     ; ARIADOS
+	db ICON_CROBAT      ; CROBAT
+	db ICON_CHINCHOU    ; CHINCHOU
+	db ICON_LANTURN     ; LANTURN
+	db ICON_PICHU       ; PICHU
+	db ICON_CLEFFA      ; CLEFFA
+	db ICON_IGGLYBUFF   ; IGGLYBUFF
+	db ICON_TOGEPI      ; TOGEPI
+	db ICON_TOGETIC     ; TOGETIC
+	db ICON_NATU        ; NATU
+	db ICON_XATU        ; XATU
+	db ICON_MAREEP      ; MAREEP
+	db ICON_FLAAFFY     ; FLAAFFY
+	db ICON_AMPHAROS    ; AMPHAROS
+	db ICON_BELLOSSOM   ; BELLOSSOM
+	db ICON_MARILL      ; MARILL
+	db ICON_AZUMARILL   ; AZUMARILL
	db ICON_SUDOWOODO   ; SUDOWOODO
-	db ICON_POLIWAG     ; POLITOED
-	db ICON_ODDISH      ; HOPPIP
-	db ICON_ODDISH      ; SKIPLOOM
-	db ICON_ODDISH      ; JUMPLUFF
-	db ICON_MONSTER     ; AIPOM
-	db ICON_ODDISH      ; SUNKERN
-	db ICON_ODDISH      ; SUNFLORA
-	db ICON_BUG         ; YANMA
-	db ICON_MONSTER     ; WOOPER
-	db ICON_MONSTER     ; QUAGSIRE
-	db ICON_FOX         ; ESPEON
-	db ICON_FOX         ; UMBREON
-	db ICON_BIRD        ; MURKROW
-	db ICON_SLOWPOKE    ; SLOWKING
-	db ICON_GHOST       ; MISDREAVUS
+	db ICON_POLITOED    ; POLITOED
+	db ICON_HOPPIP      ; HOPPIP
+	db ICON_SKIPLOOM    ; SKIPLOOM
+	db ICON_JUMPLUFF    ; JUMPLUFF
+	db ICON_AIPOM       ; AIPOM
+	db ICON_SUNKERN     ; SUNKERN
+	db ICON_SUNFLORA    ; SUNFLORA
+	db ICON_YANMA       ; YANMA
+	db ICON_WOOPER      ; WOOPER
+	db ICON_QUAGSIRE    ; QUAGSIRE
+	db ICON_ESPEON      ; ESPEON
+	db ICON_UMBREON     ; UMBREON
+	db ICON_MURKROW     ; MURKROW
+	db ICON_SLOWKING    ; SLOWKING
+	db ICON_MISDREAVUS  ; MISDREAVUS
	db ICON_UNOWN       ; UNOWN
-	db ICON_GHOST       ; WOBBUFFET
-	db ICON_EQUINE      ; GIRAFARIG
-	db ICON_BUG         ; PINECO
-	db ICON_BUG         ; FORRETRESS
-	db ICON_SERPENT     ; DUNSPARCE
-	db ICON_BUG         ; GLIGAR
-	db ICON_SERPENT     ; STEELIX
-	db ICON_MONSTER     ; SNUBBULL
-	db ICON_MONSTER     ; GRANBULL
-	db ICON_FISH        ; QWILFISH
-	db ICON_BUG         ; SCIZOR
-	db ICON_BUG         ; SHUCKLE
-	db ICON_BUG         ; HERACROSS
-	db ICON_FOX         ; SNEASEL
-	db ICON_MONSTER     ; TEDDIURSA
-	db ICON_MONSTER     ; URSARING
-	db ICON_BLOB        ; SLUGMA
-	db ICON_BLOB        ; MAGCARGO
-	db ICON_EQUINE      ; SWINUB
-	db ICON_EQUINE      ; PILOSWINE
-	db ICON_SHELL       ; CORSOLA
-	db ICON_FISH        ; REMORAID
-	db ICON_FISH        ; OCTILLERY
-	db ICON_MONSTER     ; DELIBIRD
-	db ICON_FISH        ; MANTINE
-	db ICON_BIRD        ; SKARMORY
-	db ICON_FOX         ; HOUNDOUR
-	db ICON_FOX         ; HOUNDOOM
-	db ICON_BIGMON      ; KINGDRA
-	db ICON_EQUINE      ; PHANPY
-	db ICON_EQUINE      ; DONPHAN
-	db ICON_VOLTORB     ; PORYGON2
-	db ICON_EQUINE      ; STANTLER
-	db ICON_MONSTER     ; SMEARGLE
-	db ICON_FIGHTER     ; TYROGUE
-	db ICON_FIGHTER     ; HITMONTOP
-	db ICON_HUMANSHAPE  ; SMOOCHUM
-	db ICON_HUMANSHAPE  ; ELEKID
-	db ICON_HUMANSHAPE  ; MAGBY
-	db ICON_EQUINE      ; MILTANK
-	db ICON_CLEFAIRY    ; BLISSEY
-	db ICON_FOX         ; RAIKOU
-	db ICON_FOX         ; ENTEI
-	db ICON_FOX         ; SUICUNE
-	db ICON_MONSTER     ; LARVITAR
-	db ICON_MONSTER     ; PUPITAR
-	db ICON_MONSTER     ; TYRANITAR
+	db ICON_WOBBUFFET   ; WOBBUFFET
+	db ICON_GIRAFARIG   ; GIRAFARIG
+	db ICON_PINECO      ; PINECO
+	db ICON_FORRETRESS  ; FORRETRESS
+	db ICON_DUNSPARCE   ; DUNSPARCE
+	db ICON_GLIGAR      ; GLIGAR
+	db ICON_STEELIX     ; STEELIX
+	db ICON_SNUBBULL    ; SNUBBULL
+	db ICON_GRANBULL    ; GRANBULL
+	db ICON_QWILFISH    ; QWILFISH
+	db ICON_SCIZOR      ; SCIZOR
+	db ICON_SHUCKLE     ; SHUCKLE
+	db ICON_HERACROSS   ; HERACROSS
+	db ICON_SNEASEL     ; SNEASEL
+	db ICON_TEDDIURSA   ; TEDDIURSA
+	db ICON_URSARING    ; URSARING
+	db ICON_SLUGMA      ; SLUGMA
+	db ICON_MAGCARGO    ; MAGCARGO
+	db ICON_SWINUB      ; SWINUB
+	db ICON_PILOSWINE   ; PILOSWINE
+	db ICON_CORSOLA     ; CORSOLA
+	db ICON_REMORAID    ; REMORAID
+	db ICON_OCTILLERY   ; OCTILLERY
+	db ICON_DELIBIRD    ; DELIBIRD
+	db ICON_MANTINE     ; MANTINE
+	db ICON_SKARMORY    ; SKARMORY
+	db ICON_HOUNDOUR    ; HOUNDOUR
+	db ICON_HOUNDOOM    ; HOUNDOOM
+	db ICON_KINGDRA     ; KINGDRA
+	db ICON_PHANPY      ; PHANPY
+	db ICON_DONPHAN     ; DONPHAN
+	db ICON_PORYGON2    ; PORYGON2
+	db ICON_STANTLER    ; STANTLER
+	db ICON_SMEARGLE    ; SMEARGLE
+	db ICON_TYROGUE     ; TYROGUE
+	db ICON_HITMONTOP   ; HITMONTOP
+	db ICON_SMOOCHUM    ; SMOOCHUM
+	db ICON_ELEKID      ; ELEKID
+	db ICON_MAGBY       ; MAGBY
+	db ICON_MILTANK     ; MILTANK
+	db ICON_BLISSEY     ; BLISSEY
+	db ICON_RAIKOU      ; RAIKOU
+	db ICON_ENTEI       ; ENTEI
+	db ICON_SUICUNE     ; SUICUNE
+	db ICON_LARVITAR    ; LARVITAR
+	db ICON_PUPITAR     ; PUPITAR
+	db ICON_TYRANITAR   ; TYRANITAR
	db ICON_LUGIA       ; LUGIA
	db ICON_HO_OH       ; HO_OH
	db ICON_CELEBI      ; CELEBI
	assert_table_length NUM_POKEMON
```
</details>

***

But when you add all 251 icons at once, `make` gives an error:

```
ERROR: main.asm(315) -> engine/gfx/mon_icons.asm(471) -> gfx/icons.asm(42):
    Section 'bank23' is too big (max size = 0x4000 bytes).
```

That many icons won't fit in one ROM bank. We'll have to split them into multiple sections.

How many icons *can* fit in a bank? Well, a bank is $4000 = 16,384 bytes. An icon has two frames, each 16x16 pixels, encoded with two bits per pixel (hence "2bpp"), and eight bits are in a byte. So each icon uses 128 bytes, and 16,384 / 128 = 128 icons can fit in a bank. That means two banks will be enough for the 252 icons we need (251 Pokémon plus Egg).

Re-Edit [gfx/icons.asm](../blob/master/gfx/icons.asm):

<details> 
  <summary><b>Click here to view code</b></summary>

```diff
-Icons: ; used only for BANK(Icons)
+SECTION "Mon Icons 1", ROMX

NullIcon:
BulbasaurIcon:    INCBIN "gfx/icons/bulbasaur.2bpp"
IvysaurIcon:      INCBIN "gfx/icons/ivysaur.2bpp"
VenusaurIcon:     INCBIN "gfx/icons/venusaur.2bpp"
CharmanderIcon:   INCBIN "gfx/icons/charmander.2bpp"
CharmeleonIcon:   INCBIN "gfx/icons/charmeleon.2bpp"
CharizardIcon:    INCBIN "gfx/icons/charizard.2bpp"
SquirtleIcon:     INCBIN "gfx/icons/squirtle.2bpp"
WartortleIcon:    INCBIN "gfx/icons/wartortle.2bpp"
BlastoiseIcon:    INCBIN "gfx/icons/blastoise.2bpp"
CaterpieIcon:     INCBIN "gfx/icons/caterpie.2bpp"
MetapodIcon:      INCBIN "gfx/icons/metapod.2bpp"
ButterfreeIcon:   INCBIN "gfx/icons/butterfree.2bpp"
WeedleIcon:       INCBIN "gfx/icons/weedle.2bpp"
KakunaIcon:       INCBIN "gfx/icons/kakuna.2bpp"
BeedrillIcon:     INCBIN "gfx/icons/beedrill.2bpp"
PidgeyIcon:       INCBIN "gfx/icons/pidgey.2bpp"
PidgeottoIcon:    INCBIN "gfx/icons/pidgeotto.2bpp"
PidgeotIcon:      INCBIN "gfx/icons/pidgeot.2bpp"
RattataIcon:      INCBIN "gfx/icons/rattata.2bpp"
RaticateIcon:     INCBIN "gfx/icons/raticate.2bpp"
SpearowIcon:      INCBIN "gfx/icons/spearow.2bpp"
FearowIcon:       INCBIN "gfx/icons/fearow.2bpp"
EkansIcon:        INCBIN "gfx/icons/ekans.2bpp"
ArbokIcon:        INCBIN "gfx/icons/arbok.2bpp"
PikachuIcon:      INCBIN "gfx/icons/pikachu.2bpp"
RaichuIcon:       INCBIN "gfx/icons/raichu.2bpp"
SandshrewIcon:    INCBIN "gfx/icons/sandshrew.2bpp"
SandslashIcon:    INCBIN "gfx/icons/sandslash.2bpp"
NidoranFIcon:     INCBIN "gfx/icons/nidoranf.2bpp"
NidorinaIcon:     INCBIN "gfx/icons/nidorina.2bpp"
NidoqueenIcon:    INCBIN "gfx/icons/nidoqueen.2bpp"
NidoranMIcon:     INCBIN "gfx/icons/nidoranm.2bpp"
NidorinoIcon:     INCBIN "gfx/icons/nidorino.2bpp"
NidokingIcon:     INCBIN "gfx/icons/nidoking.2bpp"
ClefairyIcon:     INCBIN "gfx/icons/clefairy.2bpp"
ClefableIcon:     INCBIN "gfx/icons/clefable.2bpp"
VulpixIcon:       INCBIN "gfx/icons/vulpix.2bpp"
NinetalesIcon:    INCBIN "gfx/icons/ninetales.2bpp"
JigglypuffIcon:   INCBIN "gfx/icons/jigglypuff.2bpp"
WigglytuffIcon:   INCBIN "gfx/icons/wigglytuff.2bpp"
ZubatIcon:        INCBIN "gfx/icons/zubat.2bpp"
GolbatIcon:       INCBIN "gfx/icons/golbat.2bpp"
OddishIcon:       INCBIN "gfx/icons/oddish.2bpp"
GloomIcon:        INCBIN "gfx/icons/gloom.2bpp"
VileplumeIcon:    INCBIN "gfx/icons/vileplume.2bpp"
ParasIcon:        INCBIN "gfx/icons/paras.2bpp"
ParasectIcon:     INCBIN "gfx/icons/parasect.2bpp"
VenonatIcon:      INCBIN "gfx/icons/venonat.2bpp"
VenomothIcon:     INCBIN "gfx/icons/venomoth.2bpp"
DiglettIcon:      INCBIN "gfx/icons/diglett.2bpp"
DugtrioIcon:      INCBIN "gfx/icons/dugtrio.2bpp"
MeowthIcon:       INCBIN "gfx/icons/meowth.2bpp"
PersianIcon:      INCBIN "gfx/icons/persian.2bpp"
PsyduckIcon:      INCBIN "gfx/icons/psyduck.2bpp"
GolduckIcon:      INCBIN "gfx/icons/golduck.2bpp"
MankeyIcon:       INCBIN "gfx/icons/mankey.2bpp"
PrimeapeIcon:     INCBIN "gfx/icons/primeape.2bpp"
GrowlitheIcon:    INCBIN "gfx/icons/growlithe.2bpp"
ArcanineIcon:     INCBIN "gfx/icons/arcanine.2bpp"
PoliwagIcon:      INCBIN "gfx/icons/poliwag.2bpp"
PoliwhirlIcon:    INCBIN "gfx/icons/poliwhirl.2bpp"
PoliwrathIcon:    INCBIN "gfx/icons/poliwrath.2bpp"
AbraIcon:         INCBIN "gfx/icons/abra.2bpp"
KadabraIcon:      INCBIN "gfx/icons/kadabra.2bpp"
AlakazamIcon:     INCBIN "gfx/icons/alakazam.2bpp"
MachopIcon:       INCBIN "gfx/icons/machop.2bpp"
MachokeIcon:      INCBIN "gfx/icons/machoke.2bpp"
MachampIcon:      INCBIN "gfx/icons/machamp.2bpp"
BellsproutIcon:   INCBIN "gfx/icons/bellsprout.2bpp"
WeepinbellIcon:   INCBIN "gfx/icons/weepinbell.2bpp"
VictreebelIcon:   INCBIN "gfx/icons/victreebel.2bpp"
TentacoolIcon:    INCBIN "gfx/icons/tentacool.2bpp"
TentacruelIcon:   INCBIN "gfx/icons/tentacruel.2bpp"
GeodudeIcon:      INCBIN "gfx/icons/geodude.2bpp"
GravelerIcon:     INCBIN "gfx/icons/graveler.2bpp"
GolemIcon:        INCBIN "gfx/icons/golem.2bpp"
PonytaIcon:       INCBIN "gfx/icons/ponyta.2bpp"
RapidashIcon:     INCBIN "gfx/icons/rapidash.2bpp"
SlowpokeIcon:     INCBIN "gfx/icons/slowpoke.2bpp"
SlowbroIcon:      INCBIN "gfx/icons/slowbro.2bpp"
MagnemiteIcon:    INCBIN "gfx/icons/magnemite.2bpp"
MagnetonIcon:     INCBIN "gfx/icons/magneton.2bpp"
FarfetchDIcon:    INCBIN "gfx/icons/farfetch_d.2bpp"
DoduoIcon:        INCBIN "gfx/icons/doduo.2bpp"
DodrioIcon:       INCBIN "gfx/icons/dodrio.2bpp"
SeelIcon:         INCBIN "gfx/icons/seel.2bpp"
DewgongIcon:      INCBIN "gfx/icons/dewgong.2bpp"
GrimerIcon:       INCBIN "gfx/icons/grimer.2bpp"
MukIcon:          INCBIN "gfx/icons/muk.2bpp"
ShellderIcon:     INCBIN "gfx/icons/shellder.2bpp"
CloysterIcon:     INCBIN "gfx/icons/cloyster.2bpp"
GastlyIcon:       INCBIN "gfx/icons/gastly.2bpp"
HaunterIcon:      INCBIN "gfx/icons/haunter.2bpp"
GengarIcon:       INCBIN "gfx/icons/gengar.2bpp"
OnixIcon:         INCBIN "gfx/icons/onix.2bpp"
DrowzeeIcon:      INCBIN "gfx/icons/drowzee.2bpp"
HypnoIcon:        INCBIN "gfx/icons/hypno.2bpp"
KrabbyIcon:       INCBIN "gfx/icons/krabby.2bpp"
KinglerIcon:      INCBIN "gfx/icons/kingler.2bpp"
VoltorbIcon:      INCBIN "gfx/icons/voltorb.2bpp"
ElectrodeIcon:    INCBIN "gfx/icons/electrode.2bpp"
ExeggcuteIcon:    INCBIN "gfx/icons/exeggcute.2bpp"
ExeggutorIcon:    INCBIN "gfx/icons/exeggutor.2bpp"
CuboneIcon:       INCBIN "gfx/icons/cubone.2bpp"
MarowakIcon:      INCBIN "gfx/icons/marowak.2bpp"
HitmonleeIcon:    INCBIN "gfx/icons/hitmonlee.2bpp"
HitmonchanIcon:   INCBIN "gfx/icons/hitmonchan.2bpp"
LickitungIcon:    INCBIN "gfx/icons/lickitung.2bpp"
KoffingIcon:      INCBIN "gfx/icons/koffing.2bpp"
WeezingIcon:      INCBIN "gfx/icons/weezing.2bpp"
RhyhornIcon:      INCBIN "gfx/icons/rhyhorn.2bpp"
RhydonIcon:       INCBIN "gfx/icons/rhydon.2bpp"
ChanseyIcon:      INCBIN "gfx/icons/chansey.2bpp"
TangelaIcon:      INCBIN "gfx/icons/tangela.2bpp"
KangaskhanIcon:   INCBIN "gfx/icons/kangaskhan.2bpp"
HorseaIcon:       INCBIN "gfx/icons/horsea.2bpp"
SeadraIcon:       INCBIN "gfx/icons/seadra.2bpp"
GoldeenIcon:      INCBIN "gfx/icons/goldeen.2bpp"
SeakingIcon:      INCBIN "gfx/icons/seaking.2bpp"
StaryuIcon:       INCBIN "gfx/icons/staryu.2bpp"
StarmieIcon:      INCBIN "gfx/icons/starmie.2bpp"
MrMimeIcon:       INCBIN "gfx/icons/mrmime.2bpp"
ScytherIcon:      INCBIN "gfx/icons/scyther.2bpp"
JynxIcon:         INCBIN "gfx/icons/jynx.2bpp"
ElectabuzzIcon:   INCBIN "gfx/icons/electabuzz.2bpp"
MagmarIcon:       INCBIN "gfx/icons/magmar.2bpp"
PinsirIcon:       INCBIN "gfx/icons/pinsir.2bpp"
TaurosIcon:       INCBIN "gfx/icons/tauros.2bpp"
+
+SECTION "Mon Icons 2", ROMX
+
MagikarpIcon:     INCBIN "gfx/icons/magikarp.2bpp"
GyaradosIcon:     INCBIN "gfx/icons/gyarados.2bpp"
LaprasIcon:       INCBIN "gfx/icons/lapras.2bpp"
DittoIcon:        INCBIN "gfx/icons/ditto.2bpp"
EeveeIcon:        INCBIN "gfx/icons/eevee.2bpp"
VaporeonIcon:     INCBIN "gfx/icons/vaporeon.2bpp"
JolteonIcon:      INCBIN "gfx/icons/jolteon.2bpp"
FlareonIcon:      INCBIN "gfx/icons/flareon.2bpp"
PorygonIcon:      INCBIN "gfx/icons/porygon.2bpp"
OmanyteIcon:      INCBIN "gfx/icons/omanyte.2bpp"
OmastarIcon:      INCBIN "gfx/icons/omastar.2bpp"
KabutoIcon:       INCBIN "gfx/icons/kabuto.2bpp"
KabutopsIcon:     INCBIN "gfx/icons/kabutops.2bpp"
AerodactylIcon:   INCBIN "gfx/icons/aerodactyl.2bpp"
SnorlaxIcon:      INCBIN "gfx/icons/snorlax.2bpp"
ArticunoIcon:     INCBIN "gfx/icons/articuno.2bpp"
ZapdosIcon:       INCBIN "gfx/icons/zapdos.2bpp"
MoltresIcon:      INCBIN "gfx/icons/moltres.2bpp"
DratiniIcon:      INCBIN "gfx/icons/dratini.2bpp"
DragonairIcon:    INCBIN "gfx/icons/dragonair.2bpp"
DragoniteIcon:    INCBIN "gfx/icons/dragonite.2bpp"
MewtwoIcon:       INCBIN "gfx/icons/mewtwo.2bpp"
MewIcon:          INCBIN "gfx/icons/mew.2bpp"
ChikoritaIcon:    INCBIN "gfx/icons/chikorita.2bpp"
BayleefIcon:      INCBIN "gfx/icons/bayleef.2bpp"
MeganiumIcon:     INCBIN "gfx/icons/meganium.2bpp"
CyndaquilIcon:    INCBIN "gfx/icons/cyndaquil.2bpp"
QuilavaIcon:      INCBIN "gfx/icons/quilava.2bpp"
TyphlosionIcon:   INCBIN "gfx/icons/typhlosion.2bpp"
TotodileIcon:     INCBIN "gfx/icons/totodile.2bpp"
CroconawIcon:     INCBIN "gfx/icons/croconaw.2bpp"
FeraligatrIcon:   INCBIN "gfx/icons/feraligatr.2bpp"
SentretIcon:      INCBIN "gfx/icons/sentret.2bpp"
FurretIcon:       INCBIN "gfx/icons/furret.2bpp"
HoothootIcon:     INCBIN "gfx/icons/hoothoot.2bpp"
NoctowlIcon:      INCBIN "gfx/icons/noctowl.2bpp"
LedybaIcon:       INCBIN "gfx/icons/ledyba.2bpp"
LedianIcon:       INCBIN "gfx/icons/ledian.2bpp"
SpinarakIcon:     INCBIN "gfx/icons/spinarak.2bpp"
AriadosIcon:      INCBIN "gfx/icons/ariados.2bpp"
CrobatIcon:       INCBIN "gfx/icons/crobat.2bpp"
ChinchouIcon:     INCBIN "gfx/icons/chinchou.2bpp"
LanturnIcon:      INCBIN "gfx/icons/lanturn.2bpp"
PichuIcon:        INCBIN "gfx/icons/pichu.2bpp"
CleffaIcon:       INCBIN "gfx/icons/cleffa.2bpp"
IgglybuffIcon:    INCBIN "gfx/icons/igglybuff.2bpp"
TogepiIcon:       INCBIN "gfx/icons/togepi.2bpp"
TogeticIcon:      INCBIN "gfx/icons/togetic.2bpp"
NatuIcon:         INCBIN "gfx/icons/natu.2bpp"
XatuIcon:         INCBIN "gfx/icons/xatu.2bpp"
MareepIcon:       INCBIN "gfx/icons/mareep.2bpp"
FlaaffyIcon:      INCBIN "gfx/icons/flaaffy.2bpp"
AmpharosIcon:     INCBIN "gfx/icons/ampharos.2bpp"
BellossomIcon:    INCBIN "gfx/icons/bellossom.2bpp"
MarillIcon:       INCBIN "gfx/icons/marill.2bpp"
AzumarillIcon:    INCBIN "gfx/icons/azumarill.2bpp"
SudowoodoIcon:    INCBIN "gfx/icons/sudowoodo.2bpp"
PolitoedIcon:     INCBIN "gfx/icons/politoed.2bpp"
HoppipIcon:       INCBIN "gfx/icons/hoppip.2bpp"
SkiploomIcon:     INCBIN "gfx/icons/skiploom.2bpp"
JumpluffIcon:     INCBIN "gfx/icons/jumpluff.2bpp"
AipomIcon:        INCBIN "gfx/icons/aipom.2bpp"
SunkernIcon:      INCBIN "gfx/icons/sunkern.2bpp"
SunfloraIcon:     INCBIN "gfx/icons/sunflora.2bpp"
YanmaIcon:        INCBIN "gfx/icons/yanma.2bpp"
WooperIcon:       INCBIN "gfx/icons/wooper.2bpp"
QuagsireIcon:     INCBIN "gfx/icons/quagsire.2bpp"
EspeonIcon:       INCBIN "gfx/icons/espeon.2bpp"
UmbreonIcon:      INCBIN "gfx/icons/umbreon.2bpp"
MurkrowIcon:      INCBIN "gfx/icons/murkrow.2bpp"
SlowkingIcon:     INCBIN "gfx/icons/slowking.2bpp"
MisdreavusIcon:   INCBIN "gfx/icons/misdreavus.2bpp"
UnownIcon:        INCBIN "gfx/icons/unown.2bpp"
WobbuffetIcon:    INCBIN "gfx/icons/wobbuffet.2bpp"
GirafarigIcon:    INCBIN "gfx/icons/girafarig.2bpp"
PinecoIcon:       INCBIN "gfx/icons/pineco.2bpp"
ForretressIcon:   INCBIN "gfx/icons/forretress.2bpp"
DunsparceIcon:    INCBIN "gfx/icons/dunsparce.2bpp"
GligarIcon:       INCBIN "gfx/icons/gligar.2bpp"
SteelixIcon:      INCBIN "gfx/icons/steelix.2bpp"
SnubbullIcon:     INCBIN "gfx/icons/snubbull.2bpp"
GranbullIcon:     INCBIN "gfx/icons/granbull.2bpp"
QwilfishIcon:     INCBIN "gfx/icons/qwilfish.2bpp"
ScizorIcon:       INCBIN "gfx/icons/scizor.2bpp"
ShuckleIcon:      INCBIN "gfx/icons/shuckle.2bpp"
HeracrossIcon:    INCBIN "gfx/icons/heracross.2bpp"
SneaselIcon:      INCBIN "gfx/icons/sneasel.2bpp"
TeddiursaIcon:    INCBIN "gfx/icons/teddiursa.2bpp"
UrsaringIcon:     INCBIN "gfx/icons/ursaring.2bpp"
SlugmaIcon:       INCBIN "gfx/icons/slugma.2bpp"
MagcargoIcon:     INCBIN "gfx/icons/magcargo.2bpp"
SwinubIcon:       INCBIN "gfx/icons/swinub.2bpp"
PiloswineIcon:    INCBIN "gfx/icons/piloswine.2bpp"
CorsolaIcon:      INCBIN "gfx/icons/corsola.2bpp"
RemoraidIcon:     INCBIN "gfx/icons/remoraid.2bpp"
OctilleryIcon:    INCBIN "gfx/icons/octillery.2bpp"
DelibirdIcon:     INCBIN "gfx/icons/delibird.2bpp"
MantineIcon:      INCBIN "gfx/icons/mantine.2bpp"
SkarmoryIcon:     INCBIN "gfx/icons/skarmory.2bpp"
HoundourIcon:     INCBIN "gfx/icons/houndour.2bpp"
HoundoomIcon:     INCBIN "gfx/icons/houndoom.2bpp"
KingdraIcon:      INCBIN "gfx/icons/kingdra.2bpp"
PhanpyIcon:       INCBIN "gfx/icons/phanpy.2bpp"
DonphanIcon:      INCBIN "gfx/icons/donphan.2bpp"
Porygon2Icon:     INCBIN "gfx/icons/porygon2.2bpp"
StantlerIcon:     INCBIN "gfx/icons/stantler.2bpp"
SmeargleIcon:     INCBIN "gfx/icons/smeargle.2bpp"
TyrogueIcon:      INCBIN "gfx/icons/tyrogue.2bpp"
HitmontopIcon:    INCBIN "gfx/icons/hitmontop.2bpp"
SmoochumIcon:     INCBIN "gfx/icons/smoochum.2bpp"
ElekidIcon:       INCBIN "gfx/icons/elekid.2bpp"
MagbyIcon:        INCBIN "gfx/icons/magby.2bpp"
MiltankIcon:      INCBIN "gfx/icons/miltank.2bpp"
BlisseyIcon:      INCBIN "gfx/icons/blissey.2bpp"
RaikouIcon:       INCBIN "gfx/icons/raikou.2bpp"
EnteiIcon:        INCBIN "gfx/icons/entei.2bpp"
SuicuneIcon:      INCBIN "gfx/icons/suicune.2bpp"
LarvitarIcon:     INCBIN "gfx/icons/larvitar.2bpp"
PupitarIcon:      INCBIN "gfx/icons/pupitar.2bpp"
TyranitarIcon:    INCBIN "gfx/icons/tyranitar.2bpp"
LugiaIcon:        INCBIN "gfx/icons/lugia.2bpp"
HoOhIcon:         INCBIN "gfx/icons/ho_oh.2bpp"
CelebiIcon:       INCBIN "gfx/icons/celebi.2bpp"
EggIcon:          INCBIN "gfx/icons/egg.2bpp"
```
</details>

***

One section, "Mon Icons 1", contains icons #1 to #128. The next, "Mon Icons 2", contains #129 to #251 and Egg. When you run `make` they'll automatically be placed in banks that fit. Make sure the species are separated in order, so that we can tell which section a Pokémon's icon belongs in just by whether its species is greater than 128.

Now edit [engine/gfx/mon_icons.asm](../blob/master/engine/gfx/mon_icons.asm):

```diff
 LoadOverworldMonIcon:
 	ld a, e
 	call ReadMonMenuIcon
+	ld [wCurIcon], a
 	ld l, a
 	ld h, 0
 	add hl, hl
 	ld de, IconPointers
 	add hl, de
 	ld a, [hli]
 	ld e, a
 	ld d, [hl]
-	ld b, BANK(Icons)
-	ld c, 8
-	ret
+	jp GetIconBank

 ...

 GetIcon:
 ; Load icon graphics into VRAM starting from tile hl.

 	...

-	lb bc, BANK(Icons), 8
+	call GetIconBank
 	call GetGFXUnlessMobile

 	pop hl
 	ret
+
+GetIconBank:
+	ld a, [wCurIcon]
+	cp ICON_MAGIKARP ; first icon in Icons2
+	lb bc, BANK("Mon Icons 1"), 8
+	ret c
+	ld b, BANK("Mon Icons 2")
+	ret
```

Now all the icons will load correctly, in the party menu and in the overworld:

![Screenshot](screenshots/251-unique-icons.png)
