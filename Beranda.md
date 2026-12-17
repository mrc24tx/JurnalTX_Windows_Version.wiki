# JurnalTX – Aplikasi Jurnal Versi Desktop Windows

Latest: **Versi 1.4.0**

<img width="200" height="200" alt="logojurnaltx" src="https://github.com/user-attachments/assets/3aba1629-acb1-4aac-ae92-1756546cc593" style="pading-top:25; padding-bottom:24" />

<br>
<br>

**JurnalTX** adalah aplikasi jurnal versi desktop yang dikonversi berjalan di sistem Windows. Aplikasi ini **ringan**, **sederhana**, dan dapat digunakan untuk berbagai kebutuhan pencatatan yang bersifat personal dan privat, seperti dalam mengerjakan tugas, pekerjaan, proyek, diary, maupun hal-hal penting lainnya.

**Journaling** dan **Mencatat** adalah 2 hal kegiatan yang sangat penting untuk menunjang keteraturan, mencatat urutan langkah, dokumentasi dalam pengerjaan tugas dan proyek. Manusia diberikan daya ingat yang terbatas. Banyak para penemu dan ahli selalu dilihat catatan pribadinya untuk melihat apa sudut pandangnya, temuannya, atau apa yang dialami yang mungkin menjadi petunjuk sejarah atau biografinya. Mencatat perjalanan perubahan dan hal baik yang datang dalam perjalanan hidup pun menjadi sebuah hal yang memorabilia. Dan semuanya itu dapat dilakukan dengan Aplikasi JurnalTX.

<br>

---

## Download
Silakan kunjungi halaman **Releases** untuk mengunduh versi aplikasi yang tersedia. Klik link berikut:

[Download JurnalTX Versi Windows – GitHub Releases](https://github.com/mrc24tx/JurnalTX_Windows_Version/releases)

<br>

---

## Instalasi

JurnalTX tersedia dalam bentuk ***Standalone***, sehingga tidak memerlukan proses instalasi seperti aplikasi pada umumnya (*Portable Folder*).

Langkah-langkah:

1. Unduh *file* **.zip** dari halaman [https://github.com/mrc24tx/JurnalTX_Windows_Version/releases](https://github.com/mrc24tx/JurnalTX_Windows_Version/releases).
> [!NOTE]
> Misal, versi 1.4.0 --> `jurnaltx_1.4.0_windows_x64.zip`
2. Ekstrak unduhan.
3. Masuk ke dalam *folder* `jurnaltx_v1.4.0_windows_x64`.
4. Pindahkan *folder* `jurnalTX_1-4-0_win64` ke direktori yang Anda inginkan.
5. Lalu, masuk ke dalam *folder* `jurnalTX_v1-4-0_win64` dan temukan *file* `JurnalTX.bat`. Atau jika ekstensi *file* tidak terlihat, *file*-nya bernama `JurnalTX` dengan tipe **Windows Batch File**. *File*-nya terlihat seperti berikut:

   <img width="820" height="42" alt="Screenshot from 2026-11-13 12-00-54" src="https://github.com/user-attachments/assets/b8a2ca3c-e33b-4d60-a6ef-10c28cc40b18" />


6. Klik dua kali pada *file* `JurnalTX.bat` untuk menjalankan aplikasi.

Selanjutnya, buat atau tentukan sebuah *folder* kosong yang akan digunakan sebagai tempat penyimpanan seluruh Catatan dan Jurnal Anda.

> [!CAUTION]
> - Jangan menjalankan *file* `JurnalTX.bat` dari luar *folder* `jurnalTX_v1-4-0_win64`. Hal tersebut dapat menyebabkan aplikasi kehilangan *path* atau pemetaan fungsi dan *file*-*file* yang diperlukan.
> - *File* `JurnalTX.bat` adalah launcher dari aplikasi utama dan menyiapkan environment untuk aplikasi.

**Integrasi dengan menu Windows**

Anda dapat membuat *file* shortcut ke `JurnalTX.bat` agar aplikasi JurnalTX tampil di menu aplikasi komputer.

<br>

---

## Fitur Aplikasi

JurnalTX dilengkapi dengan berbagai fitur untuk menunjang kegiatan pencatatan dan *journaling* seperti:

<br>

### 1. *Auto-Formatting* Teks

Mendukung pemformatan teks menggunakan sintaks **Markdown** berikut:

| Format | Sintaks | Hasil |
|---|---|---|
| Tebal | `**Teks**` | **Teks** |
| Miring | `*Teks*` | *Teks* |
| Tebal Miring | `***Teks***` | ***Teks*** |
| Garis Bawah | `<ins>Teks</ins>` | <ins>Teks</ins> |
| Pangkat Atas | `2<sup>2</sup>` | 2² |
| Pangkat Bawah | `2<sub>2</sub>` | 2₂ |

---

### 2. *Inline Code*

Untuk menampilkan sintaks di dalam baris teks, gunakan format:

```markdown
`kode`
```

---

### 3. *Pre Code* dengan *Syntax Highlighting*

JurnalTX mendukung blok kode dengan pewarnaan sintaks (syntax highlighting) sesuai bahasa pemrograman.

Contoh:

````markdown
```bash
sudo apt update
```
````

---

### 4. *Heading*

Mendukung tiga tingkatan *heading*:

```markdown
# Heading 1

## Heading 2

### Heading 3
```

---

### 5. Tabel

Anda dapat membuat tabel menggunakan format Markdown.

Contoh:

```markdown
| Nama | Alamat |
| --- | --- |
| Wowo | Hambiling |
| Wiwi | Solois |
```

---

### 6. *Link* Eksternal

Membuat tautan menuju halaman atau website eksternal.

Format:

```markdown
[nama link](url link)
```

---

### 7. *Link* Antar Catatan (Internal Link)

JurnalTX mendukung tautan antarhalaman catatan menggunakan format:

```markdown
[[Nama Catatan]]
```

Ketika Anda mengetik `Nama Catatan`, maka akan muncul popup berisi daftar catatan yang mungkin sudah dibuat.

Pilih catatan yang diinginkan. Setelah teks berubah menjadi *link*, Anda dapat mengkliknya untuk membuka halaman catatan terkait.

Jika catatan belum tersedia, halaman catatan baru akan otomatis dibuat ketika *link* tersebut diklik.

---

### 8. *Upload File*

Fitur ini memungkinkan Anda menyatukan file-file yang berkaitan dengan kegiatan atau catatan tertentu.

Caranya:

1. Ketik karakter `/` pada area pengetikan.
2. Pilih menu **Upload File**.
3. Pilih *file* yang ingin diunggah.

*File* akan disimpan di dalam folder `Assets` pada direktori utama penyimpanan JurnalTX.

Setelah proses *upload* selesai, *link file* akan muncul di dalam catatan dan dapat diklik untuk mengakses *file* tersebut.

---

### 9. *Upload* Gambar

Selain *upload file* biasa, JurnalTX juga mendukung *upload* gambar.

Pilih opsi **Upload Gambar** melalui menu yang muncul ketika mengetik karakter `/`.

Gambar akan otomatis juga disimpan di *folder* `Assets` dan otomatis ditampilkan sebagai *preview* pada halaman catatan atau jurnal.

---

### 10. Alert / Callout

JurnalTX mendukung tampilan *alert* dengan berbagai jenis kategori:

Format:

```markdown
>[!VARIABEL]
>Isi alert ditulis di baris berikutnya.
```

Ganti `VARIABEL` dengan salah satu kategori berikut:

**Bahasa Inggris:**

- NOTE
- TIP
- INFO
- IMPORTANT
- WARNING
- CAUTION
- IDEA
- ASK
- RESULT

**Bahasa Indonesia:**

- CATATAN
- PETUNJUK
- PENTING
- PERHATIAN
- WASPADA
- IDE
- TANYA
- HASIL

> [!IMPORTANT]
> Alert tidak akan berfungsi apabila **terdapat karakter lain** sebelum simbol `>` pada awal baris.

---

### 11. Kutipan (Blockquote)

Untuk membuat kutipan biasa, cukup gunakan tanda `>` diikuti teks.

Contoh:

```markdown
> Ini adalah contoh kutipan.
```

---

### 12. Task / Checklist

Mendukung pembuatan daftar tugas menggunakan *checkbox*.

Contoh:

```markdown
[ ] Tugas belum selesai

[x] Tugas sudah selesai
```

Pada mode tampilan terformat, *checkbox* dapat diklik menggunakan *mouse* untuk mengubah status tugas.

Ketika tugas diselesaikan, aplikasi akan menampilkan emoji *checklist* dan perubahan warna teks.

---

### 13. Jurnal Harian

Ketika aplikasi dibuka, secara *default* JurnalTX akan menampilkan halaman jurnal dengan tanggal hari ini.

Setiap tanggal memiliki satu halaman jurnal tersendiri.

**Kalender Jurnal**

Di pojok kanan atas terdapat tombol dengan ikon kalender. Ketika diklik, kalender akan ditampilkan.

Jika terdapat teks pada jurnal di tanggal tertentu, tanggal tersebut akan memiliki tanda khusus pada kalender.

---

**Kustomisasi Ikon Kalender**

Anda dapat mengganti ikon kalender sesuai selera dengan memasukkan file PNG ke direktori:

```text
C:\Users\<nama komputer>\AppData\Local\jurnaltx
```

> [!NOTE]
> - Jika anda tidak menemukan *folder* `AppData`, klik `View` di bar atas, klik `Show`, pilih `Hidden items`. Kalau *ngga* salah.
> - Pokoknya intinya, tampilkan hidden files dah, supaya terlihat folder `AppData

Direktori tersebut juga digunakan untuk menyimpan *file* `custom.css` dan `settings.ini`. *Nah*, letakkan *file* PNG nya di situ.

Ketentuan ikon kalender:

- Nama file harus `calendar_icon10.png`.
- Ukuran minimal 56 × 58 piksel.
- Format file PNG.

Anda dapat menggunakan foto pribadi, foto hewan peliharaan, logo anda, foto mantan, foto kekasih yang ngga pernah anggep anda ada, atau gambar lainnya.

Setelah aplikasi dijalankan ulang, ikon kalender akan berubah secara otomatis.

---

### 14. Menu Konteks Pengetikan

Ketika berada di area pengetikan, klik kanan *mouse* untuk menampilkan menu yang menyediakan beberapa fungsi standar pengetikan:

- Copy
- Cut
- Paste
- Delete
- Undo
- Redo
- Select All
- Insert Emoji
- Change Case (mengubah huruf pada teks yang dipilih)

Termasuk *shortcut keyboard standard* `Ctrl+c`, `Ctrl+v`, `Ctrl+x`.

Untuk Insert Emoji, dapat tekan `Ctrl+;` atau `Ctrl+.` untuk menampilkan pilihan emoji.

---

### 15. Pencarian dan Pengelolaan Catatan

Pada *sidebar* atau panel sebelah kiri terdapat kolom pencarian dan daftar catatan.

Anda cukup mengetikkan judul catatan pada kolom pencarian. Aplikasi akan menyaring daftar catatan berdasarkan karakter yang dimasukkan.

Jika catatan yang dicari belum tersedia, ketikkan judulnya hingga selesai kemudian tekan **ENTER** untuk membuat halaman catatan baru.

**Rename dan Delete**

Klik kanan pada salah satu catatan di *sidebar* untuk menampilkan menu:

- **Rename:** Mengubah judul catatan.
- **Delete:** Menghapus *file* catatan.

---

### 16. Penyimpanan Dengan *File* Markdown

Setiap teks yang Anda ketik akan langsung disimpan secara *real-time* ke dalam *file* dengan format Markdown di belakang layar aplikasi.

Dengan demikian, data jurnal dan data catatan anda tersimpan sebagai *file* Markdown pada masing-masing folder tersebut dan dapat anda gunakan untuk keperluan transfer catatan ke aplikasi lain yang anda inginkan.

---

### 17. Pencarian Teks Tertentu Di Jurnal dan Catatan

Ketika catatan atau jurnal yang sudah semakin banyak, maka terdapat fitur pencarian teks pada seluruh Jurnal dan Catatan dengan menekan tombol **Scrapping Text**.

Setelah mengetikkan teks yang ingin dicari, lalu tekan Enter atau tombol Cari/Search. Maka selanjutnya akan muncul teks tersebut muncul di Jurnal atau Catatan dengan judul apa. Anda dapat langsung klik dan akan diarahkan ke bagian teks tersebut berada.

---

### 18. Pengelolaan File Assets

File yang diunggah melalui fitur *Upload File* atau *Upload Gambar* akan disimpan di dalam folder `Assets`.

Penghapusan Catatan yang berisi link file tidak akan otomatis menghapus file di dalam folder `Assets`.

Hal ini merupakan mekanisme perlindungan agar file penting tidak terhapus secara tidak sengaja.

Meskipun link upload di dalam catatan sudah dihapus atau halaman catatan telah dihapus, file aslinya tetap aman tersimpan di folder `Assets`.

>[!NOTE]:
>Jika anda ingin menghapus atau memeriksa apakah ada file yang tidak terhubung dengan Jurnal atau Catatan apapun, anda dapat akses halaman **File List**.

---

### 19. Daftar File dan Validitas Link

Anda dapat memeriksa file apa saja pada folder Assets dengan menekan tombol **Daftar File**. Anda akan diarahkan ke halaman Daftar Teks yang menampilkan seluruh file yang berada di folder Assets, sekaligus pemeriksaan otomatis file tersebut memiliki link di Jurnal atau Catatan dengan judul apa. Jika terdapat file yang tidak terhubung dengan Jurnal atau Catatan apapun, maka akan muncul emoji link broken ⛓️‍💥.

Anda dapat menekan tombol Salin link teks mentah untuk menggunakan link terhadap file tersebut di Catatan atau Jurnal anda. Pertanda merujuk pada file yang sudah ada.

Anda dapat menekan tombol Hapus File untuk menghapus file dari folder Assets.

Anda juga dapat menekan tombol Purge, untuk penghapusan massal file-file tidak tertaut.

[!CAUTION]:
>- File yang sudah dihapus tidak dapat di-*undo*.
>- Pergunakan fitur ini dengan hati-hati.

---

### 20. Daftar Tugas Terpusat

Seluruh tugas yang belum selesai di seluruh jurnal atau catatan dapat dilihat pada halaman **Task List**. Dapat diklik untuk menyatakan sebagai tugas yang sudah selesai dan otomatis sikron dengan task pada halaman catatan atau jurnal bersangkutan.

---


### 21. Pengaturan dan Kustomisasi Tampilan

Di atas kolom pencarian catatan terdapat ikon **Pengaturan**.

Klik ikon tersebut untuk melakukan kustomisasi warna tampilan dan pengaturan aplikasi sesuai selera.

---

### 22. Ekspor Jurnal dan Catatan ke PDF

Pada halaman yang sedang terbuka, baik halaman Jurnal atau Catatan, dapat diekspor ke PDF dengan cara klik kanan dan pilih **Export to PDF**.

Pemisah halaman (Page Break) dan nomor halaman.

---

### 23. Ekspor Jurnal dan Catatan ke HTML

Pada halaman yang sedang terbuka, baik halaman Jurnal atau Catatan, dapat diekspor ke HTML dengan cara klik kanan dan pilih **Export to HTML**.

File HTML ini dapat langsung diletakkan pada website atau blog anda.

---

### 24. Pemutar Audio

Ketika anda mengetik, anda bisa memutar lagu favorit yang telah anda masukkan ke folder `Songs`. Atau mendengarkan hasil rekaman meeting atau studi. Terdapat bar yang berisi tombol standar dari music player seperti Play, Pause, Stop, Next, Previous, dan judul lagu yang sedang diputar.

> [!NOTE]
> Audio Format yang disupport aplikasi:
> `MP3, OGG, OGX, OGA, M4A, AAC, WMA, OPUS, FLAC, WAV, WV, ALAC, APE, TTA, AIFF, DSF`.

---

### 25. Graph View

Fitur ini memperlihatkan jurnal dan catatan dalam tampilan node dan garis hubungannya. Fitur ini membantu untuk identifikasi jalur hubungan (linking) antar jurnal dan catatan anda dalam tampilan grafis. Diharapkan juga dapat membantu menemukan hubungan dari apa yang anda telah tulis, untuk mencari solusi atau ide baru.

---


### 26. Kustomisasi Tema (Advanced Custom)

Anda dapat menambahkan tema sendiri menggunakan *file* XML kustom.

*File* XML harus mengikuti format standar XML tema GtkSourceView.

Masukkan *file* XML tersebut ke dalam *folder*:

```text
share/gtksourceview-5/styles
```

> [!IMPORTANT]
> Pastikan memeriksa tata sintaks XML pada tema-tema yang sudah tersedia agar dapat disesuaikan dengan format XML tema kustom Anda. Kesalahan format dapat menyebabkan tema tidak terbaca dengan baik oleh aplikasi.

---

## Performa dan Teknologi

JurnalTX dikembangkan untuk menunjang kebutuhan *journaling* dengan penggunaan sumber daya komputer yang ringan, tanpa membebani CPU dan RAM secara berlebihan.

Berdasarkan hasil pengujian menggunakan komputer dengan **prosesor Intel Core i5 dual-core; 4 thread** di versi linux:

| Komponen | Hasil Pengujian |
|---|---|
| Konsumsi CPU | Maksimal sekitar 7% |
| Penggunaan RAM | Maksimal sekitar 50 MB |

> [!NOTE]
> Kalau di versi windows, coba saja anda yang cek deh ya. Mudah-mudahan mah ringan.

Hal ini karena JurnalTX bukan aplikasi berbasis mini browser, melainkan aplikasi desktop sepenuhnya (*full desktop application*).

Aplikasi ini dibangun menggunakan bahasa pemrograman python dan library pendukungnya.

---

## Dukungan dan Pengembangan

JurnalTX Versi 1.4.0 tersedia **100% gratis dan privat** untuk digunakan.

Jika anda memiliki saran, masukan, laporan masalah, atau pengalaman selama menggunakan aplikasi ini, silakan menyampaikannya melalui tab **Issues** pada GitHub.

[GitHub – mrc24tx](https://github.com/mrc24tx)

Masukan dari pengguna sangat berguna untuk proses penyempurnaan dan pengembangan fitur pada versi berikutnya.

---

## Donasi

Jika Anda merasa aplikasi JurnalTX bermanfaat dan ingin memberikan apresiasi atas pengembangannya, anda dapat memberikan donasi melalui *link* sociabuzz berikut:

[Sosianesia's Sociabuzz](https://sociabuzz.com/sosianesia/donate)

Dukungan Anda menjadi salah satu motivasi untuk terus mengelola dan mengembangkan Aplikasi JurnalTX.

---

Lihat di Youtube tentang standar pemakaian v1.0.0:

### TUTORIAL - INSTALASI N CARA PAKAI APLIKASI GRATIS JURNALTX | APLIKASI NOTES LEBIH RINGAN DARI LOGSEQ

[![TUTORIAL - INSTALASI N CARA PAKAI APLIKASI GRATIS JURNALTX | APLIKASI NOTES LEBIH RINGAN DARI LOGSEQ](https://img.youtube.com/vi/Npz5gsmW2Dg/0.jpg)](https://www.youtube.com/watch?v=Npz5gsmW2Dg)

---

> [!TIP]
> **Selamat memulai mencatat hal-hal penting dengan privat, leluasa, dan penuh gaya.**

Salam Journaling,

<img width="50" height="50" alt="mrc24tx-Logo" src="https://github.com/user-attachments/assets/c72969e3-d80b-4ba2-bcc3-0a4c303e8be5" />

**<ins>mrc24tx</ins>**
