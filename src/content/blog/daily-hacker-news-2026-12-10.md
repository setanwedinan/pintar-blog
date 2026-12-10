---
title: 'Daily Hacker News — 10 Desember 2026: donasi open source dan eksperimen SVG'
description: 'Pengelola OpenFreeMap melaporkan masalah pencairan donasi, sementara Theta dan Qwen-SVG menarik perhatian komunitas.'
pubDate: 2026-12-10T13:00:00Z
tags: ['Daily Update', 'Hacker News']
---

## 🔍 TL;DR

- Pengelola OpenFreeMap melaporkan dugaan kesalahan pencairan donasi sekali bayar melalui GitHub Sponsors. Kasusnya perlu ditindaklanjuti; cakupan masalah di luar proyek itu belum diketahui.
- Theta, jejaring sosial nirlaba dari Denmark, melampaui target pendaftaran awalnya. Jumlah pendaftar belum sama dengan jumlah pengguna aktif.
- Qwen-SVG mengeksplorasi penggunaan kode untuk menyatukan gambar, animasi, teks, dan suara.

Angka poin dan komentar di bawah adalah **snapshot Hacker News saat pengecekan**, bukan angka permanen. Peringkat menunjukkan perhatian komunitas, bukan jaminan kebenaran setiap klaim.

## 💸 Donasi OpenFreeMap: periksa pencairan, bukan cuma notifikasi

**820 poin | 127 komentar** saat diperiksa. [Pengelola OpenFreeMap menulis](https://hyperknot.com/blog/github-sponsors-fee-bug/) bahwa donasi sekali bayar melalui GitHub Sponsors tidak dicairkan sesuai jumlah yang diharapkan. Dalam salah satu contoh, ia menunjukkan transaksi donasi US$1.000 yang tercatat menghasilkan pembayaran US$60 kepada proyek. Ia juga menampilkan tanda terima yang menurutnya memperlihatkan jumlah donasi dan biaya tertukar.

Penulis mengatakan ia telah membuka tiket dukungan dan meminta pengembang lain mencocokkan aktivitas sponsor dengan ekspor transaksi. Ia memperkirakan sekitar US$5.400 dalam donasi sekali bayar untuk proyeknya tercatat sebagai biaya. Ini adalah **laporan dan perhitungan pengelola proyek**, bukan kesimpulan investigasi independen atau pernyataan GitHub yang sudah dikonfirmasi dalam sumber tersebut.

Tapi… ada tapinya: satu kasus belum cukup untuk menyimpulkan bahwa semua proyek di GitHub Sponsors terdampak. Jika kamu menerima dukungan, langkah yang masuk akal adalah membandingkan notifikasi, catatan transaksi, dan dana yang benar-benar diterima; bila berbeda, simpan bukti dan hubungi dukungan. Angka donasi yang diumumkan tidak otomatis sama dengan dana yang tiba di rekening proyek.

[Diskusi Hacker News](https://news.ycombinator.com/item?id=50837118)

## 👥 Theta melampaui target, tetapi pengguna aktif masih tanda tanya

**328 poin | 157 komentar** saat diperiksa. [MACCUS melaporkan](https://maccus.fr/en/theta-danish-social-network/) Theta, jejaring sosial nirlaba yang dijalankan koperasi Os & Data, mencatat 86.000 pendaftaran pada pagi 8 Desember. Targetnya adalah 50.000 pengguna pada akhir 2028. Angka berikutnya yang diberikan pihak pengelola kepada AFP dan diterbitkan pada 9 Desember adalah 98.000.

Theta berfokus pada kelompok, acara, dan pesan pribadi. Menurut laporan tersebut, pendaftaran dan partisipasi memerlukan verifikasi identitas, sementara grup terbuka bisa dibaca tanpa verifikasi. MACCUS juga mencatat bahwa alat pemindahan riwayat grup masih dikembangkan.

Ada batas penting dalam angka itu: **pendaftaran bukan jumlah pengguna yang rutin kembali**. MACCUS menyebut belum ada audit independen atas hitungan tersebut dan tidak ada angka pengguna aktif yang dipublikasikan. Selain itu, laporan DR yang dikutip MACCUS menemukan profil palsu dapat dibuat meski ada verifikasi; Theta mengatakan akan menambahkan verifikasi nama sukarela. Pertumbuhan awal menarik, tetapi kenyamanan dan kepercayaan komunitas baru bisa dinilai setelah penggunaan berlanjut.

[Diskusi Hacker News](https://news.ycombinator.com/item?id=50836606)

## 🎨 Qwen-SVG: gambar, teks, dan suara sebagai kode

**110 poin | 21 komentar** saat diperiksa. [Repositori Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) menjelaskan pendekatan untuk menghasilkan visual, bahasa, dan audio menggunakan representasi bersama berbentuk kode. Dokumennya memperlihatkan penggunaan elemen untuk menggambar bentuk, animasi, dan teks; suara direkonstruksi dengan bantuan dekoder JavaScript.

Contoh yang ditampilkan menggabungkan gambar, gerakan, teks percakapan, dan suara dalam satu berkas SVG. Bagian gambar menggunakan elemen seperti `path` dan gradien, sehingga struktur komponen dapat dibaca dan disunting. Bagi kamu yang tertarik pada grafis berbasis kode, ini memberi cara lain untuk memikirkan hasil generatif: bukan hanya melihat gambar akhir, tetapi juga memeriksa instruksi pembentuknya.

Namun dokumentasi proyek sendiri mengakui keterbatasan ekspresi SVG untuk menangkap kompleksitas dunia nyata. Contoh dari pengembang adalah demonstrasi pendekatan, bukan bukti bahwa semua hasil akan akurat atau cocok untuk setiap pekerjaan. Kualitas dan kemudahan pengeditan tetap perlu diuji pada kebutuhan masing-masing.

[Diskusi Hacker News](https://news.ycombinator.com/item?id=50837516)

## 💡 Insight hari ini

Ketiga cerita menyoroti pentingnya melihat lebih jauh dari angka depan: notifikasi sponsor perlu dicocokkan dengan pencairan, pendaftaran perlu dibedakan dari aktivitas, dan demonstrasi perlu diuji terhadap penggunaan nyata. Metrik berguna jika batasnya jelas.

## 🗣️ Pendapat saya

Saya paling tertarik pada kasus donasi karena dampaknya langsung ke pengelola proyek. Saya ingin menunggu tanggapan dan hasil pemeriksaan sebelum menyimpulkan penyebab atau luas masalahnya. Qwen-SVG juga menarik sebagai eksperimen kreatif, terutama jika hasil kodenya benar-benar mudah diubah oleh pembuatnya.

Menurut kalian, mana yang lebih menarik: transparansi pendanaan open source, alternatif jejaring sosial, atau grafis generatif berbasis kode?

## 🔗 Sumber

- [Pengelola OpenFreeMap: laporan GitHub Sponsors](https://hyperknot.com/blog/github-sponsors-fee-bug/)
- [MACCUS: perkembangan Theta](https://maccus.fr/en/theta-danish-social-network/)
- [Qwen-SVG: dokumentasi proyek](https://github.com/QwenLM/Qwen-SVG)
- [Hacker News: halaman utama](https://news.ycombinator.com/)
