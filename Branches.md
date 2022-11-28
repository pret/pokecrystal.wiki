This page contains a list of user created branches:

- [Feature Branches](#feature-branches)
- [Base Branches](#base-branches)
- [Fix Branches](#fix-branches)

## Feature Branches

Feature branches are typically used to generate a `.patch` file that may be applied to other rom hacks. Often patch branches are too complicated for a Tutorial, but simple enough to be applied using `git apply <generated.patch>`. Other branches may be easier to apply and update with `git pull https://github.com/<user>/pokecrystal <branch>`. It is recommended you read the documentation for the branch for install directions or important notes.

- [GS-Intro-Movie.md](https://github.com/thegsproj/pokegscrystal/blob/GS-Intro-Movie/docs/gs_intro_movie.md) - Brings the Intro Movie from `pokegold` to `pokecrystal`, by (Vulcandth)

- [pokecrystal_patched](https://github.com/etdv-thevoid/pokecrystal/tree/patched) - Vanilla `pokecrystal`, but with all documented [bugs and glitches](https://pret.github.io/pokecrystal/bugs_and_glitches.html) fixed and all [design flaws](https://pret.github.io/pokecrystal/design_flaws.html) corrected; by (TheVoid)
  * An up-to-date `.patch` file can be download [**here**](https://github.com/pret/pokecrystal/compare/master...etdv-thevoid:pokecrystal:patched.patch)

## Base Branches

Base branches are typically not very portable and are designed for user's to use them as a base to build on top of.

- [pokecrystal-optimization](https://github.com/mid-kid/pokecrystal/tree/optimization) - Aims to remove all of the unused code/data.
- [pokecrystal-no-maps](https://github.com/Rangi42/pokecrystal/tree/no-maps) - Removes all but some essential maps.
- [pokecrystal-60fps-example](https://github.com/hyperdriveguy/pokecrystal-60fps-example) - 60 FPS and running shoes on vanilla pokecrystal.
- [pokecrystal-Improved Sprites](https://github.com/SoupPotato/pokecrystal_SpriteBase) - New animated sprites (by SoupPotato) and extended sprite table for further customization. Intended to be used as a base.
- [pokecrystal-mobile-restoration](https://github.com/pokecrystal-mobile/pokecrystal-mobile-en/) - Aims to restore the mobile functionality as was in Japanese Crystal.
- [newbox](https://github.com/vulcandth/pokecrystal/tree/newbox) - Brings a complete overall of Bill's PC to vanilla pokecrystal. 

## Fix Branches

Fix branches are similar to base branches yet can either be a romhack with a commit used for fixes for a particular bug or a branch exclusive to bugfixes.

- [pokegscrystal](https://github.com/thegsproj/pokegscrystal) - Aims to port Gold and Silver to the Crystal engine, has the fix for caught level in https://github.com/thegsproj/pokegscrystal/pull/8.