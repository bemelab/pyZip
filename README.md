# pyZip — LZZ arşivleyici (Python / Windows) ve ESP32 açıcı

Tkinter arayüzlü, klasör destekli `.lzz` arşiv yöneticisi. Her sürüm bir öncekinin arşivlerini açabilir; en yenisi **LZZ8** (`elfazip`).
`esp32\` altında LZZ8 arşivini SD karttan açan ESP-IDF projesi var.

![LZZ8 main window after creating an archive with Auto Best](docs/images/main-window.png)

## Sürümler

| Sürüm | Dosya | Ne eklendi |
|---|---|---|
| LZSS (`LZS2`) | `old/lzz_windows_single.py` | Tek dosya, LZSS (4095 bayt pencere) |
| LZZ1 | `old/lzz_multi_windows.py` | Çok dosyalı arşiv |
| LZZ1 | `old/lzz_iterative_windows.py` | Yinelemeli sıkıştırma denemesi |
| LZZ1 | `old/lzz_folders_windows.py` | Klasör / alt klasör desteği, arşiv yöneticisi |
| LZZ3 | `Test/lzz_deflate_windows.py`, `Test/deflate.py` | DEFLATE |
| LZZ4 | `Test/ProjeTest1_sifrelenmemis/LZZ4_Windows.py` | LZMA2 |
| LZZ5 | `Test/test3/LZZ5_TextOptimize_LZMA2_Windows.py` | Metin için sözcük tablosu + LZMA2 |
| LZZ6 | `lzz6/LZZ6_AutoBest_PPMd_LZMA2_Windows.py` | STORE, PPMd7; "Auto Best" (dosya başına en iyi yöntem) |
| LZZ7 | `brotli/LZZ7_AutoBest_Brotli_PPMd_LZMA2_Windows.py` | Brotli |
| LZZ8 | `lzz8/LZZ8_AutoBest_ZPAQ_Brotli_PPMd_LZMA2_Windows.py` | ZPAQ |
| LZZ8 açıcı | `esp32/LZZ8_ESP_IDF_DEFLATE_SD/` | ESP-IDF, SD kart (SDSPI), STORE + DEFLATE, CRC32 |

## Çalıştırma

```
python lzz8\LZZ8_AutoBest_ZPAQ_Brotli_PPMd_LZMA2_Windows.py
```

İsteğe bağlı paketler (yoksa ilgili yöntem kapalı kalır): `pip install pyppmd brotli`.

Tek exe (PyInstaller): `cd lzz8` → `pyinstaller elfazip.spec` → `dist\elfazip.exe`.

ESP32 projesi: `esp32/LZZ8_ESP_IDF_DEFLATE_SD/README.txt`.

## Depoda olmayanlar

Test arşivleri (`.lzz`, `.7z`, `.zip`), örnek veri dosyaları ve `build/` / `dist/` çıktıları yalnız yerelde tutulur (`.gitignore`).
