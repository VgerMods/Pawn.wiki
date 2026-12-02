# What Pawn supports

* Pawn supports every version of WoW currently available
	* *except* the special limited-time variants of the mainline client like Plunderstorm and Remix, which don't use standard WoW itemization so Pawn isn't really useful anyway
	* *except* Titan Reforged, as I don't have access to that version
* Pawn supports every language WoW is available in
	* Pawn *requires* localization to work because it needs to "read" stats off of tooltips—I maintain the functional aspects of each translation
	* Not every UI element is fully translated to every language—the non-functional aspects of each translation were contributed by volunteers, and most are incomplete, or only complete for one particular version of the game
* Pawn supports all of the "normal" stats in each version of the game, and some uncommon-but-important ones, but not every possible item effect
	* For example, Classic Season of Discovery and Forever support haste and expertise, even though those are rare stats, because they're important and valuable
	* Effects that only one or two items have, like an extra 1% crit in forests, or a proc for 40 fire damage, or set bonuses, are ignored (they appear as "special effects" on Pawn's Compare tab, but don't influence scores)
* Pawn is highly customizable by power users, and lets people (and character sims) import and export sets of stat weights with copy and paste
* One version of Pawn supports all versions of WoW and all languages—there isn't a separate version for Forever or for Spanish, for example
	* Differences in behavior work through runtime checks (PawnCore.IsMidnightOrLater) or TOC directives (AllowLoadTextLocale esES, esMX)
	* Pawn's release workflow produces different zips for each version, but the only difference between them is the `## Interface` directive at the top of `Pawn.toc`, which is mostly done just because CurseForge has had an endless stream of quirks and bugs over the years