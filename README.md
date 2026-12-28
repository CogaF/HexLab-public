# HexLab

A  hex editor for Windows, written in C++20 with wxWidgets 3.3.3.
It edits files of any size without loading them: changes are kept apart from the original until
you save, with unlimited undo and redo.

Copyright (C) 2026 Coga Fation. Proprietary software (Student free on verified institution
e-mail; Pro Individual and Pro Company paid; no trial) - see [LICENSE.md](LICENSE.md) and
[docs/PRICING.md](docs/PRICING.md).

## Status

| Phase | Content | State |
|---|---|---|
| 1 - core | editor, search/replace, inspector, checksums, import/export, compare, split/join, shredder | **done** |
| 2 - raw disks | physical drives and partitions (MBR/GPT), read-only by default, unlock to write | **done** |
| 3 - process memory | view/edit process memory, search all processes, physical RAM (Linux) | **done** (physical RAM written, not tested) |
| 3 - analyser | static "suspicious code" scan (PE / ELF / scripts / Office / PDF, entropy, W+X, packing, IOC strings, embedded executables) - not a signature scanner | **done** |
| 3 - walkthrough | interactive, threaded teaching tour of a file: step-by-step story with an x86 / x86-64 disassembly (Zydis) of the entry point; lists the imported library functions (names + one-line descriptions) and follows the code into main and the functions it calls (names from symbols and imports); debugger-style instruction list with Step Into/Back, a pseudo-C meaning per instruction and a byte-by-byte decoding (prefix, REX, opcode, ModRM, SIB, displacement, immediate, branch offset) | **done** |


## Features (phase 1)

- **Files of any size**: a piece table over the original file; only the visible rows are read.
  Insert, overwrite and delete; unlimited undo/redo (Replace All is one step); in-place saving
  when only bytes were overwritten, otherwise a safe rewrite through a temporary file.
- **Views**: hex + text, hex only, text only; 8-64 bytes per row, grouping, hex or decimal
  offsets, zoom (Ctrl+wheel); changed bytes in red; tabs for several documents; drag and drop.
- **Character sets**: ASCII, ISO-8859-1, Windows-1250/1251/1252, DOS 437/850, KOI8-R, EBCDIC 037.
- **Find and replace**: hex bytes with `??` wildcards, text in the current charset, UTF-8,
  UTF-16 LE ("Unicode") and BE, case sensitive or not, forward/backward, count, replace all
  (whole document or selection); constant memory on any file size.
- **Go to** offset (hex or decimal, absolute, relative, from the end); **bookmarks**.
- **Data inspector**: Int8-64 signed/unsigned (also 24 bit), half/float/double, binary, UTF-8 and
  UTF-16 characters, DOS date/time, time_t 32/64, FILETIME, OLE date, GUID; little or big
  endian; double-click to type a new value.
- **Checksums**: sums, XOR-8, CRC-8, CRC-16 (ARC, Modbus, CCITT-FALSE, XMODEM), CRC-32, CRC-32C,
  CRC-64 (ECMA-182, XZ), Adler-32, MD5, SHA-1, SHA-256, SHA-384, SHA-512 - in one pass.
- **Import/export**: Intel HEX and Motorola S-record (S19/S28/S37) both ways; export to a C or
  C++ array and to HTML; save the selection as a file.
- **Compare** the document with a file (list of differing blocks, double-click to select).
- **Split** a file into parts (`.001`, `.002`...) and **join** them again.
- **Shredder** for files and whole folders: overwrite patterns of NIST SP 800-88 Clear,
  US DoD 5220.22-M (3 and 7 passes), German BSI VSITR, Gutmann (35 passes); bold red warnings,
  two confirmations (the second lists every file, program/system files in red), and a result
  with the failures and their reasons. Drive roots, system folders and the home folder itself are
  refused. These are published overwrite patterns, not a certification; on SSDs and copy-on-write
  file systems old copies can survive any overwrite.
- Light/dark theme, translations (`src/languages`), log file, settings in `HexLab data/` next
  to the program.

## Third-party components

| Component | Version | Licence | Where | Copyright |
|---|---|---|---|---|
| wxWidgets | 3.3.3 | wxWindows Library Licence 3.1 | linked (built separately, `WXWIN`) | Julian Smart, Robert Roebling et al. |
| Zydis (x86/x86-64 disassembler) | 4.1.1 | MIT | bundled, unmodified: `src/third_party/zydis/` | (c) 2014-2024 Florian Bernd, Joel Höner |
| Zycore (inside the Zydis single file) | 1.5.2 | MIT | bundled, unmodified: `src/third_party/zydis/` | (c) 2018-2024 Florian Bernd, Joel Höner |
| Capstone (multi-arch disassembler) | 5.0.3 | BSD-3 + LLVM + Musashi MIT | bundled, unmodified: `src/third_party/capstone/` | (c) Nguyen Anh Quynh et al.; Karl Stenerud |
| YARA (`libyara`, `tlshc`, `authenticode-parser`) | 4.5+ | BSD-3-Clause / Apache-2.0 / MIT | linked (`VC_YARA`) | YARA Authors; Trend Micro; Avast |
| OpenSSL (`libcrypto`) | 3.x | Apache-2.0 | linked (`VC_OPENSSL`, ships `libcrypto-3-x64.dll`) | The OpenSSL Project |
| TweetNaCl | reference | Public Domain | `src/core/license/Ed25519.cpp` | Bernstein et al. |

The licence texts are in `src/third_party/zydis/`, `src/third_party/capstone/`, and `licenses/`; they
ship with the binaries, and the About box (Dependencies & License tabs) shows them. Everything else -
checksums, hashes, file formats, metadata inspection/stripping, deep carving, encrypted vault, and
the editor core - is part of HexLab.

### Naming note (`HexLab` app vs `wxHexLab` repository)

Huge thanks are owed to Julian Smart, Robert Roebling, Vadim Zeitlin, Stefan Csomor, Vaclav Slavik,
and the whole wxWidgets community past and present. Their decades of work on a well-documented,
genuinely cross-platform GUI toolkit are what make a project like HexLab possible for a one-person
developer. If you find HexLab useful, please also consider supporting the wxWidgets project at
<https://www.wxwidgets.org/>.
