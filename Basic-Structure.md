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

These letter's have the 5th bit set (`1 XXXX`) and are completely ignored by the password input section, but are used to represent the value of zero for letters at certain indexes in the password. They can be considered uninitialized data. It is likely impossible to determine which values each of these letters actually represent.

Garbage letters can be freely switched with one another when entering in a password. The resulting save state will always be the same. Garbage letters will change every time you look at the password. The randomization is likely seeded by the timestamp on the Root Menu when the Password Menu is opened.

## Structure of a Password

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
| S |S\^| S"| F | F |F\*|F\*|F\*

|     |Description
|:---:|:----------
|**S** |Scene ID
|**F** |Flag Data
|**\***|Garbage letter when zero, and valid
|**\^**|Garbage letter when zero, but invalid
|**"** |Last two bits are random and ignored

### Flag Data

Flag Data is a set of 20 bits that the game uses to store variables that some scenes use to determine the next scene to play. Identified flags can be found in [[Flags]].

### Scene ID

Scene IDs are a number assigned to a Title-Chapter combination. They must be located in [[Scene Directory]].

The value of the scene ID is structured as follows: `--33 2222 1111` where each number is the associated letter in the password, and `-` denotes the random unused bits as outlined below.

### 3rd Scene ID Letter

The last 2 bits in the 3rd Scene ID letter are randomly generated when looking opening the Password Menu and can always be safely ignored. This letter is the end of the number and changes the least. There probably isn't a large enough number of scenes to encounter **E**.

Below are all valid 3rd Scene ID letters, and what their real values are. Similar to Garbage Letters, each column contains letters that can be replaced with one another and still result in the same save state.

|   Z   |   A   |   U   |   E   
|:-----:|:-----:|:-----:|:-----:
|Z C L R|A G H T|U W N O|E J P X