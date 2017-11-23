# This repo

If it's not already apparent, this repository is a fork of the [official mirror](https://github.com/0ad/0ad) of the [core code repository](http://trac.wildfiregames.com/browser/ps/trunk) of **0AD : Empires Ascendant**, an Open-Source Real-Time Strategy Game currently under development by Wildfire Games.

As it is an open-source project, contributions are welcome to the core project. Hence this repo, which contains several branches of development I'm working on that may (or may not) get submitted for consideration to the core project. Other branches may be broken out at a later date as stand-alone mods, and some may be discarded altogether either due to lack of interest, time or because a better solution has been implemented.


#### Active Branches

**Note**: Branches in active development are routinely `rebase`d to be on top of the `HEAD` of the `master` branch from the upstream [0ad/0ad](https://github.com/0ad/0ad) repo. If you wish to build upon any of my branches, please bear that in mind.

The following can be used straight off, with no recompilation of the game necessary:

* [[gatherer_count]]
* 3670_reqTooltips - [trac ticket](http://trac.wildfiregames.com/ticket/3670) (Warning: may not apply cleanly!)
* rmgen_walls - [trac ticket](http://trac.wildfiregames.com/ticket/2944) / [Phab revision](https://code.wildfiregames.com/D900)

And the following branch(es) will require you to recompile 0AD in order to use. Please see the project's [Build Instructions](http://trac.wildfiregames.com/wiki/BuildInstructions) for details on how to do this.

* cpp_textsize_part1 - [Phab revision](https://code.wildfiregames.com/D836) - Return correct width from the `GenerateText()` function.
  - cpp_textsize_part2 - [Phab revision](https://code.wildfiregames.com/D844) - Add a `GetTextSize()` function to the gui.
  - scrollCleanup - [Phab revision](https://code.wildfiregames.com/D761) - Cleanup scrollbar code
    * horiz_scroll - Implementation of a horizontal scrollbar (unused by anything as of yet)
* numfmt - Work-in-progress attempt at formatting numbers in a localised manner.


#### "Abandoned" Branches

These are branches I either have no desire to continue, or have been taken over by someone else who has taken the code in a different direction. Feel free to continue where I left off, be "inspired", or whatever...

* [[civselect]]
* cts - (Capture the Sheep) [trac ticket](http://trac.wildfiregames.com/ticket/4075)
* maxSize - [trac ticket](http://trac.wildfiregames.com/ticket/4321) (Requires compilation)


#### Guides

In addition to the development work, I also wrote a guide to accompany a rather large change (resource agnostic) that I shall mirror here. Other guides may be added as I write them.

* [[Adding/Removing Resources|moddingResources]] ([trac wiki](http://trac.wildfiregames.com/wiki/ModdingResources))


Oh, and welcome, thanks for your interest!

...

At some point, I might standardise how I name branches. CamelCase, snake_case, or whatever. It is a bit inconsistent.
