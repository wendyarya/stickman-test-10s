# Stickman Test 10s (Three.js)

Dua file scene animasi 3D mandiri berbasis **Three.js r160** dalam format vertikal **1080×1920** (YouTube Shorts) untuk uji coba video explainer 10 detik (2 × 5 detik) dengan karakter stickman **Lumo**.

## Daftar Scene

| File | Durasi | Judul | Caption |
| --- | --- | --- | --- |
| `scene-01.html` | 0–5 detik | Cahaya untuk Kehidupan | *"Matahari memberi energi untuk semua kehidupan"* |
| `scene-02.html` | 5–10 detik | Dapur Kecil di Dalam Daun | *"Daun mengubah cahaya menjadi energi"* |

## Gaya Referensi

Terinspirasi dari gaya visual YouTube Shorts stickman-explainer (*"Levels of Pirate Cannonballs"*, *"The Pink Prison Cell Experiment"*, dan *"Why Perfect Railroads Don't Work"*):

- **Karakter Stickman Minimalis (`buildLumo()` identik di kedua scene):** kepala bulat putih dengan outline hitam tebal, wajah minimal (mata titik + mulut garis kecil), tubuh kapsul jaket biru gelap (`#1F3A5F`), tungkai stick hitam tebal, tangan lingkaran kecil, dan sepatu kotak putih.
- **Environment Kaya & Jenuh:** tekstur prosedural (rumput, batu, kayu, tanah, urat daun), props detail, warna jenuh (`#1F3A5F`, `#2E7D32`, `#FFC46B`), pencahayaan terukur (tidak over-lit), dan bayangan tegas.
- **Kamera & Animasi Deterministik:** animasi berbasis waktu (`elapsed time`, 0–5 detik) dengan pergerakan kamera dolly-in / push-in halus, serta caption putih tebal ber-outline hitam yang menempel di kamera bagian bawah tengah.

## Lisensi

Proyek ini menggunakan lisensi [MIT](LICENSE) © 2026 wendyarya.
