# How upgrades are determined

Once each item has been scored (see [[How items are scored]]), it's pretty simple to determine an upgrade percentage for the item: `(new item score / old item score) - 1`. When there's more than one old item—weapons and rings—Pawn compares the new item against the *lower*-valued item of the two old ones. (Pawn displays "best" and "second best" on your equipped items, so the one that says "second best" is the one that is being compared against.)

## Track for each scale (advanced)

Normally, Pawn compares new gear versus what you have equipped, which is what most players want. But with the "Track for each scale (advanced)" feature, Pawn will not only consider what you're wearing, but also everything in your equipment sets, and everything you've recently equipped, and then only show you upgrades over those. That's helpful for players using Manual mode with a main spec and an alt spec: if you're currently playing feral and some new healing gear drops, it's likely that the new healing item scores better than what you're currently wearing for your healing scale, so it would show up as an upgrade with the normal settings. But it's not a real upgrade! As soon as you put your healing gear back on, you'd see that you already had something better. This option prevents those false upgrades. It's off by default because a lot of players seemed to find it confusing that Pawn was comparing new items against something that might be in their bags or even bank, and also it's a lot less necessary in modern WoW where pretty much any item your character can equip is at least decent for all of your alt specs.

## Trinkets

Since the real value of almost all trinkets is in their special effects, which Pawn can't understand, and not their stats, Pawn doesn't give normal upgrade advice for trinkets. It can show you when a new trinket is a higher item level, but the normal upgrade features are disabled for trinkets.
