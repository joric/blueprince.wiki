* https://www.reddit.com/r/BluePrince/comments/1k06b4c/reverse_engineering_and_the_rng/

So, like a lot of people I got rather frustrated with the RNG in this game, especially in the context that it's essentially using a gambling mechanic to encourage you to spend more time on the game than you otherwise would.

So I tried to reverse engineer parts of the game to see if I could find anything out about the RNG or how it works. Annoyingly, this is a right pain in the ass on this game, as it's written in a very confusing way and has been il2cpp'ed (a process to make Unity games specifically harder to mod or inspect) which is rather aggressive for a single-player game.

But I think I've found:

* The game completely replaces the rarity probability tables based on the game week, ending at week 3. So for the first 14 game days you face harsher RNG that you will for the rest of entire campaign that point.
* The probability of drawing rare rooms increases with rank (this is mentioned), but they are also more likely in the right-hand draft slots than the left.
* There seems to be a mechanic called "minor boost" and "major boost" which gives bonusses to certain rooms, but I'm not sure what causes them to get it.
* I'm like 50%+ sure that there isn't a single deck of rooms you're drawing from. The game essentially rebuilds a new deck every time you draft, but leaves out any rooms you've already placed.
* There are a bunch of different categories rooms can be in. For example, there's separate lists called "edge creep", "edge pierce", "edge advance" and "edge retreat", and these are different for east and west edges. I'm not sure what their significance is.
Rooms that cost gems are in separate category lists. If the game keeps giving you gem rooms when you have no gems, it knows exactly what it's doing.
* There was at some point a display that showed the probability information on rooms on the draft screen, but the code seems to have been removed. There was also a "publisher mode" which let you give yourself gems and keys and rotate rooms freely, but only a help texture seems to be left. There are some "cheat objects" left in the scene graph.
* Internally this game is nowhere near as serious as it feels in play :)

Weird find of the day. RoomDraftContext::RedraftSlot seems to use this logic:

* Try once to pick a room
* If that didn't work, try again to pick a room
* If that didn't work, pick the Closet (!)

