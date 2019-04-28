## Structure of a Letter

Letters have two categories, **Valid** and **Garbage**. There are 16 Valid Letters that represent the values 0-15, and 10 Garbage Letters whose values all represent zero for letters at certain indexes in the password.

### Valid Letters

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

### Garbage Letters

|B|D|F|I|K|M|Q|S|V|Y
|-|-|-|-|-|-|-|-|-|-

These letters are a form of encryption to make the password structure harder to crack, all while making use of the remainder of the alphabet. Garbage letters are used to represent the value of **Z** (zero) for letters at certain indexes in the password.

Garbage letters can be freely switched with one another when entered into a password. The resulting save state will always be the same. Garbage letters will randomize every time you look at the password. The randomization is likely seeded by the timestamp on the Root Menu when the Password Menu is opened.

## Structure of a Password

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
| S |S<sup>G</sup>|S<sup>R</sup>| C | F |F<sup>G</sup>|F<sup>G</sup>|F<sup>G</sup>

|                 |Description
|:---------------:|:----------
|**S**            |Scene ID
|**F**            |Flag Data
|**C**            |Garbage Checksum
|**<sup>G</sup>** |Garbage letter when zero
|**<sup>R</sup>** |Last two bits are random and ignored

### Garbage Checksum

The garbage checksum is a single letter that is used to validate passwords by checking which letters are currently garbage letters. Each bit in the letter corresponds to a letter in the password that is a garbage letter when zero

|Bit       |3|2|1|0
|---------:|-|-|-|-
|**Letter**|F<sup>8</sup>|F<sup>7</sup>|F<sup>6</sup>|S<sup>2</sup>

The password below has the first two as garbage letters, and the last two as valid letters. As such, the garbage checksum is **E** (`0011`), the first two bits are set while the last two bits are unset.

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
|L|K<sup>G</sup>|A|E<sup>C</sup>|Z|Y<sup>G</sup>|G<sup><del>G</del></sup>|U<sup><del>G</del></sup>

The garbage checksum is the **only** part of the password that actually enforces if a letter needs to be represented with garbage letters. As such, user-created passwords can be greatly simplified by eliminating garbage letters altogether with the use of **Z** (`0000`) for the garbage checksum.

#### Invalid X

A bug in the game causes **X** to be an invalid garbage checksum even when all four letters are garbage letters. The only solution to get the game to accept your password input, is to change at least one of these letters to **Z** and then change the garage checksum to reflect that. An easy method is to replace the **S<sup>2</sup>** letter with **Z** and change the garbage checksum to **O** (`1110`).

See [[Password Input Glitch]] for more information on this issue.

### Flag Data

Flag Data is a set of 16 bits that the game uses to store variables used by scenes to determine the next scene to play. Identified flags can be found in [[Flags Operations]].

### Scene ID

Scene IDs are a number assigned to a Title-Chapter combination. They must be located in [[Scene Directory]].

The value of the scene ID is structured as follows: `--33 2222 1111` where each number is the associated letter in the password, and `-` denotes the random unused bits as outlined below.

#### 3rd Scene ID Letter

The last 2 bits in **S<sup>3</sup>** are randomly generated when opening the Password Menu and can always be safely ignored. This letter is the highest part of the number and changes the least.

Below are all valid **S<sup>3</sup>** letters, and what their real values are. Similar to Garbage Letters, each column contains letters that can be replaced with one another and still result in the same save state.

|   Z   |   A   |   U   |<del>   E   </del>   
|:-----:|:-----:|:-----:|:----------------:
|Z C L R|A G H T|U W N O|<del>E J P X</del>

There are not enough Scene IDs for **E** to ever be reached, thus it is never accepted as valid input, nor should it ever appear in the password at **S<sup>3</sup>**.