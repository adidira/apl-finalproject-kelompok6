# 2.2 Skenario atribut kualitas dan utility tree

Pada 23 Desember 2026, observasi melalui akun mahasiswa di [SIAKAD UMI](https://siakad.umi.ac.id/) menunjukkan bahwa Nilai Lengkap memuat 9 mata kuliah semester ganjil 2026–2027, sedangkan pilihan tahun di Kartu Hasil Studi (KHS) baru sampai 2025–2026. Penyebab perbedaan ini belum terkonfirmasi. Desain perlu menjelaskan status KHS setiap periode dan menjaga kesesuaian data yang sudah diterbitkan.

Untuk tahun akademik 2025–2026, seluruh kode mata kuliah yang diperiksa cocok antara KHS dan Nilai Lengkap, yaitu 7 pada semester ganjil dan 9 pada semester genap. Pemeriksaan tersebut hanya mencakup kode mata kuliah. Kesesuaian nilai akhir dan indeks masih perlu diuji.

**Dasar penilaian.** Enam skenario berikut merupakan usulan desain. Angka target dan prioritas perlu divalidasi bersama pengelola akademik dan tim TI. Pengujian beban, hak akses lintas akun, serta koreksi nilai direncanakan di lingkungan uji yang disetujui dengan data fiktif.

## QA-01 — Konsistensi data

**Sumber target/asumsi** — Observasi menunjukkan kesesuaian 16 kode mata kuliah. Tim perlu menguji kesesuaian nilai setelah publikasi dan koreksi. Batas 60 detik merupakan usulan desain.

| Aspek | Isian |
|---|---|
| Sumber | Petugas akademik yang berwenang dalam rancangan layanan. |
| Stimulus | Petugas menerbitkan nilai atau mengesahkan koreksi pada periode yang sudah terbuka di kedua laporan. |
| Artefak | Data publikasi, Nilai Lengkap, KHS, dan cache laporan jika digunakan. |
| Lingkungan | Layanan beroperasi normal. Mahasiswa sudah membuka laporan sebelum perubahan. |
| Respons | Sistem memperbarui kedua laporan sesuai versi publikasi terbaru ketika mahasiswa memuat ulang halaman. |
| Ukuran respons | Dalam waktu maksimal 60 detik sejak publikasi, 100% mata kuliah yang wajib tampil memiliki kode, nilai akhir, dan indeks yang sesuai dengan data acuan di kedua laporan. Tidak ada baris hilang atau ganda. |

**Metode pengukuran** — Catat waktu publikasi pada data uji. Muat ulang kedua laporan setiap 5 detik selama satu menit. Cocokkan setiap baris berdasarkan mahasiswa, periode, dan kode mata kuliah dengan versi yang diterbitkan. Catat waktu pertama saat seluruh baris sesuai dan pastikan tetap sesuai pada detik ke-60.

## QA-02 — Kemudahan penggunaan

**Sumber target/asumsi** — Perbedaan periode yang terlihat pada Nilai Lengkap dan KHS menjadi dasar skenario. Jumlah peserta dan batas waktu merupakan usulan untuk uji kegunaan.

| Aspek | Isian |
|---|---|
| Sumber | Mahasiswa. |
| Stimulus | Mahasiswa mencari KHS semester yang sudah muncul di Nilai Lengkap. |
| Artefak | Pemilih periode, pesan status, dan petunjuk pada halaman KHS. |
| Lingkungan | Mahasiswa sudah masuk. Dalam data uji, KHS periode tersebut belum diterbitkan. |
| Respons | Sistem menampilkan periode beserta status “Belum diterbitkan” dan menjelaskan tindakan yang dapat dilakukan mahasiswa. Jika status gagal dimuat, sistem menampilkan pesan gangguan yang berbeda. |
| Ukuran respons | Sedikitnya 9 dari 10 peserta dapat menyebutkan status yang benar dan langkah berikutnya dalam waktu maksimal 30 detik tanpa bantuan. |

**Metode pengukuran** — Berikan tugas yang sama kepada 10 peserta. Mulai pencatatan saat halaman KHS tampil. Hentikan saat peserta menjelaskan status dan langkah berikutnya. Cocokkan jawaban dengan kondisi data uji dan catat jumlah peserta yang memenuhi kedua syarat.

## QA-03 — Kinerja

**Sumber target/asumsi** — Asumsi beban pengujian saat publikasi nilai. Jumlah 100 pengguna dan batas 3 detik belum divalidasi dengan statistik penggunaan kampus.

| Aspek | Isian |
|---|---|
| Sumber | Mahasiswa yang mengakses KHS secara bersamaan. |
| Stimulus | Mahasiswa memilih semester atau menekan tombol Refresh. |
| Artefak | Halaman KHS, layanan pembacaan nilai, dan sumber data laporan. |
| Lingkungan | Lingkungan uji dengan 100 pengguna virtual aktif bersamaan selama 15 menit. Data semester uji sudah terbit. |
| Respons | Sistem menampilkan seluruh baris mata kuliah, total, dan IPS untuk periode yang dipilih. |
| Ukuran respons | Sedikitnya 95% permintaan menampilkan KHS lengkap dalam waktu maksimal 3 detik (p95 ≤ 3 detik). |

**Metode pengukuran** — Ukur waktu dari pemilihan semester atau klik Refresh hingga isi laporan untuk periode yang diminta selesai tampil. Hitung persentase permintaan lengkap dalam 3 detik dari seluruh percobaan. Masukkan respons gagal dan tidak lengkap sebagai percobaan yang melampaui batas.

## QA-04 — Ketersediaan

**Sumber target/asumsi** — Target ketersediaan bulanan yang diusulkan untuk layanan nilai. Belum terdapat catatan pemantauan selama 30 hari.

| Aspek | Isian |
|---|---|
| Sumber | Pemantau layanan yang mewakili mahasiswa dengan sesi valid. |
| Stimulus | Pemantau meminta satu KHS yang sudah terbit setiap menit. |
| Artefak | Jalur akses layanan KHS dari antarmuka hingga sumber data. |
| Lingkungan | Pemantauan berlangsung 24 jam sehari selama 30 hari berturut-turut, termasuk saat pemeliharaan. |
| Respons | Sistem menyajikan KHS untuk periode yang benar beserta seluruh data acuan dalam batas waktu pemeriksaan. |
| Ukuran respons | Sekurangnya 99,5% dari 43.200 pemeriksaan berhasil. Maksimal 216 pemeriksaan gagal atau terlewat. |

**Metode pengukuran** — Gunakan akun uji dan laporan acuan. Tandai pemeriksaan berhasil jika isi sesuai dan tampil dalam 10 detik. Hitung ketersediaan dengan rumus (jumlah pemeriksaan berhasil ÷ 43.200) × 100%. Batas 10 detik menentukan ketersediaan, sedangkan QA-03 mengukur kecepatan saat beban tinggi.

## QA-05 — Keamanan

**Sumber target/asumsi** — Usulan aturan akses untuk menjaga kerahasiaan nilai. Simulasi awal hanya menggunakan satu akun mahasiswa.

| Aspek | Isian |
|---|---|
| Sumber | Mahasiswa dengan sesi aktif. |
| Stimulus | Mahasiswa meminta laporan miliknya atau laporan milik mahasiswa lain dalam skenario uji hak akses. |
| Artefak | Pemeriksaan hak akses pada Nilai Lengkap, Nilai KHS, Nilai Akhir, dan Nilai Transkrip. |
| Lingkungan | Lingkungan uji terisolasi dengan dua akun mahasiswa fiktif dan data nilai yang berbeda. |
| Respons | Sistem menampilkan laporan milik pengguna aktif dan menolak permintaan atas laporan mahasiswa lain tanpa menampilkan data pribadi. |
| Ukuran respons | Seluruh 20 permintaan tanpa hak ditolak tanpa kebocoran data. Seluruh 20 permintaan atas laporan sendiri berhasil. |

**Metode pengukuran** — Gunakan matriks uji izin dengan lima kasus yang diizinkan dan lima kasus yang ditolak untuk setiap jenis laporan. Bandingkan hasil dengan hak akses yang ditetapkan. Catat jumlah keputusan yang benar untuk kedua kelompok secara terpisah.

## QA-06 — Ketertelusuran

**Sumber target/asumsi** — Usulan kebutuhan audit untuk menelusuri perubahan nilai ketika terjadi sanggahan. Mekanisme audit internal SIAKAD belum diverifikasi.

| Aspek | Isian |
|---|---|
| Sumber | Petugas akademik yang berwenang dalam rancangan layanan. |
| Stimulus | Petugas menyimpan koreksi atas nilai yang sudah diterbitkan. |
| Artefak | Layanan koreksi nilai dan log audit. |
| Lingkungan | Lingkungan uji dengan 20 koreksi yang berhasil disimpan pada data fiktif. |
| Respons | Sistem mencatat identitas petugas, waktu, referensi data, versi sebelum dan sesudah perubahan, serta alasan koreksi. |
| Ukuran respons | Setiap koreksi memiliki tepat satu catatan audit lengkap dalam waktu maksimal 5 detik. Sebanyak 20 dari 20 koreksi dapat ditelusuri. |

**Metode pengukuran** — Cocokkan ID transaksi koreksi dengan catatan audit. Periksa kelengkapan kolom, selisih waktu, serta kemungkinan catatan hilang atau ganda. Gunakan referensi versi tanpa menyalin nilai pribadi ke dalam log.

## Utility tree

Diagram dibaca dari kiri ke kanan, mulai dari layanan nilai, atribut kualitas, penyempurnaan, hingga skenario terukur. Huruf pertama menunjukkan tingkat kepentingan bagi pengguna dan huruf kedua menunjukkan tingkat kesulitan teknis. Skala yang digunakan adalah tinggi (T), sedang (S), dan rendah (R).

![Utility tree layanan nilai SIAKAD UMI dengan enam skenario dan prioritasnya](diagram/utility-tree.png)

| Atribut | Penyempurnaan | ID QA | Penting / sulit | Alasan |
|---|---|---|---|---|
| Konsistensi data | Kesesuaian nilai antarlaporan | QA-01 | T / T | Perbedaan nilai dapat menyesatkan mahasiswa. Kedua laporan harus menampilkan versi publikasi yang sama, termasuk setelah koreksi. |
| Kemudahan penggunaan | Kejelasan status KHS | QA-02 | T / S | Mahasiswa perlu memahami mengapa KHS belum tersedia. Tampilan harus mengikuti status publikasi dari pengelola akademik. |
| Kinerja | Waktu muat KHS | QA-03 | T / T | Akses serentak saat publikasi dapat memperlambat pemuatan. Optimasi pembacaan harus tetap menjaga kemutakhiran nilai. |
| Ketersediaan | Akses ke laporan nilai | QA-04 | T / T | Gangguan dapat menghambat akses banyak mahasiswa. Pemulihan melibatkan layanan laporan dan sumber datanya. |
| Keamanan | Pembatasan akses per mahasiswa | QA-05 | T / S | Nilai bersifat pribadi. Sistem perlu memeriksa kepemilikan data secara konsisten pada setiap jenis laporan. |
| Ketertelusuran | Pencatatan koreksi nilai | QA-06 | S / S | Riwayat diperlukan ketika terjadi sanggahan. Pencatatan perlu mengikuti setiap koreksi tanpa menyalin nilai ke log. |

**Prioritas desain.** QA-01 menjadi titik awal untuk menetapkan data acuan dan aturan penerbitan. QA-02 melengkapinya dengan menjelaskan status tiap periode kepada mahasiswa. QA-03 dan QA-04 perlu dipertimbangkan saat memilih cara menyimpan dan memuat ulang laporan. Jika menggunakan cache, sistem harus memperbarui atau menghapus salinan lama setelah koreksi agar tetap memenuhi batas waktu QA-01.

