# Panduan Wawancara QA / Tester Berpengalaman (≥3 tahun)
Tujuan: validasi profesional atas temuan testing yajaya.store + praktik QA di industri.
Format: online (Google Meet/Zoom/WA call) atau offline. Durasi target 30-45 menit.
Minta izin sebelum merekam, menyalin, atau mengutip jawaban narasumber.

## Kriteria narasumber (cek sebelum wawancara)
- [ ] Pengalaman QA / Software Tester minimal 3 tahun (minta bukti: LinkedIn / CV / portofolio — jangan catat data sensitif di repo publik)
- [ ] Pernah menguji website / e-commerce (lebih baik) atau aplikasi web
- [ ] Pernah memakai black-box + white-box/grey-box dan/atau testing otomatis
- [ ] Bersedia namanya dicantumkan di laporan (atau anonim — sepakati di awal)

## Profil narasumber
Diisi setelah kandidat ditemukan, dari profil publiknya (mis. LinkedIn) — bukan hasil wawancara.

| Periode | Perusahaan | Peran | Fokus utama |
|---|---|---|---|
| Kurang lebih 2 tahun terakhir | Gojek Indonesia | Senior Development Engineer in Test (SDET) | Pengujian GoPay Merchant App |
| 2018–sekarang | Industri QA/testing | QA/Software Tester | Pengujian aplikasi merchant, termasuk MokaPOS |

## Daftar pertanyaan (semi-terstruktur)
### A. Profil & pengalaman
1. Boleh perkenalkan diri secara singkat: posisi saat ini, dan sudah berapa lama berkarier di bidang QA/testing?
2. Jenis aplikasi apa yang paling sering diuji (web/mobile/API)? Pernah menangani e-commerce atau web katalog produk? Tool apa yang dipakai sehari-hari?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### B. Metode & standar
3. Dalam proyek nyata, kapan memakai black-box, grey-box, dan white-box? Beri contohnya.
4. Kapan teknik equivalence partitioning dan boundary value analysis paling tepat dipakai, misalnya untuk modul login/register?
5. Apakah tim Anda memakai standar seperti ISO/IEC/IEEE 29119 atau ISO/IEC 25010? Kalau ya, bagian mana yang benar-benar dipakai — dan kalau tidak, kenapa?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### C. Manual vs otomatis
6. Bagaimana cara tim Anda menyeimbangkan porsi manual dan otomatis? Apakah semua skenario perlu diotomatisasi?
7. Bagaimana memilih kandidat test untuk automation, dan berapa persen test case yang biasanya diotomatisasi di proyek Anda? Apa kendalanya?
8. Tool otomatis apa yang Anda rekomendasikan untuk website multi-halaman seperti yajaya.store, dan kenapa?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### D. Keamanan & performa
9. Selain fungsionalitas fitur, sejauh mana QA melakukan pengecekan keamanan dasar, misalnya validasi input (XSS/SQL injection) dan header keamanan, sebelum rilis ke production?
10. Bagaimana pengujian performa dilakukan di tim Anda — kapan cukup load ringan, kapan perlu stress test?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### E. Validasi temuan kami (tunjukkan bug report)
Kisi-kisi yang ingin digali (catatan pewawancara, bukan pernyataan narasumber): apakah klasifikasi severity kami masuk akal, temuan mana yang sebenarnya keterbatasan desain, dan urutan perbaikan yang paling berdampak untuk toko kecil.

11. Bagaimana Anda membedakan severity dan priority sebuah defect?
12. Dari temuan kami, mana yang menurut Anda Major/Minor/Cosmetic — dan kenapa? Sorotannya: BUG-11 (tombol "Pesan Sekarang" regresi ke halaman login), BUG-01/BUG-02 (filter dan lightbox galeri rusak), BUG-15 (form order terisi data dummy), dan BUG-12 s.d. BUG-14 (header keamanan tidak dipasang).
13. Apakah ada temuan yang menurut Anda bukan bug, melainkan keterbatasan desain? Perbaikan apa yang paling prioritas untuk pemilik toko?
14. Apa kriteria utama menyatakan aplikasi siap rilis, terutama jika masih ada bug minor yang belum diperbaiki? Siapa yang menentukan keputusan rilis (go/no-go), dan sejauh mana QA ikut menentukan?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### F. Kondisi lapangan & karier
Kisi-kisi yang ingin digali (catatan pewawancara, bukan pernyataan narasumber): kendala nyata di lapangan, pengujian tanpa dokumen kebutuhan yang lengkap, dan prospek karier tester untuk mahasiswa.

15. Bagaimana strategi QA saat menguji aplikasi yang sudah jadi tanpa dokumen PRD/SRS yang lengkap? Ini kondisi kami saat menguji yajaya.store.
16. Kendala apa yang paling sering muncul di lapangan, dan bagaimana menyiasatinya? Misalnya saat developer menolak bug report, atau akses ke sistem tidak diberikan.
17. Sejauh mana QA dilibatkan sebelum proses coding dimulai, misalnya saat review desain UI/UX atau spesifikasi produk?
18. Menurut Anda, apakah berkarier sebagai tester masih menjanjikan? Jenjang kariernya seperti apa, dan apa kesalahan paling umum mahasiswa/pemula saat pertama kali menguji aplikasi web nyata?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### G. Penutup
19. Satu saran terpenting untuk mahasiswa yang baru belajar QA?
20. Apakah ada dokumen/contoh test plan yang boleh dijadikan referensi (tanpa data rahasia perusahaan)?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

## Setelah wawancara
- Isi `interview-transcript.md`: tanggal, durasi, media, identitas narasumber (sesuai izin), ringkasan jawaban per nomor, kutipan penting, dan kesimpulan validasi.
- Jangan cantumkan: gaji, data internal perusahaan, password, atau informasi rahasia lainnya.
- Minta narasumber mengonfirmasi ringkasan sebelum dimasukkan ke laporan akhir.

## Status
- [x] Kandidat narasumber — Yudi Prasetyo, Senior Development Engineer in Test di Gojek Indonesia (pengalaman QA sejak 2018)
- [x] Jadwal wawancara — Rabu, 16 Desember 2026, pukul 21.00 WIB (panggilan suara, direkam dengan izin)
- [x] Transkrip — [interview-transcript.md](interview-transcript.md)

Panduan ini dipakai pada wawancara 16 Desember 2026; ringkasan jawabannya ada di [interview-transcript.md](interview-transcript.md).
