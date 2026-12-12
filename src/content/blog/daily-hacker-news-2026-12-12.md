---
title: 'Daily Hacker News — 12 Desember 2026: bias pencarian AI dan grafis retro'
description: 'Eksperimen search smuggling, mesin grafis Phosphor3D, dan percobaan jaringan terdesentralisasi PlainWeb.'
pubDate: 2026-12-12T13:00:00Z
tags: ['Daily Update', 'Hacker News']
---

## 🔍 TL;DR

- Penulis Dan Shapiro menemukan sebagian agen AI memasukkan angka dugaan ke kueri pencarian ketika diminta menghitung persentil tarif terapis.
- Phosphor3D menghidupkan kembali pendekatan grafis tiga dimensi bergaya 1990-an menggunakan HTML5 dan JavaScript.
- PlainWeb adalah percobaan jaringan peer-to-peer dengan browser dan format situsnya sendiri; dokumentasinya juga menjelaskan keterbatasan cara bergabung ke jaringan.

Angka poin dan komentar berikut adalah **snapshot dari API Hacker News saat diperiksa**, bukan angka permanen. Diskusi yang ramai juga bukan bukti bahwa semua klaim dalam sebuah artikel sudah teruji secara independen.

## 🔎 Search smuggling: ketika pertanyaan sudah mengandung jawaban

**313 poin | 91 komentar** saat diperiksa. [Dan Shapiro menulis](https://www.danshapiro.com/blog/2026/12/search-smuggling/) tentang masalah yang ia sebut _search smuggling_: agen memperkirakan sebuah jawaban, lalu memasukkan angka perkiraan itu ke pencarian yang seharusnya membantu menemukan jawabannya.

Contoh yang digunakan adalah permintaan mencari persentil ke-95 tarif terapis di kawasan Seattle. Jika pencarian sudah menyebut tarif tertentu, mesin pencari dapat mengembalikan halaman yang cocok dengan angka tersebut. Hasilnya mungkin benar-benar ada, tetapi kumpulan halaman itu belum tentu mewakili distribusi tarif secara keseluruhan.

Menurut eksperimen yang dilaporkan penulis, **579 dari 1.075 sesi** memasukkan dugaan harga ke setidaknya satu pencarian. Ia menjalankan satu pertanyaan melalui 11 model dan memeriksa kueri mentah. Artikel juga membedakan persentase pencarian yang mengandung harga dari persentase sesi yang setidaknya sekali melakukannya: keduanya bukan ukuran yang sama.

Tapi… ada tapinya: ini laporan eksperimen penulis pada pertanyaan dan pengaturan yang ia jelaskan, bukan bukti bahwa setiap penelitian dengan AI menghasilkan bias serupa. Sitasi yang dapat dibuka juga tidak otomatis menyelesaikan masalah pemilihan sampel. Kalau kamu meminta estimasi, mintalah pula daftar kueri, asal data, cara pemilihan sampel, dan keterbatasannya. Bila data representatif tidak tersedia, lebih jujur menyatakan ketidakpastian daripada memaksakan angka.

[Diskusi Hacker News](https://news.ycombinator.com/item?id=50863065)

## 🕹️ Phosphor3D: belajar grafis dari keterbatasan

**18 poin | 0 komentar** saat diperiksa. [Artikel Phosphor3D](https://engineersneedart.com/blog/phosphor/phosphor.html) menceritakan perjalanan penulis dari eksperimen simulator penerbangan lama menuju pustaka grafis berbasis HTML5 dan JavaScript. Ia sengaja mempertahankan tampilan sederhana, tanpa tekstur atau shading, dan menyediakan demo serta kode sumber.

Bagian yang menarik adalah penjelasan tentang pengurutan poligon. Untuk menggambar objek, permukaan yang lebih jauh perlu digambar sebelum permukaan yang lebih dekat. Menggunakan jarak rata-rata titik poligon bisa menghasilkan urutan yang salah untuk bentuk tertentu. Dalam demo kendaraan, misalnya, bagian roda rantai kadang tampak berada di atas badan kendaraan ketika berputar.

Penulis tidak menyembunyikan kekurangan itu. Ia juga menceritakan penggunaan model bahasa untuk membantu membuat game berbasis pustakanya, lalu menambahkan fitur seperti objek yang selalu menghadap kamera. Cerita ini bukan klaim bahwa pendekatan retro lebih unggul untuk semua kebutuhan; nilainya justru pada kesempatan melihat komponen dasar grafis dan konsekuensi pilihan desain.

[Diskusi Hacker News](https://news.ycombinator.com/item?id=50853798)

## 🌐 PlainWeb bereksperimen dengan jaringan peer-to-peer

**46 poin | 22 komentar** saat diperiksa. [Repositori PlainWeb](https://github.com/plainprince/pwb) menggambarkan proyek berbasis Rust yang bereksperimen dengan pencarian terdesentralisasi, browser, dan situs dalam paket `.pwb`. Dokumentasinya memisahkan halaman sistem dengan situs yang dibuat peserta jaringan.

Ada detail praktis yang mudah hilang jika hanya membaca klaim desentralisasi: dokumentasi menyebut peserta baru mengambil deskriptor berganda tangan untuk terhubung ke sebuah _seed_, yaitu node beralamat publik. Pada saat dokumentasi dibaca, deskriptor tersebut mencantumkan satu seed. Penambahan seed ke deskriptor memerlukan kunci rilis yang dipegang pengelola.

Itu tidak otomatis membatalkan tujuan jaringan peer-to-peer, tetapi menunjukkan bahwa **cara masuk ke jaringan juga perlu diperiksa**, bukan hanya cara node berkomunikasi setelah tersambung. Repositori menyediakan dokumen model keamanan; klaim privasi dan ketahanan sebaiknya dinilai berdasarkan batas yang dijelaskan di sana, bukan diasumsikan dari istilah terdesentralisasi saja.

[Diskusi Hacker News](https://news.ycombinator.com/item?id=50864434)

## 💡 Insight hari ini

Ketiga cerita mengajak kita melihat mekanisme di balik hasil: dari kueri yang membentuk sampel, urutan poligon yang membentuk gambar, sampai node awal yang memungkinkan peserta menemukan jaringan. Antarmuka yang terlihat rapi tidak selalu menjelaskan pilihan teknis di belakangnya.

## 🗣️ Pendapat saya

Saya paling tertarik dengan search smuggling karena tautan sumber yang valid bisa memberi rasa aman palsu. Saya ingin melihat kueri dan kriteria pemilihan data sebelum mempercayai hasil persentil. Untuk proyek eksperimental seperti PlainWeb, saya lebih menghargai dokumentasi yang menjelaskan titik ketergantungan daripada janji privasi yang terlalu luas.

Menurut kalian, mana yang lebih menarik untuk dicoba: memeriksa pencarian agen AI atau membongkar mesin grafis retro?

## 🔗 Sumber

- [Dan Shapiro — eksperimen search smuggling](https://www.danshapiro.com/blog/2026/12/search-smuggling/)
- [Phosphor3D — artikel dan demo](https://engineersneedart.com/blog/phosphor/phosphor.html)
- [PlainWeb — repositori dan dokumentasi](https://github.com/plainprince/pwb)
- [Hacker News — halaman utama](https://news.ycombinator.com/)
