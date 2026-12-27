# 3.2 Catatan iterasi 2: Keamanan dan alur nilai

**Tanggal penyusunan** 23 Desember 2026  
**Rujukan iterasi sebelumnya** Iterasi 1, *Struktur keseluruhan* (`BAB3-iterasi-1.md`), terutama ADR-I1-01 sampai ADR-I1-03 tentang pemisahan layanan, sesi SIMAK, dan status publikasi KHS.

Iterasi ini merancang alur pengajuan, penerbitan, pembacaan, dan koreksi nilai. Ketika pengampu mengajukan koreksi, mahasiswa tetap melihat versi resmi sebelumnya sampai pemeriksa mengesahkan perubahan dan sistem berhasil mencatatnya.

**Dasar dan batas observasi.** Pada 23 Desember 2026, simulasi melalui satu akun mahasiswa di [SIAKAD UMI](https://siakad.umi.ac.id/) memperlihatkan empat jenis laporan. Seluruh 16 kode mata kuliah yang diperiksa pada KHS dan Nilai Lengkap tahun 2025–2026 cocok. Pengujian tersebut hanya membandingkan kode mata kuliah. Kewenangan petugas, kesamaan nilai akhir, pembatasan akses antarakun, dan mekanisme audit internal masih perlu diverifikasi. Peran dan kontrak berikut merupakan usulan desain.

## Langkah 2. Tujuan iterasi dan driver

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Menjaga agar mahasiswa hanya dapat membaca laporan resmi miliknya, mengatur siapa yang boleh mengajukan dan mengesahkan nilai, serta memastikan setiap koreksi dapat ditelusuri tanpa menyebarkan data pribadi. |
| ID driver dan alasan | **QA-05** membatasi akses berdasarkan peran dan pemilik data. **QA-01** menjaga kesesuaian KHS dan Nilai Lengkap setelah publikasi atau koreksi. **QA-06** menghubungkan setiap koreksi dengan satu catatan audit. **CRN-02** membatasi isi log dan pihak yang dapat memeriksanya saat ada sanggahan. |

FR-KHS, CON-01, dan CON-02 tetap menjadi acuan dari iterasi 1. Mahasiswa menggunakan sesi SIMAK dan memilih periode. Layanan memeriksa status publikasi KHS secara terpisah dari keberadaan mata kuliah di Nilai Lengkap.

## Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| Sesi dan kontrol akses | Iterasi 1 mengambil identitas dari sesi. Iterasi ini menambahkan pemeriksaan tindakan, kepemilikan laporan, dan penugasan petugas sebelum data dibaca atau diubah. |
| Layanan laporan | Nilai Lengkap, Nilai KHS, Nilai Akhir, dan Nilai Transkrip perlu menerapkan aturan akses yang sama. Masing-masing tetap mengikuti aturan publikasinya. |
| Layanan pengajuan dan pengesahan | Pembaca status pada iterasi 1 memerlukan sumber keputusan publikasi. Rancangan memisahkan draf pengampu dari versi yang telah disahkan. |
| Penyimpanan versi resmi | Koreksi perlu mempertahankan versi sebelumnya agar kedua laporan dapat merujuk versi yang sama dan perubahan dapat ditelusuri. |
| Log audit dan pemeriksaan sanggahan | Pemeriksa memerlukan riwayat keputusan untuk kasus yang ditugaskan. Salinan nilai pribadi tidak diperlukan di dalam log. |

## Langkah 4. Konsep dan alternatif (minimal 2 per driver)

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| QA-05 | A. Setiap layanan laporan menerapkan aturan peran dan kepemilikan secara terpisah. | Perubahan dapat dilakukan per laporan. | Aturan mudah berbeda ketika salah satu laporan diperbarui. | Tidak |
| QA-05 | B. Gunakan satu modul otorisasi untuk memeriksa peran, tindakan, pemilik data, dan penugasan. | Keempat laporan memakai kebijakan yang sama dan dapat diuji dengan satu matriks akses. | Kesalahan pada kebijakan bersama dapat berdampak pada semua laporan. | **Ya** |
| QA-01 | A. Salin nilai terbit ke penyimpanan KHS dan Nilai Lengkap secara terpisah. | Setiap laporan dapat dibaca langsung dari salinannya. | Jika salah satu pembaruan gagal, kedua laporan dapat menampilkan nilai berbeda. | Tidak |
| QA-01 | B. Kedua laporan membaca versi resmi yang sama untuk mahasiswa, periode, dan mata kuliah yang bersesuaian. | Koreksi memiliki satu acuan. Status terbit KHS tetap dapat dibedakan dari Nilai Lengkap. | Kinerja pembacaan bergantung pada ketersediaan sumber versi resmi. | **Ya** |
| QA-06 | A. Simpan koreksi, lalu kirim peristiwa perubahan ke pencatat audit melalui antrean. | Pencatatan dapat diproses terpisah. | Perlu menangani pesan berulang, keterlambatan, dan kegagalan pengiriman setelah koreksi tersimpan. | Tidak |
| QA-06 | B. Simpan versi baru, penanda versi resmi, dan log audit dalam satu transaksi dengan ID unik. | Satu koreksi menghasilkan satu catatan. Kegagalan audit membatalkan perubahan. | Pengesahan tertunda jika penyimpanan audit bermasalah. | **Ya** |
| CRN-02 | A. Catat salinan nilai sebelum dan sesudah koreksi dalam log khusus. | Pemeriksaan perubahan cukup membaca satu tempat. | Salinan tambahan memperluas paparan data pribadi dan beban pengelolaan akses. | Tidak |
| CRN-02 | B. Catat referensi kedua versi dan batasi pembacaan log berdasarkan penugasan kasus. | Riwayat dapat ditelusuri tanpa menggandakan nilai di log. | Pemeriksaan isi nilai memerlukan izin tambahan dan ketersediaan versi terdahulu. | **Ya** |

**Rasional dan asumsi.** Modul otorisasi bersama menjaga aturan akses keempat laporan tetap seragam. Transaksi tunggal dipilih agar nilai yang berubah selalu memiliki jejak audit. Pilihan ini mengasumsikan versi nilai dan log dapat disimpan dalam satu transaksi. Tim perlu mengonfirmasi kemampuan penyimpanan, pembagian kewenangan akademik, dan masa simpan riwayat. Jika penyimpanan terpisah, keputusan transaksi harus ditinjau kembali.

## Langkah 5. Elemen, tanggung jawab, antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| Sesi SIMAK | Menyediakan identitas dan peran pengguna aktif. | `identitasAktif()` mengembalikan identitas terverifikasi. Jika sesi kedaluwarsa, hentikan proses dan minta pengguna masuk kembali. |
| Modul otorisasi | Memeriksa izin pada setiap operasi sebelum isi data diberikan. | `boleh(aktor, tindakan, objek)` memeriksa peran, pemilik, dan lingkup penugasan. Jika izin tidak dapat dibuktikan, operasi ditolak. |
| Layanan laporan | Mengambil laporan milik mahasiswa yang sedang masuk. | `lihatLaporan(jenis, periode)` menggunakan identitas sesi. Untuk KHS, layanan meneruskan alur `lihatKHS(tahun, semester)` dari iterasi 1. |
| Layanan pengajuan | Menyimpan draf, memeriksa kelengkapan, dan mengirim pengajuan ke pemeriksa. | `ajukan(idDraf, versiAcuan, alasan)` memeriksa penugasan kelas dan periode. Koreksi wajib menyertakan alasan dan versi resmi yang dirujuk. |
| Layanan pengesahan | Memeriksa penugasan pemeriksa, status pengajuan, serta kesesuaian versi. | `putuskan(idUsulan, keputusan, alasan, idTransaksi)` mengembalikan hasil pengesahan atau permintaan revisi. Pengaju tidak boleh mengesahkan usulannya sendiri. |
| Penyimpanan nilai | Menyediakan versi yang telah disahkan kepada laporan yang berhak menampilkannya. | `cekPublikasi(idMahasiswa, periode)` tetap menentukan status KHS. `bacaKHS(idMahasiswa, periode, versi)` hanya mengembalikan data untuk versi yang sesuai. |
| Pencatat audit | Menyimpan satu catatan per koreksi yang berhasil. | Catat ID transaksi, ID petugas, waktu, referensi objek, versi lama dan baru, serta kode alasan. Jangan menyalin nilai, kredensial, atau isi sanggahan ke log. |
| Penelusuran audit | Memberikan akses terbatas kepada pemeriksa sanggahan. | `riwayat(idKasus)` memeriksa penugasan kasus dan mengembalikan metadata yang relevan. Izin membaca log tidak otomatis memberi izin membaca kedua versi nilai. |

### Matriks hak akses yang diusulkan

| Peran | Membaca nilai | Mengajukan nilai / koreksi | Mengesahkan | Membaca log audit |
|---|---|---|---|---|
| Mahasiswa | Laporan resmi milik sendiri | Tidak | Tidak | Tidak |
| Dosen pengampu | Kelas yang ditugaskan | Ya, untuk kelas yang ditugaskan | Tidak | Tidak |
| Pemeriksa akademik | Pengajuan dalam lingkup tugasnya | Tidak | Ya, jika bukan pengaju | Tidak |
| Pemeriksa sanggahan | Hanya dengan izin khusus untuk kasus terkait | Tidak | Tidak | Metadata kasus yang ditugaskan |

Matriks ini memisahkan fungsi pemeriksaan akademik dan penelusuran sanggahan. Pengelola UMI perlu menentukan jabatan yang menjalankan setiap fungsi. Apabila seseorang memiliki beberapa peran, larangan mengesahkan pengajuan sendiri tetap berlaku.

### Aturan perubahan status

| Kondisi awal | Tindakan dan syarat | Hasil |
|---|---|---|
| Draf | Pengampu yang ditugaskan melengkapi data dan mengajukan nilai. | Status menjadi **Diajukan**. Mahasiswa belum melihat isi draf. |
| Diajukan | Pemeriksa meminta perbaikan beserta alasan. | Kembali ke **Draf**. Versi resmi sebelumnya tetap berlaku jika ada. |
| Diajukan | Pemeriksa yang berwenang mengesahkan. Penyimpanan nilai dan audit berhasil. | Versi baru menjadi **Terbit**. Akses KHS tetap mengikuti status publikasi KHS per periode. |
| Terbit | Pengampu mengajukan koreksi dengan referensi versi dan alasan. | Terbentuk draf baru. Versi lama tetap resmi sampai koreksi disahkan. |
| Koreksi diajukan | Versi acuan telah berubah atau penulisan log gagal. | Perubahan dibatalkan. Pemeriksa diminta memuat ulang versi atau mencoba lagi sesuai penyebabnya. |

## Langkah 6. Sketsa dan keputusan

### A. Alur pengajuan hingga pembacaan nilai

![Pengampu membuat draf, pemeriksa mengesahkan, dan mahasiswa membaca laporan yang sudah terbit.](diagram/sketsa-iterasi/alur-nilai-iterasi-2.png)

### B. Diagram urutan akses mahasiswa

![Layanan memeriksa sesi dan hak akses sebelum mengambil status publikasi serta versi resmi.](diagram/sketsa-iterasi/akses-laporan-iterasi-2.png)

Jika izin ditolak, proses berhenti tanpa menampilkan data pemilik lain. Jika izin diberikan, layanan membedakan status **belum terbit** dari **gagal memuat status**. Kedua keadaan tersebut tidak menghasilkan isi laporan.

### C. Diagram urutan pengesahan koreksi

![Pemeriksa mengesahkan koreksi dan sistem menyimpan versi baru serta catatan audit dalam satu transaksi.](diagram/sketsa-iterasi/koreksi-nilai-iterasi-2.png)

Contoh data uji fiktif menggunakan versi V1 dan V2. Saat pengampu mengajukan koreksi atas V1, mahasiswa tetap membaca V1. Jika log berhasil disimpan bersama perubahan, V2 menjadi versi resmi. Jika log gagal disimpan, V1 tetap berlaku. Pengiriman ulang permintaan identik dengan ID transaksi yang telah berhasil mengembalikan hasil terdahulu tanpa membuat V3 atau log kedua. ID yang sama dengan isi berbeda ditolak.

### D. Keputusan arsitektur

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Terapkan pemeriksaan peran, pemilik, dan penugasan pada modul otorisasi bersama. | QA-05 | Menjaga keseragaman keputusan untuk empat jenis laporan serta memisahkan pengaju dan pemeriksa. | ADR-I2-01 |
| Gunakan versi resmi bersama pada sumber nilai untuk KHS dan Nilai Lengkap. | QA-01 | Perubahan memiliki satu acuan. Status keterbukaan setiap laporan tetap diperiksa terpisah. | ADR-I2-02 |
| Simpan koreksi dan audit dalam satu transaksi dengan ID unik di penyimpanan nilai. | QA-06 | Mencegah koreksi tanpa riwayat serta pencatatan ganda. Memerlukan dukungan transaksi bersama. | ADR-I2-03 |
| Batasi isi log pada metadata dan referensi versi. Periksa akses berdasarkan kasus. | CRN-02 | Mengurangi salinan nilai pribadi dan membatasi penyebaran riwayat perubahan. | ADR-I2-04 |

Nomor ADR merupakan usulan penanda lokal. ADR-I2-03 dan ADR-I2-04 menjadi bahan untuk pembahasan log audit pada evaluasi arsitektur.

## Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| QA-05 | Selesai ditangani | Matriks hak akses, diagram B, dan ADR-I2-01 menetapkan pemeriksaan pemilik dan peran sebelum data dibaca. | Konfirmasikan peran dengan pengelola. Siapkan dua akun fiktif untuk menguji akses terhadap empat jenis laporan. |
| QA-01 | Sebagian | ADR-I2-02 menetapkan versi acuan bersama. Batas pembaruan saat laporan memakai *cache* masih perlu dirancang. | Lanjutkan kebijakan pembaruan *cache* dan verifikasi batas 60 detik pada iterasi 3. |
| QA-06 | Selesai ditangani | Diagram C dan ADR-I2-03 mencakup penyimpanan bersama, pembatalan transaksi, serta pengiriman ulang tanpa duplikasi. | Konfirmasi dukungan transaksi dan uji kegagalan pencatatan di lingkungan uji. |
| CRN-02 | Sebagian | Matriks dan ADR-I2-04 membatasi kolom log serta penelusuran berdasarkan kasus. | Penetapan pejabat pemeriksa dan masa simpan riwayat masih memerlukan persetujuan pengelola. |

### Rencana verifikasi untuk T28

| Driver | Cara memeriksa dengan data fiktif | Kriteria keberhasilan |
|---|---|---|
| QA-05 | Untuk masing-masing dari empat laporan yang sudah terbit, jalankan lima kasus laporan sendiri dan lima kasus tanpa hak di lingkungan uji terisolasi. | 20 dari 20 permintaan sendiri berhasil. Seluruh 20 permintaan tanpa hak ditolak tanpa data pribadi. |
| QA-01 | Setelah penerbitan atau koreksi pada periode yang terbuka di kedua laporan, muat ulang KHS dan Nilai Lengkap setiap 5 detik selama 60 detik. Cocokkan dengan versi acuan. | Seluruh kode mata kuliah, nilai akhir, dan indeks sesuai paling lambat pada detik ke-60, tanpa baris hilang atau ganda. |
| QA-06 | Cocokkan 20 koreksi berhasil dengan log berdasarkan ID transaksi. Uji ulang permintaan identik serta kegagalan penulisan audit secara terpisah. | Setiap koreksi berhasil memiliki tepat satu log lengkap dalam 5 detik. Pengiriman ulang tidak menambah log. Kegagalan audit tidak mengubah versi resmi. |
| CRN-02 | Bandingkan hasil penelusuran kasus yang ditugaskan dan kasus di luar kewenangan. Tinjau kolom yang dikembalikan. | Pemeriksa hanya melihat metadata kasus yang ditugaskan. Log tidak memuat nilai pribadi atau kredensial. |

**Kesimpulan iterasi.** Rancangan memeriksa kewenangan sebelum membaca atau mengubah nilai. Koreksi baru berlaku setelah versi resmi dan log audit tersimpan bersama. Iterasi 3 perlu menilai pengaruh *cache* pada kemutakhiran kedua laporan, kecepatan akses, kejelasan status, dan ketersediaan. Status di atas menyatakan cakupan rancangan. Seluruh angka pengujian masih berupa target untuk T28.
