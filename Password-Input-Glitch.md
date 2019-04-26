## The Issue

As stated in [[Structure of a Password|Password-Structure#structure-of-a-password]], the 4th letter **G<sup>4</sup>** of the password, is a Garbage Checksum used to validate the password and help avoid inputting the password incorrectly. This checksum is modified based on if the letters at **S<sup>2</sup>**, **F<sup>5</sup>**, **F<sup>6</sup>**, or **F<sup>7</sup>** are garbage letters.

The Password Input menu, for whatever reason, does not support **X** (`1111`) as a valid Garbage Checksum letter. This means that at any time during the game, if all 4 letters **S<sup>2</sup>**, **F<sup>5</sup>**, **F<sup>6</sup>**, and **F<sup>7</sup>** have a value of zero, then the game will display each of them as garbage letters and set the checksum to **X**. This leaves the user with an invalid password that will not be accepted by the Password Input menu.

So far, this scenario has only been observed at the beginning of the game, where the Scene ID is under 16 (**ZAZ**), and all flags are zero. This resolves itself the moment the game progresses to Scene ID 16 (**ZAZ**), when **S<sup>2</sup>** is no longer a garbage letter. It is very unlikely to encounter all four letters as zero after this point in the game.

## The Solution

The solution is rather straight forward and easy to remember. If at any time, the 4th letter **G<sup>4</sup>** of your password is **X**, set the 2nd letter **S<sup>2</sup>** of your password to **Z** (`0000`) and the 4th letter **G<sup>4</sup>** to **O** (`1110`). This solution works by swapping out the first garbage letter with the real value of zero (**Z**) and modifying the Garbage Checksum appropriately. You can freely modify any other amount of Garbage Letters and recalculate the password, but this way requires little memorization.

### Examples

Here are some invalid passwords generated at the beginning of the game, and their corrected versions:

|Scene|Original  |Corrected
|:---:|:--------:|:--------:
|21-18|`ABRXZFDS`|`AZROZFDS`
|21-2 |`UKLXZSQQ`|`UZLOZSQQ`
|21-19|`EMZXZBSB`|`EZZOZBSB`
|21-22|`JDCXZQVF`|`JZCOZQVF`

### Different Solution Examples

In these examples, we set all garbage letters to **Z** along with the Garbage Checksum:

**Note:** The 5th letter **F<sup>5</sup>** is not related to the Garbage Checksum or Password Input Glitch. It is only shown as **Z** (0) because that is it's initial value at the start of the game.

|Scene|Original  |Corrected
|:---:|:--------:|:--------:
|21-18|`ABRXZFDS`|`AZRZZZZZ`
|21-2 |`UKLXZSQQ`|`UZLZZZZZ`
|21-19|`EMZXZBSB`|`EZZZZZZZ`
|21-22|`JDCXZQVF`|`JZCZZZZZ`
|*Random*|`XFEXNIMF`|`XZEZNZZZ`

*Random* is not a real example taken from the game. The Scene ID is set past the highest Scene ID in the game to avoid creating a valid password.