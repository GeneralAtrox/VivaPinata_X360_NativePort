# Disc identification and first boot tests

The USA/Europe retail disc of *Viva Piñata* contains 1,009 files. Its executable identifies the game as Xbox 360 title `4D5307F2`, version `0.0.0.1`, built with SDK 3529.

## First native build

The first headless test reached 29 of the 19,264 linked functions before encountering an entry point missing from the catalogue. Adding that entry brought the linked count to 19,265.

The second test reached 319 functions. The main game thread requested information about the disc volume. The runtime handled information class 1 but stopped on class 5 in `NtQueryVolumeInformationFile`. The test ended before the first draw call or vertical blank, with no additional game threads started.

These results describe the first two tests. The [translation checks](GAPS.md) measured individual functions separately and used a different set of functions.
