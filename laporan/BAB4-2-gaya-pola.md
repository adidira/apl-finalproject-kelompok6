# 4.2 Gaya arsitektur dan pola desain

<!-- Penanggung jawab: Azhar. Hapus komentar dan semua tanda [ISI] sebelum dikumpulkan. -->

| Tingkat | Pilihan | Elemen | Driver / alasan / konsekuensi |
|---|---|---|---|
| Gaya arsitektur | | | |
| Pola arsitektur | | | |
| Pola desain 1 | State (behavioral) [11] | LembarNilai (context), StatusLembar (interface), StatusDraf, StatusDiajukan, StatusDisahkan, StatusTerbit, StatusDalamKoreksi | **Driver:** CON-03, CON-04, QA-02, CRN-02. **Alasan:** aturan "boleh atau tidak" setiap aksi bergantung pada status lembar nilai; tiap status menjadi satu kelas sehingga tidak ada rantai `if` status yang tersebar. **Konsekuensi:** transisi tidak sah ditolak di satu tempat (TransisiTidakSahException) dan status baru mudah ditambah; jumlah kelas bertambah lima. |
| Pola desain 2 | | | |
| Pola desain 3 | | | |

## Pola desain 1: State

![Gambar 4.11 Pola State pada LembarNilai](../diagram/gambar/14-pola-state.png)

**Gambar 4.11 Diagram kelas pola State pada LembarNilai.**

- **Driver:** CON-03, CON-04, QA-02, CRN-02.
- **Cara kerja:** LayananPenilaian memanggil operasi LembarNilai, misalnya `ajukan()` atau `sahkan(validator)`. LembarNilai meneruskan panggilan itu ke objek status yang sedang aktif.
- **Contoh:** StatusDiajukan hanya menerima `tolak` dan `sahkan`. Operasi lain melempar TransisiTidakSahException.
- **Perpindahan status:** Status berpindah lewat `setStatus` setelah PencatatAudit mencatat perubahan. Dengan begitu, setiap transisi pada Gambar 4.3 memiliki jejak audit.
- **Konsistensi:** Nama status dan operasi sama dengan state machine (Gambar 4.3).
