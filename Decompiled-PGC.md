# Decompiled PGC

> *🚧 This page is a work in progress*

The PGC programs for Hourglass of Summer can be decompiled using [ldo/dvdauthor](https://github.com/ldo/dvdauthor)'s `dvdunauthor.exe` tool.

## Global Variables

Global variables `g0` to `g15` are used to store the state of the game when running. Earlier variables are mostly used locally, while later variables are used globally, to store flags and other states.

A global variable is the size of a 16-bit integer.

|Var |Usage|
|:---|:----|
|`g0`|*(local variable)*|
|`g1`|*(local variable)*|
|`g2`|**Configuration:** Button Value|
|`g3`|
|`g4`|
|`g5`|
|`g6`|
|`g7`|**Password Input:** Slot <sup>(1-8)</sup>|
|`g8`|**Password Input:** Button Value|
|`g9`|**Password Input:** Digit <sup>(0-25)</sup>|
|`g10`|Password Input: Garbage Flags <sup>(0-255)</sup>|
|`g11`|*(unused)*|
|`g12`|Password Letters 4-7|
|`g13`|Password Letters 0-3|
|`g14`|**Story:** Flags|
|`g15`|**Story:** Scene ID|

## Titlesets

|Set|Title|Usage|
|:--|:----|:----|
| 1|Title 1-10|Save Password Input|
| 2|Title 11-20|Current Password View|
| 3|Title 21|Story (Common)|
| 4|Title 22|Story (Common)|
| 5|Title 23|Story (Common)|
| 6|Title 24|Story (Common)|
| 7|Title 25|Story (Common)|
| 8|Title 26|Story (Common)|
| 9|Title 27|Story (Common)|
|10|Title 28|Story (Common)|
|11|Title 29|Story (Kaho)|
|12|Title 30|Story (Ai)|
|13|Title 31|Story (Mana)|
|14|Title 32|Story (Tomomi)|
|15|Title 33|Story (Lee Jane)|
|16|Title 34-51|Extras Gallery & Password Input|
|17|Title 52|Title Configuration Menu|
|18|Title 53|Pause Configuration Menu|

## See also

### External links

* [ldo/dvdauthor](https://github.com/ldo/dvdauthor)
* [DVD-Video Information (stnsoft)](http://stnsoft.com/DVD/index.html)
* [DVD-Video Information (SourceForge)](http://dvd.sourceforge.net/dvdinfo/index.html)
* [DVD Standard (Dave Marshall)](https://users.cs.cf.ac.uk/Dave.Marshall/Multimedia/node130.html)
* [DVDSubEdit (tool)](https://www.videohelp.com/software/DVDSubEdit)
* [SubRip (tool)](https://www.videohelp.com/software/Subrip)