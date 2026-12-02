# The codebase

Pawn was started 20 years ago, at a time when addon development was done in Notepad, there weren't any common shared libraries, and you mostly just needed to figure things out as you went. And all of my professional experience was in C++, not a scripting language. The code... sometimes reflects that. In most cases, if something's been working for years already, I preferred to leave the code as it is rather than try to update to something new, but that doesn't mean you have to do the same.

I'm pretty heavy-handed with comments, because I forget things very quickly. I wouldn't remember what half of Pawn's code was there for without them. My forgetfulness is your gain—hopefully most of the confusing parts have a comment explaining why things work that way.

Here's how things are organized:

| File                       | What's there                                                                                                                            |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `PawnCore.lua`             | General shared code: game version checks, printing messages, hooking functions, etc.                                                    |
| `Localization.Core.lua`    | Helper functions mostly used by localizations, like icons, helpers for dealing with game constants, escaping strings, etc.              |
| `Localization.lua`         | The main English localization, only loaded for English players                                                                          |
| `Localization.*.lua`       | Non-English localizations, only loaded for those languages                                                                              |
| `UIStrings.lua`            | The master list of stats for the Values tab, and mapping strings between the localization files and the XML UI                          |
| `TooltipParsing.lua`       | Maps strings between the localization files and actual stats                                                                            |
| `Gems*.lua`                | Databases of the gems available in each version of the game                                                                             |
| `ScaleTemplates.lua`       | Default values of stats, and primary stats, leveling specs, and proficiencies for each class                                            |
| `ItemIDs.lua`              | A list of items that need special treatment by Pawn                                                                                     |
| `Pawn.lua`                 | Basically all of Pawn's non-UI code                                                                                                     |
| `PawnBags.lua`             | Pawn's Bag Upgrade Advisor code, separated into another file so that it's clear what other bag addons need to do to implement their own |
| `PawnUI.lua`, `PawnUI.xml` | Pawn's UI                                                                                                                               |
| `AskMrRobot.lua`           | Default stat weights for Midnight / retail                                                                                              |
| `ClassicHawsJon.lua`       | Default stat weights for Classic and Forever versions                                                                                   |
