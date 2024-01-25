# Gallery of Rogues developer diary!

The _Gallery of Rogues_ is a virtual museum intended as a submission to **Bitsy Fest 2023**. Each room in the gallery was planned as an homage to the game _Rogue_ and the significant roguelikes that were derived from it. Unfortunately, that was more of a challenge than expected and the game was not completed in time for the deadline. The **Finally Finish Something 2024 Jam** started at the beginning of January 2024, so game development continued with a more limited scope.

## Order of rooms

When deciding on the progression of the rooms in the gallery, there were two choices: follow the sequence of each roguelike from the first branch from _Rogue_ to the most recent derivative in the branch or present the derivatives in chronological order. I made the decision to present in chronological order even though that will cause some jumping between variants.

This was the planned order of roguelikes in the gallery:
* [_Rogue_](http://rogue.rogueforge.net) (1980)
* [_Hack_](https://homepages.cwi.nl/~aeb/games/hack/hack.html) (1982)
* _Moria_ (1983) - actually [_UMoria_](https://umoria.org/) (1988) since the original _Moria_ won't run on modern hardware (it was written for the VAX VMS)
* [_Larn_](https://larn.org/) (1986)
* [_Omega_](http://www.alcyone.com/max/projects/omega/) (1987)
* [_NetHack_](https://www.nethack.org/) (1987)
* [_Angband_](https://rephial.org/) (1990)
* [_Ancient Domains of Mystery_](https://www.adom.de/home/index.html) (1994)
* [_Linley's Dungeon Crawl_](http://www.dungeoncrawl.org/) (1997)
* [_Dungeon Crawl Stone Soup_](https://crawl.develz.org/) (2006)

You can find more information about _Rogue_ and roguelikes at [_RogueBasin_](https://www.roguebasin.com/index.php/Main_Page). Many of these games are playable in the browser at the [Internet Archive](https://archive.org/).

_FFS 2024 update_: Due to the color pallet limitations in Bitsy, it was apparent that it would be very difficult to create rooms for the later roguelike variants because they are so dependent on different colors for monsters and items. So, the rooms are limited to the "classic" Rogue variants:
* Rogue
* Hack
* UMoria
* Larn
* Omega

These were all games designed for monochrome monitors, making implementation in Bitsy possible.

## Room size

The other issue with Bitsy is the screen size limitation of 16 x 16. Most roguelikes consist of 3 rooms x 3 rooms connected by passages. The Bitsy display area is too small for that many dungeon rooms, so it was necessary to reduce the size of the roguelike levels to 2 rooms x 2 rooms. That would allow for room sizes up to 6 x 6, with leftover cells for passageways. (Still makes for a small map.)

## Implementation notes

### Rogue

### Hack

One element of _Hack_ that is hard to simulate in Bitsy is the annoying little dog that follows you around, gets in your way sometimes, and occasionally helps you fight monsters. Since the dog is effectively a second avatar, I'm not sure how to get around the limit of one avatar in Bitsy.
 
### Moria

In the game of _Moria_, you have to wield a lamp or a torch from your inventory to be able to see the walls of passageways. In order to avoid having to create an inventory management system for the _Moria_ level, I decided that the player will already be wielding a light source so the walls will appear as you traverse a passageway (as they do in _Rogue_ and _Hack_).

_Moria_ also has an interesting dynamic where the map scrolls as you explore a level. The next level in the gallery (_Larn_) also scrolls, but it is a large chamber with many walls and passageways in it, not the Roguelike rooms and passageways that scroll. To provide some of the feel of _Moria_, I decided to expand the map to four rooms in Bitsy that have two-way exits to allow limited scrolling.

### Larn

### Omega