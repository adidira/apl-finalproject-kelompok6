# 1.1 Latar belakang dan masalah utama

<!-- Penanggung jawab: Teguh. Hapus komentar ini sebelum dikumpulkan. -->

Layanan nilai SIAKAD UMI mengubah nilai yang diberikan dosen menjadi Kartu Hasil Studi (KHS) dan transkrip yang sah bagi mahasiswa. Layanan ini berada pada subsistem Academic Management (kelompok II-3) dan berjalan sebagai modul aplikasi web pada platform "Gamelan ERP Academic Support System", sesuai yang tercantum di kaki halaman SIAKAD [1]. Laporan ini melanjutkan Tugas Kelompok 1, yang menganalisis konteks, stakeholder, dan atribut kualitas layanan yang sama. Rancangan UTS untuk layanan KRS dalam subsistem yang sama dipakai sebagai pembanding gaya arsitektur pada Iterasi 1.

**Pengguna dan proses saat ini.** Ada empat kelompok pengguna yang terlibat dalam proses nilai.

1. **Dosen pengampu** menginput nilai lewat akun dosen di SIAKAD per mata kuliah dan kelas. Nilai direkap lebih dulu dari komponen penilaian (kehadiran, tugas, UTS, UAS, dan praktikum bila ada) sesuai bobot RPS, lalu diperiksa kembali sebelum diserahkan (R6).
2. **Program studi dan bagian akademik fakultas** mengawasi dan memvalidasi nilai sebelum nilai dianggap sah (R6).
3. **Mahasiswa** membuka menu Nilai Matakuliah yang berisi Nilai Lengkap, Nilai KHS, Nilai Akhir, dan Nilai Transkrip. KHS dipilih berdasarkan NPM/NIM, tahun akademik, dan semester [1].
4. **BAA** menerima koreksi nilai yang diajukan setelah periode input ditutup. Koreksi ini dimulai saat mahasiswa menghubungi dosen pengampu dengan alasan dan bukti. Dosen memeriksa ulang rekap nilai. Bila periode input masih terbuka, dosen mengoreksi nilai lewat sistem. Bila periode sudah ditutup, perubahan dikoordinasikan dengan program studi dan administrasi akademik fakultas, lalu diteruskan ke BAA dengan berita acara perbaikan nilai (R6).

Alur sanggahan ini berjalan di luar sistem. Menu Nilai Matakuliah tidak memuat fitur sanggahan [1].

**Masalah utama.** Layanan nilai lambat atau error tepat saat nilai baru terbit. Pada saat itu banyak mahasiswa membuka KHS bersamaan untuk melihat nilai dan IPK.

**Dampak.** Mahasiswa tidak dapat melihat nilai dan IPK pada saat paling dibutuhkan, misalnya untuk merencanakan KRS semester berikutnya. Saat nilai terbit, permintaan klarifikasi kepada dosen juga bertambah (R6). Pada SIAKAD versi lama, gangguan pernah berlangsung 1 sampai 3 hari (R3). Ada pula masalah turunan pada keandalan dan keterlacakan:

- Nilai yang belum muncul hanya ditunggu beberapa hari tanpa dilaporkan (R2).
- 5 dari 5 mahasiswa tidak tahu cara menyanggah nilai.
- Koreksi setelah periode ditutup berjalan lewat berita acara di luar sistem, sehingga jejak perubahannya tidak berada di tempat yang sama dengan nilai.

**Tabel 1.1 Bukti masalah utama**

| Sumber | Waktu | Metode | Temuan |
|---|---|---|---|
| Mahasiswa R1 sampai R5 | 1 Desember 2026 | Wawancara terstruktur, 5 pertanyaan (Lampiran B) | 4 dari 5 (R1, R3, R4, R5) pernah mengalami SIAKAD lambat atau error. R5 menyebut lambat setiap nilai baru terbit. R3 menyebut SIAKAD lama pernah error 1 sampai 3 hari dan berharap nilai tetap terbuka saat banyak pengguna masuk bersamaan. R2 sering menunggu nilai yang belum muncul selama beberapa hari. 5 dari 5 tidak tahu cara menyanggah nilai. |
| Dosen pengampu R6 | 2 Desember 2026 | Wawancara terstruktur, 3 pertanyaan (Lampiran B) | Ada lonjakan pengguna bersamaan saat nilai terbit, kemungkinan salah input, dosen terlambat menyerahkan nilai, dan banyak permintaan klarifikasi. Ada periode input yang dapat dibuka dan ditutup. Koreksi setelah periode ditutup memakai berita acara ke BAA. R6 tidak menyebut jumlah pengguna bersamaan. |
| Pengamatan SIAKAD dengan akun sendiri | 1 Desember 2026 | Membuka menu Nilai Matakuliah (Nilai Lengkap, KHS, Nilai Akhir, Transkrip) | Layanan berjalan di platform Gamelan ERP. KHS difilter per NPM, tahun akademik, dan semester. Tidak ada menu sanggahan nilai. R3 dan R4 menyebut ada tampilan SIAKAD baru di samping yang lama. |

**Fakta dan asumsi.** Temuan di atas adalah fakta dari 6 responden dan satu pengamatan. Sampelnya kecil, jadi belum mewakili seluruh mahasiswa UMI. Jumlah 2.000 mahasiswa yang membuka KHS bersamaan, yang dipakai pada skenario kinerja di BAB II, adalah **asumsi perancang** dari Tugas Kelompok 1, karena tidak ada responden yang menyebut angka. Angka ini perlu dikonfirmasi ke tim IT kampus.
