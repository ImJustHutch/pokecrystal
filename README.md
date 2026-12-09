# Pokémon Crystal with all bugs fixed [![Build Status][ci-badge]][ci]

All Crystal 1.1 fixes have been implemented except for a corrupted tilemap. This means that there is no distinction between using "make" or "make crystal11" to build a rom. It will produce identical files apart from the name. And of course, all documented bugs in docs/bugs_and_glitches.md have been implemented...

With one exception.

If memory serves, the "Some trainer NPCs have inconsistent overworld sprites" fix creates visual glitches without also implementing the improved outdoor sprite system (found in the pret/pokecrystal wiki tutorials section). Without it, I believe it causes too many different sprites/palettes to be loaded at one time in National Park. That's the only area that's affected to my knowledge\*, but I didn't want to implement a half-fix or add a feature outside the scope of this branch. Besides, it may have been intentional. That said, implement that change however you will. Or don't.

\* I do not know everything and could very well be wrong about some or all of that. This is just an issue I remember running into when making my hack.

To pull the changes from this branch into your repository, add it as a remote, fetch, and pull like so:
```bash
git remote add hutch https://github.com/ImJustHutch/pokecrystal --track bugfix
```
```bash
git fetch hutch
```
```bash
git pull hutch bugfix
```

If you would like to use it as a base, simply create a new repo and clone this repository (please do not fork):
```bash
git clone -b bugfix --single-branch https://github.com/ImJustHutch/pokecrystal.git
```
