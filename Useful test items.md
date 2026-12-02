# Useful test items

When testing changes to Pawn, you need test items! If you have a bug report to go on that includes an actual item name or ID, you're in luck, but that's not always the case.

## TooltipParsing.lua

Most of the lines in `TooltipParsing.lua` also include a comment listing a real-world item that that line is meant to support. Check there first! For example, if you need to test some changes that affect shadow spell damage, search that file for `ShadowSpellDamage` and you'll find four different test items to use.

## More test items

In the past it's sometimes been helpful to me to maintain a separate table of test items relevant to a particular expansion. I already made those tables so I'll include them here—sorry that they're not consistently formatted.

### Test items for Classic Era

| Stat               | English                                         | Item that contains it                                                                                                                                                            | Command                            |
| ------------------ | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| Ap                 | +100 Attack Power                               | …of Power                                                                                                                                                                        | /pawn compare item:789::::::1547   |
| ArcaneSpellDamage  | +100 Arcane Spell Damage                        | …of Arcane Wrath                                                                                                                                                                 | /pawn compare item:789::::::1801   |
| FireSpellDamage    | +100 Fire Spell Damage                          | …of Fiery Wrath                                                                                                                                                                  | /pawn compare item:789::::::1878   |
| FrostSpellDamage   | +100 Frost Spell Damage                         | …of Frozen Wrath                                                                                                                                                                 | /pawn compare item:789::::::1954   |
| NatureSpellDamage  | +100 Nature Spell Damage                        | …of Nature's Wrath                                                                                                                                                               | /pawn compare item:789::::::1997   |
| ShadowSpellDamage  | +100 Shadow Spell Damage                        | …of Shadow Wrath                                                                                                                                                                 | /pawn compare item:789::::::1841   |
| DefenseSkillSimple | +100 Defense                                    | …of Defense                                                                                                                                                                      | /pawn compare item:789::::::89     |
| Dodge (updated)    | +1% Dodge                                       | …of Eluding                                                                                                                                                                      | /pawn compare item:789::::::1754   |
| Healing            | +100 Healing Spells                             | …of Healing                                                                                                                                                                      | /pawn compare item:789::::::2028   |
| Mp52               | +100 mana every 5 sec.                          | …of Concentration                                                                                                                                                                | /pawn compare item:789::::::2074   |
| FeralAp            | Equip: +100 Attack Power in Cat, Bear, …        | [The End of Dreams](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d22988%252fthe-end-of-dreams)                            | /pawn compare 22988                |
| Mp5                | Equip: Restores 100 mana per 5 sec.             | [The End of Dreams](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d22988%252fthe-end-of-dreams)                            | /pawn compare 22988                |
| SpellDamage2       | Equip: Increases damage and healing done…       | [The End of Dreams](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d22988%252fthe-end-of-dreams)                            | /pawn compare 22988                |
| ArcaneResist       | +100 Arcane Resistance                          | [Polychromatic Visionwrap](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d12609%252fpolychromatic-visionwrap)              | /pawn compare 12609                |
| FireResist         | +100 Fire Resistance                            | [Polychromatic Visionwrap](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d12609%252fpolychromatic-visionwrap)              | /pawn compare 12609                |
| FrostResist        | +100 Frost Resistance                           | [Polychromatic Visionwrap](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d12609%252fpolychromatic-visionwrap)              | /pawn compare 12609                |
| NatureResist       | +100 Nature Resistance                          | [Polychromatic Visionwrap](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d12609%252fpolychromatic-visionwrap)              | /pawn compare 12609                |
| ShadowResist       | +100 Shadow Resistance                          | [Polychromatic Visionwrap](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d12609%252fpolychromatic-visionwrap)              | /pawn compare 12609                |
| NatureSpellDamage2 | Equip: Increases damage done…                   | [Deep Earth Spaulders](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d18829%252fdeep-earth-spaulders)                      | /pawn compare 18829                |
| ArcaneSpellDamage2 | Equip: Increases damage done…                   | [Tome of Arcane Domination](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d19308%252ftome-of-arcane-domination)            | /pawn compare 19308                |
| FireSpellDamage2   | Equip: Increases damage done…                   | [Elemental Mage Staff](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d944%252felemental-mage-staff)                        | /pawn compare 944                  |
| FrostSpellDamage2  | Equip: Increases damage done…                   | [Elemental Mage Staff](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d944%252felemental-mage-staff)                        | /pawn compare 944                  |
| ShadowSpellDamage2 | Equip: Increases damage done…                   | [Underworld Band](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d1980%252funderworld-band)                                 | /pawn compare 1980                 |
| HolySpellDamage2   | Equip: Increases damage done…                   | [Lightforged Blade](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d20504%252flightforged-blade)                            | /pawn compare 20504                |
| SpellHit           | Equip: Improves your chance to hit with spells… | [Arcanist Crown](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d16795%252farcanist-crown)                                  | /pawn compare 16795                |
| Block              | 100 Block                                       | [Barrier Shield](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d18499%252fbarrier-shield)                                  | /pawn compare 18499                |
| BlockPercent       | Equip: Increases your chance to block…          | [Barrier Shield](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d18499%252fbarrier-shield)                                  | /pawn compare 18499                |
| BlockValue         | Equip: Increases the block value…               | [Barrier Shield](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d18499%252fbarrier-shield)                                  | /pawn compare 18499                |
| DefenseSkill       | Equip: Increased Defense +100.                  | [Bloodlord's Defender](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d19867%252fbloodlords-defender)                       | /pawn compare 19867                |
| Ap2                | Equip: +100 Attack Power.                       | [Devilsaur Leggings](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d15062%252fdevilsaur-leggings)                          | /pawn compare 15062                |
| CritPercent        | Equip: Improves your chance to get a critical…  | [Devilsaur Leggings](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d15062%252fdevilsaur-leggings)                          | /pawn compare 15062                |
| Healing2           | Equip: Increases healing done by spells…        | [Helmet of Ten Storms](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d16947%252fhelmet-of-ten-storms)                      | /pawn compare 16947                |
| SpellCrit          | Equip: Improves your chance to get a critical…  | [Helmet of Ten Storms](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d16947%252fhelmet-of-ten-storms)                      | /pawn compare 16947                |
| Rap                | Equip: +100 ranged Attack Power.                | [**Rhok'delar**](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d18713%252frhokdelar-longbow-of-the-ancient-keepers)        | /pawn compare 18713                |
| Hit                | Equip: Improves your chance to hit by 1%.       | [Truestrike Shoulders](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d12927%252ftruestrike-shoulders)                      | /pawn compare 12927                |
| DodgePercent       | Equip: Increases your chance to dodge…          | [Verek's Collar](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d11755%252fvereks-collar)                                   | /pawn compare 11755                |
| SpellDamage        | +100 Damage and Healing Spells                  | ...of Sorcery                                                                                                                                                                    | /pawn compare item:20686::::::2159 |
| ParryRating        | Equip: Increases your chance to parry an...     | [Maladath, Runed Blade](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fclassic.wowhead.com%252fitem%253d19351%252fmaladath-runed-blade-of-the-black-flight) | /pawn compare 19351                |

### Test items for Season of Discovery

| Stat                    | Quantity | How to see it          |
| ----------------------- | -------- | ---------------------- |
| CritPercentCombined     | 1        | `/pawn compare 216621` |
| HitPercentCombined      | 1        | `/pawn compare 213312` |
| SpellPenetrationClassic | 10       | `/pawn compare 21338`  |

### Test items for some weird Classic Era enchantments

#### +13 Healing and Spell Damage/+15 Intellect
`/script PawnUIGetAllTextForItem("item:16947:2587")`

|Stat|Qty|
|-|-|
|SpellDamage|13|
|Healing|13|
|Intellect|15|

*supported in English as SpellDamage3*

#### +24 Healing and +8 Spell Damage
`/script PawnUIGetAllTextForItem("item:16943:2566")`

|Stat|Qty|
|-|-|
|Healing|24|
|SpellDamage|8|

#### +30 Healing and +10 Spell Damage
`/script PawnUIGetAllTextForItem("item:16948:2617")`

|Stat|Qty|
|-|-|
|Healing|30|
|SpellDamage|10|

### Test items for Burning Crusade Classic

|Stat|Quantity|How to see it|
|-|-|-|
|ArcaneSpellDamage3|4|`/pawn compare item:789::::::-21`|
|BlockRating|10|`/pawn compare 18499`|
|BlockRating2|15|`/pawn compare 29323`|
|CritRating|14|`/pawn compare 15062`|
|CritRating2|17|`/pawn compare 30710` or `30258`|
|CritRating3|42|`/pawn compare 28796`|
|CritRatingShort|28|`/pawn compare item:789::::::78`|
|CritRatingShort2|3|`/pawn compare 29317`|
|DefenseRating|6|`/pawn compare 19867`|
|DefenseRating2|27|`/pawn compare 29171`|
|DefenseRatingSimple|4|`/pawn compare item:789::::::89`|
|DodgeRating|12|`/pawn compare 11755`|
|DodgeRating2|26|`/pawn compare 29323`|
|DodgeRatingShort|12|`/pawn compare item:789::::::1754`|
|ExpertiseRating|9|`/pawn compare 19351`|
|FeralApMoonkin|712|`/pawn compare 29171`|
|FireSpellDamage3|4|`/pawn compare item:789::::::-22`|
|FrostSpellDamage3|4|`/pawn compare item:789::::::-23`|
|HasteRating|35|`/pawn compare 32570`|
|Healing3|43|`/pawn compare item:24593::::::-38`|
|HitRating|19|`/pawn compare 32570`|
|HitRating2|10|`/pawn compare 18500`|
|HitRatingShort|8|`/pawn tooltip 24051`|
|Hp55|1|`/pawn compare item:789::::::-28`|
|Mp54||`/script PawnUIGetAllTextForItem("item:24057")`|
|NatureSpellDamage3|4|`/pawn compare item:789::::::-24`|
|ParryRating|20|`/pawn compare 19351`|
|ParryRatingShort||`/script PawnUIGetAllTextForItem("item:24036")`|
|ResilienceRating|24|`/pawn compare 29181`|
|ResilienceRatingShort||`/script PawnUIGetAllTextForItem("item:24053")`|
|ShadowSpellDamage4|4|`/pawn compare item:789::::::-25`|
|SpellCritRating|14|`/pawn compare 16947`|
|SpellCritRating2|20|`/pawn compare 24256`|
|SpellCritRatingShort||`/script PawnUIGetAllTextForItem("item:24050")`|
|SpellDamage2|39|`/pawn compare 24256`|
|SpellDamage5|1|`/pawn compare item:789::::::-36`|
|SpellDamageAndHealing|64+22|`/pawn compare 34360`|
|SpellDamageAndHealing2|55+19|`/pawn compare 28304`|
|SpellDamageAndHealingEnchant|64+22|`/script PawnUIGetAllTextForItem("item:16943:2566")`|
|SpellDamageAndHealingShort|64+22|`/pawn compare item:789::::::2041`|
|SpellDamageAndHealingShort2|64+22|`/script PawnUIGetAllTextForItem("item:24060")`|
|SpellHasteRating|25|`/pawn compare 34360`|
|SpellHasteRatingShort||`/script PawnUIGetAllTextForItem("item:35315")`|
|SpellHitRating|8|`/pawn compare 16795`|
|SpellHitRating2|16|`/pawn compare 24266`|
|SpellHitRatingShort||`/script PawnUIGetAllTextForItem("item:31861")`|
|SpellPenetration|20|`/pawn compare 21563`|
|SpellPenetrationShort||`/script PawnUIGetAllTextForItem("item:24039")`|
|RedSocket|1|`/pawn compare 24266`|
|YellowSocket|1|`/pawn compare 24266`|
|BlueSocket|1|`/pawn compare 24266`|
|MetaSocket|1|`/pawn compare 28224`|

Example of a fully-socketed and enchanted helm, including a meta gem:

`/script DEFAULT_CHAT_FRAME:AddMessage("\124cff0070dd\124Hitem:32087:3003:24058:32409:\124h[drink me]\124h\124r");`

### Test items for Wrath of the Lich King Classic

|Stat|Quantity|How to see it|
|-|-|-|
|ArmorPenetrationRating|18|`/pawn compare 32497`|
|ArmorPenetrationRating2|86|`/pawn compare 45453`|
|ArmorPenetrationShort|16|`/script PawnUIGetAllTextForItem("item:40002")`|
|ExpertiseRatingShort|12|`/script PawnUIGetAllTextForItem("item:39910")`|
|FeralApWrath|n/a|`/pawn compare 29171`|
|ParryRating*|39|`/pawn compare 42884`|
|SpellPower2|59|`/pawn compare 40585`|
|SpellPower3|15|`/pawn compare item:20686::::::2159`|

\* Alternate ParryRating string for zhCN has an extra `点`.

### Test items for Forever

|Stat|Quantity|How to see it|
|-|-|-|
|SpellDamageNoHealing|1|`/pawn compare both 286427`|
|ExpertiseForever|1|`/pawn compare both 275971`|
|DefenseSkill|6|`/pawn compare both 275971`|
|Mp5|2|`/pawn compare both 280696`|
|Hp5|5|`/pawn compare both 274749`|
|HitPercentCombined|2|`/pawn compare both 12640`|
|CritPercentCombined|2|`/pawn compare both 12640`|
|BlockPercent|2|`/pawn compare both 7963`|
|DodgePercent|1|`/pawn compare both 18511`|
|ParryPercent|1|`/pawn compare both 19168`|
|Rap|5|`/pawn compare both 3040`|
|HasteCombined|2|`/pawn compare both 240128`|
|Healing4|68|`/pawn compare both 2816`|
|SpellDamageAndHealing|48, 16|`/pawn compare both 2042`|
|SpellDamage3|8|`/pawn compare both 20641`|
|ArcaneSpellDamage2|31|`/pawn compare both 19308`|
|FrostSpellDamage2|31|`/pawn compare both 19310`|
|FireSpellDamage2|100|`/pawn compare both 944`|
|HolySpellDamage2|17|`/pawn compare both 20504`|
|NatureSpellDamage2|4|`/pawn compare both item:6554::::::::60::::1:12760`|
|ShadowSpellDamage2|28|`/pawn compare both 2816`|
|SpellPenetrationForever|8|`/pawn compare both 944`|
|BlockValueForever|23|`/pawn compare both 18499`|
|AllResist|10|`/pawn compare both 12410`|
|Armor3|50|`/pawn compare both 16455`|
