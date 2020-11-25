# Propagating X Input <sup>(Invalid X)</sup>

> **Note:** This bug is associated with PowerDVD. When testing in other less-functional players, X input works as expected.

When inputting a password, every time you set the 4th letter **C<sup>4</sup>** or last letter **F<sup>8</sup>** of your password to **X**, the previous 3 letters will all be overwritten with **X** as well.

The **X<sup>4</sup>** position will cause headaches for anyone trying to access the early scenes at the beginning of the game as this will make the Scene ID invalid and the password unusable without replacing the first 3 letters. On the other hand, **X<sup>8</sup>** seems to be taken care of by how the game clears its flags, this bug should only be an issue if you are manipulating the passwords yourself.

<!--The **X<sup>8</sup>** position *may* cause issues when trying to continue Kaho's or Tomomi's route, as this will change all garbage letter flags and invalidate the checksum if any existed.-->

For example, trying to enter in the following passwords will result in the password on the right. For the **In-Game** result in the bottom right, **B** is a [[Garbage Letter|Password Structure#garbage-letters]].

|Input     |Result    |In-Game
|:---------|:---------|:-----
|`ABRXZFDS`|`XXXXZFDS`|*Invalid Scene ID*
|`JWTUAIGX`|`JWTUXXXX`|`JWTUXBXX`

### Solution for Either

The basic solution is to just navigate to whichever position **X** appears in the password and input **X** as normal, then use the arrow buttons to move password cursor and input the rest of the letters in the password. You must not enter in **X** again in either slot 4 or slot 8 after entering in the rest of the password as it will just cause the same problem to happen again.

You **should not** enter in letters before inputting **X<sup>4</sup>** or **X<sup>8</sup>**, as you may risk triggering the [[Password Navigation Crash|Password Input Glitches#password-navigation-crash]]

### Fast Solution for X<sup>4</sup>

During input, set the 2nd letter **S<sup>2</sup>** of your password to **Z** and the 4th letter **G<sup>4</sup>** to **O**.

This solution works by swapping out the first garbage letter with the real value of zero (**Z**) and modifying the Garbage Checksum appropriately. You can freely modify any other amount of Garbage Letters and recalculate the password, but this way requires little memorization.

Here are some examples of passwords that have their second and fourth letter changed for faster input.

|Original  |Modified
|:---------|:---------
|`ABRXZFDS`|`AZROZFDS`
|`UKLXZSQQ`|`UZLOZSQQ`
|`EMZXZBSB`|`EZZOZBSB`
|`JDCXZQVF`|`JZCOZQVF`

### Fast Solution for X<sup>8</sup>

First move the password cursor to the 8th slot then enter **X**, then move it to the first slot and enter in the rest of the password.

# Password Navigation Crash

> **Note:** This bug is associated with PowerDVD, and its parent glitch.

The Password Navigation Crash is a subglitch directly associated with the [[Propagating X Input|Password Input Glitches#propagating-x-input-invalid-x]] glitch. If you enter in [[Garbage Letters|Password Structure#garbage-letters]] (B, D, F, I, K, M, Q, S, V, Y) for any of the 3 letters before inputting **X<sup>4</sup>** or **X<sup>8</sup>**, then when you try to navigate the password cursor back to that letter slot, the game will crash.

### Workaround

Do not enter in any letters before inputting **X<sup>4</sup>** or **X<sup>8</sup>** if you plan on navigating back to them.

# Out of Bounds Scene IDs

Scene IDs greater than or equal to **XAU** are not treated as valid input by the Password Input Menu. One of the bad ends uses these scene IDs and it even contains a choice, so it is very likely someone may encounter this. The Title-Chapters in question are **26-14**, and **26-71** to **26-76**.

### Workaround

The workaround for this is to jump to the Scene *before* the bad end starts then just skip chapters until you reach where you last were. Users can reach this bad end from **26-47 <sup>COZ</sup>** or **26-58 <sup>UXZ</sup>**.

Here are passwords to jump to either of these scenes. The last four letters do not need to be entered in, as their data is no longer used, and they will represent a valid password by default if you input the first four letters correctly.

|Scene|Password
|:----|:---------
|26-47|`COZZZZZZ`
|26-58|`UXZZZZZZ`

# TZA Scene ID Crash

The Scene ID **TZA <sup>(TZG, TZH, TZT)</sup>** is accepted as a valid password Scene ID, but the moment you press **OK** with this Scene ID in place (and the rest of the password is valid), the game will crash. This Scene ID likely does not have anything assigned to it, and thus the game fails to handle it properly.

There is no solution, nor is there a need for one, just don't accidentally enter in this for the first 3 letters of your password.
