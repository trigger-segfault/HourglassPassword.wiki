Branching scenes are Scene IDs that do not send you to one specific Title-Chapter scene, but instead, choose which scene to send you to using flag conditional logic. These Scene IDs are marked as **A/\\** in the [[Scene Directory]]. Branching Scene IDs almost always appear just before the list of available scenes that you can jump to.

**TODO:** Identify the Scene ID for the branch between Choice variants 24-2 (GJZ) and 24-3 (WJZ). (Jumped to from 24-8 (CJZ)). If one does not exist, determine why not.

### X Developer Cheat

Whenever you reach a Branching Scene, there are two ways to get the positive outcome. A) By having the necessary flags, or be, having the last letter in your password **F<sup>8</sup>** as **X**. If you have the last letter as **X**, then the positive outcome is guaranteed, no matter what the rest of your flags may be. The positive outcome for each branch has been labeled with an **X** in the **X** column.

**Example:** The password `XTAZZZZX` will give you the the outcome **31-53 (UOA)** in the branch **Ma/\ (XTA)**, even though the flag conditions are not met.

## Conditions

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**A/\ , ZZZ**|21-18 , AZZ|*always*|-
|**B/\ , AEZ**|21-18 , AZZ|*always*|-
|**C/\ , ZCZ**|21-67 , ACZ<br>21-68 , UCZ|Tomo Route<br>Not Tomo Route|**X**<br>-
|**D/\ , RCZ**|22-15 , TCZ<br>22-16 , OCZ|`& -C-- == -C--`<br>`& -C-- == -Z--`|**X**<br>-
|**E/\ , UGZ**|22-19 , EGZ<br>22-20 , CGZ<br>22-21 , GGZ|`& ---U == ---U`<br>`& ---W == ---C`<br>`& ---W == ---Z`|**X**<br>-<br>-
|**F/\ , JWZ**|23-14 , LWZ<br>23-15 , HQZ|`& --C- == --Z-`<br>`& --C- == --C-`|-<br>**X**
|**G/\ , OJZ**|24-15 , XJZ<br>24-16 , ZLZ|`& --C- == --Z-`<br>`& --C- == --C-`|-<br>**X**
|**H/\ , AHZ**|25-20 , UHZ<br>25-21 , EHZ|`& AU-- != AU--`<br>`& AU-- == AU--`|-<br>**X**
|**Ma/\ , XTA**|31-51 , ZOA<br>31-53 , UOA|`& -W-- != -W--`<br>`& -W-- == -W--`|-<br>**X**
|**To/\ , TZU**|32-41 , OZU<br>32-42 , XZU|`& ---X == ---X`<br>`& ---X != ---X`|**X**<br>-