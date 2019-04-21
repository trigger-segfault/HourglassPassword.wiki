## Normal Letters

These letters in passwords represent the following values.

|  #  |Bin   |Dec |Hex
|:---:|:----:|:--:|:-:
|**Z**|`0000`|`0` |`0`
|**A**|`0001`|`1` |`1`
|**U**|`0010`|`2` |`2`
|**E**|`0011`|`3` |`3`
|**C**|`0100`|`4` |`4`
|**G**|`0101`|`5` |`5`
|**W**|`0110`|`6` |`6`
|**J**|`0111`|`7` |`7`
|**L**|`1000`|`8` |`8`
|**H**|`1001`|`9` |`9`
|**N**|`1010`|`10`|`A`
|**P**|`1011`|`11`|`B`
|**R**|`1100`|`12`|`C`
|**T**|`1101`|`13`|`D`
|**O**|`1110`|`14`|`E`
|**X**|`1111`|`15`|`F`

## Garbage Letters

These letter's have the 5th bit set (`1 XXXX`) and are completely ignored by the password input section. They can be considered uninitialized data. It is likely impossible to determine which values these numbers actually represent.

Garbage letters can be freely switched with one another when entering in a password. The resulting save state will always be the same. Garbage letters also change every time you look at the password. The randomization is likely seeded by the timestamp on the Root Menu when the Password Window is opened.

|B|D|F|I|K|M|Q|S|V|Y
|-|-|-|-|-|-|-|-|-|-