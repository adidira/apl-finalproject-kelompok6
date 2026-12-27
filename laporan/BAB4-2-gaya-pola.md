# 4.2 Gaya arsitektur dan pola desain

**Tabel 4.2 Gaya, pola arsitektur, dan pola desain**

| Tingkat | Pilihan | Elemen | Driver / alasan / konsekuensi |
|---|---|---|---|
| Gaya arsitektur | Monolit modular berlapis [8] | Presentasi, aplikasi, akses data | CON-01, CON-05, CRN-03. Satu unit deploy; seluruh aplikasi diskalakan bersama (ADR-003) |
| Pola arsitektur | Berlapis dengan jalur baca terpisah dan cache-aside | LayananKHS, CacheKHS, RepositoriNilai | QA-03, QA-04. Baca cepat; cache harus dihapus saat nilai berubah (ADR-002) |
| Pola desain 1 | State [11] | LembarNilai, StatusLembar | CON-03, CON-04, CRN-02. Aturan transisi terpusat; lima kelas status |
| Pola desain 2 | Observer [11] | PenerbitEventNilai, IPendengarNilai | QA-04, CRN-03. Penerbit tidak mengenal cache atau email; urutan pendengar tidak dijamin |
| Pola desain 3 | Strategy [11] | KalkulatorNilai, StrategiBobot | QA-06, CRN-05. Bobot dapat diganti; konfigurasi harus divalidasi |

## Gaya dan pola arsitektur

![Gambar 4.11 Gaya monolit modular berlapis](../diagram/gambar/12-gaya-arsitektur.png)

**Gambar 4.11 Gaya monolit modular berlapis.** Panah menunjukkan arah dependensi yang diizinkan: hanya ke lapisan di bawahnya.

![Gambar 4.12 Pola jalur baca dan jalur tulis](../diagram/gambar/13-pola-arsitektur.png)

**Gambar 4.12 Jalur tulis dan jalur baca dengan cache-aside.** Jalur baca mencoba cache lebih dulu; jalur tulis menghapus entri setelah nilai terbit.

## Pola desain 1: State

![Gambar 4.13 Pola State pada LembarNilai](../diagram/gambar/14-pola-state.png)

**Gambar 4.13 Diagram kelas pola State.** LembarNilai meneruskan operasi ke objek status aktif. StatusDiajukan hanya menerima `tolak` dan `sahkan`; operasi lain melempar TransisiTidakSahException. Perpindahan status dicatat PencatatAudit.

## Pola desain 2: Observer

![Gambar 4.14 Pola Observer pada event nilai](../diagram/gambar/15-pola-observer.png)

**Gambar 4.14 Diagram kelas pola Observer.** Setelah nilai terbit atau dikoreksi, PenerbitEventNilai memanggil operasi `tangani` pada setiap IPendengarNilai. PembaruCacheKHS menghapus entri KHS dan Notifikasi mengirim email. PencatatAudit bukan pendengar karena harus berada dalam transaksi yang sama.

## Pola desain 3: Strategy

![Gambar 4.15 Pola Strategy pada KalkulatorNilai](../diagram/gambar/16-pola-strategy.png)

**Gambar 4.15 Diagram kelas pola Strategy.** KalkulatorNilai menghitung nilai akhir lewat antarmuka StrategiBobot, dengan dua implementasi: BobotRPSKonfigurasi dan BobotStandarProdi. Komponen nilai yang tampak pada halaman Nilai Lengkap SIAKAD (aktivitas partisipatif, hasil proyek, tugas, quiz) menunjukkan perlunya bobot yang dapat diatur.
