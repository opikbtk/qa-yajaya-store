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
| (belum ada kandidat) | | | |

## Daftar pertanyaan (semi-terstruktur)
### A. Profil & pengalaman
1. Boleh perkenalkan diri secara singkat: posisi saat ini, dan sudah berapa lama berkarier di bidang QA/testing?
2. Jenis aplikasi apa yang paling sering diuji (web/mobile/API)? Pernah menangani e-commerce atau web katalog produk?
3. Tool apa yang dipakai sehari-hari (mis. Cypress/Playwright/Selenium, Postman, Jira, TestRail)?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### B. Metode & standar
4. Dalam proyek nyata, kapan memakai black-box, grey-box, dan white-box? Beri contohnya.
5. Kapan teknik equivalence partitioning dan boundary value analysis paling tepat dipakai, misalnya untuk modul login/register?
6. Apakah tim Anda memakai standar seperti ISO/IEC/IEEE 29119 atau ISO/IEC 25010? Kalau ya, bagian mana yang benar-benar dipakai — dan kalau tidak, kenapa?
7. Bagaimana Anda menentukan test case sudah cukup (coverage, risk-based, atau berdasarkan waktu)?
8. Bagaimana menjaga traceability dari requirement ke test case?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### C. Manual vs otomatis
9. Bagaimana cara tim Anda menyeimbangkan porsi manual dan otomatis? Apakah semua skenario perlu diotomatisasi?
10. Bagaimana memilih kandidat test untuk automation, dan berapa persen test case yang biasanya diotomatisasi di proyek Anda? Apa kendalanya?
11. Tool otomatis apa yang Anda rekomendasikan untuk website multi-halaman seperti yajaya.store, dan kenapa?
12. Seberapa luas regression testing yang dilakukan setiap ada update fitur kecil?
13. Bagaimana mengelola test environment dan test data supaya hasil pengujian konsisten?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### D. Keamanan & performa
14. Selain fungsionalitas fitur, sejauh mana QA melakukan pengecekan keamanan dasar, misalnya validasi input (XSS/SQL injection) dan header keamanan, sebelum rilis ke production?
15. Bagaimana pengujian performa dilakukan di tim Anda — kapan cukup load ringan, kapan perlu stress test?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### E. Validasi temuan kami (tunjukkan bug report)
Kisi-kisi yang ingin digali (catatan pewawancara, bukan pernyataan narasumber): apakah klasifikasi severity kami masuk akal, temuan mana yang sebenarnya keterbatasan desain, dan urutan perbaikan yang paling berdampak untuk toko kecil.

16. Bagaimana Anda membedakan severity dan priority sebuah defect?
17. Dari temuan kami, mana yang menurut Anda Major/Minor/Cosmetic — dan kenapa? Sorotannya: BUG-11 (tombol "Pesan Sekarang" regresi ke halaman login), BUG-01/BUG-02 (filter dan lightbox galeri rusak), BUG-15 (form order terisi data dummy), dan BUG-12 s.d. BUG-14 (header keamanan tidak dipasang).
18. Apakah ada temuan yang menurut Anda bukan bug, melainkan keterbatasan desain? Mana?
19. Perbaikan apa yang paling prioritas untuk pemilik toko?
20. Apa kriteria utama menyatakan aplikasi siap rilis, terutama jika masih ada bug minor yang belum diperbaiki? Siapa yang menentukan keputusan rilis (go/no-go), dan sejauh mana QA ikut menentukan?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### F. Kondisi lapangan & karier
Kisi-kisi yang ingin digali (catatan pewawancara, bukan pernyataan narasumber): kendala nyata di lapangan, pengujian tanpa dokumen kebutuhan yang lengkap, dan prospek karier tester untuk mahasiswa.

21. Bagaimana strategi QA saat menguji aplikasi yang sudah jadi tanpa dokumen PRD/SRS yang lengkap? Ini kondisi kami saat menguji yajaya.store.
22. Kendala apa yang paling sering muncul di lapangan, dan bagaimana menyiasatinya? Misalnya saat developer menolak bug report, atau akses ke sistem tidak diberikan.
23. Sejauh mana QA dilibatkan sebelum proses coding dimulai, misalnya saat review desain UI/UX atau spesifikasi produk?
24. Metrik apa yang berguna untuk melaporkan kualitas ke manajemen atau pemilik produk?
25. Menurut Anda, apakah berkarier sebagai tester masih menjanjikan? Jenjang kariernya seperti apa (QA Engineer, Senior/Lead, SDET, QA Architect)?
26. Apa kesalahan paling umum mahasiswa/pemula saat pertama kali menguji aplikasi web nyata?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

### G. Penutup
27. Satu saran terpenting untuk mahasiswa yang baru belajar QA?
28. Apakah ada dokumen/contoh test plan yang boleh dijadikan referensi (tanpa data rahasia perusahaan)?

Jawaban narasumber:
> (diisi saat wawancara — belum ada jawaban)

## Setelah wawancara
- Isi `interview-transcript.md`: tanggal, durasi, media, identitas narasumber (sesuai izin), ringkasan jawaban per nomor, kutipan penting, dan kesimpulan validasi.
- Jangan cantumkan: gaji, data internal perusahaan, password, atau informasi rahasia lainnya.
- Minta narasumber mengonfirmasi ringkasan sebelum dimasukkan ke laporan akhir.

## Status
- [ ] Kandidat narasumber dicari — BELUM ADA (butuh nama/kontak dari user atau pencarian LinkedIn/komunitas)
- [ ] Jadwal wawancara — BELUM
- [ ] Transkrip — BELUM

Panduan ini dipakai apa adanya kalau nanti ada narasumber yang bersedia diwawancarai.
