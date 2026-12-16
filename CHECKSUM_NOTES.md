# Checksum notes

Checked 16 December 2026 at commit `fec3120`, as part of an internal check of every checksum list in the public CAIN-42 repositories.

Some checksum lists here name files that are not in this repository, or whose contents differ from the listed checksum. The lists and the files have been left exactly as they were. This note only records the differences.

| | Entries |
|---|---:|
| Entries in all checksum lists | 532 |
| Present here, but different from the listed checksum | 0 |
| Not in this repository; identical copy in another public CAIN-42 repository | 14 |
| Not in any public CAIN-42 repository | 0 |

## Listed files that are not here

| List | Copy in another public repository | No public copy |
|---|---:|---:|
| `artifacts/e420x/bundle/E420X_MANIFEST.json` | 1 | 0 |
| `artifacts/e420x/bundle/MANIFEST.json` | 1 | 0 |
| `artifacts/e421d/bundle/E421D_MANIFEST.json` | 1 | 0 |
| `artifacts/e421d/bundle/MANIFEST.json` | 1 | 0 |
| `artifacts/e422m/bundle/E422M_MANIFEST.json` | 2 | 0 |
| `artifacts/e422m/bundle/MANIFEST.json` | 2 | 0 |
| `artifacts/e422n/bundle/E422N_MANIFEST.json` | 1 | 0 |
| `artifacts/e422n/bundle/MANIFEST.json` | 1 | 0 |
| `artifacts/e423n/bundle/E423N_MANIFEST.json` | 1 | 0 |
| `artifacts/e423n/bundle/MANIFEST.json` | 1 | 0 |
| `artifacts/e427n/bundle/E427N_MANIFEST.json` | 1 | 0 |
| `artifacts/e427n/bundle/MANIFEST.json` | 1 | 0 |

Every entry, with its full checksum and the location of any public copy, is in [`CHECKSUM_GAPS.csv`](CHECKSUM_GAPS.csv).

## Limits of this check

It compares checksums only. It does not test whether any result is correct, and archives such as `.zip` files were not opened. The private archive was searched by file name, so a renamed copy could have been missed. It was run by the project itself and is not an external review.
