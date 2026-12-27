# 2.3 Kendala dan 2.4 Concern

## 2.3 Kendala

| ID | Kendala | Sumber | Dampak desain |
|---|---|---|---|
| CON-01 | Pengembangan terbatas pada layanan nilai dalam modul SIMAK yang sudah berjalan. | Ruang lingkup proyek *brownfield* dan observasi menu Nilai Matakuliah di [SIAKAD UMI](https://siakad.umi.ac.id/) pada 23 Desember 2026. | Rancangan menggunakan alur masuk yang tersedia dan mempertahankan akses ke Nilai Lengkap, Nilai KHS, Nilai Akhir, dan Nilai Transkrip tanpa merancang ulang modul lain. |
| CON-02 | Kemunculan mata kuliah di Nilai Lengkap belum cukup untuk menentukan apakah KHS periode tersebut sudah terbit. | Pada 23 Desember 2026, Nilai Lengkap menampilkan 9 mata kuliah ganjil 2026–2027, sedangkan pilihan tahun di KHS hanya sampai 2025–2026. | Sistem perlu memeriksa status publikasi KHS per periode. Jika status gagal dimuat, tampilkan pesan gangguan agar mahasiswa dapat membedakannya dari status “Belum diterbitkan” (QA-02). |

Penyebab perbedaan periode pada CON-02 belum terkonfirmasi. Aturan penerbitan KHS perlu divalidasi bersama pengelola akademik.

## 2.4 Concern

| ID | Concern | Jenis | Catatan |
|---|---|---|---|
| CRN-01 | Bagaimana menjaga akses KHS tetap cepat dan tersedia saat banyak mahasiswa mengaksesnya, sekaligus mencegah nilai lama tampil setelah koreksi? | Kinerja, ketersediaan, dan konsistensi data | Jika menggunakan *cache*, perbarui atau hapus salinan lama setelah publikasi atau koreksi. Targetnya, kedua laporan sesuai dengan data resmi dalam 60 detik, dengan waktu muat KHS p95 maksimal 3 detik untuk 100 pengguna serentak dan ketersediaan minimal 99,5% selama 30 hari (QA-01, QA-03, QA-04). |
| CRN-02 | Bagaimana menelusuri koreksi nilai ketika ada sanggahan tanpa membuka data mahasiswa kepada pihak yang tidak berwenang? | Keamanan dan ketertelusuran | Batasi akses mahasiswa pada laporan miliknya. Catat ID transaksi, petugas, waktu, alasan, serta referensi versi sebelum dan sesudah koreksi ke log audit paling lambat 5 detik setelah koreksi tersimpan. Batasi akses log kepada petugas berwenang dan hindari penyalinan nilai pribadi ke log (QA-05, QA-06). |

Target pada bagian 2.4 mengikuti usulan di bagian 2.2. Penggunaan *cache* dan log audit merupakan pilihan desain yang masih perlu dievaluasi. Observasi melalui akun mahasiswa belum mengungkap implementasi internal SIAKAD UMI.
