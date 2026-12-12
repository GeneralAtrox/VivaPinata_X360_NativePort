# Viva Piñata on Xbox 360 — USA/Europe vs Japan/Korea

[Evidence and dataset guide](EVIDENCE.md) · [Audio and localisation](LOCALISATION.md)

**Only the header of `default.xex` differs among the 1,009 files on each retail disc.** All 1,008 other files match by exact path, size and SHA-256. The two executables have different media IDs, versions and region masks, but their stored bodies are byte-for-byte identical.

## Which releases were compared?

| Retail disc | Media ID | Version | Base version | Region mask |
| --- | --- | --- | --- | --- |
| USA/Europe | `690B3287` | `0.0.0.1` | `0.0.0.1` | `00FF00FF` |
| Japan/Korea | `39A3EE9F` | `0.0.0.3` | `0.0.0.3` | `0000FD00` |

Both identify the original game as title `4D5307F2`, disc 1 of 1, with savegame ID `00000000`. Each paired territory label identifies one disc image. These two images yield one comparison. The XEX version numbers alone do not establish a retail revision sequence.

The available material contained no separate World image or additional main-game revision. The European and US bonus discs and US tutorial are companion releases. They were identified by their archive listings and excluded. Sequels, DLC and title updates fall outside this comparison.

## Files and languages

Each XDVDFS filesystem contains 5,223,709,743 readable file bytes. No files were added, removed, renamed, resized or moved to a different offset. The only modified path, `default.xex`, is 3,244,032 bytes on each disc.

| Matching paths | Files | Bytes per disc |
| --- | ---: | ---: |
| `Beta/bundles_packages/*` | 617 | 1,355,755,089 |
| `Beta/bundles/*` | 18 | 6,872,709 |
| `Beta/movie/*` | 48 | 1,641,264,375 |
| `Beta/xwavebank/*` | 251 | 343,834,624 |
| `Beta/xwavebankloc/*` | 17 | 1,038,034,944 |
| `Beta/font*` | 24 | 53,444,436 |
| `Beta/vincedata/*` | 27 | 24,209 |
| `Beta/debug/*` | 3 | 778,116,905 |
| `$SystemUpdate/*` | 1 | 3,100,672 |
| `gardensave.png` and `settingssave.png` | 2 | 17,748 |

Both discs share 18 named bundles and 17 localized speech banks. The [locale inventory](LOCALISATION.md) accounts for 61 labelled files and 1,044,931,643 bytes per disc. All 17 banks declare 1,058 entries each. The archive names list 16 language codes. Neither the labels nor the entry counts establish which options appear on a console.

## Executable and code

All 326 changed bytes precede the payload boundary at `0x3000`. The following offsets are relative to the start of the XEX and include both endpoints.

| XEX offset or field range | Area | Changed bytes |
| --- | --- | ---: |
| `0x006E` | Optional header value for `0x30000` | 1 |
| `0x0098–0x0197` | Signature | 254 |
| `0x01D0–0x020B` | Security metadata including region mask | 39 |
| `0x14D8–0x14EF` | Execution ID | 6 |
| `0x14F0–0x152F` | Optional field `0x40310` | 10 |
| `0x1530–0x153F` | Optional field `0x40404` | 16 |

The 3,231,744-byte stored body has SHA-256 `6c4b9ad177ad87704cc2f15e1f69ff086044e22f62cdf381f703af9e1f977d24` on both discs. Image base `0x82000000`, entry point `0x826B8B48` and all 16 library records (build 2.0.3529) agree.

All 185 page descriptors match by kind, address, size and declared SHA-1. The 96 code pages cover 6,291,456 bytes from `0x820E0000` through `0x826DFFFF`. The remaining descriptors cover 67 data pages and 22 read-only pages. There is no evidence of a code change in these measurements. Loaded page hashes were not independently recomputed, and no function-level or runtime comparison was performed.

## Disc layout

Each ISO contains 7,834,892,288 bytes in 3,825,631 sectors of 2,048 bytes. Across the full images, 2,066,766,336 bytes differ in 1,014,373 sectors. Only sectors 1,912,166 and 1,912,168 overlap listed files, both in the XEX header.

The other changed sectors are 129,824–129,855, 129,858–129,872, 129,888–131,630, 131,648–161,714, 1,912,165 and 2,715,183–3,697,695. These ranges are zero-based and inclusive. Their contents outside listed files were not classified.

## Verification and fingerprints

Each main-game archive contained one ISO and a text sidecar. Only the ISOs entered DecompPipeline’s `tools/region_diff.py` comparison. A second pass checked exact path spelling, file offsets and sizes, compared sectors and split the executable at its declared header boundary. A separate SHA-256 check matched the existing 1,009-file extraction to USA/Europe, as did a staged copy of the executable. Those copies contribute no further release.

| Input | USA/Europe SHA-256 | Japan/Korea SHA-256 |
| --- | --- | --- |
| 7z archive | `112b8f54ba1c3e8e755bfaba5e5ed2b9e9ef719904093a6207236138faea2255` | `a0dd79d68ed69b84e039ef7f1e12dd107160bc5ea57d3c1f06b447fdafae99db` |
| ISO | `ed732daec607cb4e2b5be4d58f89b51f3e9408cf258ebdb94d8554568eef752b` | `38ccf1fd0dbd63004c43fb688de0d7931664eae8223be013450a5285b837d61a` |
| `default.xex` | `e9c50a67db15aa59d4887f819e103db0718f1392f5577e01547c5711d92f18d5` | `d09e7920c2a47a0ae24c7b98faf0e2970525fe165986117e3c9cf6c97d15914a` |

Matching assets and stored executable bodies do not establish region-free operation, identical gameplay or cross-region save compatibility. None of those behaviors was tested.
