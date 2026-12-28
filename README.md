# AKA Football Formation LCS Lab

Aplikasi statis untuk membandingkan **Longest Common Subsequence (LCS)** secara iteratif dan rekursif bermemoisasi. Data pemain dibaca otomatis dari `archive/FIFA22_official_data.csv`; pengguna tidak perlu memilih atau mengunggah CSV.

## Jalankan lokal

Dari Terminal, masuk ke folder proyek lalu jalankan:

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`. Jangan membuka `index.html` sebagai `file://`, karena browser biasanya memblokir `fetch()` ke CSV lokal.

## Deploy ke Netlify

Deploy seluruh isi folder proyek sebagai situs statis. Pastikan `archive/FIFA22_official_data.csv` ikut terunggah dan folder `archive` berada di root yang sama dengan `index.html`. Aplikasi mengambil CSV melalui URL relatif `archive/FIFA22_official_data.csv`, sehingga pemanggilan tetap bekerja di domain publik Netlify. Tidak perlu backend.

## Cara menggunakan

1. Tunggu status Dataset Kaggle berubah menjadi **Dataset aktif**. Jika gagal, periksa apakah folder `archive` ikut ter-deploy.
2. Pilih **Iteratif**, **Rekursif**, atau **Keduanya**.
3. Pilih skenario: normal, terbaik rekursif (urutan identik), atau terburuk rekursif (tanpa posisi yang cocok).
4. Pilih sumber Tim A dan Tim B. Sumber dapat berupa formasi simulasi atau kelompok dari CSV.
5. Atur `n`, lalu tekan **Jalankan satu ukuran**; atau isi seri ukuran dan tekan **Jalankan benchmark seri**.
6. Baca panjang LCS, persentase kemiripan, tabel waktu, grafik, dan garis pencocokan pada papan taktik.

`n` adalah panjang urutan posisi yang dibandingkan. Jika kelompok data lebih pendek dari `n`, urutan pemain diulang. Dataset diproses di browser dan tidak dikirim ke server aplikasi.

## Struktur utama

- `index.html`: antarmuka dan kontrol algoritma.
- `script.js`: parsing CSV, pembentukan urutan, algoritma LCS, benchmark, tabel, papan taktik, dan grafik.
- `style.css`: tampilan responsif.
- `archive/FIFA22_official_data.csv`: dataset bawaan yang dimuat otomatis.
- `archive/FIFA17_official_data.csv` hingga `FIFA23_official_data.csv`: arsip dataset yang tersedia; versi aktif saat ini FIFA22.

## Algoritma

LCS mencari subsekuens terpanjang yang muncul dalam urutan yang sama pada dua daftar posisi. Elemen boleh dilewati, tetapi urutan relatif harus dipertahankan.

- **Iteratif (`lcsIter`)** mengisi tabel DP dari indeks kecil ke besar. Waktu dan ruang: `Θ(n·m)`.
- **Rekursif (`lcsRec`)** memecah masalah menjadi state `(i,j)` dan menyimpan hasil di memo. Waktu worst-case `Θ(n·m)`; ruang memo `Θ(n·m)`, dengan stack rekursi sampai `O(n+m)`.
- **Keduanya** menjalankan pengukuran iteratif dan rekursif untuk pasangan urutan yang sama agar hasil waktu dan panjang LCS bisa dibandingkan.

Pengukuran milidetik bergantung pada perangkat dan kondisi browser. Kesamaan kelas kompleksitas tidak berarti waktu aktual kedua implementasi harus sama.
