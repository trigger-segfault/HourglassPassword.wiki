Branching scenes are Scene IDs that do not send you to one specific Title-Chapter scene, but instead, choose which scene to send you to using flag conditional logic. These Scene IDs are marked as **A/\\** in the [[Scene Directory]]. Branching Scene IDs almost always appear just before the list of available scenes that you can jump to.

There is one scene that is an exception to these rules: The end of **24-8 (CJZ)** brings you to either **24-2 (GJZ)** or **24-3 (WJZ)**. If there is a Branching Scene ID associated with this, it is unknown, as it does not appear immediately after **24-8 (CJZ)**.

### X Flag Cheat

Whenever you reach a Branching Scene, there are two ways to get the positive outcome. A) By having the necessary flags, or B) Having the last letter in your password **F<sup>8</sup>** set to **X**. If you have the last letter as **X**, then the positive outcome is guaranteed, no matter what the rest of your flags may be. The positive outcome for each branch has been labeled with an **X** in the **X** column.

**Example:** The password `XTAZZZZX` will give you the the outcome **31-53 (UOA)** in the branch **Ma/\ (XTA)**, even though the flag conditions are not met.

## Common Route

### Title 21

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**A/\ , ZZZ**|21-18 , AZZ|*always*|-
|**B/\ , AEZ**|21-18 , AZZ|*always*|-
|**C/\ , ZCZ**|21-67 , ACZ<br>21-68 , UCZ|`& CLE- == CLE-`<br>`else`|**X**<br>-

### Title 22

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**D/\ , RCZ**|22-15 , TCZ<br>22-16 , OCZ|`& -C-- == -C--`<br>`else`|**X**<br>-
|**E/\ , UGZ**|22-19 , EGZ<br>22-20 , CGZ<br>22-21 , GGZ|`& ---U == ---U`<br>`& ---C == ---C`<br>`else`|**X**<br>-<br>-

### Title 23

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**F/\ , JWZ**|23-15 , HQZ<br>23-14 , LWZ|`& --C- == --C-`<br>`else`|**X**<br>-

### Title 24

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**24-8 , CJZ**|24-3 , WJZ<br>24-2 , GJZ|`& ---A == ---A`<br>`else`|**X**<br>-
|**G/\ , OJZ**|24-16 , ZLZ<br>24-15 , XJZ|`& --C- == --C-`<br>`else`|**X**<br>-

### Title 25

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**H/\ , AHZ**|25-21 , EHZ<br>25-20 , UHZ|`& AU-- == AU--`<br>`else`|**X**<br>-
|**I/\ , GNZ**|25-39 , JNZ<br>25-38 , WNZ<br>25-40 , LNZ|`& ---C == ---C`<br>`& ---U == ---U`<br>`else`|**X**<br>-<br>-
|**J/\ , TNZ**|25-44 , ONZ<br>25-45 , XNZ|`& C--- == C---`<br>`else`|**X**<br>-
|**K/\ , TPZ**|25-58 , OPZ<br>25-59 , XPZ|`& -OU- == -OU-`<br>`else`|**X**<br>-

### Title 26

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**L/\ , ETZ**|26-34 , CTZ<br>26-35 , GTZ|`& ---L == ---L`<br>`else`|**X**<br>-
|**M/\ , RTZ**|26-42 , TTZ<br>26-43 , OTZ<br>26-44 , XTZ|`& ---L == ---L`<br>`& ---C == ---C`<br>`else`|**X**<br>-<br>-
|**N/\ , AOZ**|26-46 , UOZ|*always*|-
|**O/\ , EOZ**|26-47 , COZ|*always*|-

### Title 27

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**P/\ , LAA**|27-29 , HAA<br>27-30 , NAA|`& U--- == U---`<br>`else`|**X**<br>-

### Title 28

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**Q/\ , ACA**|28-31 , ECA<br>28-30 , UCA|`& --L- == --L-`<br>`else`|**X**<br>-
|**R/\ , GGA**|28-45 , WGA<br>28-46 , JGA|`& ---U == ---U`<br>`else`|**X**<br>-
|**S/\ , NGA**|28-48 , PGA<br>28-49 , RGA|`& --A- == --A-`<br>`else`|**X**<br>-
|**T/\ , GWA**|28-16 , JWA<br>30-16 , AHA<br>33-15 , LUA|`& ---X == ---X`<br>`& J--- == J---`<br>`else`|**X**<br>-<br>-
|**U/\ , WWA**|28-16 , JWA|*always*|-

## Heroine Routes

|Branch       |Jumps      |Conditions|  X
|:-----------:|:----------|:---------|:---:
|**Ma/\ , XTA**|31-53 , UOA<br>31-51 , ZOA|`& -W-- == -W--`<br>`else`|**X**<br>-
|**To/\ , TZU**|32-41 , OZU<br>32-42 , XZU|`& ---X == ---X`<br>`else`|**X**<br>-