# Bahasa Indo GTA VI (IndoMod)

Terjemahan Bahasa Indonesia untuk teks GTA VI (`game_scarlett_master.exe`, build 1.0.2.1). Mod yang sama dapat dipakai lewat **PengVIn** di Linux dan **launcher Windows**.

## Fitur

- Kamus terjemahan `indonesia.tsv` (Format 1 hash + Format 2 teks Inggris).
- Hot reload kamus saat game berjalan.
- Bisa diaktifkan/nonaktifkan tanpa melepas hook.
- Mode dump teks Inggris yang belum ada di kamus.
- Hanya menambal memori game saat pre-boot; file game asli, save, dan arsip RPF tidak pernah diubah.

## Struktur repositori

- `indonesia.tsv` — kamus terjemahan utama.
- `indomod.ini` — konfigurasi untuk versi Windows.
- `native-mod/` — source Rust bersama:
  - `core/` — parser kamus, lookup, translate, hot reload, statistik.
  - `pengvin/` — mod PengVIn (`.so`) dan `mod.toml`.
  - `windows/` — DLL Windows untuk launcher.
  - `install-pengvin.sh` — build dan pasang ke folder mods PengVIn.
  - `build-windows.sh` — build dan paketkan versi Windows.
  - `dist/windows/` — hasil paket Windows (di-ignore, dibuat oleh build script).

## Pakai di PengVIn (Linux)

Prasyarat: Rust toolchain dan source PengVIn dengan crate `pengvin-mod` di `~/.local/share/PengVIn/build/crates/pengvin-mod`. Jika lokasinya berbeda, sesuaikan path `pengvin-mod` di `native-mod/pengvin/Cargo.toml`.

```bash
./native-mod/install-pengvin.sh
```

Script akan build `libindomod.so` lalu memasang:

- `~/.local/share/PengVIn/mods/indomod/mod.toml`
- `~/.local/share/PengVIn/mods/indomod/indomod.so`
- `~/.local/share/PengVIn/mods/.pengvin/data/indomod/indonesia.tsv`

Aktifkan lewat **PengVIn Launcher → Mods**, lalu atur di **Pause → Settings → PengVIn → Mods**.

## Pakai di Windows

Butuh target Rust `x86_64-pc-windows-gnu` dan `mingw-w64` (untuk cross-build dari Linux):

```bash
./native-mod/build-windows.sh
```

Hasil paket siap pakai ada di `native-mod/dist/windows/`:

- `IndoMod.dll`
- `indomod.ini`
- `indonesia.tsv`

Salin ketiga file tersebut ke folder yang sama dengan launcher/game sesuai cara pemakaian launcher Windows. DLL membaca `indomod.ini` dan `indonesia.tsv` dari folder yang sama dengan DLL.

Jika build langsung di Windows:

```bash
cd native-mod
cargo build --release -p indomod-windows
```

Lalu ganti nama `target/release/indomod_win.dll` menjadi `IndoMod.dll` dan letakkan bersama `indomod.ini` dan `indonesia.tsv`.

## Konfigurasi Windows (`indomod.ini`)

```ini
enabled=1
dump_mode=0
hot_reload=1
test_prefix=0
```

- `enabled` — `1` aktif, `0` passthrough tanpa menerjemahkan.
- `dump_mode` — `1` mencatat teks Inggris yang muncul ke `dump_en.tsv`.
- `hot_reload` — `1` memuat ulang `indonesia.tsv` otomatis saat file diubah.
- `test_prefix` — `1` memberi awalan `[ID]` untuk uji cepat hook.

## Build dan test

```bash
cd native-mod
cargo test -p indomod-core -p indomod-pengvin
cargo build --release -p indomod-pengvin
cargo build --release --target x86_64-pc-windows-gnu -p indomod-windows
```

## Catatan

- Folder `backup/`, `work/`, `.tools/`, `tools/`, `native-mod/target/`, dan `native-mod/dist/` tidak di-commit (lihat `.gitignore`).
- Jangan menaruh file mod hasil build atau data dump berisi teks game mentah ke repositori publik.
