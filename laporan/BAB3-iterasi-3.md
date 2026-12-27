# 3.2 Catatan iterasi 3: Kinerja dan ketersediaan saat nilai terbit

Tanggal: 26 Desember 2026 | Rujukan iterasi sebelumnya: Iterasi 1 (struktur, ADR-003) dan iterasi 2 (alur nilai, ADR-001).

## Langkah 2. Tujuan iterasi dan driver

| Aspek | Isian |
|---|---|
| Tujuan iterasi | Menjaga KHS tetap cepat dan tersedia saat nilai terbit tanpa menampilkan nilai usang |
| ID driver dan alasan | **QA-03, QA-05:** keluhan utama mahasiswa. **QA-04:** cache tidak boleh membuat nilai salah. **CRN-01, CRN-04:** dua server harus dapat dipantau dan diperbarui. |

## Langkah 3. Elemen yang disempurnakan

| Elemen | Kondisi awal / alasan dipilih |
|---|---|
| LayananKHS | Membaca langsung dari basis data; titik lonjakan |
| Penempatan pada node | Belum ditentukan; satu server menjadi titik gagal |

## Langkah 4. Konsep dan alternatif (minimal 2 per driver)

| Driver | Alternatif | Kelebihan | Kekurangan | Pilihan |
|---|---|---|---|---|
| QA-03 | A. Optimasi kueri dan indeks saja | Data selalu baru | Basis data tetap menanggung semua beban | Tidak |
| | B. Cache-aside untuk KHS per mahasiswa dan semester | Beban baca turun | Komponen tambahan | **Ya (ADR-002)** |
| QA-04 | A. Cache hanya kedaluwarsa oleh waktu (TTL) | Sederhana | Nilai lama tampil sampai TTL habis | Tidak |
| | B. Hapus entri lewat event (Observer) dan TTL 5 menit | Cepat mutakhir; TTL sebagai cadangan | Perlu menangani kegagalan hapus | **Ya** |
| QA-05 | A. Satu server besar | Mudah dioperasikan | Titik gagal tunggal | Tidak |
| | B. Dua server di belakang load balancer | Satu gagal, satu tetap melayani | Perlu konfigurasi yang sama | **Ya** |
| CRN-04 | A. Pembaruan serentak | Cepat | Layanan berhenti | Tidak |
| | B. Pembaruan bergiliran | Layanan tetap jalan | Dua versi hidup sebentar | **Ya** |

**Rasional dan asumsi.** Pembacaan jauh lebih sering daripada perubahan nilai, sehingga cache memberi manfaat terbesar. Kapasitas dua server untuk 2.000 pengguna belum diuji.

## Langkah 5. Elemen, tanggung jawab, antarmuka

| Elemen | Tanggung jawab | Antarmuka / kontrak |
|---|---|---|
| CacheKHS | Menyimpan KHS per mahasiswa dan semester, TTL 5 menit | `baca(kunciKHS)`, `simpan(kunciKHS, khs, ttl)`, `hapus(kunciKHS)` |
| PenerbitEventNilai | Memberi tahu saat nilai terbit atau dikoreksi | IEventNilai, IPendengarNilai |
| PembaruCacheKHS, Notifikasi | Menghapus entri terkait; memberi tahu mahasiswa | IPendengarNilai |
| Load balancer | Membagi permintaan, health check | HTTPS |

Bila cache mati, LayananKHS membaca langsung dari basis data. Akses diperiksa sebelum cache dibaca.

## Langkah 6. Sketsa dan keputusan

![Gambar 3.3 Sketsa iterasi 3](../diagram/sketsa-iterasi/iterasi-3.png)

**Gambar 3.3 Sketsa iterasi 3: jalur baca KHS dan dua server.**

| Keputusan / lokasi | Driver | Rasional / asumsi | ID ADR |
|---|---|---|---|
| Cache-aside pada jalur baca KHS | QA-03 | Basis data tidak dibaca berulang | ADR-002 |
| Observer untuk hapus cache dan notifikasi | QA-04 | Modul penilaian tidak bergantung pada cache | ADR-002 |
| Dua server aplikasi dan load balancer | QA-05, CRN-04 | Satu jenis unit deploy, disalin dua | ADR-003 |

## Langkah 7. Analisis dan tinjauan

| Driver | Status | Bukti / alasan | Risiko / tindak lanjut |
|---|---|---|---|
| QA-03 | Sebagian | Desain cache; belum diuji beban | Uji beban sebelum periode terbit |
| QA-04 | Terpenuhi (desain) | Hapus cache saat terbit; uji prototipe | Gagal hapus dibatasi TTL 5 menit |
| QA-05 | Sebagian | Dua server; belum diuji gagal | Server data dan cache masih tunggal |
| CRN-01, CRN-04 | Terpenuhi (desain) | Health check dan pembaruan bergiliran | Ambang peringatan ditetapkan tim IT |

Kesimpulan iterasi: jalur baca dan penempatan sudah dirancang. Target QA-03 dan QA-05 masih perlu dibuktikan dengan uji.
