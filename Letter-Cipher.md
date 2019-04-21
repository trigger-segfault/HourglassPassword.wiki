## Normal Letters

These letters in passwords represent the following values.

|#|Dec|Bin|
|:---:|:-:|:-----|
|**Z**|`0`|`0000`|
|**A**|`1`|`0001`|
|**U**|`2`|`0010`|
|**E**|`3`|`0011`|
|**C**|`4`|`0100`|
|**G**|`5`|`0101`|
|**W**|`6`|`0110`|
|**J**|`7`|`0111`|
|**L**|`8`|`1000`|
|**H**|`9`|`1001`|
|**N**|`10`|`1010`|
|**P**|`11`|`1011`|
|**R**|`12`|`1100`|
|**T**|`13`|`1101`|
|**O**|`14`|`1110`|
|**X**|`15`|`1111`|

## Garbage Letters

These letter's have the 5th bit set (`1 XXXX`) and are completely ignored by the password input section. They can be considered uninitialized data. It is likely impossible to determine which values these numbers actually represent.

Garbage letters can be freely switched with one another when entering in a password. The resulting save state will always be the same. Garbage letters also change every time you look at the password. The randomization is likely seeded by the timestamp on the Root Menu when the Password Window is opened.

|B|D|F|I|K|M|Q|S|V|Y|
|-|-|-|-|-|-|-|-|-|-|