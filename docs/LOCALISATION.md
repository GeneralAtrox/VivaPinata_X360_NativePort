# Viva Piñata audio and localisation

[Regional report](USA_EUROPE_VS_JAPAN_KOREA_DIFFERENCES.md) · [Evidence guide](EVIDENCE.md) · [Locale totals](data/locales.csv) · [File hashes](data/files.csv)

Both discs carry the same **17 speech banks and 18 named bundles**. The filenames on the two archives list 16 language codes. English has two bundles and one speech bank. Spanish has two of each.

## Inventory per disc

Each row joins exact labels from `Beta/bundles/<label>.bnl`, `Beta/xwavebankloc/<label>/065e1758` and the `metafont_<label>.ini` and `precache_<label>.ini` files under `Beta/vincedata`. Each nonzero resource column represents one file. A dash means no matching path.

| Label | Files | Bundle bytes | Speech bytes | Metafont bytes | Precache bytes | Total bytes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `chech` | 1 | — | — | 227 | — | 227 |
| `chinese` | 1 | — | — | 219 | — | 219 |
| `czech` | 3 | 409,446 | 71,950,336 | 235 | — | 72,360,017 |
| `dutch` | 3 | 389,343 | 57,706,496 | 235 | — | 58,096,074 |
| `english` | 2 | 374,570 | — | 227 | — | 374,797 |
| `englishus` | 3 | 379,084 | 60,694,528 | 229 | — | 61,073,841 |
| `euro` | 1 | — | — | — | 1,096 | 1,096 |
| `french` | 3 | 393,665 | 55,201,792 | 226 | — | 55,595,683 |
| `german` | 3 | 403,070 | 57,894,912 | 226 | — | 58,298,208 |
| `hungarian` | 3 | 396,761 | 64,172,032 | 239 | — | 64,569,032 |
| `italian` | 3 | 391,222 | 63,035,392 | 227 | — | 63,426,841 |
| `japanese` | 4 | 327,950 | 54,837,248 | 228 | 2,912 | 55,168,338 |
| `korean` | 4 | 337,773 | 57,112,576 | 226 | 3,368 | 57,453,943 |
| `latamspanish` | 3 | 389,329 | 62,431,232 | 242 | — | 62,820,803 |
| `norwegian` | 3 | 380,674 | 52,809,728 | 239 | — | 53,190,641 |
| `polish` | 3 | 393,657 | 58,134,528 | 236 | — | 58,528,421 |
| `portuguese` | 3 | 385,778 | 67,135,488 | 230 | — | 67,521,496 |
| `simpchinese` | 2 | — | — | 242 | 5,882 | 6,124 |
| `slovak` | 3 | 408,933 | 71,950,336 | 236 | — | 72,359,505 |
| `spanish` | 3 | 389,894 | 57,782,272 | 227 | — | 58,172,393 |
| `swedish` | 3 | 389,002 | 61,112,320 | 237 | — | 61,501,559 |
| `tradchinese` | 4 | 332,558 | 64,073,728 | 241 | 5,858 | 64,412,385 |
| **Total** | **61** | **6,872,709** | **1,038,034,944** | **4,874** | **19,116** | **1,044,931,643** |

The 21 metafont and five precache files account for 23,990 bytes. The unsuffixed `metafont.ini` adds 219 bytes, reconciling all 27 files in `vincedata`. The labels `chech`, `chinese`, `euro` and `simpchinese` appear only in configuration filenames in this inventory. We preserve the spelling `chech` separately from `czech`. The table assigns no language to numbered packages, movies or font caches.

## Speech bank evidence

| Directory under `Beta` | Banks | Bytes | Declared entries |
| --- | ---: | ---: | ---: |
| `xwavebank` | 251 | 343,834,624 | 6,417 |
| `xwavebankloc` | 17 | 1,038,034,944 | 17,986 |
| **Combined** | **268** | **1,381,869,568** | **24,403** |

All 17 localized banks use the internal name `streamingspeech` and declare 1,058 entries apiece. Their SHA-256 values are all distinct. Even Czech and Slovak, both 71,950,336 bytes, differ by hash. The smallest bank is Norwegian at 52,809,728 bytes. Latin American Spanish uses 4,648,960 more bytes than Spanish. Their bundles also differ, as do `english.bnl` and `englishus.bnl`. Only `englishus` has a bank under that exact label.

The [bank inventory](data/banks.csv) joins to the file matrix by `path`. For each `DNBW` file, read big-endian 32-bit words at `0x04` (version), `0x08` (bank data offset, always 48), `0x10` (entry metadata offset) and `0x14` (metadata bytes). Read the entry count at bank data +4, the name at +8 and the record width at +72. Every metadata span lies inside its file and equals `entries × record_bytes`. All localized banks use version 40 and 24-byte records.

These counts describe records, which may repeat across languages. They cannot establish distinct spoken lines, translation completeness, dubbing, menu availability or which audio plays when a matching label is absent. No audio was decoded or played for this comparison.
