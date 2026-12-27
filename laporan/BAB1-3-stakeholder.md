# 1.3 Ruang lingkup dan stakeholder

**Termasuk:** input nilai per kelas oleh dosen dan rekap nilai akhir dari komponen penilaian sesuai bobot RPS; pengajuan dan pengesahan nilai oleh program studi dan akademik fakultas; pengaturan periode input dan jadwal terbit nilai; penerbitan nilai; tampilan KHS dan transkrip beserta IP dan IPK; sanggahan nilai oleh mahasiswa dan koreksinya, termasuk jalur berita acara perbaikan nilai setelah periode input ditutup; log audit setiap perubahan nilai; notifikasi; serta antarmuka keluar ke PDDikti Feeder untuk nilai yang sudah terbit.

**Tidak termasuk:** login, akun, dan sesi pengguna (disediakan platform, CON-02); pengisian KRS dan jadwal kuliah (layanan nilai hanya membaca daftar peserta kelas); keuangan dan UKT; isi dan aturan PDDikti Feeder; aplikasi mobile khusus; migrasi data nilai lama; serta implementasi produksi.

Batas tersebut digambarkan pada diagram konteks (Gambar 4.1, BAB 4.1.1).

Stakeholder diidentifikasi dari lima kelompok menurut Freeman [3] dan dipetakan dengan matriks power/interest Mendelow [4]. Power dinilai dari kemampuan memengaruhi keputusan layanan, bukan dari jumlah orang. Data diambil dari Tugas Kelompok 1, wawancara R1 sampai R6, dan pengamatan SIAKAD.

**Tabel 1.3 Stakeholder layanan nilai**

| Stakeholder | Peran | Power | Interest | Concern utama |
|---|---|---|---|---|
| Mahasiswa | Membaca KHS dan transkrip, menyanggah nilai | Rendah | Tinggi | KHS cepat saat nilai terbit, nilai benar dan hanya terlihat pemiliknya, cara sanggah jelas (R1 sampai R5) |
| Dosen pengampu | Menginput dan mengoreksi nilai | Rendah | Tinggi | Input sesuai bobot RPS, koreksi selama periode terbuka, perubahan tercatat (R6) |
| Program studi dan akademik fakultas | Mengesahkan nilai dan berita acara | Tinggi | Tinggi | Nilai sah sebelum terbit, jejak perubahan lengkap (R6) |
| BAA | Mengatur periode dan menerima berita acara | Tinggi | Tinggi | Jadwal terkendali, koreksi terdokumentasi (R6) |
| Tim IT kampus (PDTI) | Mengoperasikan SIAKAD | Tinggi | Tinggi | Stabil saat lonjakan, mudah dipantau oleh tim kecil (CON-05) |
| Pengembang platform Gamelan ERP | Pemilik platform | Tinggi | Rendah | Modul baru kompatibel, tidak mengganggu modul lain (CON-01) |
| PDDikti | Penerima pelaporan nasional | Tinggi | Rendah | Data konsisten sesuai format pelaporan |
| Lembaga akreditasi dan auditor mutu | Memeriksa mutu akademik | Rendah | Rendah | Riwayat nilai dapat ditelusuri |

![Gambar 1.1 Peta power/interest stakeholder layanan nilai](../diagram/gambar/00-peta-power-interest.png)

**Gambar 1.1 Peta power/interest stakeholder layanan nilai.** Sumber: Tugas Kelompok 1, disesuaikan untuk laporan ini.

**Alasan penempatan.**

- **Kelola erat (program studi, fakultas, BAA, tim IT kampus).** Dapat menghentikan atau mengubah layanan dan paling terdampak bila gagal, sehingga dilibatkan pada tiap keputusan penting. CON-03, CON-04, dan CON-05 diperlakukan sebagai batas tetap.
- **Puaskan (pengembang platform, PDDikti).** Menentukan aturan teknis dan format data; diberi tahu bila antarmuka berubah.
- **Beri informasi (mahasiswa, dosen).** Pemakai paling sering dan sumber utama use case (BAB 2.1); jadwal terbit diumumkan kepada mereka.
- **Pantau (akreditasi dan auditor).** Kebutuhannya sudah dijawab log audit (QA-02).

Penempatan ini rekomendasi perancang; peran tim IT kampus dan pengembang platform belum dikonfirmasi langsung.
