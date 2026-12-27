# 4.1 Ikhtisar struktur dan views

Arsitektur final layanan nilai adalah **monolit modular berlapis yang berjalan di dalam platform Gamelan ERP** (ADR-003). Lapisan presentasi (PortalNilai) melayani dosen, validator, BAA, dan mahasiswa. Setiap permintaan melewati PenjagaAkses, yang memeriksa sesi platform, peran, dan kepemilikan data.

Lapisan aplikasi dibagi menjadi empat modul: LayananPenilaian, LayananSanggahan, LayananKHS, dan KalkulatorNilai. Status lembar nilai dikendalikan dengan pola State, yaitu Draf, Diajukan, Disahkan, Terbit, dan DalamKoreksi. Setiap perubahan dicatat oleh PencatatAudit dalam transaksi yang sama (ADR-001).

Jalur baca KHS dipisahkan dari jalur tulis dan memakai CacheKHS dengan pola cache-aside (ADR-002). Saat nilai terbit atau dikoreksi, PenerbitEventNilai memberi tahu PembaruCacheKHS dan Notifikasi (pola Observer). Perhitungan nilai memakai StrategiBobot (pola Strategy), sehingga bobot RPS dapat diubah tanpa mengubah kode.

Secara fisik, dua server aplikasi berjalan di belakang load balancer pada cloud privat kampus (BAB 4.3). Views disusun menurut model 4+1 [10].

## 4.1.1 Diagram konteks

![Gambar 4.1 Diagram konteks layanan nilai SIAKAD UMI](../diagram/gambar/01-konteks.png)

**Gambar 4.1 Diagram konteks layanan nilai SIAKAD UMI.**

- **Driver:** CON-01, CON-02, UC-01 sampai UC-06.
- **Isi:** Pengguna di kiri, sistem lain di kanan, serta pihak yang mengoperasikan dan mengaudit. Panah menunjukkan arah data. Ini bukan notasi UML baku, sehingga legendanya disertakan.

## 4.1.2 Gambar arsitektur perangkat lunak

![Gambar 4.2 Blueprint arsitektur layanan nilai SIAKAD UMI](../diagram/gambar/03-blueprint.png)

**Gambar 4.2 Blueprint arsitektur layanan nilai SIAKAD UMI.**

- **Driver:** CON-01, CON-02, CRN-03, QA-01 sampai QA-04, QA-06.
- **Isi:** Lapisan, modul, komponen lintas lapisan (ungu), penyimpanan, dan sistem lain. Blueprint bukan notasi UML baku, sehingga legendanya disertakan.
- **Fokus:** Struktur logis. Penempatan pada server ada di Gambar 4.10.

## 4.1.3 Pemetaan views

**Tabel 4.1 Pemetaan 4+1 view**

| View | Diagram / nomor gambar | Driver / uraian |
|---|---|---|
| Logical | Gambar 4.2 Blueprint (`03-blueprint`), Gambar 4.4 Class (`05-class`), Gambar 4.9 State machine (`10-state-machine`) | Struktur modul dan kelas domain, serta status LembarNilai. Driver: UC-01 sampai UC-06, CON-03, CON-04, QA-02. |
| Development | Gambar 4.6 Package (`07-package`), Gambar 4.5 Component (`06-component`) | Pembagian paket per lapisan dan modul, serta antarmuka yang disediakan dan dibutuhkan. Driver: CRN-03, CRN-05, QA-06. |
| Process | Gambar 4.7 Sequence (`08-sequence`), Gambar 4.8 Activity (`09-activity`) | Interaksi saat runtime pada jalur baca KHS, serta alur sanggahan dan koreksi lintas peran. Driver: QA-01, QA-03, QA-04, UC-05, UC-09. |
| Physical | Gambar 4.10 Deployment (`11-deployment`) | Penempatan komponen pada node cloud privat kampus. Driver: QA-03, QA-05, CON-05, CON-06. |
| +1 Scenario | Gambar 4.3 Use case (`04-usecase`), dengan skenario Gambar 4.7 dan 4.8 | Use case dan skenario kualitas yang menguji keempat view lain. Driver: UC-01 sampai UC-09. |

## 4.1.4 Use case diagram

![Gambar 4.3 Diagram use case layanan nilai](../diagram/gambar/04-usecase.png)

**Gambar 4.3 Diagram use case layanan nilai.**

- **Driver:** UC-01 sampai UC-09 (Tabel 2.1).
- **Notasi:** «include» berarah dari use case dasar ke yang disertakan; «extend» berarah dari UC-09 ke UC-05 pada titik perluasan "periode input ditutup". Login tidak dimodelkan karena disediakan platform (CON-02).

## 4.1.5 Class diagram

![Gambar 4.4 Diagram kelas domain layanan nilai](../diagram/gambar/05-class.png)

**Gambar 4.4 Diagram kelas domain layanan nilai.**

- **Driver:** UC-01, UC-02, UC-05, CON-03, CON-04, QA-02.
- **Isi:** LembarNilai menyimpan banyak Nilai (komposisi) dan memegang satu status aktif. Sanggahan merujuk satu Nilai, dan setiap perubahan menghasilkan CatatanAudit. Operasi StatusLembar dirinci pada Gambar 4.13.

## 4.1.6 Component diagram

![Gambar 4.5 Diagram komponen layanan nilai](../diagram/gambar/06-component.png)

**Gambar 4.5 Diagram komponen layanan nilai.**

- **Driver:** CRN-03, CRN-05, QA-06.
- **Isi:** Setiap komponen menyediakan antarmuka (lingkaran) dan hanya bergantung pada antarmuka komponen lain. Rincian node ada pada Tabel 4.3.

## 4.1.7 Package diagram

![Gambar 4.6 Diagram paket layanan nilai](../diagram/gambar/07-package.png)

**Gambar 4.6 Diagram paket layanan nilai.**

- **Driver:** CRN-03.
- **Isi:** Paket dikelompokkan per lapisan dan modul. Dependensi mengarah ke bawah atau ke paket lintas modul, sehingga tidak ada lapisan bawah yang bergantung ke atas.

## 4.1.8 Sequence diagram

![Gambar 4.7 Diagram sequence mahasiswa melihat KHS](../diagram/gambar/08-sequence.png)

**Gambar 4.7 Diagram sequence: mahasiswa melihat KHS.**

- **Driver:** UC-03, QA-01, QA-03.
- **Pemeriksaan akses:** PenjagaAkses mencocokkan NIM sesi dengan NIM yang diminta; fragmen `alt` menolak dengan HTTP 403 bila tidak cocok.
- **Cache miss:** Fragmen `opt` membaca nilai berstatus Terbit, menghitung IP dan IPK, lalu menyimpannya ke CacheKHS. Saat lonjakan, sebagian besar permintaan berhenti pada cache hit.

## 4.1.9 Activity diagram

![Gambar 4.8 Diagram activity sanggahan dan koreksi nilai](../diagram/gambar/09-activity.png)

**Gambar 4.8 Diagram activity: sanggahan dan koreksi nilai.**

- **Driver:** UC-05, UC-09, CON-04, QA-02, QA-04.
- **Isi:** Lima swimlane (Mahasiswa, Dosen, Prodi dan akademik fakultas, BAA, Sistem). Bila periode input tertutup, koreksi perlu berita acara. Penerbitan ulang menghapus cache KHS (QA-04).
- **Asumsi:** Setelah BAA memverifikasi berita acara, dosen memasukkan perbaikan sendiri di sistem. R6 hanya menyebut berita acara diteruskan ke BAA.

## 4.1.10 State machine diagram

![Gambar 4.9 State machine LembarNilai](../diagram/gambar/10-state-machine.png)

**Gambar 4.9 State machine LembarNilai.**

- **Driver:** CON-03, CON-04, QA-02, UC-01, UC-02, UC-05, UC-09.
- **Aturan:** Transisi ditulis `event [guard] / effect`. Nilai hanya terbit dari Disahkan oleh validator berwenang. Koreksi setelah terbit hanya dibuka bila periode masih terbuka atau berita acara disetujui. Tidak ada status akhir karena nilai terbit tetap dapat disanggah.

## 4.1.11 Deployment diagram

![Gambar 4.10 Diagram deployment layanan nilai](../diagram/gambar/11-deployment.png)

**Gambar 4.10 Diagram deployment layanan nilai.**

- **Driver:** QA-03, QA-05, CON-05, CON-06.
- **Isi:** Dua server aplikasi di belakang load balancer, server cache, dan server data pada cloud privat kampus. Server cache dan data masih tunggal (risiko, BAB 5.1).
