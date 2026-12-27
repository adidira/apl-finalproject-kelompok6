# 1.2 Tujuan desain dan jenis proyek

<!-- Penanggung jawab: Teguh. Hapus komentar ini sebelum dikumpulkan. -->

Tujuan desain mengikuti langkah persiapan ADD 3.0 [2]. Tujuan ini menentukan seberapa dalam rancangan dibuat dan kapan rancangan dianggap cukup.

**Tabel 1.2 Tujuan desain dan jenis proyek**

| Aspek | Isian |
|---|---|
| Tujuan desain | Merancang ulang arsitektur layanan nilai SIAKAD UMI dengan dua sasaran. Pertama, KHS dan transkrip tetap cepat, benar, dan hanya dapat dibaca pemiliknya saat nilai terbit. Kedua, alur input, pengesahan, terbit, sanggahan, dan koreksi nilai berjalan di dalam sistem dan setiap perubahannya tercatat. |
| Jenis proyek | **Brownfield (perancangan ulang sebagian).** Layanan nilai sudah berjalan di platform Gamelan ERP sejak sekitar 2014 (kaki halaman SIAKAD [1]), dan R3 dan R4 menyebut ada versi baru di samping yang lama. Rancangan harus bekerja di dalam platform itu (CON-01, CON-02), sehingga bukan pembangunan dari nol (greenfield). |
| Kedalaman desain | Arsitektur sampai tingkat modul, komponen, antarmuka (operasi dan kontrak), status data nilai, dan penempatan pada node. Tiga pola desain dirancang sampai diagram kelas. Implementasi produksi tidak dibuat. Pembuktian target kualitas dilakukan dengan penalaran desain dan rencana atau prototipe uji di lingkungan uji, bukan pada SIAKAD kampus yang sedang berjalan. |
| Kriteria keberhasilan | (1) Setiap driver prioritas tinggi (H,H) pada utility tree memiliki keputusan desain yang terlacak ke iterasi, ADR, dan diagram (BAB 5.3). (2) Setiap skenario QA memiliki target terukur dan metode uji. (3) Nama elemen, operasi, dan status konsisten di semua diagram. (4) Risiko, sensitivitas, dan trade-off tercatat pada evaluasi ATAM (BAB 5.1). |
