# Debugging and testing tools

## The Compare tab

Pawn's Compare tab is what I use the most when testing changes, because it shows me exactly which stats Pawn thinks each item has, and it does it in a way that matches what end users will see. The main thing to watch out for is that Compare only shows you stats that are relevant to the currently-selected scale, so if you're testing a change that affects how spell power works, you don't want a death knight scale selected, because spell power won't show up in the list. I usually have a scale in each version of WoW called something like "! ALL !" that sorts to the top of the list and has a value of 1 for every stat, and then I use that scale when checking things on the Compare tab.

## Testing items you don't have

Testing Pawn changes requires doing a lot of stuff with items you don't have, so over the years I've built several little shortcuts for myself for testing items that users tell me about or that I find on Wowhead.

### `/pawn tooltip`

```
/pawn tooltip 12345
/pawn tooltip item:12345:67::::-123
```

The `/pawn tooltip` command takes an item ID or item link and shows the popup for that item, the same as if you'd clicked that item in chat. You can right-click on an item popup (not just one opened with `/pawn tooltip`) to put it directly into Pawn's Compare tab.

### `/pawn compare`

```
/pawn compare 12345
/pawn compare item:12345:67::::-123
/pawn compare both 12345
/pawn compare left 12345 right 67890
```

The `/pawn compare` command puts an item directly into Pawn's Compare tab. Like `/pawn tooltip`, you can use an item ID or a full item link. You can add the word `both` to put the same item into both sides of the Compare tab (useful when you're on a level 1 alt and you want to look at the stats of a helm while you don't have a helm to compare against). You can use `left` and `right` to put items into both slots with a single command. And if you don't specify otherwise, the item you include goes into the right slot, and Pawn will put your equipped item into the left.

### Alt+LeftClick

You can Alt+LeftClick on an item popup or the slots on the Compare tab to open a little debugging window that includes all of the text from the item ready to copy and paste. It also includes a `/pawn tooltip` command with the full item ID—great for bug reports.

#### `PawnUIGetAllTextForItem`

Alt+LeftClick just runs `PawnUIGetAllTextForItem`, so you can run that manually too if you want:

```
/run PawnUIGetAllTextForItem("item:12345")
```

## Debug mode

```
/pawn debug on
/pawn debug off
```

Pawn's Debug mode causes Pawn to spit out a lot of text to the chat log whenever it processes an item. It slows down the game and gets overwhelming quickly, so typically when I use it, I turn it on, hover over an item, and then immediately turn it off again until the next time I need it. It shows the parsing steps and how the item's score is calculated, but it's probably most useful for making it clear which lines on the tooltip didn't get read properly—look for blue text in the chat log!
