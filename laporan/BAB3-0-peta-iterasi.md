# 3.1 Peta iterasi

<!-- Penanggung jawab: Teguh dan Azhar. Hapus komentar ini sebelum dikumpulkan. -->

Desain dibuat dalam tiga iterasi ADD 3.0 [2]. Iterasi pertama membentuk struktur keseluruhan. Dua iterasi berikutnya menyempurnakan elemen yang paling berisiko menurut utility tree (BAB 2.2).

**Tabel 3.1 Peta iterasi**

| Iterasi | Tujuan | Driver | Elemen | Materi / keluaran |
|---|---|---|---|---|
| 1 | Membentuk struktur keseluruhan: gaya arsitektur, pembagian lapisan dan modul, serta hubungan dengan platform | UC-01 sampai UC-06, CON-01, CON-02, CON-05, CRN-03 | Layanan nilai sebagai satu sistem | Monolit modular berlapis dengan empat modul layanan dan dua komponen lintas modul; sketsa iterasi 1; ADR-003; blueprint (Gambar 4.1) |
| 2 | Membuat alur nilai aman, sah, dan tercatat, termasuk sanggahan dan koreksi | QA-01, QA-02, QA-04, QA-06, CON-03, CON-04, UC-05, UC-09 | LayananPenilaian, LayananSanggahan, KalkulatorNilai, PenjagaAkses, PencatatAudit | Pola State pada LembarNilai, pola Strategy pada KalkulatorNilai; state machine, activity, dan class diagram; ADR-001 |
| 3 | Menjaga KHS tetap cepat dan tersedia saat nilai terbit | QA-03, QA-05, CRN-01, CRN-04 | LayananKHS, CacheKHS, PenerbitEventNilai, penempatan pada node | Pola Cache-Aside pada jalur baca, pola Observer untuk pembaruan cache dan notifikasi, dua server aplikasi di belakang load balancer; sequence dan deployment diagram; ADR-002 |
