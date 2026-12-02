# How scales are managed

Pawn calls sets of stat weights "scales" because if you're selling some kind of valuable object at a Pawn shop, you might put weights on scales to determine how much gold is in it. I dunno, it made sense at the time.

Pawn ships with a default scale for every class and spec in every version of the game, plus a few extras—in Classic Era, Forever, and Burning Crusade Classic, Pawn also includes:

* A Feral Tank scale for druids, corresponding to what in later versions of the game is a separate Guardian spec distinct from Feral
* An Off Hand spec for rogues, who sometimes want to use a different set of weights for evaluating their off-hand weapon because of the odd way that ability scaling used to work

Pawn offers **Automatic mode** and **Manual mode**, and you switch between the two on the Scales tab.

## Automatic mode

Automatic mode is the default on Mists of Pandaria through Midnight (and beyond). In modern WoW, each character has a distinct current specialization—as in, for shamans, elemental, enhancement, or restoration. In Automatic mode, Pawn automatically enables the built-in scale that corresponds to your current spec, and whenever your spec changes, the new scale is activated and others are deactivated. Automatic mode is a great default for both beginner players, and also advanced players starting out on a new character, because it gives you *decent* advice right after installing Pawn with no additional input.

Automatic mode isn't available in Forever or Classic Era, Burning Crusade Classic, Wrath Classic, or Cataclysm Classic because those versions of the game don't have a distinct single current specialization. However, there's nothing stopping a future version of Pawn from detecting which tree the player has put the most talent points into and treating that as the "current specialization," and then enabling Automatic mode based on that—Automatic mode was simply created after the modern specialization system and I haven't prioritized Pawn features for old versions of the game.

## Manual mode

Manual mode is the default in Classic Era, Burning Crusade Classic, Wrath Classic, and Cataclysm Classic, and indeed is the only mode that's available in that version. In Manual mode, Pawn enables all of the scales for your class by default, but allows you to manually show and hide any number of them. Want to see resto shaman and enhancement shaman, but also alt gear for your feral druid, and also some custom weights you've imported from a sim? Go right ahead.

You show and hide scales by either shift+clicking them in Pawn's list, or by clicking one and then toggling "Show scale in tooltips" on the Scales tab. When multiple scales are enabled, Pawn will show you upgrade advice for all of those scales, anywhere it normally gives advice: tooltips, bags, the socketing and reforging popups, loot rolls, and more.

### Custom weights

I always recommend that advanced players put their character into a sim and get custom stat weights for use in Pawn. Most sims include a built-in "export to Pawn" feature that spits out something in this format:

```
{ Pawn: v1: "My custom weights": Class=Shaman, Spec=Enhancement, Agility=3, CritRating=1 }
```

Pawn calls this a "scale tag," terminology that never caught on and you probably will never see outside of Pawn's code.

Pawn can import and export scales in that format using the Import and Export buttons on the Scales tab. This makes it just a few clicks to go from your character's simulation results to seeing those weights in Pawn, and then Pawn uses those weights to give you real-time advice in game. Weights from a decent character simulation that take your gear and talents and playstyle into account will obviously always be better than some generic defaults, and importing custom weights into Pawn lets anyone get instantly smarter advice from Pawn.

Custom weights require you to be in Manual mode, and you can mix and match the default weights and your own custom weights—for example, if you're a druid who mostly plays resto, you might want to use a sim for your main spec, but also include the default Feral Cat scale to help you find upgrades when questing alone.

## Storage

Scales are stored in account-wide SavedVariables, so players can easily see and manage all of their characters' scales from any other character. The list of which scales are visible, and the best items the player has for that scale, are still specific to the current character, of course.
