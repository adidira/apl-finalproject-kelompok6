# 5.3 Pelacakan driver ke keputusan

Tabel 5.5 menelusuri setiap driver ke iterasi yang menanganinya, keputusan atau ADR, diagram, dan statusnya. Status **Ditangani** berarti driver sudah dijawab oleh keputusan desain. Hasil uji terukur untuk skenario QA dicatat pada evaluasi BAB 5.1 dan folder `bukti-evaluasi/`.

**Tabel 5.5 Matriks pelacakan driver**

| Driver | Iterasi | Keputusan / ADR | Diagram | Evaluasi / status |
|---|---|---|---|---|
| UC-01 sampai UC-06 | 1 | Satu modul pemilik untuk setiap use case utama (ADR-003) | Gambar 4.3, 3.1, 4.2 | Ditangani |
| UC-05, UC-09 | 2 | Sanggahan di dalam sistem; koreksi lewat status DalamKoreksi dan jalur berita acara | Gambar 4.9, 4.8 | Ditangani. Jalur BAA setelah verifikasi adalah asumsi perancang |
| QA-01 Keamanan | 1, 2 | PenjagaAkses pada setiap permintaan, pencocokan NIM sesi dengan NIM yang diminta | Gambar 4.2, 4.7 | Ditangani; uji akses silang dicatat di BAB 5.1 |
| QA-02 Audit | 2 | PencatatAudit dalam transaksi yang sama, Log Audit hanya tambah (ADR-001) | Gambar 4.2, 4.9, 4.8, 4.13 | Ditangani; risiko: log membesar, perlu arsip berkala |
| QA-03 Kinerja | 3 | Jalur baca terpisah dengan cache-aside, dua server aplikasi (ADR-002) | Gambar 4.2, 4.7, 4.10 | Ditangani; target p95 kurang dari 3 detik diuji dengan uji beban (BAB 5.1) |
| QA-04 Kebenaran IP/IPK | 2, 3 | KalkulatorNilai terpisah; cache dihapus saat nilai terbit atau dikoreksi (Observer) | Gambar 4.7, 4.8 | Ditangani; trade-off dengan QA-03 karena cache, dibatasi TTL |
| QA-05 Ketersediaan | 3 | Dua server aplikasi di belakang load balancer dengan health check | Gambar 4.10 | Ditangani; server data masih titik tunggal (risiko) |
| QA-06 Kemudahan perubahan | 2 | StrategiBobot: bobot RPS dibaca dari konfigurasi (Strategy) | Gambar 4.5, 4.15 | Ditangani |
| CON-01, CON-02 | 1 | Monolit modular di dalam platform, sesi platform (ADR-003) | Gambar 4.1, 4.2 | Ditangani; akses ke basis data dan sesi platform masih asumsi |
| CON-03 | 2 | Transisi Diajukan ke Disahkan hanya dengan guard `[validator berwenang]` (State) | Gambar 4.9, 4.13 | Ditangani |
| CON-04 | 2 | Guard periode input; jalur berita acara (UC-09) | Gambar 4.9, 4.8 | Ditangani |
| CON-05 | 1, 3 | Satu jenis unit deploy, pembaruan bergiliran | Gambar 4.2, 4.10 | Ditangani |
| CON-06 | 3 | Cloud privat kampus dengan model IaaS | Gambar 4.10, Tabel 4.4 | Ditangani; CON-06 adalah asumsi yang perlu dikonfirmasi PDTI |
| CRN-01 Pemantauan | 3 | Health check, p95 KHS, rasio cache hit | Gambar 4.10, Tabel 4.4 | Ditangani |
| CRN-02 Penanganan kesalahan | 2 | TransisiTidakSahException, penolakan HTTP 403 | Gambar 4.7, 4.13 | Ditangani |
| CRN-03 Modularitas | 1 | Modul per kapabilitas dan aturan dependensi antarlapisan | Gambar 3.1, 4.2, 4.6 | Ditangani |
| CRN-04 Deploy dan konfigurasi | 3 | Konfigurasi sama untuk kedua server, pembaruan bergiliran | Gambar 4.10 | Ditangani |
| CRN-05 Kemudahan uji perhitungan | 2 | KalkulatorNilai tanpa ketergantungan basis data, sehingga dapat diuji dengan 20 kasus nilai | Gambar 4.5, 4.15 | Ditangani |

Semua driver memiliki setidaknya satu keputusan dan satu diagram. Dua keputusan masih bergantung pada asumsi yang perlu dikonfirmasi pihak kampus, yaitu akses ke platform (CON-01, CON-02) dan lokasi data (CON-06).
