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
|`g12`|Password Bytes 4-7|
|`g13`|Password Bytes 0-3|
|`g14`|**Story:** Flags|
|`g15`|**Story:** Scene ID|

## See also

### External links

* [ldo/dvdauthor](https://github.com/ldo/dvdauthor)
* [DVD-Video Information (stnsoft)](http://stnsoft.com/DVD/index.html)
* [DVD-Video Information (SourceForge)](http://dvd.sourceforge.net/dvdinfo/index.html)
* [DVD Standard (Dave Marshall)](https://users.cs.cf.ac.uk/Dave.Marshall/Multimedia/node130.html)