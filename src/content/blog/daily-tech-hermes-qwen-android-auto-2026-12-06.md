---
title: 'Adapter Hermes untuk Qwen, YouTube mulai hadir di Android Auto'
description: 'Kartu model melaporkan hasil adapter untuk agen coding, sementara YouTube mulai muncul di sebagian mobil dan Google membuka kode ABFS.'
pubDate: 2026-12-06T00:00:00Z
tags: ['berita', 'Google', 'Android', 'AI', 'Tech']
---

## 🔍 TL;DR

- **Adapter Qwen untuk Hermes Agent** menunjukkan hasil lebih tinggi daripada model dasar dalam pengujian yang dilaporkan pembuatnya, tetapi hasilnya punya batas penting.
- **YouTube mulai muncul di Android Auto** pada kendaraan tertentu, untuk ditonton saat parkir. Audio latar yang dijanjikan belum terlihat dalam satu pengujian awal.
- **ABFS dari Google** membuka kode sistem yang dirancang untuk mempercepat pekerjaan pada repositori Git sangat besar.

Tiga cerita ini menyentuh kebutuhan yang berbeda: agen yang membantu pekerjaan teknis, hiburan saat berhenti, dan alat untuk membangun perangkat lunak. Persamaannya adalah janji efisiensi yang tetap perlu dibaca bersama syarat penggunaannya.

## 🤖 Adapter Qwen yang dilatih untuk Hermes

Kartu model di Hugging Face menjelaskan bahwa **Qwen3.8-27B-hermes-adapted** adalah adapter LoRA untuk model dasar Qwen3.8-27B. Adapter tersebut dilatih dengan reinforcement learning agar bekerja bersama Hermes Agent pada tugas rekayasa perangkat lunak dan terminal.

Dalam perbandingan yang dilaporkan pembuatnya, tanpa mode thinking, adapter memperoleh **43,1%** pada 51 tugas sulit SWE-bench Pro, dibandingkan **29,4%** untuk model dasar. Pada Terminal-Bench 2.1, angkanya **58,8%** dibandingkan **44,7%**. Angka ini berasal dari evaluasi pembuat, bukan pengujian independen untuk semua jenis pekerjaan.

Kartu model juga membandingkan adapter tanpa thinking dengan model dasar yang memakai tingkat reasoning tertinggi. Hasilnya mendekati atau menyamai pada dua pengujian tersebut, dengan token yang dihasilkan lebih sedikit. Bagi pengguna agen, ukuran ini menarik karena pekerjaan yang sama dapat menghabiskan jumlah token berbeda.

**Tapi… ada tapinya:** banyak sesi dengan thinking aktif kehabisan jendela konteks dalam setup Hermes yang diuji. Perbandingan itu bukan bukti bahwa reasoning selalu tidak berguna. Pengujian memakai satu percobaan per tugas dan batas langkah tertentu; kartu model juga mengingatkan agar angkanya tidak dibandingkan langsung dengan hasil Qwen yang menggunakan harness dan anggaran berbeda.

Kalau kamu tertarik mencoba, anggap hasil ini sebagai petunjuk awal. Ukur juga tugas yang benar-benar kamu kerjakan, termasuk kualitas perubahan dan apakah hasilnya lolos pengujian, bukan hanya berapa cepat jawaban keluar.

## 🚗 YouTube di Android Auto: untuk saat parkir

Digital Trends melaporkan aplikasi YouTube mulai terlihat pada sebagian kendaraan yang menjalankan **Android Auto**. Ini berbeda dari Android Automotive OS yang tertanam di mobil. Keduanya punya nama mirip, tetapi laporan tersebut menjelaskan bahwa dukungan aplikasi videonya tidak sama.

Dalam pengujian awal yang dikutip media itu, video hanya dapat dibuka ketika rem parkir aktif. Ketika mobil bergerak, video berhenti. Itu batas keselamatan yang penting: layar hiburan bukan alasan untuk menonton sambil mengemudi.

Ada satu bagian yang belum sesuai ekspektasi. Google sebelumnya menjanjikan audio dapat berlanjut bagi pelanggan YouTube Premium setelah mobil bergerak, tetapi pada pengujian awal yang dilaporkan, aplikasi justru berhenti tanpa audio latar. Belum jelas apakah kemampuan itu akan datang lewat pembaruan berikutnya.

Ketersediaan juga belum merata. Digital Trends menyebut kendaraan tertentu dari sejumlah merek dan syarat ponsel Android 17 atau lebih baru untuk video saat parkir. Jadi, kalau ikon belum muncul di mobil kamu, jangan langsung menganggap perangkatnya rusak atau mencoba mengakali pembatasan keselamatan.

## 🛠️ Google membuka kode ABFS

Google membuka kode **Another Build File Service**, atau ABFS, yang ditujukan untuk repositori Git sangat besar. Sistem ini mengambil isi berkas saat diperlukan dan memakai cache build bersama agar pekerjaan yang sama tidak perlu selalu diulang.

Google melaporkan bahwa pada kasus pengembangan Android, waktu checkout turun dari sekitar **36 menit menjadi kurang dari 8 detik**, sedangkan build penuh turun dari sekitar **80 menit menjadi sedikit lebih dari 2 menit**. Itu angka dari kasus Google sendiri, bukan janji bahwa semua proyek akan memperoleh percepatan yang sama.

InfoQ menjelaskan bahwa ABFS menggabungkan filesystem virtual, daemon cache lokal, dan infrastruktur server. Ada juga mekanisme pengecekan sebelum hasil cache digunakan ulang. Ini penting karena hasil build cepat tidak banyak membantu kalau ternyata sudah basi.

ABFS memakai modul kernel Linux dan komponen infrastruktur lain, jadi bukan sekadar tombol percepat untuk setiap laptop atau proyek kecil. Manfaatnya perlu ditimbang terhadap ukuran repositori, sistem yang sudah dipakai, dan biaya menyiapkan infrastruktur tersebut.

## 🗣️ Pendapat saya

Saya paling tertarik pada cara adapter Hermes diukur: bukan cuma skor, tetapi juga berapa banyak pekerjaan yang dilakukan untuk sampai ke hasil. Meski begitu, angka dari pembuat tetap harus dibaca bersama keterbatasan konteks dan diuji lagi dengan pekerjaan nyata.

Untuk YouTube, saya lebih suka pembatasan parkir tetap jelas daripada fitur hiburan dipaksakan saat mobil berjalan. Sementara ABFS terdengar berguna untuk tim dengan kode raksasa, tetapi saya ngga akan menganggapnya kebutuhan otomatis untuk semua proyek.

**Kalau kalian, mana yang paling ingin dicoba: adapter agen, YouTube saat parkir, atau alat build Google?**

## 🔗 Sumber

- [Kartu model Qwen3.8-27B Hermes adapter — Hugging Face](https://huggingface.co/harness-hub/Qwen3.8-27B-hermes-adapted)
- [YouTube mulai hadir di Android Auto — Digital Trends](https://www.digitaltrends.com/cars/android-auto-finally-gets-youtube-but-its-not-quite-what-google-promised/)
- [ABFS untuk repositori Git besar — Google Developers](https://developers.googleblog.com/accelerating-development-for-massive-git-repositories/)
- [Penjelasan teknis ABFS — InfoQ](https://www.infoq.com/news/2026/12/google-abfs-large-git-repos/)
