This page contains a list of user created "Patch Branches" and "Base Branches".

## Patch Branches

Patch branches are typically used to generate a `.patch` file that may be applied to other rom hacks. Often patch branches are too complicated for a Tutorial, but simple enough to be applied using `git apply <generated.patch>`. It is recommended you read the documentation for the patch branch for install directions or important notes.

- [GS-Intro-Movie.md](https://github.com/thegsproj/pokegscrystal/blob/GS-Intro-Movie/docs/gs_intro_movie.md) - Brings the Intro Movie from `pokegold` to `pokecrystal`, by (Vulcandth)

## Base Branches

Base branches are typically not very portable and are designed for user's to use them as a base to build on top of.

- [pokecrystal-optimization](https://github.com/mid-kid/pokecrystal/tree/optimization) - Aims to remove all of the unused code/data.
- [pokecrystal-no-maps](https://github.com/Rangi42/pokecrystal/tree/no-maps) - Removes all but some essential maps.
- [pokecrystal-60fps-example](https://github.com/hyperdriveguy/pokecrystal-60fps-example) - 60 FPS and running shoes on vanilla pokecrystal.
- [pokecrystal-Improved Sprites](https://github.com/SoupPotato/pokecrystal_SpriteBase) - New animated sprites (by SoupPotato) and extended sprite table for further customization. Intended to be used as a base.
- [pokecrystal-mobile-restoration](https://github.com/Sudel-Matze/pokecrystal) - Aims to restore the mobile functionality as was in Japanese Crystal.

## Fix Branches

Fix branches are similar to base branches yet can either be a romhack with a commit used for fixes for a particular bug or a branch exclusive to bugfixes.

- [pokeindigo/fixed_bugs_glitches_and_flaws](https://github.com/etdv-thevoid/pokeindigo/tree/fixed_bugs_glitches_and_flaws) - Vanilla pokecrystal, but with all documented [bugs & glitches](https://pret.github.io/pokecrystal/bugs_and_glitches.html) and [design flaws](https://pret.github.io/pokecrystal/design_flaws.html) fixed.
  * Optionally, you can download the [.patch file](https://github.com/pret/pokecrystal/compare/master...etdv-thevoid:pokeindigo:fixed_bugs_glitches_and_flaws.patch) to apply these changes to a fresh copy of pokecrystal.

- [pokegscrystal](https://github.com/thegsproj/pokegscrystal) - Aims to port Gold and Silver to the Crystal engine, has the fix for caught level in https://github.com/thegsproj/pokegscrystal/pull/8.