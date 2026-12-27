# 2.2 Skenario atribut kualitas dan utility tree

Atribut mengacu pada ISO/IEC 25010 [7] dan setiap skenario ditulis dalam enam bagian [6]. Seluruh angka adalah **target desain**, bukan hasil pengukuran SIAKAD. Angka 2.000 pengguna serentak adalah asumsi perancang karena wawancara hanya menyebut adanya lonjakan (R6). Observasi 23 Desember 2026 pada satu akun mahasiswa menunjukkan Nilai Lengkap memuat 9 mata kuliah semester ganjil 2026-2027, sedangkan pilihan tahun KHS baru sampai 2025-2026. Karena itu status terbit perlu ditentukan per periode.

**Tabel 2.2a Skenario QA-01 sampai QA-03**

| Bagian | QA-01 Keamanan | QA-02 Ketertelusuran (audit) | QA-03 Kinerja |
|---|---|---|---|
| Sumber | Mahasiswa yang sudah masuk | Dosen, validator, atau BAA | 2.000 mahasiswa (asumsi) |
| Stimulus | Meminta nilai milik mahasiswa lain | Menambah, mengubah, atau mengesahkan nilai | Membuka KHS bersamaan |
| Artefak | PenjagaAkses, LayananKHS | PencatatAudit, Log Audit | LayananKHS, CacheKHS |
| Lingkungan | Operasi normal | Operasi normal dan koreksi | Sesaat setelah nilai terbit |
| Respons | Permintaan ditolak tanpa data | Pelaku, waktu, nilai lama dan baru dicatat | KHS lengkap ditampilkan |
| Ukuran | 100% akses silang ditolak | 100% perubahan tercatat | p95 kurang dari 3 detik |
| Metode uji | 20 akses sendiri dan 20 akses silang dengan akun uji | Cocokkan 20 perubahan dengan isi log; gagalkan log | Uji beban di lingkungan uji dengan data fiktif |

**Tabel 2.2b Skenario QA-04 sampai QA-06**

| Bagian | QA-04 Kebenaran IP/IPK | QA-05 Ketersediaan | QA-06 Kemudahan perubahan |
|---|---|---|---|
| Sumber | Sistem atau dosen (koreksi) | Kerusakan perangkat | Kebijakan akademik |
| Stimulus | Nilai terbit atau dikoreksi | Satu server aplikasi mati | Bobot komponen RPS berubah |
| Artefak | KalkulatorNilai, CacheKHS | Server aplikasi, load balancer | KalkulatorNilai, StrategiBobot |
| Lingkungan | Operasi normal | Periode terbit nilai | Waktu pemeliharaan |
| Respons | IP/IPK benar dan KHS diperbarui | Permintaan dialihkan ke server lain | Bobot diubah lewat konfigurasi |
| Ukuran | 20 dari 20 kasus benar; koreksi tampil paling lambat 5 menit | Layanan pulih kurang dari 60 detik | Tanpa mengubah kode program |
| Metode uji | 20 kasus hitung manual; koreksi lalu muat ulang KHS | Matikan satu server di lingkungan uji | Ganti konfigurasi, bandingkan hasil |

## Utility tree

![Gambar 2.1 Utility tree layanan nilai](../diagram/gambar/02-utility-tree.png)

**Gambar 2.1 Utility tree layanan nilai.** Pasangan huruf menyatakan kepentingan bisnis dan kesulitan teknis (H = tinggi, M = sedang, L = rendah). Skenario (H,H) menjadi ASR utama.

**Tabel 2.3 Prioritas skenario**

| ID | Penting, sulit | Alasan |
|---|---|---|
| QA-01 | H, H | Nilai bersifat pribadi; pemeriksaan harus konsisten pada setiap jalur baca. |
| QA-02 | H, M | Dibutuhkan saat sanggahan; teknik log tambah saja sudah mapan. |
| QA-03 | H, H | Keluhan utama mahasiswa; lonjakan terjadi bersamaan. |
| QA-04 | H, M | Kesalahan IP berdampak pada studi; cache dapat membuat data usang. |
| QA-05 | H, M | Gangguan terjadi justru saat nilai paling dibutuhkan. |
| QA-06 | M, L | Bobot RPS berbeda antar mata kuliah, tetapi jarang berubah. |
