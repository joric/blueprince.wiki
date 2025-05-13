Kudos to [Hyphz](https://www.reddit.com/user/Hyphz/) for reverse engineering.

## Decompiling

* https://www.reddit.com/r/BluePrince/comments/1k06b4c/reverse_engineering_and_the_rng/mndw7j9/

Ill2CppDumper-net6-v6.7.46 and Ghidra 11.3.1 plus potentially a .NET DLL analyser will get you started on the code. However, reading il2cpp'ed code is a pain in the ass - everything is NULL checked, meaning that there's a huge nest of IF statements in the decompiled output, and the CPP compiler also sticks in an anonymous function for almost any duplicated code. The class you're looking to start with for the RNG is RoomDraftHelper. There's a lot of other code for Rooms, but most of it is to do with displaying the rooms you can see while culling the ones that can't be visible to increase performance.

However, here's the snag: a lot of this game isn't in that code. Most of the probability data is in Unity objects. Plus, a lot of the game logic is in PlaymakerFsms.

So next step is: BepinEx ILCPP win64 6.0.0 and RunTimeUnityEditor Bepin6 IL2CPP v6.0. The object tree for this game is big, so expect a few seconds of lag when you hit F12. The place to look in the object tree is in "__SYSTEM/THE DRAFT/Draft Code" and nearby items (capitals sic). There's a probabilities object and a whole bunch of room lists.

There is a dumper out there to generate a header file for Ghidra, information is pretty limited and the closest thing you will find to a guide is this:

* https://gist.github.com/BadMagic100/47096cbcf64ec0509cf75d48cfbdaea5

## RNG

### Curves

* https://www.reddit.com/r/BluePrince/comments/1jyghzo/some_tips_for_skeptical_players_of_the_blue_prince/mna7f58/

Should also note. The game makes the probability curves significantly easier on day 7 and then again on day 14. So if you’re suddenly hitting 46 on those days, don’t start crowing about skill!

I mean the easier curve helps everything. You’re like 10x more likely to get rare rooms on day 21 than day 1.

### Tips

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

#### Probabilites

* https://forums.somethingawful.com/showthread.php?threadid=4086243&pagenumber=31

At the start of the game your percentage probabilities for drawing each room rarity on each rank are:

```
Rank Common Standard Unusual Rare
1    99.48  0.5      0.01    0.01          
2    99.28  0.7      0.01    0.01    
3    97.89  2        0.1     0.01    
4    95.49  4        0.5     0.01    
5    91.95  7        1       0.05    
6    89.65  7.5      2.5     0.35    
7    88.6   8        3       0.4     
8    87.5   8.5      3.5     0.5     
9    86     9        4       1       
```

However, these change as you play. The game has 4 probability schedules: "Week 1", "Week 2", "Week 3", and "Solarium". So just taking more days increases your probabilities. As an example, by week 3, here's the chart:

```
Rank Common Standand Unusual Rare
1    91.8   7        1       0.2
2    89.7   8        2       0.3
3    87.5   9        3       0.5
4    74.3   20       5       0.7
5    71     22       6       1
6    64     28.5     7.5     2
7    60     28       9       3
8    57     29.9     10      3.5
9    56     30       11      3
```

And that's not all - on the later weeks, the three slots of the draft have different probabilities, with the right hand slots notably more likely to get rarer prints.

Also the authors of this game had some kind of freaky obsession with the PlaymakerFSM library and with giving things names like "THE BIG RESET".

