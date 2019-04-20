## Game Opening Password Glitch

At least when testing via PowerDVD... the passwords supplied before a certain point pre-OP are not accepted as valid input. They are formatted as `@--XZ---`, where `@` is a placeholder for the chapter's letter, '-' is used to denote garbage letters, and `X` and `Z` are constants.

Based on some testing, it seems it's possible to "fix" these passwords so that they are accepting by making the following changes `@--XZ---` -> `@Z-OZ---`. Not only will this send you to the desired location, the placed `Z` and `O` will go back to being a garbage letter, and `X` respectively when inspecting the passwords.

A recommended fast password to type is `@ZZOZYYY` where --Z--YYY are 3rd and Garbage letters

## Letter Codes

Based on current knowledge, it's likely that each letter in a password does **not** resolve to the index of the letter in the alphabet.

## Garbage Letters

|B|D|F|I|K|M|Q|S|V|Y|
|-|-|-|-|-|-|-|-|-|-|

These are letters that, so far, do not seem to appear anywhere unless they are unused. When a garbage letter is present, any other garbage letter can be substituted when typing in the password. This can make life easier by reducing the amount of memorization and writing required for passwords.

### Positions

Garbage letters appear in the following positions. However, as more variables are needed in the game, these letters are replaced with valid letters one by one.

|1|2|3|4|5|6|7|8|
|-|-|-|-|-|-|-|-|
|-|-|3rd|-|-|G|G|G|

### Theories

A-Z can generate up to 26 different numeric values, however, out of these values, only 4 of the 5 bits have the capacity to be set to any value regardless of the other bits. When the final bit is not set, 16 different states can be represented. When the final bit *is* set, only 10 states can be represented. As such, my theory is that the 5th bit is likely a garbage bit that denotes the data has no meaning. There are exactly 10 garbage letters to help enforce this hypothesis.

## 3rd Letters

|C|L|R|Z|
|-|-|-|-|

Coined by the fact that the 3rd letter in every password is one of 4 letters labeled as `3rd Letters`. Unlike Garbage Letters, 3rd Letters do have used values outside of the 3rd slot in a password.

Just like Garbage Letters, 3rd Letters can be freely substituted with one another when present.

Start of game:


## Letters


|Letter|Value|Notes|
|--:|:--|:--|
|A|||
|C||3rd|
|E|||
|G|||
|H|||
|J|||
|L||3rd|
|N|||
|O|||
|P|||
|R||3rd|
|T|||
|U|||
|W|||
|X|||
|Z||3rd|

|Letter|Value|Notes|
|--:|:--|:--|
|A|||
|B|1 XXXX|G|
|C||3rd|
|D|1 XXXX|G|
|E|||
|F|1 XXXX|G|
|G|||
|H|||
|I|1 XXXX|G|
|J|||
|K|1 XXXX|G|
|L||3rd|
|M|1 XXXX|G|
|N|||
|O|||
|P|||
|Q|1 XXXX|G|
|R||3rd|
|S|1 XXXX|G|
|T|||
|U|||
|V|1 XXXX|G|
|W|||
|X|||
|Y|1 XXXX|G|
|Z||3rd|

### Normal Letter Chart

|I|L|Value|
|:-:|:-:|:-:|
|0|A|`0 0000`|
|1|B|`0 0001`|
|2|C|`0 0010`|
|3|D|`0 0011`|
|4|E|`0 0100`|
|5|F|`0 0101`|
|6|G|`0 0110`|
|7|H|`0 0111`|
|8|I|`0 1000`|
|9|J|`0 1001`|
|10|K|`0 1010`|
|11|L|`0 1011`|
|12|M|`0 1100`|
|13|N|`0 1101`|
|14|O|`0 1110`|
|15|P|`0 1111`|
|16|Q|`1 0000`|
|17|R|`1 0001`|
|18|S|`1 0010`|
|19|T|`1 0011`|
|20|U|`1 0100`|
|21|V|`1 0101`|
|22|W|`1 0110`|
|23|X|`1 0111`|
|24|Y|`1 1000`|
|25|Z|`1 1001`|

## Letter Cipher (Index 5)


|I|L|Value|
|:-:|:-:|:-:|
|0|Z|`0000`|
|1|A|`0001`|
|2|C|`0010`|
|3|G|`0011`|
|4|?|`0100`|
|5|?|`0101`|
|6|J|`0110`|
|7|W|`0111`|
|8|H|`1000`|
|9|?|`1001`|
|10|T|`1010`|
|15|O|`1111`|
|3|D|`0 0011`|
|4|E|`0 0100`|
|5|F|`0 0101`|
|6|G|`0 0110`|
|7|H|`0 0111`|
|8|I|`0 1000`|
|9|J|`0 1001`|
|10|K|`0 1010`|
|11|L|`0 1011`|
|12|M|`0 1100`|
|13|N|`0 1101`|
|14|O|`0 1110`|
|15|P|`0 1111`|
|16|Q|`1 0000`|
|17|R|`1 0001`|
|18|S|`1 0010`|
|19|T|`1 0011`|
|20|U|`1 0100`|
|21|V|`1 0101`|
|22|W|`1 0110`|
|23|X|`1 0111`|
|24|Y|`1 1000`|
|25|Z|`1 1001`|