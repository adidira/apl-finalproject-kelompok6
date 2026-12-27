# 3.2 Catatan iterasi 2: Keamanan, audit, dan alur nilai

Tanggal: 25 Desember 2026 | Rujukan iterasi sebelumnya: Iterasi 1 (monolit modular berlapis, PenjagaAkses dan PencatatAudit, ADR-003).

## Langkah 2. Tujuan iterasi dan driver

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Membuat alur nilai aman, sah, dan tercatat, termasuk sanggahan dan koreksi |
| ID driver dan alasan | **QA-01, QA-02:** nilai pribadi dan dapat disanggah. **QA-04, QA-06:** hasil hitung benar dan bobot mudah diubah. **CON-03, CON-04:** pengesahan dan periode input. **UC-05, UC-09:** sanggahan masuk ke sistem. |

## Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| PenjagaAkses, PencatatAudit | Baru ditentukan tempatnya, belum ada aturan |
| LayananPenilaian, LayananSanggahan | Alur status, pengesahan, dan koreksi belum dirinci |
| KalkulatorNilai | Bobot komponen belum dipisahkan dari kode |

## Langkah 4. Konsep dan alternatif (minimal 2 per driver)

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| QA-01 | A. Tiap modul memeriksa sendiri | Modul mandiri | Aturan mudah berbeda | Tidak |
| | B. Satu PenjagaAkses (peran, pemilik, penugasan) | Seragam dan mudah diuji | Harus diuji ketat | **Ya** |
| QA-02 | A. Catat audit lewat antrean setelah simpan | Tidak menambah waktu simpan | Catatan bisa hilang atau terlambat | Tidak |
| | B. Simpan nilai dan log dalam satu transaksi | Tidak ada perubahan tanpa jejak | Simpan gagal bila log bermasalah | **Ya (ADR-001)** |
| CON-03, CON-04 | A. Percabangan `if` atas kolom status | Cepat dibuat | Aturan tersebar di banyak tempat | Tidak |
| | B. Pola State pada LembarNilai [11] | Aturan transisi terpusat | Kelas bertambah | **Ya** |
| QA-04, QA-06 | A. Rumus dan bobot ditulis di kode | Sederhana | Ubah bobot berarti rilis ulang | Tidak |
| | B. KalkulatorNilai terpisah dengan pola Strategy [11] | Teruji sendiri; bobot dari konfigurasi | Konfigurasi harus divalidasi | **Ya** |
| UC-05, UC-09 | A. Sanggahan tetap lewat chat atau tatap muka | Tidak perlu dibangun | Tidak ada jejak | Tidak |
| | B. Sanggahan di sistem, koreksi membuka status DalamKoreksi | Terlacak dari alasan sampai nilai baru | Alur bertambah | **Ya** |

**Rasional dan asumsi.** Keamanan dan jejak perubahan diutamakan daripada waktu simpan karena perubahan nilai jauh lebih jarang daripada pembacaan. Asumsi: nilai dan log audit berada pada basis data yang mendukung satu transaksi.

## Langkah 5. Elemen, tanggung jawab, antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| PenjagaAkses | Menolak bila peran, pemilik, atau penugasan tidak cocok | `periksaAkses(idPengguna, nim)` |
| LembarNilai + StatusLembar | Draf, Diajukan, Disahkan, Terbit, DalamKoreksi | `ajukan`, `tolak`, `sahkan(validator)`, `terbitkan`, `bukaKoreksi` |
| PencatatAudit | Log hanya tambah, satu transaksi dengan nilai | `catat(pelaku, aksi, nilaiLama, nilaiBaru, rujukan)` |
| LayananSanggahan | Sanggahan, keputusan dosen, berita acara | `ajukanSanggahan`, `putuskanSanggahan`, `catatBeritaAcara` |
| KalkulatorNilai + StrategiBobot | Nilai akhir, IP, IPK | `hitungNilaiAkhir(komponen, bobot)`, `hitungIPdanIPK(daftarNilai)` |

## Langkah 6. Sketsa dan keputusan

![Gambar 3.2 Sketsa iterasi 2](../diagram/sketsa-iterasi/iterasi-2.png)

**Gambar 3.2 Sketsa iterasi 2: alur pengesahan dan koreksi.**

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Otorisasi terpusat di PenjagaAkses | QA-01 | Satu matriks akses untuk semua jalur | ADR-003 |
| Log audit hanya tambah dalam transaksi yang sama | QA-02, CON-04 | Gagal log berarti perubahan dibatalkan | ADR-001 |
| Pola State pada LembarNilai | CON-03, CON-04, CRN-02 | Operasi tidak sah melempar TransisiTidakSahException | - |
| Pola Strategy pada KalkulatorNilai | QA-04, QA-06, CRN-05 | Bobot RPS dibaca dari konfigurasi | - |

## Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| QA-01 | Terpenuhi (desain) | PenjagaAkses; uji prototipe 40/40 | Peran resmi perlu dikonfirmasi kampus |
| QA-02 | Terpenuhi (desain) | ADR-001; uji prototipe | Log membesar; arsip berkala |
| CON-03, CON-04 | Terpenuhi (desain) | State machine (Gambar 4.9) | Jalur BAA setelah verifikasi adalah asumsi |
| QA-04 | Sebagian | Perhitungan teruji pada prototipe | Kemutakhiran cache dibahas di iterasi 3 |
| QA-06 | Terpenuhi (desain) | StrategiBobot; uji dua konfigurasi | Validasi total bobot 100 |

Kesimpulan iterasi: alur nilai kini terkendali oleh status, akses, dan log. Iterasi 3 menangani kinerja dan ketersediaan.
