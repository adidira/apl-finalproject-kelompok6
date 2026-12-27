# 4.1 Ikhtisar struktur dan views

<!-- Penanggung jawab: Teguh dan Azhar. Hapus komentar ini sebelum dikumpulkan. -->

Arsitektur final layanan nilai adalah **monolit modular berlapis yang berjalan di dalam platform Gamelan ERP** (ADR-003). Lapisan presentasi (PortalNilai) melayani dosen, validator, BAA, dan mahasiswa. Setiap permintaan melewati PenjagaAkses, yang memeriksa sesi platform, peran, dan kepemilikan data.

Lapisan aplikasi dibagi menjadi empat modul: LayananPenilaian, LayananSanggahan, LayananKHS, dan KalkulatorNilai. Status lembar nilai dikendalikan dengan pola State, yaitu Draf, Diajukan, Disahkan, Terbit, dan DalamKoreksi. Setiap perubahan dicatat oleh PencatatAudit dalam transaksi yang sama (ADR-001).

Jalur baca KHS dipisahkan dari jalur tulis dan memakai CacheKHS dengan pola cache-aside (ADR-002). Saat nilai terbit atau dikoreksi, PenerbitEventNilai memberi tahu PembaruCacheKHS dan Notifikasi (pola Observer). Perhitungan nilai memakai StrategiBobot (pola Strategy), sehingga bobot RPS dapat diubah tanpa mengubah kode.

Secara fisik, dua server aplikasi berjalan di belakang load balancer pada cloud privat kampus (BAB 4.3). Views disusun menurut model 4+1 [10].

**Tabel 4.1 Pemetaan 4+1 view**

| View | Diagram / nomor gambar | Driver / uraian |
|---|---|---|
| Logical | Gambar 4.1 Blueprint (`03-blueprint`), Gambar 4.2 Class (`05-class`), Gambar 4.3 State machine (`10-state-machine`) | Struktur modul dan kelas domain, serta status LembarNilai. Driver: UC-01 sampai UC-06, CON-03, CON-04, QA-02. |
| Development | Gambar 4.4 Package (`07-package`), Gambar 4.5 Component (`06-component`) | Pembagian paket per lapisan dan modul, serta antarmuka yang disediakan dan dibutuhkan. Driver: CRN-03, CRN-05, QA-06. |
| Process | Gambar 4.6 Sequence (`08-sequence`), Gambar 4.7 Activity (`09-activity`) | Interaksi saat runtime pada jalur baca KHS, serta alur sanggahan dan koreksi lintas peran. Driver: QA-01, QA-03, QA-04, UC-05, UC-09. |
| Physical | Gambar 4.8 Deployment (`11-deployment`) | Penempatan komponen pada node cloud privat kampus. Driver: QA-03, QA-05, CON-05, CON-06. |
| +1 Scenario | Gambar 2.1 Use case (`04-usecase`), dengan skenario Gambar 4.6 dan 4.7 | Use case dan skenario kualitas yang menguji keempat view lain. Driver: UC-01 sampai UC-09. |

## 4.1.1 Blueprint arsitektur

![Gambar 4.1 Blueprint arsitektur layanan nilai](../diagram/gambar/03-blueprint.png)

**Gambar 4.1 Blueprint arsitektur layanan nilai SIAKAD UMI.**

- **Driver:** CON-01, CON-02, CRN-03, QA-01 sampai QA-04, QA-06.
- **Isi:** Gambar ini menunjukkan lapisan, modul, komponen lintas lapisan (ungu), penyimpanan, dan sistem lain.
- **Notasi:** Blueprint bukan notasi UML baku, sehingga legendanya disertakan di bawah gambar.
- **Fokus:** Gambar ini menunjukkan struktur logis. Penempatan pada server ada di Gambar 4.8, dan gaya arsitektur sebagai konsep ada di BAB 4.2.

## 4.1.2 State machine lembar nilai

![Gambar 4.3 State machine LembarNilai](../diagram/gambar/10-state-machine.png)

**Gambar 4.3 State machine LembarNilai.**

- **Driver:** CON-03, CON-04, QA-02, UC-01, UC-02, UC-05, UC-09.
- **Notasi:** Setiap transisi ditulis `event [guard] / effect`.
- **Aturan yang dijaga:**
  - Nilai hanya dapat terbit dari status Disahkan, dan hanya oleh validator berwenang.
  - Koreksi setelah terbit hanya dibuka bila periode input masih terbuka atau berita acara sudah disetujui.
  - Setiap transisi yang mengubah nilai memanggil `catatAudit()`.
- **Status akhir:** Diagram ini tidak memiliki status akhir, karena nilai terbit tetap dapat dikoreksi lewat sanggahan.

## 4.1.3 Sequence jalur baca KHS

![Gambar 4.6 Sequence mahasiswa melihat KHS](../diagram/gambar/08-sequence.png)

**Gambar 4.6 Diagram sequence: mahasiswa melihat KHS.**

- **Driver:** UC-03, QA-01, QA-03.
- **Pemeriksaan akses:** PenjagaAkses mencocokkan NIM pada sesi dengan NIM yang diminta. Fragmen `alt` menolak permintaan dengan HTTP 403 bila keduanya tidak cocok.
- **Cache miss:** Fragmen `opt` hanya berjalan saat terjadi cache miss. Saat itu LayananKHS membaca nilai berstatus Terbit, menghitung IP dan IPK, lalu menyimpan hasilnya ke CacheKHS.
- **Saat lonjakan:** Sebagian besar permintaan berhenti pada langkah 6 dan 7 (cache hit), sehingga Basis Data Akademik tidak menerima seluruh beban.

## 4.1.4 Activity sanggahan dan koreksi nilai

![Gambar 4.7 Activity sanggahan dan koreksi nilai](../diagram/gambar/09-activity.png)

**Gambar 4.7 Diagram activity: sanggahan dan koreksi nilai.**

- **Driver:** UC-05, UC-09, CON-04, QA-02, QA-04.
- **Swimlane:** Diagram memakai lima swimlane, yaitu Mahasiswa, Dosen pengampu, Prodi dan akademik fakultas, BAA, dan Sistem.
- **Percabangan:** Keputusan "periode input terbuka?" menentukan apakah koreksi perlu berita acara yang disetujui program studi dan diverifikasi BAA.
- **Setelah koreksi:** Nilai diajukan ulang, disahkan ulang, lalu diterbitkan. Penerbitan menghapus entri cache KHS, sehingga mahasiswa melihat nilai terbaru (QA-04).
- **Asumsi perancang:** Setelah BAA memverifikasi berita acara, dosen memasukkan perbaikan nilai sendiri di sistem. R6 hanya menyebut bahwa berita acara diteruskan ke BAA.
