# 3.1 Peta iterasi

Perancangan layanan nilai SIAKAD UMI menggunakan tiga iterasi *Attribute-Driven Design* (ADD). Setiap iterasi mengembangkan hasil iterasi sebelumnya dan berfokus pada driver dari bagian 2.5.

| Iterasi | Tujuan | Driver | Elemen | Materi / keluaran |
|---|---|---|---|---|
| 1 | Menetapkan struktur layanan nilai dan alur mahasiswa dari pemilihan periode hingga pembacaan KHS. | FR-KHS, CON-01, CON-02 | Modul SIMAK, antarmuka KHS, layanan nilai, dan sumber status publikasi per periode. | Diagram konteks, diagram *use case*, rancangan awal komponen, dan aturan penentuan status publikasi KHS. |
| 2 | Menjaga kesesuaian nilai antarlaporan, memperjelas status KHS, dan mempertahankan kecepatan serta ketersediaan saat akses serentak. | QA-01, QA-02, QA-03, QA-04, CRN-01 | Halaman KHS dan Nilai Lengkap, layanan publikasi, sumber data nilai, serta *cache* laporan yang diusulkan. | Diagram urutan pemuatan dan pembaruan nilai, rancangan pesan status KHS, ADR penggunaan *cache*, serta rencana uji konsistensi, kegunaan, kinerja, dan ketersediaan. |
| 3 | Membatasi akses sesuai kewenangan dan memastikan setiap koreksi nilai dapat ditelusuri. | QA-05, QA-06, CRN-02 | Pemeriksaan hak akses dan kepemilikan laporan, layanan koreksi nilai, serta log audit. | Matriks hak akses, diagram urutan koreksi nilai, ADR pencatatan audit, serta skenario uji akses dan ketertelusuran. |

Pada akhir setiap iterasi, tim meninjau keluaran desain, memperbarui status driver di bagian 2.5, dan mencatat bukti keputusan pada matriks pelacakan. Setiap *Architecture Decision Record* (ADR) menjelaskan pilihan yang dipertimbangkan, alasan keputusan, dan konsekuensinya.

**Catatan perencanaan.** FR-KHS merupakan ID sementara sampai diselaraskan dengan bagian 2.1. Peta ini merupakan usulan pembagian pekerjaan. Rincian iterasi 2 dan 3 perlu mengikuti struktur komponen dan aturan publikasi yang disepakati pada iterasi 1.
