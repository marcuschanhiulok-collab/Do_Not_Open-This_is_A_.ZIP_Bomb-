# Recursive Zip Bomb Archive (`New_Folder_With_Items.zip`)

> [!CAUTION]
> **DO NOT RECURSIVELY EXTRACT THIS ARCHIVE.**
> `New_Folder_With_Items.zip` is an **18-level nested recursive zip bomb** (~84 KB compressed) designed to exhaust disk space, inodes, memory, and CPU if unpacked recursively. Only inspect or handle it inside isolated, resource-limited environments.

## Overview

This repository hosts `New_Folder_With_Items.zip`, a nested macOS zip archive built by duplicating identical compressed folders across 18 layers (`Depth 0` through `Depth 17`).

Extracting the top-level archive once is harmless, but **recursively extracting** all nested `.zip` layers will rapidly fill storage and crash extraction tools or systems.

## Archive Specifications

| Metric | Value |
| --- | --- |
| **Compressed file size** | `84,024 bytes` (~84.0 KB) |
| **Nesting depth** | 18 levels (`Depth 0`–`Depth 17`) |
| **Total leaf `.txt` files** | `19,619,905,536,000` (~19.62 trillion) |
| **Expanded size (leaf `.txt` files only)** | **3,413,863.56 GB** (~3.41 PB / 3,179,408.20 GiB) |
| **Expanded size (all intermediate zips + `__MACOSX/` + leaf `.txt`)** | **45,925,194.85 GB** (~45.93 PB / 42,771,170.71 GiB) |

### Layer Structure

- **Depths 0–3:** `9 × 4 × 4 × 5` nested `.zip` files
- **Depths 4–16:** `24 × 5 × 7 × 8 × 4 × 4 × 4 × 4 × 6 × 4 × 5 × 6 × 11` nested `.zip` files
- **Depth 17 (Leaf):** `2` text files per archive (`Untitled.txt` and `Untitled copy.txt`, 174 bytes each)

## Safe Inspection

To inspect the top-level contents without extracting:

```bash
unzip -l New_Folder_With_Items.zip
```

## Disclaimer

This archive is provided strictly for **educational, archival, and defensive security testing** (e.g., testing archive scanners, upload limits, and recursive-extraction safeguards). Do not deploy or distribute it to disrupt systems you do not own or have explicit permission to test.
