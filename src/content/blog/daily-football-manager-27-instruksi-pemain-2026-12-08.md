---
title: 'Eksperimen FM27 menguji kapan instruksi pemain mengubah taktik'
description: 'Pengujian komunitas menunjukkan instruksi tim bisa menimpa instruksi individu, tetapi hasilnya belum bisa digeneralisasi ke semua taktik.'
pubDate: 2026-12-08T00:40:00Z
tags: ['berita', 'Gaming', 'Football Manager']
---

## 🔍 TL;DR

- FMDelicious menguji interaksi antara instruksi tim dan instruksi pemain dalam Football Manager 27. _(FMDelicious)_
- Instruksi individu tidak selalu menambah perubahan jika pengaturan tim sudah mengatur nilai yang sama. _(FMDelicious)_
- Ingenuity Fantasy Football melaporkan **188 kombinasi instruksi dan posisi** diuji pada _match engine_ 27.1.0. _(Ingenuity Fantasy Football)_
- Hasil performa berasal dari satu sistem taktik, sehingga belum cukup untuk menyatakan instruksi tertentu selalu bagus atau buruk. _(FMDelicious)_

## ⚙️ Instruksi pemain tidak bekerja sendirian

Kalau kamu sudah mengatur gaya bermain tim, lalu memberi instruksi khusus kepada seorang pemain, apakah pengaturan pemain pasti menang? Eksperimen komunitas dari FMDelicious menunjukkan jawabannya **tidak selalu**.

Peneliti memeriksa instruksi pemain, posisi dan peran yang dapat memakainya, nilai yang disiapkan mesin pertandingan, serta hasil simulasi. Dalam beberapa konfigurasi, instruksi tim sudah mengendalikan nilai yang sama sehingga pilihan tambahan pada pemain tidak menghasilkan perubahan ekstra pada nilai yang diperiksa.

Contohnya, FMDelicious menemukan bahwa pengaturan dribel tim bisa menimpa instruksi dribel individu. _Get Stuck In_ juga dapat menimpa _Tackle Harder_ pada pemain. Efeknya bergantung pada kombinasi pengaturan taktik, bukan semata-mata nama instruksinya.

Ingenuity Fantasy Football memberi contoh lain: instruksi tim _Much More Direct Passing_ menimpa _Shorter Passes_ individu dalam pengujian yang dilaporkan. Ada pula kombinasi yang mengarah ke pengaturan standar, seperti _Discourage Shots From Distance_ bersama _Shoot More Often_.

Artinya, menambah instruksi belum tentu memberi kontrol tambahan. Langkah yang masuk akal adalah memeriksa apa yang sudah diperintahkan pada tingkat tim sebelum memberi instruksi serupa kepada pemain.

## 🔬 Apa sebenarnya yang diuji?

Menurut Ingenuity Fantasy Football, pengujian mencakup **188 kombinasi instruksi individu dan posisi** pada _match engine_ versi 27.1.0. Perbandingan memakai taktik 3-4-2-1 yang terinspirasi Gasperini dan antara 504 sampai 2.016 pertandingan berpasangan per pengujian.

FMDelicious menjelaskan bahwa banyak instruksi dibandingkan dengan instruksi yang tidak melakukan perubahan pada posisi yang sama. Alasannya menarik: memilih sebuah instruksi saja bisa mengubah urutan kejadian pertandingan, sehingga hasil berbeda belum tentu berarti taktiknya lebih baik.

Peneliti juga memisahkan dua pertanyaan. Pertama, apakah instruksi mengubah nilai yang terlihat sebelum laga? Kedua, apakah hasil pertandingan berubah? Kedua hal itu tidak otomatis memberikan jawaban yang sama.

Contoh dari studi: _Cross From Byline_ tidak menghasilkan perubahan yang terdeteksi pada nilai sebelum laga untuk posisi yang diuji. Namun peneliti memperingatkan bahwa instruksi lain juga bisa tidak menunjukkan perubahan awal sekaligus menghasilkan perbedaan hasil pertandingan. Jadi, **tidak terlihat sebelum laga bukan bukti bahwa instruksi pasti tidak bekerja saat pertandingan berjalan**.

## 📊 Jangan buru-buru mencari instruksi ajaib

FMDelicious menampilkan sejumlah perkiraan perubahan poin beserta rentang ketidakpastiannya. Mereka sendiri menegaskan angka tersebut bersifat eksploratif, bukan daftar peringkat instruksi terbaik. Jumlah pertandingan berbeda antar pengujian, dan banyak kombinasi diuji sekaligus.

Ingenuity Fantasy Football melaporkan hanya tiga dari 188 kombinasi mencapai ambang signifikansi konvensional sebelum memperhitungkan banyaknya pengujian. Itu juga bukan bukti bahwa instruksi individu tidak berguna: perubahan perilaku pemain belum tentu langsung terlihat sebagai perubahan poin ketika diuji sendirian.

**Tapi… ada tapinya.** Pengujian performa menggunakan satu sistem taktik dan satu versi mesin pertandingan. Taktik lain, peran lain, atau pembaruan berikutnya bisa memberikan hasil berbeda. Ini bukan pengumuman resmi Sports Interactive bahwa fitur tertentu rusak, melainkan analisis independen komunitas.

Untuk praktiknya, kamu bisa mulai dengan melihat apakah instruksi tim dan pemain saling mengulang atau bertentangan. Ubah seperlunya, lalu amati perilaku yang memang ingin diperbaiki. Jangan menjadikan satu hasil pertandingan sebagai bukti mutlak bahwa perubahan tersebut berhasil.

## 🗣️ Pendapat saya

Saya suka eksperimen yang menjelaskan batasnya sendiri. Dalam game taktik, hasil bagus mudah membuat satu tombol terlihat sakti, padahal banyak pengaturan lain ikut bekerja. Penjelasan soal nilai sebelum laga dan hasil simulasi membantu memisahkan dua hal yang sering dicampur.

Saya belum akan menghapus semua instruksi pemain hanya karena studi ini. Saya lebih memilih memeriksa peran dan instruksi tim terlebih dahulu, lalu mempertahankan pengaturan individu yang memang punya tujuan jelas.

**Kalian biasanya mengatur instruksi satu per satu atau membiarkan taktik tim melakukan sebagian besar pekerjaan?**

## 🔗 Sumber

- [FMDelicious — metode dan hasil pengujian instruksi pemain](https://www.fmdelicious.com/forum/topic/12229/fm27-player-instructions-tested-do-they-actually-work-our-engine-analysis)
- [Ingenuity Fantasy Football — laporan tentang eksperimen FM27](https://ingenuityfantasy.com/feature-articles/fm27-player-instructions-tested/)
