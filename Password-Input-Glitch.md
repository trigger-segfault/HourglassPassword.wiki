# Invalid X<sup>4</sup> Input

As stated in [[Structure of a Password|Password-Structure#structure-of-a-password]], the 4th letter **C<sup>4</sup>** of the password, is a Garbage Checksum used to validate the password and help avoid inputting the password incorrectly. This checksum is modified based on if the letters at **S<sup>2</sup>**, **F<sup>5</sup>**, **F<sup>6</sup>**, or **F<sup>7</sup>** are garbage letters.

The Password Input menu, for whatever reason, does not support **X** (`1111`) as a valid Garbage Checksum letter. This means that at any time during the game, if all 4 letters **S<sup>2</sup>**, **F<sup>5</sup>**, **F<sup>6</sup>**, and **F<sup>7</sup>** have a value of zero, then the game will display each of them as garbage letters and set the checksum to **X**. This leaves the user with an invalid password that will not be accepted by the Password Input menu.

So far, this scenario has only been observed at the beginning of the game, where the Scene ID is under 16 (**ZAZ**), and all flags are zero. This resolves itself the moment the game progresses to Scene ID 16 (**ZAZ**), when **S<sup>2</sup>** is no longer a garbage letter. It is very unlikely to encounter all four letters as zero after this point in the game.

## Solution

The solution is rather straight forward and easy to remember. If at any time, the 4th letter **C<sup>4</sup>** of your password is **X**, set the 2nd letter **S<sup>2</sup>** of your password to **Z** (`0000`) and the 4th letter **C<sup>4</sup>** to **O** (`1110`). This solution works by swapping out the first garbage letter with the real value of zero (**Z**) and modifying the Garbage Checksum appropriately. You can freely modify any other amount of Garbage Letters and recalculate the password, but this way requires little memorization.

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

# Propagating X<sup>4/8</sup> Input (Invalid X<sup>4</sup>)

When inputting a password, every time you set the 4th letter **C<sup>4</sup>** or last letter **F<sup>8</sup>** of your password to **X**, the previous 3 letters will all be overwritten with **X** as well.

The **X<sup>4</sup>** position will cause headaches for anyone trying to access the early scenes at the beginning of the game as this will make the password invalid and unusable without replacing the first 3 letters. On the other hand, **X<sup>8</sup>** seems to be taken care of by how the game clears its flags, this bug should only be an issue if you are manipulating the passwords yourself.

## Solution for Either

The basic solution is to just navigate to whichever position **X** appears in the password and input **X** as normal, then use the arrow buttons to move password cursor and input the rest of the letters in the password. You must not enter in **X** again in either slot 4 or slot 8 after entering in the rest of the password as it will just cause the same problem to happen again.

## Fast Solution for X<sup>4</sup>

When inputting your password, set the 2nd letter **S<sup>2</sup>** of your password to **Z** and the 4th letter **G<sup>4</sup>** to **O**.

This solution works by swapping out the first garbage letter with the real value of zero (**Z**) and modifying the Garbage Checksum appropriately. You can freely modify any other amount of Garbage Letters and recalculate the password, but this way requires little memorization.

#### Examples

Here are some passwords that have their second and 3rd letter swapped for faster input.

|Scene|Original  |Corrected
|:---:|:--------:|:--------:
|21-18|`ABRXZFDS`|`AZROZFDS`
|21-2 |`UKLXZSQQ`|`UZLOZSQQ`
|21-19|`EMZXZBSB`|`EZZOZBSB`
|21-22|`JDCXZQVF`|`JZCOZQVF`

## Fast Solution for X<sup>8</sup>

First move the password cursor to the 8th slot then enter **X**, then move it to the first slot and enter in the rest of the password.

# Password Navigation Crash

The Password Navigation Crash is a subglitch directly related to linked to the 


# Out of Bounds Scene IDs

Scene IDs greater than or equal to **XAU** are not treated as valid input by the Password Input Menu. One of the bad ends uses these scene IDs and it even contains a choice, so it is very likely someone may encounter this. The Title-Chapters in question are **26-14**, and **26-71** to **26-76**.

## Workaround

The workaround for this is to navigate to the Scene *before* the bad end starts and just skip chapters until you reach where you last were.

Users can reach this bad end from **26-47 <sup>COZ</sup>** or **26-58 <sup>UXZ</sup>**.

# TUA Scene ID Crash

The Scene ID **TUA <sup>(TUG, TUH, TUT)</sup>** is accepted as a valid password, but the moment you press **OK** with this Scene ID in place, the game will crash. This Scene ID likely does not have anything assigned to it, and thus the game fails to handle it properly.

There is no solution, nor is there a need for one.
