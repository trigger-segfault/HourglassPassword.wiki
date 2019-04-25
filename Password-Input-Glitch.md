## TODO: Re-document this based on the discovery of the [[Garbage Checksum|password-structure#garbage-checksum]]

At least when testing via PowerDVD, the passwords supplied before Scene IDs **ZAZ** (21-6) / **AAZ** (21-29) and later are not accepted as valid input. They are formatted as `@--XZ---`, where `@` is a for the Scene's 1st ID letter, '-' is used to denote randomly generated letters, and `XZ` are constant.

It's possible to "correct" these passwords so that they are accepting by making the following changes:

`@--XZ---` **->** `@Z-OZ---`

Not only will this send you to the desired location, the placed `Z` and `O` will go back to being a garbage letter, and `X` respectively when inspecting the passwords.

A recommended fast password to type is `@ZZOZYYY` where `--Z--YYY` are 3rd Scene ID letter and Garbage letters respectively.

### Why this Works

The `@Z` is relatively straight forwards: The game is passing Garbage Letters because the value is zero, but the password input screen fails to acknowledge these garbage letters and expects an valid letter here, so we directly pass zero (`Z`) and it accepts it.

The `OZ` part is only a wild guess. But it's likely that when the game initializes, all 4 bits are set for the first letter leaving `1111` (`X`). The game's valid input tester does not seem to accept this, possibly because it only looks for valid flag data by comparing the result of flag operations. Whatever the reason, the first bit is always unset at the start of scene 21-6 or 21-29, which must be encountered during normal gameplay, leaving us with `1110` (`O`). This theory does not explain why `O` is changed back to `X` when loading the game.

### Later Scene IDs with 2nd Letter of Zero

All Scene IDs after **ZAZ** (21-6) / **AAZ** (21-29) that have a value of zero in the second letter will also give you Garbage Letters when looking at the password, however these **are** required to be passed as Garbage Letters to the password input to work. `Z` is not valid in this case.