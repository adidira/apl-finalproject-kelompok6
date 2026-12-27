# 2.5 Daftar driver terpilih

Daftar ini menjadi acuan awal untuk iterasi *Attribute-Driven Design* (ADD) layanan nilai SIAKAD UMI. Fokusnya adalah membantu mahasiswa mengetahui status KHS setiap semester dan memperoleh nilai yang sesuai dengan versi resmi setelah diterbitkan.

| ID | Jenis | Ringkasan | Prioritas | Status |
|---|---|---|---|---|
| FR-KHS | Fungsional | Mahasiswa memilih tahun akademik dan semester, melihat status KHS, lalu membaca nilai, total SKS, dan IPS jika KHS sudah terbit. | Tinggi | Belum |
| CON-01 | Kendala | Pertahankan alur masuk SIMAK dan akses ke Nilai Lengkap, Nilai KHS, Nilai Akhir, serta Nilai Transkrip dalam lingkup layanan nilai. | Tinggi | Belum |
| CON-02 | Kendala | Tentukan status KHS dari informasi publikasi per periode. Kemunculan mata kuliah di Nilai Lengkap saja belum membuktikan KHS telah terbit. | Tinggi | Belum |
| QA-01 | Konsistensi data | Seluruh kode mata kuliah, nilai akhir, dan indeks di KHS dan Nilai Lengkap sesuai dengan data resmi maksimal 60 detik setelah publikasi atau koreksi. | Tinggi | Belum |
| QA-02 | Kemudahan penggunaan | Sedikitnya 9 dari 10 peserta mengenali status KHS dan langkah berikutnya dalam 30 detik tanpa bantuan. | Tinggi | Belum |
| QA-03 | Kinerja | Sedikitnya 95% permintaan menampilkan KHS lengkap dalam 3 detik dengan 100 pengguna aktif bersamaan selama 15 menit. | Tinggi | Belum |
| QA-04 | Ketersediaan | Minimal 99,5% pemeriksaan KHS per menit berhasil selama 30 hari. Maksimal 216 dari 43.200 pemeriksaan gagal atau terlewat. | Tinggi | Belum |
| QA-05 | Keamanan | Sistem menolak seluruh 20 permintaan tanpa hak dan mengizinkan seluruh 20 permintaan atas laporan milik sendiri. | Tinggi | Belum |
| QA-06 | Ketertelusuran | Setiap koreksi dari 20 kasus uji menghasilkan tepat satu catatan audit lengkap dalam 5 detik setelah tersimpan. | Sedang | Belum |
| CRN-01 | Concern | Jika memakai *cache*, tentukan kapan salinan lama diperbarui agar akses tetap cepat dan tersedia tanpa melewati batas pembaruan nilai (QA-01, QA-03, QA-04). | Tinggi | Belum |
| CRN-02 | Concern | Tentukan siapa yang boleh menelusuri koreksi dan informasi apa yang perlu dicatat agar riwayat dapat diperiksa tanpa mengungkap nilai pribadi (QA-05, QA-06). | Tinggi | Belum |

**Dasar prioritas.** Prioritas QA mengikuti tingkat kepentingan pada *utility tree* bagian 2.2. Prioritas fungsional, kendala, dan *concern* merupakan usulan berdasarkan dampaknya pada akses, keakuratan, dan kerahasiaan nilai. FR-KHS adalah ID sementara untuk alur utama sampai ID kebutuhan di bagian 2.1 dikonfirmasi.

**Pembaruan status.** Tabel ini menggambarkan kondisi sebelum iterasi ADD pertama. Angka pada baris QA merupakan target rancangan. Pada akhir setiap iterasi, perbarui kolom Status dan cantumkan bukti keputusan desain dalam matriks pelacakan driver.

- **Belum** berarti belum ada keputusan desain yang terdokumentasi untuk driver tersebut.
- **Sebagian** berarti keputusan desain sudah mencakup sebagian kebutuhan dan masih ada aspek yang perlu ditangani.
- **Selesai ditangani** berarti seluruh kebutuhan driver telah dicakup dan dapat ditelusuri ke keputusan atau artefak desain. Hasil pengujian aktual dicatat terpisah pada T28.

