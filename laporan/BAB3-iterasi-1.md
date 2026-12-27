# 3.2 Catatan iterasi 1: Struktur keseluruhan

<!-- Penanggung jawab: Teguh. Hapus komentar ini sebelum dikumpulkan. -->

Tanggal: 24 Desember 2026 | Rujukan iterasi sebelumnya: tidak ada (iterasi pertama). Masukan berasal dari driver BAB 2, Tugas Kelompok 1, dan rancangan UTS layanan KRS.

## Langkah 2. Tujuan iterasi dan driver

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Membentuk struktur keseluruhan layanan nilai, yaitu memilih gaya arsitektur, membagi sistem menjadi lapisan dan modul, dan menentukan hubungannya dengan platform Gamelan ERP. Pada proyek brownfield, iterasi pertama ADD 3.0 menetapkan struktur ini lebih dulu sebelum atribut kualitas dirinci [2]. |
| ID driver dan alasan | **UC-01 sampai UC-06:** setiap fungsi utama harus punya tempat yang jelas. **CON-01:** layanan harus berjalan di platform yang sudah ada. **CON-02:** autentikasi memakai platform. **CON-05:** tim IT kecil, sehingga struktur harus mudah dioperasikan. **CRN-03:** modul perlu batas yang jelas agar mudah diubah dan diuji. QA-03 hanya dipakai sebagai pembanding alternatif, dan rinciannya dibahas di Iterasi 3. |

## Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| Layanan nilai SIAKAD UMI (seluruh sistem) | Sudah berjalan sebagai bagian platform, tetapi struktur internalnya tidak terlihat dari luar. Alur sanggahan dan berita acara masih di luar sistem. Elemen ini dipilih karena seluruh driver Iterasi 1 berlaku pada sistem secara utuh. |
| Batas dengan platform Gamelan ERP | Akun, sesi, dan data KRS dimiliki platform. Batas ini perlu ditetapkan agar jelas bagian mana yang dirancang dan bagian mana yang hanya dipakai. |

## Langkah 4. Konsep dan alternatif (minimal 2 per driver)

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| CON-01, CON-05 (gaya arsitektur) | A. Microservices, seperti rancangan UTS layanan KRS | Setiap layanan dapat diskalakan dan di-deploy sendiri | Memerlukan banyak unit deploy, jaringan antarlayanan, dan pemantauan terdistribusi; sulit dijalankan di dalam satu platform oleh tim kecil | Tidak |
| | B. Berlapis biasa tanpa batas modul | Sederhana dan sudah dikenal tim | Fitur saling bergantung lintas lapisan, sehingga satu perubahan menyentuh banyak tempat (bertentangan dengan CRN-03) | Tidak |
| | C. Monolit modular berlapis | Satu unit deploy sesuai platform; batas modul jelas; modul dapat dipisah kelak bila perlu [8] | Seluruh aplikasi diskalakan bersama; disiplin batas modul harus dijaga | **Ya (ADR-003)** |
| UC-01 sampai UC-06, CRN-03 (pembagian modul) | A. Per lapisan teknis saja (tampilan, logika, data) | Struktur paket mudah dipahami | Satu use case tersebar di banyak paket | Tidak |
| | B. Per kapabilitas bisnis di dalam lapisan (Penilaian, Sanggahan, KHS, Kalkulator) | Sejalan dengan use case; setiap modul dapat diuji sendiri | Perlu aturan berbagi data melalui repositori | **Ya** |
| CON-02 (pemeriksaan akses) | A. Setiap modul memeriksa hak akses sendiri | Modul mandiri | Aturan terduplikasi dan mudah terlewat | Tidak |
| | B. Satu komponen lintas modul (PenjagaAkses) dilalui setiap permintaan | Aturan konsisten di satu tempat | Menjadi titik tunggal yang harus diuji ketat | **Ya** |
| CON-01 (penyimpanan data) | A. Basis data terpisah khusus layanan nilai | Terisolasi dari modul lain | Data peserta dan mahasiswa harus disalin dan disinkronkan | Tidak |
| | B. Basis Data Akademik platform, diakses lewat RepositoriNilai | Tidak ada salinan data; sesuai platform | Beban baca basis data tinggi saat lonjakan (dijawab di Iterasi 3) | **Ya** |

Rasional dan asumsi: Pilihan utama mengikuti kendala, bukan selera. Platform tunggal (CON-01) dan tim kecil (CON-05) membuat microservices terlalu mahal untuk dioperasikan. Kebutuhan modularitas (CRN-03) membuat berlapis biasa tidak cukup. Asumsinya, platform mengizinkan modul tambahan yang memakai sesi dan basis data platform. Asumsi ini belum dikonfirmasi pengembang platform. Kebutuhan skala (2.000 pengguna serentak, asumsi BAB 1.1) diperkirakan cukup dijawab dengan menjalankan beberapa salinan monolit yang sama dan menambahkan cache, bukan dengan memecah layanan.

## Langkah 5. Elemen, tanggung jawab, antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| PortalNilai (presentasi) | Menyediakan halaman dosen, validator, BAA, dan mahasiswa | HTTPS lewat browser; meneruskan permintaan ke modul setelah lolos PenjagaAkses |
| PenjagaAkses (lintas modul) | Memeriksa sesi platform, peran, dan kepemilikan data pada setiap permintaan | `periksaAkses(idPengguna, nim)` menghasilkan keputusan diizinkan atau ditolak |
| LayananPenilaian | Input nilai, pengajuan, pengesahan, penolakan, penerbitan, serta periode input dan jadwal terbit (UC-01, UC-02, UC-06) | `inputNilai`, `ajukanLembar`, `sahkanLembar`, `terbitkan`, `aturPeriodeInput`, `aturJadwalTerbit` |
| LayananSanggahan | Sanggahan dan berita acara perbaikan nilai (UC-05, UC-09) | `ajukanSanggahan(nim, idNilai, alasan)`, `putuskanSanggahan`, `catatBeritaAcara` |
| LayananKHS | KHS dan transkrip (UC-03, UC-04) | `ambilKHS(nim, tahunAkademik, semester)`, `ambilTranskrip(nim)` |
| KalkulatorNilai | Nilai akhir, IP, dan IPK (UC-07) | `hitungNilaiAkhir(komponen, bobot)`, `hitungIPdanIPK(daftarNilai)` |
| PencatatAudit (lintas modul) | Mencatat setiap perubahan nilai (UC-08) | `catat(pelaku, aksi, nilaiLama, nilaiBaru, rujukan)` |
| RepositoriNilai | Membaca dan menyimpan LembarNilai, Nilai, Sanggahan, PeriodeInput; membaca peserta kelas | `bacaNilaiTerbit(nim, tahunAkademik, semester)`, `simpan(lembarNilai)`, `bacaPeserta(kelas)` |

## Langkah 6. Sketsa dan keputusan

![Gambar 3.1 Sketsa iterasi 1](../diagram/sketsa-iterasi/iterasi-1.png)

**Gambar 3.1 Sketsa iterasi 1: struktur keseluruhan layanan nilai.** Sketsa papan tulis ini kemudian dirapikan menjadi blueprint (Gambar 4.1).

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Gaya monolit modular berlapis di dalam platform (seluruh sistem) | CON-01, CON-05, CRN-03 | Satu unit deploy yang tetap bermodul; skala dicapai dengan beberapa salinan | ADR-003 |
| Empat modul per kapabilitas bisnis di lapisan aplikasi | UC-01 sampai UC-06, CRN-03 | Setiap use case utama punya satu modul pemilik | ADR-003 |
| PenjagaAkses dan PencatatAudit sebagai komponen lintas modul | CON-02, QA-01, QA-02 | Aturan akses dan audit tidak terduplikasi; dirinci di Iterasi 2 | ADR-003, ADR-001 |
| Data di Basis Data Akademik platform lewat RepositoriNilai | CON-01 | Tidak ada salinan data; asumsi akses diizinkan platform | ADR-003 |

Setiap keputusan dicatat dalam format ADR Nygard [9].

## Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| UC-01 sampai UC-06 | Terpenuhi | Setiap use case punya modul pemilik (Langkah 5) | Rincian alur dibahas di Iterasi 2 |
| CON-01, CON-02 | Terpenuhi | Modul berjalan di dalam platform dan memakai sesinya | Asumsi akses ke basis data dan sesi platform perlu dikonfirmasi |
| CON-05 | Terpenuhi | Hanya satu jenis unit deploy yang dioperasikan | Pemantauan dirinci di Iterasi 3 (CRN-01) |
| CRN-03 | Sebagian | Batas modul ditetapkan | Aturan dependensi antarpaket dicek di package diagram |
| QA-01, QA-02 | Sebagian | Tempat pemeriksaan akses dan audit sudah ditentukan | Dirinci di Iterasi 2 |
| QA-03 | Belum | Struktur belum menangani lonjakan baca | Cache dan penambahan server di Iterasi 3 |

Kesimpulan iterasi: Iterasi 1 menghasilkan kerangka yang dipakai semua iterasi berikutnya, yaitu monolit modular berlapis di dalam platform dengan empat modul layanan, dua komponen lintas modul, dan satu repositori. Kendala platform dan tim kecil terpenuhi. Keamanan, audit, dan kinerja baru memiliki tempat, belum memiliki taktik, sehingga menjadi fokus Iterasi 2 dan 3.
