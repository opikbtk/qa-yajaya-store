# Transkrip Wawancara Praktisi QA

- **Narasumber:** Yudi Prasetyo — Senior Development Engineer in Test (SDET), Gojek Indonesia
- **Pengalaman:** di bidang QA/testing sejak 2018 (kurang lebih 8 tahun); sekitar 2 tahun terakhir menangani proyek GoPay Merchant App
- **Tanggal:** Rabu, 16 Desember 2026, pukul 21.00 WIB
- **Media:** panggilan suara, direkam dengan izin narasumber
- **Durasi:** kurang lebih 19 menit
- **Pewawancara:** Mohamad Taufik Wibowo, Riyan Hidayat, dan Willy Saputro (Kelompok 9)
- **Rekaman:** [Google Drive](https://drive.google.com/file/d/1A9UeYBoWmifFDnjgnB15GPTHAuWw7i7-/view?usp=sharing)

Pertanyaan mengikuti [panduan wawancara](interview-guide.md); yang ditanyakan adalah 10 pertanyaan inti dari panduan tersebut, ditambah satu pertanyaan saran di penutup.

## Profil narasumber

Pak Yudi Prasetyo adalah Senior Development Engineer in Test di Gojek Indonesia. Saat ini beliau menangani proyek GoPay Merchant App, aplikasi untuk merchant yang antara lain bisa membuat QRIS dalam waktu kurang dari lima menit. Sebelumnya beliau mengerjakan pengujian untuk MokaPOS, aplikasi kasir (POS) untuk merchant. Beliau terjun ke bidang quality assurance sejak 2018, jadi pengalamannya sudah jauh di atas syarat minimal 3 tahun yang ditetapkan di test plan kami.

## Ringkasan jawaban

### 1. Profil dan pengalaman

Narasumber adalah Senior Development Engineer in Test di Gojek Indonesia, saat ini mengerjakan proyek GoPay Merchant App selama kurang lebih 2 tahun. Di industri QA/testing sendiri beliau sudah berkecimpung sejak 2018.

### 2. Aplikasi yang diuji

Saat ini yang diuji adalah GoPay Merchant App. Sebelumnya beliau pernah menguji aplikasi untuk merchant juga, yaitu MokaPOS, aplikasi kasir (POS) yang dipakai toko-toko.

### 3. Black-box dan white-box

Di industri, pemakaian black-box dan white-box tergantung kebutuhan. Di tempat narasumber bekerja, dua-duanya dipakai dan masing-masing masih dibagi lagi jenis pengujiannya.

### 4. Equivalence partitioning dan boundary value analysis pada login

Test case dibuat dari PRD (product requirement document) yang disusun product manager. Dari situ QA mulai membuat test case, salah satunya dengan boundary testing. Contohnya pada fitur login: kalau aturannya password hanya boleh angka atau tidak boleh lebih dari 20 karakter, QA mencoba memasukkan 1 karakter, lebih dari 20 karakter, sampai karakter khusus. Intinya, QA sebisa mungkin mencoba membuat fitur login tersebut "break".

### 5. Pembagian manual dan otomatis

Pembagiannya kembali ke timeline: apakah ada waktu yang cukup untuk mengerjakan automation testing atau tidak. Kalau bisa lebih cepat, lebih baik.

### 6. Tool otomatis yang direkomendasikan untuk web

Untuk web, Selenium dinilai sudah paling oke. Yang sedang naik daun sekarang adalah Playwright. Narasumber menyarankan mempelajari salah satunya; tutorialnya banyak tersedia, misalnya di YouTube.

### 7. Keamanan dan kecepatan website

Pengecekan keamanan itu ada, tetapi biasanya bukan tugas QA sehari-hari. Keamanan ditangani tim lain, yaitu pentest dan tim infra/security di perusahaan, dengan cara pengujian yang berbeda dari yang dilakukan QA.

### 8. Menentukan bug parah atau ringan

Kuncinya mempelajari severity dan priority. Bug yang menghalangi pengguna atau konsumen dikategorikan blocker atau P0 (priority nol), artinya harus langsung diperbaiki developer karena menghalangi bisnis. Contohnya tidak bisa login, atau kasir di POS tidak bisa melakukan transaksi saat ada konsumen datang. Di bawahnya ada P1, misalnya tidak bisa mengedit atau mencari suatu item, lalu P2, misalnya warna tampilan tidak sama dengan PRD atau desainnya.

### 9. Validasi temuan kami

Kami menyampaikan temuan tombol "Pesan Sekarang" yang malah masuk ke halaman login. Menurut narasumber, bug seperti itu termasuk parah/berat, karena pelanggan yang mau memesan jadi terhalang.

### 10. Keseharian QE

Alurnya mengikuti SDLC dan STLC (software testing life cycle) dengan metode Agile. Begitu PRD turun dari product manager, QE menganalisa fiturnya, bertanya langsung ke product manager kalau ada yang tidak jelas, lalu membuat test case dan skenario. Test case tersebut di-review bersama product manager. Setelah fiturnya dikembangkan developer, barulah dilakukan pengujian; kalau ditemukan bug, dibuatkan bug report supaya developer tahu dan bisa segera memperbaikinya.

### Saran penutup

Saran narasumber untuk mahasiswa yang baru belajar QA: banyak cari tahu dan terus belajar, apalagi sekarang sudah ada AI yang memudahkan proses belajar. Tantangan terbesar menurut beliau adalah ketidaktahuan — tidak tahu cara menggunakan suatu tools atau cara menguji suatu fitur — dan itu adalah tantangan tersendiri yang harus dilawan dengan belajar.

## Kesimpulan validasi

- Sudut pandang black-box dari sisi pelanggan yang kami pakai sejalan dengan praktik industri; black-box dan white-box dipilih sesuai kebutuhan, bukan salah satu yang selalu lebih baik.
- Teknik boundary value analysis untuk login yang kami pakai dibenarkan: di industri pun test case login dibuat dengan mencoba batas-batas input seperti panjang password dan karakter khusus.
- Klasifikasi severity kami terkonfirmasi untuk temuan terpenting: bug yang menghalangi alur utama pelanggan (BUG-11, tombol "Pesan Sekarang" mengarah ke halaman login, bukan WhatsApp) termasuk parah/blocker karena menghalangi pelanggan memesan, jadi memang prioritas perbaikan pertama.
- Temuan header keamanan (BUG-12 s.d. BUG-14) tetap dicatat, tetapi di industri pengujian keamanan mendalam (pentest) ditangani tim infra/security terpisah, jadi prioritasnya berada di bawah bug fungsional yang menghalangi order.
- Pembagian manual dan otomatis ditentukan oleh timeline; Cypress yang kami pakai untuk E2E web sekelas dengan Selenium dan Playwright yang direkomendasikan narasumber.
- Di industri, test case disusun dari PRD product manager, sedangkan kami menguji tanpa dokumen kebutuhan dari pemilik toko. Itu keterbatasan yang kami akui di laporan: pengujian kami berbasis observasi perilaku website sebagai pelanggan.
