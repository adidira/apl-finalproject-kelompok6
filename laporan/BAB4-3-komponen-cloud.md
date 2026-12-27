# 4.3 Komponen dan cloud

<!-- Penanggung jawab: Teguh. Hapus komentar ini sebelum dikumpulkan. -->

Tabel 4.2 memetakan setiap komponen ke antarmuka yang disediakan, antarmuka yang dibutuhkan, dan node tempatnya berjalan. Nama komponen dan antarmuka sama dengan component diagram (Gambar 4.5) dan deployment diagram (Gambar 4.8).

**Tabel 4.2 Komponen, antarmuka, dan node**

| Komponen | Disediakan | Dibutuhkan | Node / model layanan |
|---|---|---|---|
| PortalNilai | Halaman web lewat HTTPS | IPenjagaAkses, IPenilaian, ISanggahan, IKHS | Server aplikasi 1 dan 2 (VM, IaaS cloud privat) |
| PenjagaAkses | IPenjagaAkses | ISesiPlatform (layanan akun dan sesi platform) | Server aplikasi 1 dan 2 |
| LayananPenilaian | IPenilaian | IKalkulator, IRepositoriNilai, IAudit, IEventNilai | Server aplikasi 1 dan 2 |
| LayananSanggahan | ISanggahan | IPenilaian, IRepositoriNilai, IAudit | Server aplikasi 1 dan 2 |
| LayananKHS | IKHS | ICacheKHS, IRepositoriNilai, IKalkulator | Server aplikasi 1 dan 2 |
| KalkulatorNilai | IKalkulator | StrategiBobot (bobot RPS dari konfigurasi) | Server aplikasi 1 dan 2 |
| PenerbitEventNilai | IEventNilai | IPendengarNilai | Server aplikasi 1 dan 2 |
| PembaruCacheKHS, Notifikasi | IPendengarNilai | ICacheKHS; layanan email kampus (SMTP) | Server aplikasi 1 dan 2; email kampus sebagai SaaS (asumsi) |
| PencatatAudit | IAudit | Koneksi ke Log Audit | Server aplikasi 1 dan 2 |
| RepositoriNilai | IRepositoriNilai | Koneksi SQL ke Basis Data Akademik, data peserta dari modul KRS | Server aplikasi 1 dan 2 |
| CacheKHS | ICacheKHS | Penyimpanan cache di memori | Server cache (VM, IaaS cloud privat) |
| Basis Data Akademik, Log Audit | Penyimpanan data nilai dan log | Penyimpanan cadangan | Server data (VM, IaaS cloud privat) |

Kedua server aplikasi menjalankan salinan yang sama dari seluruh modul (ADR-003). Load balancer membagi permintaan dan berhenti mengirim ke server yang gagal health check.

**Tabel 4.3 Pemetaan cloud**

| Aspek | Isian |
|---|---|
| Model penerapan cloud | **Cloud privat kampus** dengan model layanan **IaaS** menurut definisi NIST [12]. Load balancer, dua server aplikasi, server cache, dan server data berupa mesin virtual di pusat data PDTI, di tempat yang sama dengan platform Gamelan ERP. Email kampus dipakai sebagai SaaS (asumsi). Cloud publik dan cloud hybrid tidak dipilih karena data nilai adalah data pribadi yang harus tetap di kampus (CON-06), dan platform tidak berjalan di cloud publik. |
| Dampak kualitas dan biaya | **Kinerja (QA-03):** cache dan dua server aplikasi menahan lonjakan saat nilai terbit. **Ketersediaan (QA-05):** bila satu server gagal, load balancer mengalihkan permintaan ke server lain dalam waktu kurang dari 60 detik. **Biaya:** memakai pusat data yang sudah ada, tanpa biaya langganan. Tambahannya hanya satu VM aplikasi dan satu VM cache. **Kekurangan:** kapasitas tetap dan tidak dapat bertambah otomatis seperti di cloud publik. Untuk mengurangi risiko ini, jadwal terbit dapat dibuat bertahap per fakultas (UC-06). |
| Keamanan dan operasi | **Jaringan:** HTTPS berhenti di load balancer. Server cache dan server data hanya dapat diakses dari jaringan internal oleh server aplikasi. **Log dan cadangan:** Log Audit hanya dapat ditambah dan ikut dicadangkan setiap hari ke penyimpanan cadangan. **Pemantauan (CRN-01):** health check load balancer, waktu respons p95 halaman KHS, dan rasio cache hit. **Pembaruan (CRN-04):** kedua server memakai konfigurasi yang sama dan diperbarui bergiliran, satu server sekali jalan, di luar jadwal terbit. Cara ini sesuai dengan tim IT yang kecil (CON-05). |
