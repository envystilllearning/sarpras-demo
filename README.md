# Sarpras — Versi Dummy Interaktif (Demo Publik)

`index.html` adalah **versi dummy interaktif** Sarpras yang berjalan penuh di browser, **tanpa login**: dashboard dengan Skor Kesiapan yang dihitung live, daftar aset, Cek 3 Menit, peminjaman 5 status, perawatan, cetak dokumen (Berita Acara + KIR + Rekap), Tanya Cepat, dan impor CSV dengan rollback. Semua perubahan tersimpan di localStorage browser pengunjung; tombol "Atur Ulang Data Demo" mengembalikan data awal.

File di repo ini:
- `index.html` — aplikasi dummy mandiri (HTML+CSS+JS, tanpa dependensi luar)
- `contoh-dokumen-pemeriksaan.pdf` — contoh dokumen asli yang dihasilkan aplikasi sungguhan

File lokal yang TIDAK diunggah ke GitHub Pages:
- `barang40.json` dan `pinjam.json` — hanya sumber seed lokal; isinya sudah disematkan (inline) di dalam `index.html` sebagai data awal demo.

Aplikasi aslinya (Laravel, Fase 1) berjalan terpisah dengan akun per peran. Status: tahap pilot.
