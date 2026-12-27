# Velvet

Kumpulan aplikasi HTML kecil yang dipakai di HP. Tiap file berdiri sendiri.

## Aplikasi utama

| File | Nama | Kegunaan |
|---|---|---|
| `index.html` | PromptStudio | Kartu prompt, foto variasi, file referensi, bantuan Gemini, sinkron terenkripsi ke Koofr. |
| `foto.html` | Galeri Foto | Galeri per kategori, favorit, judul AI, cek kembar, sinkron terenkripsi ke Koofr. |
| `temporary.html` | Cadangan Prompt | Simpan prompt dan variasi gambar, lalu ekspor `.json` untuk diimpor di `index.html`. |

## Alat tambahan

| File | Kegunaan |
|---|---|
| `github-push.html` | Upload, ganti nama, dan push file ke GitHub dari HP, serta cek status GitHub Pages. |
| `enkidu.html` | Chat karakter Enkidu (Gemini), dengan gambar pose dan pencarian web. |
| `unduh-x.html` | Unduh video dari X.com. |
| `split.html` | Layar terbagi: putar video dari HP sambil membuka galeri/halaman lain. |

## Alat pemeriksaan

| File | Kegunaan |
|---|---|
| `cek-data.html` | Melihat data yang tersimpan di browser (hanya membaca). |
| `cek-cache.html` | Memindai Cache Storage dan IndexedDB, lalu mengekspor gambar atau teksnya. |
| `tes-koofr.html` | Tes unduh file dari Koofr. Bisa membuat salinan sementara di Koofr lalu menghapusnya. |

## File data

| File | Isi |
|---|---|
| `prompts (1).txt` | Daftar prompt referensi. |
| `prompts (2).txt` | Cadangan daftar prompt, dimuat oleh PromptStudio. |

## Penting

- **Penyimpanan:** data ada di browser HP. "Hapus data situs" menghapus data semua aplikasi di alamat yang sama.
- **Koofr:** `index.html` dan `foto.html` membutuhkan link Worker, email, app password, dan kode enkripsi. Kalau kode enkripsi hilang, cadangan tidak bisa dibuka.
- **Akhiran file:** pakai `.enc`. Unduhan file `.bin` lewat Worker pernah gagal.
- **Keamanan:** jangan unggah token, password, kode enkripsi, atau file ekspor `.json` ke repo.