# How to update default stat weights

Pawn's default stat weights come from a variety of sources, depending on the game version: some are edited fully manually, and some come from simulators in a machine-readable format and transformed via script. But they all work pretty much the same.

## All versions of WoW

All of Pawn's default stat weights are effectively set up as Pawn plugins that I called "scale providers," though I'm not aware of any third-party scale providers. Scales from a scale provider can't be edited in the UI and get their own heading in the scales list. Pawn includes exactly one for each game version, class, and spec combination. In Automatic mode (Mists of Pandaria and Midnight), Pawn shows that one scale and hides all the rest automatically.

### `PawnAddPluginScaleFromTemplate`

Every scale from a scale provider calls `PawnAddPluginScaleFromTemplate` to add a scale like this:

```lua
PawnAddPluginScaleFromTemplate(
    "MrRobot",
    6, -- Death Knight
    1, -- Blood
    { Strength=8.37, Armor=3.36, Stamina=2.42, MaxDamage=0.93, MinDamage=0.93, HasteRating=8.80, MasteryRating=6.59, CritRating=6.34, Versatility=5.87, Leech=1.24, Avoidance=0.02, Indestructible=0.01, MovementSpeed=0.01 }
)
```

It's pretty self-explanatory:

* All scales from a scale provider supply a unique string for that scale provider: in this case, `"MrRobot"` since the Midnight stat weights come from Ask Mr. Robot.
* They specify the class the scale is for, using its class ID (from `UnitClass("player")`)
* They specify the spec the scale is for, using its spec ID (from `GetSpecialization()`)
* They include weights as a table that looks nearly identical to Pawn scale tags, using the same internal names for the stats.

`PawnAddPluginScaleFromTemplate`  merges those weights with the ones returned from `PawnFindScaleTemplate`.

### `PawnFindScaleTemplate`

The weights supplied to `PawnAddPluginScaleFromTemplate` are the opinionated numbers what most people would think of as the stat weights. The weights returned from `PawnFindScaleTemplate` are less "weights" per se, and more just things that are simply true about that spec. For example, priests can't use swords. Instead of having to specify that swords are unusable for every scale tag and plugin scale for every priest scale in every game version, Pawn separates those boring but important details into the scale templates in `ScaleTemplates.lua`.

The base scale templates have the following information:
* The class's primary stat (Stamina, Agility, or Intellect)
* Whether that class should hide upgrades for 1-handed weapons, 2-handed weapons, or neither (for example, Retribution Paladins don't typically want to use 1-handed weapons, even though they *can* use them)
* Item types that that class can't ever use
* Item types that *certain specs* of that class can't use
* Which spec Pawn should give advice for if the level-1 player hasn't chosen a spec yet (basically, what's a good leveling spec for that class)

## Midnight/retail

Stat weights for Midnight are in `AskMrRobot.lua`. That file is written as example code to show how someone could write their own scale provider, and it's pretty no-nonsense. The weights themselves come from Ask Mr. Robot and were transformed via a script. Each new set of weights is a one-off export; it's not some real-time stat weights API.

## Classic and Forever

Stat weights for all of the Classic and Forever versions of the game are all crammed into a single file called `ClassicHawsJon.lua`. The Classic, Forever, and Burning Crusade defaults were curated by a person who goes by "HawsJon" from expert sources, and no automated process was involved. Stat weights for other versions of the game come from Wowhead and WoWSims.

The file is structured largely the same as `AskMrRobot.lua` except with a big if statement. There are a few differences:

* Rogues sometimes have an extra scale especially for evaluating off-hand weapons using slightly different weights than other items. That was pretty common in the Classic days and HawsJon used that technique, so I did the same.
* Druids get separate scales for cat and bear forms. (In modern WoW, they're separate specs, but in Classic, they were the same talent tree.)
* Classic Era and Burning Crusade Classic use the same weights, with one important change: in Classic Era, 1 `CritRating` means 1% crit, but in Burning Crusade Classic, 1 `CritRating` means 1 crit rating. So all of the rating-based stats are multiplied appropriately for Classic Era based on their level 60 rating-to-percentage conversions.
	* There's no need for this to continue in the future; it was just done this way because I didn't have separate defaults to use between the two games.

## How to make updates

Updating the stat weights is pretty straightforward: you just change the numbers in the appropriate file. Then, once that's done, each file has a version number at the top that should be changed to match the next released version of Pawn. For example, if the current released version of Pawn is 3.20.5, and you're working on new retail stat weights for Pawn 3.20.6, then `Pawn.lua` will have `PawnVersion = 3.2006` at the top, and `AskMrRobot.lua` should have `PawnMrRobotLastUpdatedVersion = 3.2006` at the top to match.

When logging in, Pawn checks that number to the last version of Pawn the player used. If the player just upgraded to a version of Pawn with new default stat weights, it does a one-time clear of cached data that depended on the old stat weights.
