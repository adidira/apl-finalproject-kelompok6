# 5.1 Evaluasi arsitektur (ATAM)

**Tabel 5.1 Rencana evaluasi**

| Aspek | Isian |
|---|---|
| Metode dan alasan | ATAM yang disederhanakan [6]: menilai skenario prioritas, titik sensitivitas, trade-off, dan risiko. Dipilih karena fokusnya pada atribut kualitas. |
| Ruang lingkup | QA-01 sampai QA-06 dan keputusan ADR-001, ADR-002, ADR-003 |
| Peserta / tanggal | Muhammad Teguh Adiguna Arif (perancang, penilaian mandiri), 27 Desember 2026 |
| Artefak desain | Utility tree, views BAB IV, ADR, prototipe logika di `bukti-evaluasi/prototipe` |

## Analisis skenario

**Tabel 5.2 Analisis skenario prioritas**

| Skenario | Pendekatan | Sensitivitas / trade-off | Risiko / non-risiko |
|---|---|---|---|
| QA-01 | PenjagaAkses pada setiap permintaan | S: kebenaran aturan pemilik data | Risiko: jalur baru yang melewati penjaga. Mitigasi: uji akses silang tiap rilis |
| QA-02 | Log dan nilai satu transaksi (ADR-001) | T: audit lengkap, tetapi simpan gagal bila log bermasalah | Non-risiko pada beban tulis rendah. Risiko: log membesar |
| QA-03 | Cache-aside, dua server (ADR-002) | S: rasio cache hit dan TTL. T: cepat tetapi data bisa usang | Risiko: saat awal terbit cache masih kosong sehingga basis data tetap melonjak |
| QA-04 | Hapus cache lewat event; kalkulator terpisah | T: kebenaran melawan kinerja | Risiko: event gagal; dibatasi TTL 5 menit |
| QA-05 | Load balancer dan health check | S: interval health check | Risiko: server data dan cache masih tunggal |
| QA-06 | Strategy dan konfigurasi | S: validasi konfigurasi bobot | Non-risiko untuk perubahan bobot |

## Bukti dan hasil

Prototipe adalah kode Python di memori dengan data fiktif. Hasilnya membuktikan **logika desain**, bukan perilaku SIAKAD. Berkas hasil: `bukti-evaluasi/prototipe/hasil-uji.txt`.

**Tabel 5.3 Bukti per skenario**

| ID | Target | Metode dan bukti | Hasil / status | Tindak lanjut |
|---|---|---|---|---|
| QA-01 | 100% akses silang ditolak | Prototipe | 20/20 sendiri berhasil, 20/20 silang ditolak | Uji ulang pada sistem nyata |
| QA-02 | 100% perubahan tercatat | Prototipe | 23/23 tercatat; log gagal membatalkan perubahan | Uji dengan transaksi basis data |
| QA-03 | p95 kurang dari 3 detik | Penalaran desain dan rencana uji beban | **Belum diuji** | Uji beban 2.000 pengguna virtual |
| QA-04 | 20/20 benar; koreksi paling lambat 5 menit | Prototipe | 20/20 benar; koreksi tampil setelah cache dihapus | Uji TTL saat penghapusan gagal |
| QA-05 | Pulih kurang dari 60 detik | Penalaran desain | **Belum diuji** | Matikan satu server di lingkungan uji |
| QA-06 | Tanpa ubah kode | Prototipe | 2/2 konfigurasi sesuai | Validasi konfigurasi di antarmuka |

**Keterbatasan evaluasi.** Dinilai oleh perancang sendiri tanpa BAA, prodi, atau tim IT kampus. Prototipe tidak menguji jaringan, basis data, beban, atau kegagalan server.
