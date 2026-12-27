# 2.1 Kebutuhan fungsional utama

<!-- Penanggung jawab: Teguh. Hapus komentar ini sebelum dikumpulkan. -->

Kebutuhan fungsional ditulis sebagai use case. UC-01 sampai UC-06 adalah use case utama yang menjadi driver Iterasi 1. UC-07 sampai UC-09 adalah use case pendukung yang dipanggil lewat relasi «include» atau «extend» [5].

**Tabel 2.1 Use case layanan nilai**

| ID | Use case | Deskripsi | Alasan arsitektural |
|---|---|---|---|
| UC-01 | Input nilai | Dosen mengisi nilai komponen per mahasiswa dalam satu kelas selama periode input terbuka. Sistem menghitung nilai akhir sesuai bobot RPS, lalu dosen mengajukan lembar nilai untuk disahkan. | Menentukan status lembar nilai dan aturan periode input (CON-04). Setiap perubahan harus dicatat (QA-02). |
| UC-02 | Sahkan nilai | Program studi atau akademik fakultas memeriksa lembar nilai yang diajukan, lalu mengesahkan atau menolaknya dengan catatan. | Nilai tidak boleh terbit sebelum sah (CON-03). Hanya validator berwenang yang dapat mengesahkan (QA-01). |
| UC-03 | Lihat KHS | Mahasiswa memilih tahun akademik dan semester, lalu melihat nilai yang sudah terbit beserta IP dan IPK. | Beban baca terbesar terjadi saat nilai terbit (QA-03). Mahasiswa hanya boleh membaca datanya sendiri (QA-01). |
| UC-04 | Lihat transkrip | Mahasiswa melihat seluruh nilai terbit dan IPK kumulatif. | Memakai jalur baca dan perhitungan yang sama dengan KHS (QA-03, QA-04). |
| UC-05 | Ajukan sanggahan nilai | Mahasiswa mengajukan sanggahan atas satu nilai terbit dengan alasan dan bukti. Dosen memeriksa, lalu menolak dengan alasan atau membuka koreksi. | Memindahkan alur sanggahan yang sebelumnya di luar sistem ke dalam sistem. Hasil koreksi harus tampil benar di KHS (QA-04). |
| UC-06 | Atur periode input dan jadwal terbit | BAA membuka dan menutup periode input serta menetapkan jadwal terbit nilai per semester. | Periode input menentukan jalur koreksi (CON-04). Jadwal terbit menentukan waktu lonjakan beban (QA-03). |
| UC-07 | Hitung IP dan IPK | Sistem menghitung IP dan IPK dari nilai terbit. Use case ini di-include oleh UC-03 dan UC-04. | Perhitungan harus benar dan teruji (QA-04, CRN-05). Bobot dapat berubah tanpa mengubah kode (QA-06). |
| UC-08 | Catat log audit | Sistem mencatat pelaku, waktu, nilai lama, dan nilai baru untuk setiap perubahan. Use case ini di-include oleh UC-01 dan UC-02. | Jejak perubahan wajib lengkap (QA-02, ADR-001). |
| UC-09 | Koreksi lewat berita acara perbaikan nilai | Bila periode input sudah ditutup, koreksi dari sanggahan memerlukan berita acara dari dosen, persetujuan program studi, dan verifikasi BAA. Use case ini memperluas («extend») UC-05. | Persetujuan berjenjang harus tercatat dan terhubung dengan nilai (CON-04, QA-02). |

![Gambar 2.1 Diagram use case layanan nilai](../diagram/gambar/04-usecase.png)

**Gambar 2.1 Diagram use case layanan nilai.** Driver: UC-01 sampai UC-09. Login tidak dimodelkan sebagai use case karena disediakan platform (CON-02). Relasi «include» berarah dari use case dasar ke use case yang disertakan. Relasi «extend» berarah dari UC-09 ke UC-05 pada titik perluasan "periode input ditutup".
