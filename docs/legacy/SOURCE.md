# SOURCE - Asal bahan legacy

- **Repo asal:** https://github.com/bahrimard/Company-Profile-Static-Website (branch `main`)
- **Commit:** `263b673d7de2c32fbbed8a8912f3ee94ea9f4c09`
- **Tanggal ekspor:** 2026-10-25
- **Jumlah file:** 128

## Aturan

- `docs/legacy/` dan `seed/legacy-static/` adalah **salinan read-only**. Jangan diedit; perubahan data masuk lewat seeder/admin.
- Tautan relatif di dokumen legacy menunjuk ke struktur repo statis dan bisa putus di sini; buka repo asal pada commit di atas bila perlu.
- Gambar `assets/img/` adalah hasil olah. Status hak pakai tiap gambar ada di `data/images.json` (`ok|review|no`). Foto sumber (`img-source/`) sengaja tidak ikut.
- Logika murni teruji ada di `reference/src/lib/`, tesnya di `reference/tests/`. Jalankan (Node 24, mis. di Docker) dari folder `reference/`: `node --test "tests/*.test.mjs"` (26 tes).
- `assets/fonts/` diambil dari build terakhir (`dist/assets/fonts`).
