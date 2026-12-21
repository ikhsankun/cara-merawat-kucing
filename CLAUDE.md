# cara-merawat-kucing · CLAUDE

## Kolaborasi Codex dan Claude Code

Baca panduan proyek yang sudah ada, termasuk AGENTS.md dan CLAUDE.md. Gunakan PETA-KODE.md sebagai titik awal. Pertahankan aturan khusus proyek. Jika ada konflik, jelaskan sebelum mengedit.

- GitHub menjadi acuan. Periksa git status -sb, pastikan origin benar, lalu git fetch origin --prune. Periksa branch tugas, upstream, commit terbaru dan PR terkait. Jika tertinggal, sarankan git pull --ff-only pada branch bersih. Jangan menimpa edit lokal atau memaksa push.
- Sepakati pembagian berkas dan gunakan branch kerja berbeda bila dua agen aktif. Telusuri pemanggil dan dampak perubahan sebelum mengedit.
- Jalankan pemeriksaan lokal yang relevan setelah meninjau skrip. Hindari data produksi. Jangan masukkan rahasia ke Git. Jangan menghubungi remote VPS, menjalankan skrip deploy atau melakukan deploy kecuali diminta eksplisit dalam pesan terkait.
- Saat menyerahkan tugas, tulis branch, SHA, perubahan lokal, hasil tes, keterbatasan dan langkah berikutnya. Ingatkan tentang commit serta push bila masih tertunda.

Mulai di repo cara-merawat-kucing dengan memeriksa `index.html`, `stylesheet.css`.
