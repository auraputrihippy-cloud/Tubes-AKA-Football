# AKA Football Formation LCS Lab

Aplikasi statis untuk membandingkan **Longest Common Subsequence (LCS)** secara iteratif dan rekursif bermemoisasi. Data pemain dimuat otomatis dari salah satu CSV di folder `archive`. Pengguna dapat memilih edisi FIFA 17 sampai FIFA 23 dari halaman; tidak perlu mengunggah CSV.

🌐 **Website publik:** [akafootball.netlify.app](https://akafootball.netlify.app/)

Buka tautan tersebut untuk memakai versi yang sudah dideploy. Pilih edisi FIFA 17–23 pada halaman. File edisi terpilih dimuat otomatis di browser dari folder `archive` yang ikut dipublikasikan bersama situs.

## Jalankan lokal

Dari Terminal, masuk ke folder proyek lalu jalankan:

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`. Jangan membuka `index.html` sebagai `file://`, karena browser biasanya memblokir `fetch()` ke CSV lokal.

## Deploy dan perbarui situs Netlify

Situs proyek ini sudah dideploy di [akafootball.netlify.app](https://akafootball.netlify.app/). Jika ada perubahan kode atau dataset, deploy ulang seluruh isi folder proyek sebagai situs statis. Pastikan semua tujuh CSV ikut terunggah dan folder `archive` berada di root yang sama dengan `index.html`. Aplikasi mengambil file yang dipilih melalui path relatif di folder `archive`, sehingga tetap bisa dimuat di domain publik Netlify tanpa backend.

## Cara menggunakan

1. Pilih edisi pada bagian **Dataset Kaggle · edisi FIFA**. Tunggu status berubah menjadi **Dataset aktif**. Jika gagal, periksa apakah file edisi itu ikut ter-deploy di folder `archive`.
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
- `archive/FIFA17_official_data.csv` hingga `archive/FIFA23_official_data.csv`: tujuh edisi yang tersedia pada pemilih dataset.

**Catatan dataset:** ketujuh file siap digunakan, tetapi aplikasi memuat hanya edisi yang dipilih. Saat pertama dibuka, pilihan awal adalah FIFA 22. Ketika pengguna mengganti edisi, aplikasi mengambil CSV edisi tersebut dan membangun ulang pilihan sumber Tim A/B. Cara ini mencegah browser membaca tujuh file besar sekaligus.

## Algoritma

LCS mencari subsekuens terpanjang yang muncul dalam urutan yang sama pada dua daftar posisi. Elemen boleh dilewati, tetapi urutan relatif harus dipertahankan.

- **Iteratif (`lcsIter`)** mengisi tabel DP dari indeks kecil ke besar. Waktu dan ruang: `Θ(n·m)`.
- **Rekursif (`lcsRec`)** memecah masalah menjadi state `(i,j)` dan menyimpan hasil di memo. Waktu worst-case `Θ(n·m)`; ruang memo `Θ(n·m)`, dengan stack rekursi sampai `O(n+m)`.
- **Keduanya** menjalankan pengukuran iteratif dan rekursif untuk pasangan urutan yang sama agar hasil waktu dan panjang LCS bisa dibandingkan.

Pengukuran milidetik bergantung pada perangkat dan kondisi browser. Kesamaan kelas kompleksitas tidak berarti waktu aktual kedua implementasi harus sama.
