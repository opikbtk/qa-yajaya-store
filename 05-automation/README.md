# Automation

Folder ini berisi skrip dan hasil pengujian otomatis website yajaya.store (Tahap 6).

## Isi Folder

- [cypress/](cypress/) — skrip Cypress E2E (`e2e/smoke.cy.js`) dan hasil run: 4 Desember 2026, 9 dari 15 tes lolos, 0 gagal, 6 di-skip.
- [jmeter/](jmeter/) — skrip load test (baseline, load 50, stress 200, spike 200) dan hasil run di laptop 4 Desember 2026: 1.380 sampel, 0 error, waktu respons paling lambat 830 ms.
- [security-dast/](security-dast/) — panduan baseline scan OWASP ZAP dan hasil scan 4 Desember 2026 (ZAP desktop 2.17.1): 6 alert, 0 High, 3 Medium menjadi BUG-12 s.d. BUG-14.

HTTP smoke test Node: 5 dari 5 pengujian lolos. Hasil lengkap tersedia di test report bagian 5.

## Cara Menjalankan Pengujian

### 1. Cypress E2E

Persyaratan: Node.js dan npm sudah terpasang.

Dari PowerShell atau terminal, masuk ke folder automation:

```powershell
cd 05-automation
```

Jika Cypress belum terpasang, jalankan:

```powershell
npm install --save-dev cypress
```

Jalankan seluruh pengujian E2E:

```powershell
npx cypress run
```

Untuk menjalankan file smoke test saja:

```powershell
npx cypress run --spec "cypress/e2e/smoke.cy.js"
```

Catatan: beberapa skenario masih berstatus skip karena selector belum dipastikan atau fitur memiliki temuan bug pada pengujian manual.

### 2. Apache JMeter

Persyaratan: Apache JMeter sudah terpasang.

Buka file skenario `.jmx` yang tersedia di folder `jmeter/` menggunakan aplikasi Apache JMeter. Jalankan skenario sesuai kebutuhan pengujian.

Hasil pengujian sebelumnya mencatat 1.380 sampel dengan 0 error dan waktu respons paling lambat 830 ms. Pengujian tersebut dilakukan di laptop, bukan VM.

### 3. OWASP ZAP

Panduan pelaksanaan scan tersedia di:

[security-dast/zap-baseline.md](security-dast/zap-baseline.md)

Hasil scan 4 Desember 2026 tersedia di:

- [Laporan HTML](security-dast/zap-baseline-report-2026-12-04.html)
- [Ringkasan temuan](security-dast/ZAP-FINDINGS.md)

## Catatan Hasil Pengujian

Hasil pengujian otomatis merupakan pelengkap pengujian manual. Temuan yang berpotensi menjadi bug harus diperiksa terlebih dahulu terhadap dokumen bug report agar tidak terjadi duplikasi.

Setiap pembaruan hasil pengujian perlu mencantumkan tanggal pelaksanaan, tools atau versi yang digunakan, serta ringkasan hasilnya.

Pengujian otomatis dijalankan di Tahap 6, setelah eksekusi manual selesai.
