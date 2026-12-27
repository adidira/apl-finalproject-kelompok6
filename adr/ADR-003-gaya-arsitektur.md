# ADR-003: Gaya arsitektur monolit modular berlapis di dalam platform

- **Status:** Diusulkan
- **Tanggal:** 24 Desember 2026
- **Penulis:** Muhammad Teguh Adiguna Arif

## Konteks
Layanan nilai SIAKAD UMI sudah berjalan sebagai bagian dari platform Gamelan ERP. Rancangan baru harus tetap berjalan di platform itu (CON-01) dan memakai akun serta sesi platform (CON-02). Tim IT kampus kecil (CON-05), sehingga jumlah unit yang harus dioperasikan perlu sesedikit mungkin. Di sisi lain, layanan nilai memiliki beberapa kapabilitas yang berbeda, yaitu input dan pengesahan, sanggahan, KHS dan transkrip, serta perhitungan nilai. Kapabilitas ini perlu dibatasi dengan jelas agar mudah diubah dan diuji (CRN-03). Beban baca juga melonjak saat nilai terbit (QA-03). Rancangan UTS untuk layanan KRS memakai microservices, sehingga gaya itu ikut dipertimbangkan.

## Alternatif
1. **Microservices.** Setiap kapabilitas menjadi layanan yang di-deploy sendiri.
   - Kelebihan: skala dan rilis per layanan.
   - Kekurangan: banyak unit deploy, komunikasi jaringan antarlayanan, pemantauan terdistribusi, dan konsistensi data yang lebih sulit. Sulit dijalankan di dalam satu platform oleh tim kecil.
2. **Berlapis biasa tanpa batas modul.**
   - Kelebihan: sederhana dan sudah dikenal.
   - Kekurangan: logika semua fitur bercampur dalam satu lapisan, sehingga perubahan satu fitur dapat merusak fitur lain dan pengujian per fitur sulit.
3. **Monolit modular berlapis.** Satu unit deploy dengan lapisan presentasi, aplikasi, dan akses data. Lapisan aplikasi dibagi menjadi modul per kapabilitas bisnis.
   - Kelebihan: operasi sederhana dan batas modul jelas.
   - Kekurangan: seluruh aplikasi diskalakan bersama dan batas modul harus dijaga dengan disiplin.

## Keputusan
Layanan nilai dibangun sebagai **monolit modular berlapis di dalam platform Gamelan ERP**. Strukturnya terdiri atas:

- PortalNilai di lapisan presentasi.
- Modul LayananPenilaian, LayananSanggahan, LayananKHS, dan KalkulatorNilai di lapisan aplikasi.
- PenjagaAkses dan PencatatAudit sebagai komponen lintas modul.
- RepositoriNilai di lapisan akses data, di atas Basis Data Akademik platform.

Lapisan hanya memanggil lapisan di bawahnya. Antarmodul hanya saling memanggil lewat operasi publik.

## Rasional
Kendala platform tunggal dan tim kecil lebih menentukan daripada kebutuhan rilis per layanan, sehingga satu unit deploy lebih tepat. Batas modul memenuhi CRN-03 tanpa biaya operasi microservices. Kebutuhan kinerja tetap dapat dipenuhi dengan menjalankan dua salinan aplikasi di belakang load balancer dan menambahkan cache pada jalur baca KHS (ADR-002). Kalau suatu saat jalur baca KHS memerlukan skala sendiri, modul LayananKHS dapat dipisah karena batasnya sudah jelas.

## Konsekuensi
- **Untung:**
  - Hanya satu jenis unit deploy.
  - Transaksi nilai dan log audit dapat berada dalam satu transaksi basis data (ADR-001).
  - Pengujian per modul dimungkinkan.
  - Sesuai cara kerja platform.
- **Rugi:**
  - Seluruh aplikasi harus diskalakan bersama walaupun hanya jalur KHS yang sibuk.
  - Kesalahan pada satu modul dapat menghentikan seluruh salinan aplikasi.
  - Pelanggaran batas modul harus dicegah lewat tinjauan kode dan aturan dependensi paket.
- **Asumsi:** platform mengizinkan modul tambahan yang memakai sesi dan basis data platform. Asumsi ini belum dikonfirmasi pengembang platform.

## Rujukan
- Driver: CON-01, CON-02, CON-05, CRN-03, UC-01 sampai UC-06; QA-03 sebagai pembanding.
- Iterasi: Iterasi 1 (BAB 3.2).
- Diagram: `diagram/sketsa-iterasi/iterasi-1.png`, `diagram/gambar/03-blueprint.png`.
- Terkait: ADR-001 (log audit) dan ADR-002 (cache KHS).
