# Viva Piñata regional evidence

[Regional report](USA_EUROPE_VS_JAPAN_KOREA_DIFFERENCES.md) · [Audio and localisation](LOCALISATION.md) · [Project home](../README.md)

The two retail discs share **1,008 files (5,220,465,711 bytes per disc)**. The only file with a different hash is `default.xex`. Its first 12,288 bytes account for every difference inside listed files.

| Dataset | Coverage | Use it to check |
| --- | --- | --- |
| [releases.json](data/releases.json) | 2 discs | Archive, ISO, executable, header and body SHA-256 values, sizes and release identifiers. |
| [pairs.json](data/pairs.json) | 1 pair | Changed sectors, file counts and every differing XEX byte offset. |
| [files.csv](data/files.csv) | 1,009 paths | ISO placement, file size and full SHA-256 per release. |
| [categories.csv](data/categories.csv) | 13 groups | File and byte totals, including the subset identical across all releases. |
| [locales.csv](data/locales.csv) | 22 labels | File counts and bytes by resource type. See [grouping rules](LOCALISATION.md). |
| [banks.csv](data/banks.csv) | 268 wave bank headers | Entry counts, metadata lengths and bank sizes. |
| [executable.json](data/executable.json) | 185 page descriptors | Common entry point, image base, library versions and declared page hashes. |

## How to read the evidence

Release keys are `US_EU` (USA/Europe), `JP_KR` (Japan/Korea). They join the JSON records to the `<key>_sha256` columns in the file matrix. All CSV files use UTF-8 with a header row and comma separators. Sizes and counts are decimal. Offsets start at zero.

1. **Identify the disc.** Hash the complete 7z archive and its uncompressed ISO separately. The archive sidecar contributes no disc files. In `releases.json`, `file_bytes` sums logical file lengths. The ISO also contains filesystem structures, gaps and areas outside those files.
2. **Check a file.** DecompPipeline’s `region_diff.py` supplied the release manifests. A fresh XDVDFS walk with its Xbox reader checked each exact path, absolute `iso_offset`, byte length and SHA-256 against the images. Size and placement are shared columns because they agree in every pair. A row is `identical` when all file hashes agree. Blank `locale` means no label assigned by the inventory.
3. **Reconcile the totals.** Group the matrix by the first two path components under `Beta`, with separate groups for the system update, save icons and executable. Summing `files` and `bytes` in the category table gives 1,009 files and 5,223,709,743 bytes per disc. The `identical_*` columns count whole matching files only. Locale totals are a subset of that same inventory.
4. **Compare images.** For each `left` and `right` pair, count unequal bytes at corresponding ISO positions. Each `sector_ranges` entry gives the first and last changed 2,048-byte sectors, inclusive. Intersect those sectors with the file extents to obtain `sectors_intersecting_files`. This leaves the other sectors unclassified.
5. **Compare executables.** Read the big-endian word at XEX offset `0x08`. Each body starts at `0x3000`. Hash both slices separately and compare them directly. `header_changed_offsets` lists decimal positions from the start of the XEX. Its length equals `header_changed_bytes`. Convert positions to hex to check the field ranges in the regional report.

The executable table records the common declarations once. Each page has a virtual `address`, byte `size`, `kind` and `declared_sha1`. These declarations agree across releases. The comparison did not recompute hashes from loaded memory, recover individual functions or test runtime behaviour.
