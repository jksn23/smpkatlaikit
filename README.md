# smpkatlaikit

Situs profil SMP Katolik St. Johanis Laikit — domain utama `smpkatlaikit.my.id`.
Deploy ke **Cloudflare Pages** (proyek terhubung ke repo ini, branch `main`).

## Isi

- `index.html` — halaman profil: tentang sekolah, sambutan Kepala Sekolah
  Annastas Wantania, S.Pd, data pokok, prestasi, ekstrakurikuler, PPDB,
  layanan digital, kontak.
- `404.html` — halaman tidak ditemukan.

## Sumber data

- Pusdatin Kemendikdasmen (semester 2026/2027 Gasal): NPSN 40102434,
  akreditasi B (nilai 86, 2023), 7 guru, 110 siswa, 3 rombel, fasilitas.
- Pemberitaan dan kanal resmi sekolah: Piagam Penghargaan Bupati Minahasa
  Utara 4 Mei 2025, kolintang di hadapan Presiden RI 19 Jan 2023, peresmian
  gedung baru dan lapangan basket 25 Nov 2024, MIYF 2026, SPMB 2026/2027.

Catatan: teks visi dan misi resmi sekolah belum tercantum — tambahkan setelah
dokumen resmi diterima. Motto sekolah yang ditampilkan sudah terverifikasi
dari kanal resmi sekolah.

## Deploy

Cloudflare Pages → proyek terhubung ke repo ini → custom domain
`smpkatlaikit.my.id` (domain apex — DNS domain harus memakai nameserver
Cloudflare, atau ikuti petunjuk Cloudflare Pages untuk domain apex).
Setiap push ke `main` otomatis deploy ulang.
