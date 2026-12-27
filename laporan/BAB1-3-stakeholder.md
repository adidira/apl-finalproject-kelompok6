# 1.3 Ruang lingkup dan stakeholder

<!-- Penanggung jawab: Teguh. Hapus komentar ini sebelum dikumpulkan. -->

**Termasuk:** input nilai per kelas oleh dosen dan rekap nilai akhir dari komponen penilaian sesuai bobot RPS; pengajuan dan pengesahan nilai oleh program studi dan akademik fakultas; pengaturan periode input dan jadwal terbit nilai; penerbitan nilai; tampilan KHS dan transkrip beserta IP dan IPK; sanggahan nilai oleh mahasiswa dan koreksinya, termasuk jalur berita acara perbaikan nilai setelah periode input ditutup; log audit setiap perubahan nilai; notifikasi; serta antarmuka keluar ke PDDikti Feeder untuk nilai yang sudah terbit.

**Tidak termasuk:** login, akun, dan sesi pengguna (disediakan platform, CON-02); pengisian KRS dan jadwal kuliah (layanan nilai hanya membaca daftar peserta kelas); keuangan dan UKT; isi dan aturan PDDikti Feeder; aplikasi mobile khusus; migrasi data nilai lama; serta implementasi produksi.

Gambar 1.1 menunjukkan batas tersebut. Layanan nilai berada di tengah, pengguna di kiri, sistem lain di kanan, dan pihak yang mengoperasikan atau mengaudit di atas dan bawah.

![Gambar 1.1 Diagram konteks layanan nilai SIAKAD UMI](../diagram/gambar/01-konteks.png)

**Gambar 1.1 Diagram konteks layanan nilai SIAKAD UMI.** Driver: CON-01, CON-02, UC-01 sampai UC-06. Panah menunjukkan arah data masuk dan keluar. Diagram ini bukan notasi UML baku, sehingga legendanya disertakan di dalam gambar.

Stakeholder diidentifikasi dari lima kelompok menurut Freeman [3] dan dipetakan dengan matriks power/interest Mendelow [4]. Power dinilai dari kemampuan memengaruhi keputusan layanan, bukan dari jumlah orang. Data diambil dari Tugas Kelompok 1, wawancara R1 sampai R6, dan pengamatan SIAKAD.

**Tabel 1.3 Stakeholder layanan nilai**

| Stakeholder | Peran | Power | Interest | Concern utama |
|---|---|---|---|---|
| Mahasiswa | Pengguna akhir yang membaca KHS dan transkrip, serta mengajukan sanggahan | Rendah | Tinggi | KHS cepat dibuka saat nilai terbit, nilai dan IPK benar, hanya dirinya yang dapat melihat nilainya, cara sanggah jelas (R1 sampai R5) |
| Dosen pengampu | Menginput dan mengoreksi nilai, pintu pertama sanggahan | Rendah | Tinggi | Input mudah sesuai bobot RPS, koreksi dapat dilakukan selama periode terbuka, perubahan tercatat (R6) |
| Program studi dan akademik fakultas | Mengawasi dan mengesahkan nilai, menyetujui berita acara | Tinggi | Tinggi | Nilai sah sebelum terbit, alur pengesahan jelas, jejak perubahan lengkap (R6) |
| BAA | Mengatur kalender akademik dan menerima berita acara perbaikan nilai | Tinggi | Tinggi | Periode input dan jadwal terbit terkendali, koreksi setelah periode ditutup terdokumentasi (R6) |
| Tim IT kampus (PDTI) | Mengoperasikan dan memantau SIAKAD | Tinggi | Tinggi | Sistem stabil saat lonjakan, mudah dipantau dan dipulihkan, sesuai kapasitas tim yang kecil (CON-05) |
| Pengembang platform Gamelan ERP | Pemilik platform tempat modul berjalan | Tinggi | Rendah | Modul baru kompatibel dengan platform dan tidak mengganggu modul lain (CON-01) |
| PDDikti | Penerima pelaporan nilai nasional | Tinggi | Rendah | Data nilai konsisten dan sesuai format pelaporan |
| Lembaga akreditasi dan auditor mutu | Memeriksa mutu akademik | Rendah | Rendah | Riwayat nilai dapat ditelusuri saat audit |

![Gambar 1.2 Peta power/interest stakeholder layanan nilai](../diagram/gambar/00-peta-power-interest.png)

**Gambar 1.2 Peta power/interest stakeholder layanan nilai.** Sumber: Tugas Kelompok 1, disesuaikan untuk laporan ini.

**Alasan penempatan.**

- **Kelola erat (program studi, akademik fakultas, BAA, tim IT kampus).** Keempatnya dapat menghentikan atau mengubah layanan, dan sekaligus paling terdampak oleh kegagalannya. Mereka dilibatkan pada setiap keputusan penting dan tinjauan ADR. Konsekuensinya, kendala pengesahan (CON-03), periode input (CON-04), dan tim kecil (CON-05) diperlakukan sebagai batas yang tidak dapat ditawar.
- **Puaskan (pengembang platform, PDDikti).** Keduanya menentukan aturan teknis dan format data, tetapi tidak mengikuti operasi harian layanan. Rancangan memenuhi batasan platform (CON-01, CON-02) dan format pelaporan, lalu memberi tahu mereka hanya bila ada perubahan antarmuka.
- **Beri informasi (mahasiswa, dosen).** Keduanya paling sering memakai layanan, tetapi tidak memutuskan arsitekturnya. Kebutuhan mereka menjadi sumber utama use case (BAB 2.1) dan skenario kualitas, lalu jadwal terbit serta perubahan layanan diumumkan kepada mereka.
- **Pantau (lembaga akreditasi dan auditor).** Kebutuhannya muncul menjelang audit. Kebutuhan ini sudah dijawab oleh log audit (QA-02), sehingga cukup dipantau.

Penempatan ini adalah rekomendasi perancang. Peran tim IT kampus dan pengembang platform belum dikonfirmasi langsung oleh mereka.
