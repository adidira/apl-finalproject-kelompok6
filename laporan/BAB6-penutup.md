# 6.1 Kesimpulan dan rekomendasi

## Kesimpulan

1. **Masalah utama.** Masalah utama layanan nilai SIAKAD UMI adalah layanan yang lambat atau error saat nilai baru terbit. Masalah ini dialami 4 dari 5 mahasiswa responden. Selain itu, alur sanggahan dan koreksi nilai masih berjalan di luar sistem.
2. **Gaya arsitektur.** Dengan tiga iterasi ADD 3.0, layanan dirancang ulang sebagai monolit modular berlapis di dalam platform Gamelan ERP (ADR-003). Gaya ini dipilih karena kendala platform tunggal dan tim IT kecil lebih menentukan daripada kebutuhan rilis per layanan. Karena itu, microservices dari rancangan UTS tidak dipakai.
3. **Alur nilai.** Alur nilai dikendalikan oleh pola State dengan lima status: Draf, Diajukan, Disahkan, Terbit, dan DalamKoreksi. Nilai hanya terbit setelah disahkan. Koreksi setelah periode ditutup memerlukan berita acara. Setiap perubahan tercatat di log audit.
4. **Kinerja.** Kinerja saat nilai terbit dijawab oleh jalur baca terpisah dengan cache KHS dan dua server aplikasi di cloud privat kampus. Kebenaran nilai tetap dijaga karena cache dihapus setiap kali nilai terbit atau dikoreksi.
5. **Evaluasi.** Semua driver terlacak ke keputusan dan diagram (BAB 5.3). Prototipe logika lulus untuk QA-01, QA-02, QA-04, dan QA-06. Target kinerja (QA-03) dan ketersediaan (QA-05) **belum diuji**.

## Rekomendasi

1. **Konfirmasi ke tim IT kampus dan pengembang platform.** Ada tiga asumsi yang perlu dikonfirmasi:
   - akses modul ke sesi dan basis data platform;
   - lokasi data di kampus;
   - angka 2.000 pengguna serentak.
2. **Uji beban sebelum dipakai.** Jalur KHS perlu diuji beban di lingkungan uji dengan data tiruan, sebelum diterapkan menjelang jadwal terbit nilai.
3. **Jadwal terbit bertahap.** Nilai dapat diterbitkan bertahap per fakultas lewat pengaturan jadwal terbit (UC-06). Cara ini mengurangi lonjakan selama kapasitas server masih tetap.
4. **Redundansi server data.** Server data masih menjadi titik kegagalan tunggal. Basis data cadangan (replika) dapat ditambahkan bila anggaran tersedia.
5. **Sosialisasi sanggahan.** Cara mengajukan sanggahan nilai perlu disosialisasikan, karena 5 dari 5 mahasiswa responden tidak mengetahuinya.
6. **Wawancara lanjutan.** Sampel wawancara perlu diperluas, termasuk ke BAA dan tim IT kampus, agar alur berita acara dan kebutuhan operasi dapat dipastikan.
