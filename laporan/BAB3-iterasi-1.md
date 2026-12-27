# 3.2 Catatan iterasi 1: Struktur keseluruhan

**Tanggal penyusunan** 23 Desember 2026  
**Rujukan iterasi sebelumnya** Tidak ada karena ini iterasi pertama. Acuan awal berasal dari daftar driver pada bagian 2.5 dan peta iterasi pada bagian 3.1.

**Status dokumen** Draf rancangan untuk ditinjau kelompok. Nama komponen dan kontrak di bawah menggambarkan usulan desain. ID FR-KHS masih menunggu penyelarasan dengan kebutuhan fungsional pada bagian 2.1.

## Langkah 2. Tujuan iterasi dan driver

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Menetapkan struktur layanan nilai agar mahasiswa dapat memilih periode, mengetahui status Kartu Hasil Studi (KHS), dan membaca laporan resmi setelah diterbitkan. |
| ID driver dan alasan | **FR-KHS** menentukan alur utama mahasiswa. **CON-01** membatasi perubahan pada layanan nilai dan menjaga akses melalui SIMAK. **CON-02** mengharuskan layanan memeriksa status publikasi KHS untuk periode yang diminta. |

**Dasar observasi.** Pada 23 Desember 2026, akun mahasiswa di [SIAKAD UMI](https://siakad.umi.ac.id/) menampilkan sembilan mata kuliah semester ganjil 2026–2027 pada Nilai Lengkap. Pilihan tahun pada Nilai KHS hanya sampai 2025–2026. Penyebab perbedaan tersebut belum diketahui. Karena itu, rancangan memisahkan pemeriksaan status publikasi dari pembacaan nilai.

## Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| Modul SIMAK | Mahasiswa sudah mengakses empat laporan dari menu Nilai Matakuliah. Perubahan alur KHS perlu mempertahankan sesi dan akses ke tiga laporan lainnya. |
| Antarmuka KHS | Mahasiswa memilih tahun akademik dan semester. Jika suatu periode tidak muncul, mahasiswa memerlukan penjelasan tentang ketersediaan laporannya. |
| Layanan KHS | Rancangan membutuhkan satu tempat untuk memeriksa identitas, periode, dan status sebelum mengambil isi laporan. |
| Sumber status publikasi dan nilai resmi | Antarmuka mahasiswa tidak memperlihatkan aturan internal penerbitan KHS. Rancangan perlu menentukan data apa yang harus disediakan pengelola akademik agar status dan versi laporan dapat diperiksa. |

## Langkah 4. Konsep dan alternatif (minimal 2 per driver)

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| FR-KHS | A. Halaman KHS yang mengatur sendiri pengambilan status dan nilai. | Sedikit komponen untuk prototipe awal. | Setiap tampilan perlu menerapkan kembali aturan publikasi. Perubahan antarmuka dapat mengubah perilaku laporan. | Tidak |
| FR-KHS | B. Antarmuka mengirim periode ke layanan KHS yang mengatur pemeriksaan dan pembacaan data. | Aturan dapat diuji terpisah dari tampilan dan digunakan kembali. | Tim perlu mendefinisikan kontrak permintaan, respons, dan kondisi gagal. | **Ya** |
| CON-01 | A. Sempurnakan halaman KHS di dalam SIMAK dengan mempertahankan menu dan sesi yang ada. | Mahasiswa menggunakan alur masuk yang sudah dikenal. Dampak perubahan terbatas pada KHS. | Integrasi bergantung pada mekanisme sesi dan aturan navigasi SIMAK. | **Ya** |
| CON-01 | B. Gunakan aplikasi laporan terpisah yang dibuka dari SIMAK melalui akses masuk tunggal. | Aplikasi laporan dapat dirilis secara mandiri. | Memerlukan integrasi identitas lintas aplikasi dan pengelolaan layanan tambahan. | Tidak |
| CON-02 | A. Salin daftar periode yang sudah diterbitkan melalui sinkronisasi terjadwal dari sumber resmi. | Daftar masih dapat dibaca saat sumber utama terganggu. | Salinan berisiko tertinggal ketika status berubah setelah sinkronisasi terakhir. | Tidak |
| CON-02 | B. Periksa status dan referensi versi langsung pada sumber resmi setiap kali mahasiswa meminta KHS. | Status mengikuti keputusan publikasi terbaru dan gangguan dapat dilaporkan secara terpisah. | Waktu respons dan ketersediaan bergantung pada sumber resmi. | **Ya** |

**Rasional dan asumsi.** Draf ini mengusulkan pemisahan tanggung jawab antarmuka, layanan, dan akses data di dalam SIMAK. Pilihan ini menjaga alur mahasiswa sekaligus memusatkan aturan penerbitan. Ketiga bagian dapat berada dalam aplikasi yang sama. Rancangan mengasumsikan identitas mahasiswa tersedia dari sesi aktif dan pengelola dapat menyediakan daftar periode yang berlaku, status publikasi, serta referensi versi resmi. Bentuk sumber data dan kewenangan penerbitan perlu dikonfirmasi.

## Langkah 5. Elemen, tanggung jawab, antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| Menu Nilai Matakuliah | Mempertahankan empat jalur akses dari SIMAK. | Nilai Lengkap, Nilai KHS, Nilai Akhir, dan Nilai Transkrip tetap dapat dipilih. |
| Sesi mahasiswa | Menentukan identitas pengguna aktif. | `identitasAktif()` mengembalikan ID mahasiswa dari sesi yang valid. Jika sesi kedaluwarsa, layanan menghentikan permintaan dan meminta pengguna masuk kembali. |
| Antarmuka KHS | Menampilkan periode, menerima pilihan, dan menyajikan hasil. | `daftarPeriode()` menyediakan periode akademik yang berlaku bagi mahasiswa. Pengguna memilih tahun dan semester tanpa mengirim identitas mahasiswa lain. |
| Layanan KHS | Memvalidasi periode dan mengatur urutan pemeriksaan status serta pembacaan nilai. | `lihatKHS(tahun, semester)` menghasilkan laporan resmi, pesan belum terbit, atau pesan gangguan. Identitas berasal dari sesi. |
| Pembaca status publikasi | Memeriksa status pada sumber yang ditetapkan pengelola. | `cekPublikasi(idMahasiswa, periode)` memberikan status terbit beserta referensi versi, status belum terbit, atau hasil pemeriksaan gagal. |
| Pembaca nilai resmi | Mengambil laporan sesuai mahasiswa, periode, dan versi yang diterbitkan. | `bacaKHS(idMahasiswa, periode, versi)` memberikan daftar mata kuliah, SKS, nilai, indeks, total SKS, dan IPS. Jika versi tidak sesuai, layanan menahan laporan dan menawarkan pemuatan ulang. |

### Aturan tampilan KHS

| Kondisi | Respons kepada mahasiswa |
|---|---|
| Status terbit dan versi sesuai | Tampilkan KHS resmi untuk periode pilihan beserta total SKS dan IPS. |
| Sumber resmi menyatakan belum terbit | Tampilkan “KHS periode ini belum diterbitkan. Silakan periksa kembali nanti.” |
| Status tidak dapat diperiksa | Tampilkan “Status KHS belum dapat dimuat. Coba lagi.” Pertahankan pilihan periode dan sediakan tombol **Coba lagi**. |
| Status terbit tetapi data tidak tersedia atau versinya berbeda | Jangan tampilkan nilai dari versi lain. Tampilkan “KHS belum dapat dimuat. Muat ulang untuk mendapatkan versi terbaru.” |

## Langkah 6. Sketsa dan keputusan

### A. Diagram konteks

![Interaksi mahasiswa dengan layanan nilai, sesi SIMAK, dan sumber akademik](diagram/sketsa-iterasi/konteks-layanan-nilai.png)

### B. Diagram use case

![Mahasiswa memilih salah satu dari empat laporan. Akses KHS mencakup pemilihan periode dan pemeriksaan status.](diagram/sketsa-iterasi/use-case-mahasiswa.png)

### C. Sketsa struktur keseluruhan

![Layanan KHS memeriksa sesi dan status publikasi sebelum mengambil nilai resmi](diagram/sketsa-iterasi/struktur-iterasi-1.png)

Nomor pada panah menunjukkan urutan permintaan. Langkah kelima hanya berlangsung jika sumber resmi menyatakan KHS telah terbit. Saat mahasiswa memuat ulang laporan, layanan memeriksa kembali status dan referensi versinya.

### D. Keputusan arsitektur

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Pisahkan antarmuka, logika layanan, dan pembaca data di modul KHS. | FR-KHS | Aturan publikasi dapat diuji tanpa bergantung pada tampilan. Pemisahan ini menjadi dasar usulan arsitektur berlapis untuk layanan nilai. | ADR-I1-01 |
| Pertahankan sesi dan navigasi Nilai Matakuliah di SIMAK. | CON-01 | Mengurangi perubahan bagi mahasiswa. Tim perlu memastikan kontrak sesi mendukung integrasi tersebut. | ADR-I1-02 |
| Gunakan pembaca status publikasi sebelum membaca versi resmi KHS. | CON-02 | Status diambil dari sumber berwenang. Ketersediaan dan waktu respons sumber tersebut menjadi perhatian pada iterasi 2. | ADR-I1-03 |

ID ADR di atas merupakan penanda lokal untuk usulan keputusan iterasi 1. Kelompok dapat memetakannya ke nomor ADR pada repositori saat menyetujui keputusan.

## Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| FR-KHS | Selesai ditangani | Diagram use case, kontrak `lihatKHS`, dan aturan tampilan mencakup pemilihan periode, pemeriksaan status, dan penyajian laporan resmi. | Selaraskan ID dengan bagian 2.1. Uji pemahaman mahasiswa terhadap pesan status pada QA-02. |
| CON-01 | Sebagian | Diagram konteks dan ADR-I1-02 mempertahankan akses dari SIMAK serta keempat menu laporan. Kontrak sesi aktual belum tersedia untuk diperiksa. | Konfirmasi mekanisme sesi dengan tim TI dan periksa bahwa keempat jalur laporan tetap berfungsi setelah integrasi. |
| CON-02 | Sebagian | ADR-I1-03 dan aturan tampilan membedakan status belum terbit dari kegagalan pemuatan. Sumber status dan aturan publikasi resmi belum dikonfirmasi. | Validasi sumber, pihak yang berwenang, dan cara mengenali versi KHS yang sah bersama pengelola akademik. |

Status menunjukkan cakupan keputusan pada draf desain. Pengujian sistem aktual dan bukti pemenuhan target kualitas dicatat terpisah pada T28.

**Kesimpulan iterasi.** Iterasi pertama menetapkan alur KHS melalui SIMAK dan menempatkan pemeriksaan status publikasi sebelum pembacaan nilai. Dua hal yang masih perlu dikonfirmasi adalah mekanisme sesi dan sumber status resmi. Iterasi 2 akan menilai konsistensi data, kejelasan pesan, waktu muat, ketersediaan, dan penggunaan *cache*. Iterasi 3 akan merinci hak akses serta audit perubahan nilai.
