# How to support new stats

Let's say Blizzard decided to add a new stat called Instakill Chance to WoW Forever. Here's how you'd update Pawn to support it.

## Add the new stat to the UI

Open `UIStrings.lua` and find the big table of stats near the top. Find the section where Instakill Chance makes the most sense—that's probably the "Enhancements" category next to hit and crit and the other chance-based secondary stats. Add a line like this:

```lua
{ITEM_MOD_INSTAKILL_SHORT, "Instakill", L.InstakillInfo, PawnStatNormal, nil, { PawnStatForever = true }},
```

* `ITEM_MOD_INSTAKILL_SHORT`: This is the string that Pawn uses when referring to the stat on the Weights and Compare tabs. Usually, but not *always*, there's a game constant that you can reuse. (If you use a game constant, make sure that that constant is defined for each version of the game that needs it!)
* `"Instakill"`: This is how Pawn will refer to the stat internally. It'll be used everywhere in the code that needs to refer to that stat as the key to countless tables, and it'll also be used when exporting stat weights from the Scales tab.
* `L.InstakillInfo`: Each stat also has a description that appears on the Weights tab. All of the rest of them end with `Info` so a new one should too. These strings are in the localization tables in the `Stats` section.
* `PawnStatNormal`: This is a regular stat.
	* Use `PawnStatUnignorable` instead if Pawn shouldn't give the user the option to say that items with this stat should have no value. That's mostly used on the primary stats and a few other things like DPS.
	* Use `PawnStatItemType` if the new stat represents a whole class of items, like the existing "is a two-handed axe" stat, or a theoretical new "is a missile launcher" stat.
* `nil`: This is pretty much just there for `SpeedBaseline` to supply a different string to use in place of "1 of this stat is worth:" on the Weights tab.
* `{ PawnStatForever = true }`: This is a list of expansions that this stat should show up for. Since this new stat is only used in Forever, we'll hide it from the UI for all other versions of the game.

## Add your localized string

Now add your new string to the localization tables in `Localization.lua`. In `PawnLocal.Stats`, add:

```lua
["InstakillInfo"] = "Instakill Chance. Increases the chance that you instantly kill your enemy with an attack. Really makes people angry in PVP.",
```

Then copy and paste that to all of the other `Localization.[language].lua` files. (Whenever I add something to the English localization, I like to *immediately* add it to all of the other languages just in case. If any strings are missing from the language the user is playing in, Pawn will fail at runtime.)

You'll have more strings to add in a moment.

## Add the parsing for the new string

Let's assume that the stat appears like this on English tooltips:

```
Equip: Increases your chance to instakill by 1%.
```

You'll need to add the following to the big table of tooltip lines in `TooltipParsing.lua`:

```lua
{L.InstaKillForever, "Instakill"}, -- Forever, /pawn tooltip 12345
```

* `L.InstakillForever`: This is the string that contains the tooltip text that matches this stat. There's rarely an existing game constant that you can use for this, but every once in a while you can do something like `PawnGameConstant(EMPTY_SOCKET_RED)` and don't need to add a new localized string.
* `"Instakill"`: This needs to match the name of the stat you used in `UIStrings.lua`.
* I *strongly* recommend you add a comment that indicates which version of the game it appeared in, and a test item that contains that stat.

## Add the localized pattern for that stat

Now you need to define `InstakillForever` in the localization files. The patterns ("regular expressions") are defined in a separate table from the other strings in the same localization file. I did it this way so that all of the UI strings could be put into a Lua localization tool (like CurseForge's) without having to also put all of the patterns into the same tool, since the person localizing UI strings probably isn't the same person making things work from a functional perspective.

Add this to `Localization.lua`:

```lua
["InstakillForever"] = "^Equip: Increases your chance to instakill by #%%%.$",
```

* `InstakillForever`: This needs to match what you added to `TooltipParsing.lua`.

The string here is a Lua pattern using [Lua pattern matching syntax](https://www.lua.org/pil/20.2.html), which is like a simplified version of regular expression syntax. There are a few things to know:

* The period/full stop (`.`) character needs to be escaped with a `%`, because `.` on its own means "any character."
* The percent sign needs to be escaped with `%` as well, because `%` normally is an escape character.
* Almost all patterns should start with `^` and end with `$`. If you don't, the pattern will match substrings instead of the whole line.
* The `#` in this pattern is a Pawn extension that captures a number from the tooltip. It's shorthand for `(-?[%%d%%., ]+)` to make the patterns more readable, and to allow all of the patterns for all languages to be updated at once without changing a thousand lines of code.
* French WoW uses non-breaking spaces (aka NBSP, aka ASCII 160) all over the place. They look identical to regular spaces, but they're not the same as a regular space character, so they can make pattern matching really tricky. I added a workaround where in French, all non-breaking spaces are replaced with regular spaces before parsing each line, so you don't have to think about non-breaking spaces.
	* VS Code's "Editor > Unicode Highlight > Ambiguous Characters" and "Editor > Unicode Highlight > Invisible Characters" options are helpful for showing you when you've accidentally mixed up a space and a non-breaking space, because it'll draw little boxes around characters that aren't usually used in code.

Once you've added that to `Localization.lua`, I recommend immediately adding the stat to all of the other `Localization.[language].lua` files as well so you don't forget, and if you do forget, it'll be easy to spot in code review. But rather than including the English text, I always do this:

```lua
["InstakillForever"] = "^UNUSED$",
```

That UNUSED string will never match any real tooltips, and it really stands out.

### Getting the localized strings

Getting the localized strings for the other languages is annoying but not difficult. In the game, just run whatever command you added as a comment to `TooltipParsing.lua` to look at the item in-game. Then Alt+LeftClick on the item, and Pawn will give you a textbox with all of the text in the tooltip ready for copy and paste. Find the appropriate line and copy and paste it into the code.

* Be sure to add `^` and `$` as appropriate, and escape `.` in the string as `%.` and `%` as `%%`.
* In French, be sure to replace non-breaking spaces (there's usually one right after the `:`) with regular spaces, because of that workaround I mentioned earlier.
* Replace the number from that stat with `#`.

The [[Debugging and testing tools]] page lists some handy ways to put items into Pawn without actually owning them, which tends to be pretty important for this kind of task.

## Unusual situations

There are a couple of less-common situations that Pawn also supports.

### Stats with no number

Pawn supports "stats" with no number too. For example, if you were adding support for the new Missile Launcher item type, all missile launchers would get 1 `IsMissileLauncher` stat like how all other weapons work. But there's no "1" in the tooltip text. For cases like that, the line in `TooltipParsing.lua` has some extra stuff on it. Here's what it looks like for guns:

```lua
{L.Gun, "IsGun", 1, PawnMultipleStatsFixed},
```

### Stats with multiple numbers

There are a few stats with multiple numbers—for example, in Classic, some items have a different amount of healing and spell damage on the same line of text. Pawn can pull multiple stats out of a single line of text:

```lua
{L.SpellDamageAndHealing, "Healing", 1, PawnMultipleStatsExtract, "SpellDamage", 2, PawnMultipleStatsExtract}, -- Burning Crusade, /pawn compare 34360
```

Of course, list the stats here in the same order that they appear on the tooltip. It's always the same order for every localized version of the tooltip string, thankfully.

### Stats that are ignored

`TooltipParsing.lua` also lists some common bits of irrelevant text that appear on items so that they don't get interpreted as unknown "special effects":

```lua
{PawnGameConstant(ITEM_BIND_ON_EQUIP)}, -- Binds when equipped
```

If you don't list a stat for a string, that's cool too; Pawn will just ignore that line.

### Languages that require multiple strings

It's less common now, but in the past it was obnoxiously common for some localized versions of WoW to use multiple different strings where the English version only used one. That's the main reason there are a bunch of things like this:

```lua
{L.Haste, "HasteRating"}, -- Leggings of the Betrayed
{L.Haste2, "HasteRating"}, -- unused in English
```

In that case, for every language except the one that needed two different strings, you'd just use `"^UNUSED$"` as the translation, and then Pawn would optimize that out at runtime.

### Spanish

When I first started translating Pawn, the European Spanish and Latin American Spanish versions of the game were close to identical, so I used one file `Localization.es.lua` for both. Unfortunately, since then, lots of variances have started appearing, including many strings that are different depending on which version of the game you're playing. Sorry, that file's kind of a mess now with lots of little hacks at the bottom. Now you know why.
