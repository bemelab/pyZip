# pyZip — LZZ archiver (Python / Windows) and ESP32 extractor

A Tkinter archive manager for `.lzz` archives with folder support. Each version can open the archives of the versions before it; the latest is **LZZ8**.
`esp32/` holds an ESP-IDF project that extracts LZZ8 archives from an SD card.

![LZZ8 main window after creating an archive with Auto Best](docs/images/main-window.png)

*LZZ8 after packing sample folders with Auto Best: the result box shows which codec won for how many files.*

## Quick try (Windows)

Download [`bin/pyZip.exe`](bin/pyZip.exe) and run it. No Python needed.
It is a single-file PyInstaller build of LZZ8 with all codecs (STORE, DEFLATE, LZMA2, PPMd, Brotli, ZPAQ).
The exe is not code-signed, so Windows SmartScreen may warn: *More info → Run anyway*.

SHA-256 of `bin/pyZip.exe`: `a949e1d577440cbcc6a99cb049250dd2880e2e099dc90d3e73421e232b95c2d4`

## Versions

| Version | File | What it added |
|---|---|---|
| LZSS (`LZS2`) | `old/lzz_windows_single.py` | Single file, LZSS (4095-byte window) |
| LZZ1 | `old/lzz_multi_windows.py` | Multi-file archive |
| LZZ1 | `old/lzz_iterative_windows.py` | Iterative compression experiment |
| LZZ1 | `old/lzz_folders_windows.py` | Folders / subfolders, archive manager |
| LZZ3 | `Test/lzz_deflate_windows.py`, `Test/deflate.py` | DEFLATE |
| LZZ4 | `Test/ProjeTest1_sifrelenmemis/LZZ4_Windows.py` | LZMA2 |
| LZZ5 | `Test/test3/LZZ5_TextOptimize_LZMA2_Windows.py` | Text token table + LZMA2 |
| LZZ6 | `lzz6/LZZ6_AutoBest_PPMd_LZMA2_Windows.py` | STORE, PPMd7; "Auto Best" (best codec per file) |
| LZZ7 | `brotli/LZZ7_AutoBest_Brotli_PPMd_LZMA2_Windows.py` | Brotli |
| LZZ8 | `lzz8/LZZ8_AutoBest_ZPAQ_Brotli_PPMd_LZMA2_Windows.py` | ZPAQ |
| LZZ8 extractor | `esp32/LZZ8_ESP_IDF_DEFLATE_SD/` | ESP-IDF, SD card (SDSPI), STORE + DEFLATE, CRC32 |

## Run from source

```
pip install pyppmd brotli zpaq
python lzz8\LZZ8_AutoBest_ZPAQ_Brotli_PPMd_LZMA2_Windows.py
```

The extra packages are optional; a codec whose package is missing is disabled.

Build the exe yourself: `pip install pyinstaller`, then `cd lzz8` → `pyinstaller pyZip.spec` → `dist\pyZip.exe`.

ESP32 project: see `esp32/LZZ8_ESP_IDF_DEFLATE_SD/README.txt`.

## Not in the repository

Test archives (`.lzz`, `.7z`, `.zip`), sample data files and `build/` / `dist/` output are kept locally only (`.gitignore`).
