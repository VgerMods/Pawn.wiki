# How items are scored

## Tooltip parsing

Pawn gets item stats by "reading" them from item tooltips. This is, very unfortunately, the only reliable way to get stats from items. The WoW API has `C_Item.GetItemStats`, but you must not trust it, for it is naught but lies. It will work fine for many if not most items, but each version of the game has a variety of items that it fails on: maybe for some items the API gives you the unscaled version of an item that has been scaled to a specific level, or maybe it doesn't give you the right socket information, or maybe... it doesn't matter. Each time I've investigated the API there have been far too many items that it didn't work correctly for.

(I've also investigated shared third-party item stats libraries, and none of them had anywhere close to the feature set that Pawn requires, though it's been several years now, so maybe that's no longer the case!)

To do this, Pawn needs a database of strings that it can compare against the lines on tooltips. Technically they're Lua "[patterns](https://www.lua.org/pil/20.2.html)" and not "regular expressions," but Pawn mostly calls them regexes because even I am not that pedantic. This needs to include strings for every important line on every item tooltip in every language. The `Localization*.lua` files define a map of "regexes" for each language called `TooltipParsing`, and `TooltipParsing.lua` has a map of those strings to the stats they represent called `PawnRegexes`.

As an example, imagine you have an item with the following line of text when playing in English:

```
Equip: Reduces chance to be Dodged or Parried by 1%.
```

When Pawn is determining the stats of that item, it will compare that string against each of the strings in `PawnRegexes`. It will find a match for this line:

```lua
{L.ExpertiseForever, "ExpertiseRating"},
```

`ExpertiseForever` is defined in `Localization.lua` (the English version of the file) with the following Lua pattern:

```lua
["ExpertiseForever"] = "^Equip: Reduces chance to be Dodged or Parried by #%%%.$",
```

The `#` in that is a Pawn shorthand for `(-?[%%d%%., ]+)` that makes the translations *much* easier to read. Pawn uses `string.find` to determine that the line of text matches that pattern, and also that the `#` placeholder is `1`. From that information and the `"ExpertiseRating"` in `PawnRegexes`, it can determine that the item has 1 Expertise. (`ExpertiseRating` is the internal Pawn name for that stat, chosen many eons ago. It's called that even in versions of the game that have percentages instead of combat ratings, like Classic Era and Forever.)

Pawn scans that table repeatedly for each line on the tooltip until it has a full list of stats. And, of course, there are a hundred little special edge cases to handle weird things from each version of the game. That process starts in `PawnGetItemData` in `Pawn.lua` and then continues to `PawnGetStatsForItemLink`.

## Gems

Pawn automatically determines the "right" gems to use for items with sockets, and values items assuming that the player will put those items in. That way, when looking at an item that just dropped in a dungeon, or when reading through loot tables, items are scored based on their potential, and you don't miss upgrades just because an item was evaluated before it had gems yet.

Pawn has a database of all of the interesting gems in the game in the `Gems*.lua` files.

In some versions of the game, like Burning Crusade Classic, socketed items also have socket bonuses, and Pawn handles those intelligently as well. If an item has a red socket and a yellow socket, but your best gem is blue, it will add up the stats you'd get from your best red (probably purple) and your best yellow (probably green) gem plus the stats in the socket bonus. Then it'll compare the value of those stats against the value of the stats you'd get from just using two of your best blue gem but losing the socket bonus. Whichever of those two is higher will be used when determining the item's value, and Pawn will recommend those exact gems when you Shift+RightClick the item to open the socketing window.

Meta gems work a little differently. Meta gems have stats, and Pawn knows about those stats, but the most important part of a meta gem is its special effect, such as "Chance to restore mana on spellcast." So, Pawn lets each scale define the value of a meta gem's special effect, and when an item has a meta socket, Pawn adds both the points for the meta gem's stats, and also the meta socket value defined in in the scale. Since meta gems are typically very important to performance in versions of the game where they're used, the meta socket value is typically at least as good as dozens of your primary stat, so most helms with a meta socket will be considered upgrades to a helm that doesn't have one, even if the actual stat difference might be something like +12 Intellect that might not give a complete picture of how important the meta gem's effect was.

In modern WoW (Midnight as of writing), Pawn doesn't need to worry about socket bonuses since sockets are prismatic, but there are many expansions' worth of gems to consider. Pawn knows that a player leveling through Northrend isn't going to put some high-end gem from Midnight content in their green quest reward helm. So, it first filters the available gems to the ones it feels are appropriate for that item level, and then only considers those when valuing the item. There's also an option to ignore the sockets on all items before you reach the level cap, for people who don't even bother with cheap gems while leveling a new character. The mapping between item level and which gems Pawn will consider for that item is at the bottom of `Gems.lua`.

## Reforging

In Cataclysm Classic and Mists of Pandaria Classic, Pawn also takes reforging into account. After each item's stats have been tallied, Pawn assumes that the player will reforge the worst stat on that item to the best stat not already present, and then it adds and removes stats from the item appropriately. It also gives the player that same advice when they visit the reforger.

## Unenchanted/base vs. enchanted/current

The vast majority of the time, it's most useful for Pawn to consider a version of an item that doesn't have enchantments or gems or reforges. Pawn's code calls that the "unenchanted" version of the item, and the UI calls it the "base" version. Pawn calculates that version of the item in `PawnUnenchantItemLink` by manipulating the spell IDs in the item's link. Pawn always uses only the unenchanted version of an item when suggesting upgrades, and most players will only ever see that score.

If an option is enabled, Pawn can also calculate and display the enchanted, or "current" in the UI, version of the item, and it can display both on the tooltip. The main time this is useful is when a brand new item drops in a raid, and you're determining whether it's such a good upgrade that it's worth equipping right away, before it's been gemmed and prepared for use. But that's a pretty niche case and almost no one uses that feature, for good reason.
