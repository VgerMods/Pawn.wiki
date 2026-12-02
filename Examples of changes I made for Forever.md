# Examples of changes I made for Forever

Here are some examples of changes I made to support WoW Forever. Forever was a strange case because I wasn't admitted to the beta and so I had to make most of my changes without the ability to test them, so some of the commit look even odder than usual. (I did get to test things right before launch during that 4-hour server stress test... fun times.)

## Merging Hit and Spell Hit, and Crit and Spell Crit

https://github.com/VgerMods/Pawn/commit/a5d4d29bc630d6aea87278770a71164f3a15d563

In Classic Era, hit and spell hit are different stats, but in Forever, they're the same. Wrath of the Lich King also merged those, so I could reuse some of the work I did for that.

* In `Pawn.lua`, I updated `PawnCorrectScaleErrors` to automatically merge together the `Hit`Rating and `SpellHitRating` stats. There was already working code for this from Wrath of the Lich King, so I was able to reuse that.
* In `UIStrings.lua`, I added Forever as a game version that `HitRating` should show up in, but not `SpellHitRating`.

That commit includes other work for just getting Forever up and running.

## Adding the new Expertise tooltip lines

https://github.com/VgerMods/Pawn/commit/9be9721ac0d58c4e1ec39f68468bf8b3016cd536

In Forever, Expertise on items appears as "Equip: Reduces chance to be Dodged or Parried". This change shows what I did to add support for Expertise and Haste, as well as some other new text on tooltips.

* I added new `ExpertiseForever` and `HasteCombined` strings to the stat parsing localization tables.
* I added some overrides for European Spanish, which uses different text on tooltips for a few different stats. I also added an override for Latin American Spanish, which uses different text for one line on Forever than it did in earlier versions of the game.
* I made various little tweaks to the patterns that were necessary to support new ways that stats appear on items in French: Some words that used to be capitalized aren't anymore, so I adjusted the patterns to support both. And I added several overrides for Forever for strings that appear differently in Forever compared to how they appear in other French versions of the game.
* I added placeholders for new strings for Italian—Italian is only supported for modern WoW, so all of the strings that are needed for Classic versions and Forever are unused.
* Korean, Brazilian Portuguese, Russian, Simplified Chinese, and Traditional Chinese also have new wordings for several stats in Forever that are different from earlier versions, so they also got override tables.
* Some languages use a comma as a decimal separator (`2,0`) and a period as a thousands separator (`5.000`) (it varies between languages, but also game versions), but the Lua functions only support numbers formatted as they would be in English, so Pawn has a bunch of workarounds here and there to transform numbers. In Forever, a few languages that use `.` as a thousands separator started using strings like `2.0%` on tooltips, and Pawn's workarounds were causing that to be read as 20 (because Pawn has to strip out the thousands separator) instead of 2. So I adjusted the workaround to handle that specific case. In general, for things that feel hacky like those, I try to limit the impact to the specific languages that need it, because the workarounds tend to have a performance cost. This is also an example of why it's useful to double-check the actual stat numbers that Pawn finds in localized versions of the game and not just whether things work without errors.

## Disabling Classic caching hacks

https://github.com/VgerMods/Pawn/commit/1592150c25ec846cad3eb40388dfa54fc25b6515

The Classic versions of the game have a variety of strange bugs that impact Pawn. The most impactful one is that sometimes items will appear with some of their stats missing for a while, and then the tooltip will refresh later with the rest of the stats. There isn't a way to tell at runtime whether you have an incomplete version of the item or the final one.

Pawn caches the results of its parsing and calculations for the last few hundred items it's seen to minimize its impact on performance. Unfortunately, that Classic bug means that it can't blindly trust the cache, because it might have cached that incomplete version of the item. So for Classic, Pawn does extra work to invalidate cached items when it finds out that an item's tooltip has more lines than it did before. That and other workarounds help, but the workarounds do still have significant performance penalties.

I determined that in Forever, those workarounds are luckily not needed, since it's a more recent fork of the retail codebase. So I added Forever to the list of game versions that can assume that any cached item is "complete" and doesn't need those workarounds.

## Removing unnecessary localized strings for stat names

https://github.com/VgerMods/Pawn/commit/9cbefda3b64684b39af418e2d6120b261ffe5a0d

`UIStrings.lua` gets names of stats from the game client when it can, but curiously, lots of stat names don't have a constant to use. Would you believe that there's not a single game constant for the "Mail" armor type? But luckily, over the years, the game has added more constants for stat names than there used to be, so now that those new constants have appeared in all supported game versions, I was able to get rid of some localized strings. Some of those strings were never even translated from English in the first place, so Pawn's string tables got shorter *and* French Pawn users see less English.

## Rogues can use axes

https://github.com/VgerMods/Pawn/commit/d62a1f7f4e519ed878f424752ba659cbe1ecf604

Rogues couldn't use axes until Wrath of the Lich King, so Pawn needed a special case in `ScaleTemplates.lua` to mark axes as unusable (no value, and never suggested as upgrades) only in Classic Era and Burning Crusade. I updated Pawn to remove Forever from that list once I was informed that rogues get to use axes "early" in Forever.

