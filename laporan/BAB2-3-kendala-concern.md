# 2.3 Kendala dan 2.4 Concern

## 2.3 Kendala

**Tabel 2.4 Kendala**

| ID | Kendala | Sumber | Dampak desain |
|---|---|---|---|
| CON-01 | Layanan berjalan di platform Gamelan ERP | Observasi SIAKAD [1] | Tidak membangun ulang platform; modul mengikuti cara kerjanya |
| CON-02 | Login dan sesi memakai platform | Observasi SIAKAD [1] | Autentikasi tidak dirancang ulang; otorisasi tetap diperiksa |
| CON-03 | Nilai disahkan prodi atau akademik fakultas sebelum terbit | R6 | Status terbit hanya dicapai lewat pengesahan |
| CON-04 | Ada periode input; setelah ditutup koreksi lewat berita acara ke BAA | R6 | Alur koreksi bercabang menurut periode |
| CON-05 | Tim IT kampus kecil | Asumsi perancang | Jumlah unit yang dioperasikan sesedikit mungkin |
| CON-06 | Data nilai tetap berada di kampus | Asumsi perancang | Cloud privat kampus |

## 2.4 Concern

**Tabel 2.5 Concern arsitektural**

| ID | Concern | Jenis | Catatan |
|---|---|---|---|
| CRN-01 | Logging dan pemantauan | Operasi | Health check, waktu respons KHS, rasio cache hit |
| CRN-02 | Penanganan kesalahan | Umum | Transisi tidak sah dan akses tanpa hak ditolak dengan pesan jelas |
| CRN-03 | Modularitas | Internal | Modul per kapabilitas dengan aturan dependensi |
| CRN-04 | Deploy dan konfigurasi | Operasi | Server disamakan konfigurasinya; pembaruan bergiliran |
| CRN-05 | Kemudahan uji perhitungan IP/IPK | Internal | Perhitungan dipisah dari basis data |
