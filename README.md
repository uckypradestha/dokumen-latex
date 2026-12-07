# Template Dokumen Teknik Komputer

Repository ini berisi template dokumen berbasis **LaTeX** untuk mendukung penyusunan dokumen akademik di lingkungan Program Studi Teknik Komputer, Fakultas Teknik, Universitas Jenderal Soedirman.

Template menggunakan ukuran kertas A4 dan dapat disesuaikan dengan kebutuhan dokumen.

## 1. Struktur Direktori

```text
DOKUMEN TEKOM/
│
├── img/
│   └── logo_unsoed_line.png
│
├── README.md
├── LICENSE
└── dokumen.tex
```

Keterangan:
- img/: Folder penyimpanan gambar dan aset visual.
- logo_unsoed_line.png: Logo Universitas Jenderal Soedirman untuk kop dokumen.
- dokumen.tex: File utama LaTeX.
- README.md: Dokumentasi dan petunjuk penggunaan.
- LICENSE: Informasi lisensi repository.

## 2. Persiapan

Pastikan perangkat telah memiliki perangkat lunak berikut:
1. Visual Studio Code sebagai editor LaTeX.
2. LaTeX Distribution, seperti TeX Live atau MiKTeX.
3. LaTeX Workshop Extension pada Visual Studio Code (direkomendasikan).
   
## 3. Cara Menggunakan Template
1. Clone atau download repository ini.
2. Buka folder repository menggunakan Visual Studio Code.
3. Buka file dokumen.tex.
4. Sesuaikan identitas dokumen dan informasi yang diperlukan.
5. Simpan perubahan.
6. Kompilasi menggunakan pdfLaTeX.
   
Kompilasi melalui terminal:

```bash
pdflatex dokumen.tex
```

Jika berhasil, file dokumen.pdf akan dihasilkan pada direktori yang sama.

## 4. Bagian yang Perlu Disesuaikan

### A. Identitas Institusi
Sesuaikan nama kementerian, universitas, fakultas, alamat, nomor telepon, website, dan email sesuai kebutuhan.

Contoh:
```
{\large\textbf{KEMENTERIAN PENDIDIKAN TINGGI, SAINS, DAN TEKNOLOGI}}\\[3pt]

{\large\textbf{UNIVERSITAS JENDERAL SOEDIRMAN}}\\[3pt]

{\large\textbf{FAKULTAS TEKNIK}}\\[3pt]
```

Informasi alamat dan kontak:
```
{\small
Jalan Mayor Jenderal Sungkono Km 5, Blater Purbalingga 53371\\
Telepon: (0281) 623 456, Fax: (0281) 623 457\\
Website: www.ft.unsoed.ac.id, Email: ft@unsoed.ac.id
}
```

### B. Logo Institusi
Logo dapat diganti sesuai kebutuhan dengan menyesuaikan nama dan lokasi file gambar.
```
\includegraphics[
    width=0.95\linewidth,
    height=2.8cm,
    keepaspectratio
]{img/logo_unsoed_line.png}
```

Keterangan parameter:
Parameter	Fungsi
```
width=0.95\linewidth	Mengatur lebar logo
height=2.8cm	Membatasi tinggi maksimum logo
keepaspectratio	Mempertahankan proporsi gambar
```

Pastikan file gambar berada di dalam folder img.

### C. Ukuran dan Posisi Logo serta Kop
Pengaturan lebar logo dan teks kop terdapat pada bagian berikut:
```
\begin{minipage}[c]{0.20\textwidth}
    ...
\end{minipage}
\hfill
\begin{minipage}[c]{0.78\textwidth}
    ...
\end{minipage}
```

Keterangan:
- `0.20\textwidth`: Alokasi lebar untuk logo.
- `0.78\textwidth`: Alokasi lebar untuk teks kop.
- `\hfill`: Memberikan jarak fleksibel antara logo dan teks kop.
- `[c]`: Menyelaraskan posisi vertikal di tengah.
Catatan: Total lebar kedua minipage harus tetap menyediakan ruang untuk \hfill dan tidak melebihi \textwidth.

### D. Identitas Dokumen
Bagian identitas dokumen dapat disesuaikan berdasarkan jenis dokumen yang dibuat.
```
\begin{center}

    Lorem Ipsum\\[3pt]

    {\fontsize{17}{22}\selectfont
    \textbf{TK24xxxx - Lorem Ipsum}}\\[5pt]

    Program Studi Teknik Komputer\\
    Semester xxx 20xx/20xx

\end{center}
```

Sesuaikan informasi berikut:
- Lorem Ipsum: Jenis atau nama dokumen.
- TK24xxxx: Kode atau nomor dokumen.
- Lorem Ipsum: Judul dokumen.
- Semester xxx 20xx/20xx: Informasi semester dan tahun akademik.
  
### E. Pengaturan Margin dan Ukuran Kertas
Pengaturan halaman terdapat pada bagian:
```
\geometry{
    left=3cm,
    right=3cm,
    top=2cm,
    bottom=2cm
}
```

Ukuran kertas yang digunakan adalah A4 dengan pengaturan margin:
Bagian	Ukuran
Kiri	3 cm
Kanan	3 cm
Atas	2 cm
Bawah	2 cm

Nilai margin dapat diubah sesuai kebutuhan dokumen.

### F. Pengaturan Ukuran Font
Pengaturan ukuran font judul dokumen:
```
{\fontsize{17}{22}\selectfont
\textbf{TK24xxxx - Lorem Ipsum}}
```

Keterangan:
- `17`: Ukuran font dalam point.
- `22`: Jarak antarbaris dalam point.
- `\selectfont`: Mengaktifkan ukuran font yang ditentukan.
  
## 5. Paket LaTeX yang Digunakan
Template menggunakan beberapa package berikut:
| Package | Fungsi |
| :--- | :--- |
| `amsmath` | Mendukung penulisan persamaan matematika |
| `graphicx` | Menyisipkan dan mengatur gambar |
| `geometry` | Mengatur ukuran kertas dan margin |
| `float` | Mengatur posisi objek float |
| `enumitem` | Mengatur format daftar |
| `tabularx` | Membuat tabel dengan lebar fleksibel |

Package tambahan dapat dimasukkan pada bagian preamble, yaitu sebelum \begin{document}.

## 6. Troubleshooting
Beberapa kendala yang mungkin muncul:
| No | Kendala | Solusi |
| :--- | :--- | :--- |
| 1 | Logo tidak muncul | Periksa lokasi file gambar. Pastikan file berada di dalam folder `img` dan nama file sesuai dengan pemanggilan pada kode LaTeX. |
| 2 | Error *File Not Found* | Pastikan file gambar tersedia dan penulisan *path* sudah benar. |
| 3 | Kop dokumen melewati batas margin | Periksa kembali pembagian lebar `minipage`. Pastikan total lebar tidak melebihi `\textwidth`. |
| 4 | Perubahan tidak muncul pada PDF | Simpan file `.tex`, kemudian lakukan kompilasi ulang. |

## 7. Pengembangan Template
Template ini dapat dikembangkan untuk berbagai kebutuhan dokumen akademik, antara lain:
- Surat dan dokumen administrasi akademik.
- Lembar pengesahan.
- Laporan praktikum.
- Laporan kegiatan akademik.
- Dokumen perkuliahan.
- Dokumen pendukung kegiatan Program Studi Teknik Komputer.

Pengguna dipersilakan melakukan penyesuaian dan pengembangan template sesuai kebutuhan, dengan tetap memperhatikan ketentuan lisensi serta penggunaan identitas visual institusi.

Repository ini dikembangkan sebagai sarana berbagi dan standardisasi template dokumen berbasis LaTeX.
