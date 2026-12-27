# 5.2 Architecture Decision Record (ADR)

Tiga keputusan besar dicatat dengan format Nygard [9]. Keputusan yang paling luas dampaknya, ADR-003, diringkas pada Tabel 5.4. Isi lengkap ADR-001 (log audit), ADR-002 (cache KHS), dan ADR-003 ada di Lampiran A dan folder `adr/`.

**Tabel 5.4 Ringkasan ADR-003**

| Aspek | Isian |
|---|---|
| Judul dan nomor | ADR-003: Gaya arsitektur monolit modular berlapis di dalam platform |
| Status dan tanggal | Diusulkan, 24 Desember 2026 |
| Konteks | Layanan harus berjalan di platform Gamelan ERP (CON-01, CON-02), tim IT kecil (CON-05), modul perlu batas jelas (CRN-03), dan beban baca melonjak saat nilai terbit (QA-03) |
| Alternatif | (1) Microservices seperti rancangan UTS layanan KRS; (2) berlapis biasa tanpa batas modul; (3) monolit modular berlapis |
| Keputusan | Monolit modular berlapis: PortalNilai, empat modul layanan, PenjagaAkses dan PencatatAudit, serta RepositoriNilai |
| Rasional | Platform tunggal dan tim kecil lebih menentukan daripada rilis per layanan; batas modul didapat tanpa biaya operasi microservices |
| Konsekuensi | Satu jenis unit deploy, dan nilai serta log dapat disimpan dalam satu transaksi. Ruginya, seluruh aplikasi diskalakan bersama dan batas modul harus dijaga |
| Rujukan | Iterasi 1; Gambar 3.1, 4.2, 4.11; ADR-001, ADR-002 |
