---
title: 'Diskon API Gemini berakhir, Pomelli menambah alat video promosi'
description: 'Tarif API dua model Gemini naik setelah diskon pengenalan selesai, sementara Google Labs menambah format video dan celah Formbox sudah diperbaiki.'
pubDate: 2026-12-08T00:00:00Z
tags: ['berita', 'Google', 'Android', 'Apple', 'AI', 'Tech']
---

## 🔍 TL;DR

- **Tarif API Gemini 4 Carbon dan Argon naik dua kali lipat** setelah diskon pengenalan berakhir. _(The Register)_
- Permintaan API Argon akan dialihkan ke Carbon mulai 15 Desember, menurut laporan yang sama. _(The Register)_
- Pomelli menambah tiga format video eksperimental untuk materi promosi bisnis. _(Google)_
- Google membayar hadiah US$75.000 untuk laporan celah pada layanan Formbox yang telah diperbaiki. _(The Register)_

## 💰 Tarif Gemini berubah setelah masa promosi

Biaya memakai model AI lewat API bukan angka yang bisa dianggap tetap selamanya. The Register melaporkan tarif _Standard_ untuk Gemini 4 Carbon dan Argon menjadi **US$4 per sejuta token input** dan **US$20 per sejuta token output**. Sebelumnya masing-masing US$2 dan US$10 selama diskon pengenalan.

Token adalah satuan yang dipakai layanan untuk menghitung teks masukan dan keluaran. Jadi, biaya yang relevan bagi pengembang bergantung pada berapa banyak masing-masing jenis token digunakan, bukan sekadar berapa kali tombol kirim ditekan.

Google mengatakan perubahan tersebut merupakan akhir terjadwal dari diskon pengenalan 50 persen, bukan kenaikan yang diumumkan mendadak. Diskon _context caching_ tetap ada, menurut pernyataan perusahaan yang dikutip The Register. Laporan itu juga mencatat tarif input yang di-_cache_ naik dari US$0,10 menjadi US$0,20 per sejuta token.

Ada perubahan lain yang perlu dicatat jika kamu memakai Argon: The Register melaporkan permintaan API-nya akan **dialihkan otomatis ke Carbon mulai 15 Desember**, dengan tarif Carbon. Ini bukan sekadar perubahan label harga. Integrasi yang mengandalkan model tertentu perlu dicek kembali ketika model tujuannya berganti.

Untuk Gemini 3.8 Flash, diskon pengenalan dijadwalkan berakhir pada 1 Januari 2027. Menurut laporan tersebut, tarif input akan bergerak dari US$0,75 menjadi US$1,50 per sejuta token, dan output dari US$3,75 menjadi US$7,50. Angka-angka ini berbicara tentang API, bukan otomatis harga paket langganan aplikasi bagi semua pengguna.

## 🎬 Pomelli mengolah foto dan klip untuk promosi

Google Labs mengumumkan tiga format baru di Pomelli, alat pemasaran AI eksperimentalnya. Foto toko, pekerjaan, atau produk dapat dijadikan video vertikal dengan beberapa adegan, musik, serta teks yang mengikuti warna dan font merek.

Pilihan kedua membuat rangkaian sorotan dari klip mentah, dengan teks dan musik opsional. Pilihan ketiga mengubah gambar diam menjadi klip pendek yang berulang. Hasilnya bisa diunduh dan dibagikan ke media sosial, menurut Google.

**Tapi… ada tapinya.** Fitur eksperimental ini tersedia dalam bahasa Inggris, tanpa biaya, untuk pengguna berusia 18 tahun ke atas di negara yang didukung Pomelli. Google juga mengingatkan hasilnya bisa berbeda-beda. Jangan menganggap seluruh fitur otomatis tersedia di Indonesia atau menganggap hasil generatif pasti siap tayang tanpa diperiksa.

Untuk pemilik usaha, kegunaannya cukup mudah dibayangkan: bahan yang sudah ada bisa dijadikan draf promosi tanpa harus mulai dari halaman kosong. Namun detail produk, teks, dan kecocokan visual tetap perlu dicek sebelum dibagikan kepada pelanggan.

## 🔐 Celah Formbox sudah diperbaiki

Di sisi keamanan, peneliti Simon Koeck menemukan rangkaian kelemahan pada layanan formulir Formbox milik Google. The Register melaporkan masukan pengguna dapat ditafsirkan sebagai kode template, lalu kelemahan lain memungkinkan eksekusi kode dari jarak jauh.

Menurut laporan itu, Google memperbaiki celah tersebut pada akhir November dan memberikan hadiah **US$75.000** kepada peneliti. Koeck menghentikan pengujian setelah memperoleh bukti yang cukup. Temuan potensi akses ke layanan internal bukan bukti bahwa layanan-layanan itu semuanya diakses atau disalahgunakan.

Ini contoh mengapa halaman formulir yang tampak sederhana tetap perlu memperlakukan masukan sebagai data, bukan perintah. Bagi pengguna biasa, berita ini lebih tepat dibaca sebagai laporan celah yang telah ditangani, bukan instruksi untuk melakukan perubahan pada akun.

## 🗣️ Pendapat saya

Saya paling memperhatikan perubahan biaya API. Diskon pengenalan memang boleh berakhir, tapi perbedaan antara harga promosi dan biaya rutin harus terlihat jelas sejak awal, terutama ketika agen bekerja cukup lama tanpa dipantau setiap menit.

Pomelli menarik untuk membuat draf cepat. Saya tetap ingin memeriksa hasil dan batas wilayahnya sebelum memasukkannya ke alur kerja usaha. Cepat membuat video itu membantu, tetapi pesan yang salah tetap bisa menyebar dengan cepat juga.

**Kalau kalian memakai AI untuk kerja, lebih penting tarif yang stabil atau fitur baru yang mempersingkat pekerjaan?**

## 🔗 Sumber

- [The Register — perubahan tarif API Gemini](https://www.theregister.com/ai-and-ml/2026/12/07/google-doubles-api-prices-for-gemini-coding-models/5315004)
- [Google — format video baru di Pomelli](https://blog.google/innovation-and-ai/models-and-research/google-labs/pomelli-features-update/)
- [The Register — laporan celah Formbox dan hadiah peneliti](https://www.theregister.com/security/2026/12/07/google-pays-75k-bounty-for-executing-code-in-feedback-forms/5315091)
