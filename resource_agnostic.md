## resource_agnostic
Introduction from the original mod the code in this branch is `rebase`d from:
> The aim of this mod is to make all JS Simulation Components and game UI
> resource agnostic - that is to say, that they do not have the game's
> resources hard-coded into them.
> 
> This is so that modders can add/remove resources easily and without
> having to modify the simulation or GUI code.

The mod was designed to permit modders to be easily add or remove resources that may be collected by game units. Unfortunately, there are some not-very-mod-friendly aspects of the core game layout particularly in relation to animations for actors that make adding a resource mildly unpleasant and there's not much I can do about it. That said, the mod does its job in making the GUI and game components relatively resource agnostic.

This branch has a subbranch `resource_agnostic-example` which contains a rudimentary example of how to implement a new resource (water).

#### Scripting Notes
To add an new resource:

1. Copy one of the currently existing resources in `simulation/data/resources` and amend as needed.
2. Provide two icons, in the form of `{res}.png` and `{res}_small.png`, and place them in `art/textures/ui/session/icons/resources`
3. Amend `gui/common/setup_resources.xml` so that you can use `[icon={res}]` in game UI texts.

Congratulations! Your new resource can now be used for tribute, trade, loot, or barter.

To permit gathering this new resource:

1. You'll need to supply two cursors, in the form `action-gather-{res}` and `action-return-{res}`, and place them in `art/textures/cursors`. They get included automagically.
2. To the templates of the units (or their parent templates) doing the gathering, add a gather rate `ResourceGatherer/Rates/{res}` and a capacity `ResourceGatherer/Capacities/{res}`.
3. And to create a dropsite, add the resource code to a structure's `ResourceDropsite/Types`.
4. For animations and props, first create/define them if needed (see official wiki on how to make art assets and animations)
5. Next, create `biped/carry_{res}.xml` and `biped/gather_{subtype}.xml` files inside `art/variants`, defining the props and animations to use. (See current files in the folder for inspiration)
6. Then, add these new variants to all *all* the actors of *all* the units you wish to gather this new resource, at *every* promotion level.

To remove a resource:

1. Set the `enabled` property in the resource's JSON file to false. That's it. (The rest of the file, particularly the `code` and `subtypes` properties, must remain intact)

Please note that the GUI only has space for eight resources maximum. Having more than eight will not cause any errors - they just won't be displayed.

#### Known Issues
* To add a new resource, a modder has to modify `gui/common/setup_resources.xml` in a not-very-mod-friendly fashion.
* To make a resource collectable, a modder has to modify `art/actor` and `simulation/template` xml files in a *seriously*-not-very-mod-friendly fashion.
* The text on resources in the barter/market UI is partly obscured when prices reach four digits.

#### See also:
* Original mod repo - https://github.com/0ADMods/resource_agnostic

