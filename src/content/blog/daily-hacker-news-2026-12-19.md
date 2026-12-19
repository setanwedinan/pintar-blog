---
title: 'Daily Hacker News 19 Desember 2026: Privasi, kode sumber, dan PureDarwin'
description: 'Sorotan Hacker News tentang riset pelacak, perubahan akses kode CockroachDB, dan proyek sistem operasi PureDarwin.'
pubDate: 2026-12-19T13:00:00Z
tags: ['Daily Update', 'Hacker News']
---

## 🔍 TL;DR

- OpenDingo menemukan layanan pelacak tetap dimuat di sebagian situs yang tombol penolakannya berhasil ditekan, dalam sampel yang ditelitinya.
- Cockroach Labs akan menghentikan publikasi kode sumber versi baru CockroachDB dan Pebble, tetapi menyatakan lisensinya tidak berubah.
- PureDarwin mencoba membuat sistem berbasis Darwin yang dapat dijalankan di perangkat non-Mac, dengan sejumlah keterbatasan yang masih perlu diperhatikan.
- Tulisan teratas di halaman Hacker News saat pemantauan mengajak pembaca mempertimbangkan ulang kebiasaan mengganti perangkat.

Angka poin dan komentar di bawah merupakan **potret saat halaman Hacker News diakses**, bukan angka tetap. Urutan situs juga bisa berubah.

## 🔐 Tombol tolak belum tentu menghentikan pemuatan pelacak

**322 poin | 158 komentar** saat pemantauan. Dalam laporan OpenDingo, data dikumpulkan pada November–Desember 2026 dari 40.215 situs yang diakses dari wilayah Uni Eropa. Dari jumlah itu, 9.260 situs memiliki tombol penolakan yang dapat dipastikan berhasil ditekan. Peneliti melaporkan layanan pelacak terkenal tetap dimuat setelah penolakan pada **41,9% kelompok tersebut**.

Penyebutnya penting: hasil itu **bukan** berarti 41,9% dari seluruh situs dalam sampel. Laporan juga menghitung 3.877 situs yang masih memuat pelacak terkenal setelah penolakan. Metodenya mengidentifikasi pemuatan layanan yang cocok dengan daftar pelacak publik; angka itu tidak dengan sendirinya menjelaskan setiap data yang dikirim atau menetapkan pelanggaran hukum untuk tiap situs.

Bagi pengelola situs, temuan ini mengingatkan bahwa tampilan banner dan perilaku kode perlu diuji bersama. OpenDingo menyarankan pemilik situs menekan tombol penolakan di situs sendiri dan memeriksa layanan yang masih dimuat. Pengujian seperti itu lebih berguna daripada hanya melihat apakah banner sudah menghilang.

[Sumber riset](https://opendingo.com/research/2026-11-popular-websites) · [Diskusi Hacker News](https://news.ycombinator.com/item?id=50961743)

## 🗃️ CockroachDB mengubah akses kode versi mendatang

**392 poin | 244 komentar** saat pemantauan. Cockroach Labs menyatakan kode sumber versi baru CockroachDB tidak lagi akan diterbitkan di repositori publik. Perubahan yang sama berlaku untuk mesin penyimpanan Pebble. Repositori yang ada tetap tersedia, tetapi perusahaan mengatakan tidak akan lagi memelihara atau memperbaruinya.

Ada perbedaan penting antara lisensi dan akses ke kode. Menurut perusahaan, **ketentuan lisensi CockroachDB tidak berubah**; yang berubah adalah visibilitas kode untuk rilis baru. Perusahaan menyebut risiko keamanan serta ketidakpastian terkait penggunaan kode oleh AI sebagai alasan keputusannya. Itu adalah penjelasan perusahaan, bukan kesimpulan independen bahwa menutup kode pasti meningkatkan keamanan.

Tapi… ada tapinya: pengembang yang biasa membaca implementasi atau merujuk kode publik untuk memahami masalah perlu mempertimbangkan perubahan akses tersebut saat mengevaluasi ketergantungan mereka. Kode lama yang masih tersedia juga tidak sama dengan jaminan bahwa perubahan berikutnya dapat diperiksa secara publik.

[Pengumuman Cockroach Labs](https://www.cockroachlabs.com/blog/source-code-protection/) · [Diskusi Hacker News](https://news.ycombinator.com/item?id=50957123)

## 💻 PureDarwin kembali dengan rilis yang bisa dicoba

**61 poin | 9 komentar** saat pemantauan. PureDarwin menjelaskan dirinya sebagai sistem operasi gratis yang dibangun dari rilis sumber terbuka Darwin milik Apple. Proyek ini menggabungkan komponen lain dan kode buatannya untuk menyediakan bagian yang diperlukan agar sistem dapat dijalankan.

Menurut situs proyek, PureDarwin 2026.12 adalah rilis pertamanya setelah sekitar delapan tahun, dan pembaruan 2026.12.1 sudah tersedia. Sistem tersebut menargetkan PC x86_64, QEMU, dan Lenovo ThinkPad X13s. Proyek menyediakan image yang sudah berisi sistem, bukan installer biasa.

Jangan menganggapnya sebagai pengganti macOS yang kompatibel sepenuhnya. Dokumentasi proyek menyebut hanya sebagian kecil aplikasi macOS yang berjalan tanpa modifikasi; dukungan perangkat dan fitur juga berbeda menurut target. Untuk X13s, misalnya, situs proyek menyebut audio dan Bluetooth belum berfungsi. Situs itu juga memperingatkan bahwa build tidak stabil tidak ditandatangani dan tidak cocok untuk mesin yang diandalkan.

[Situs PureDarwin](https://puredarwin.org/) · [Catatan rilis awal](https://puredarwin.org/news/PureDarwin-2026-12-A-Fresh-Start.html) · [Diskusi Hacker News](https://news.ycombinator.com/item?id=50915267)

## ♻️ Pertanyaan sederhana: harus ganti perangkat sekarang?

**23 poin | 4 komentar** saat pemantauan, dan berada di urutan pertama halaman ketika diakses. Dalam esai pribadinya, penulis Tadaima bercerita masih memakai iPhone 8 untuk kebutuhan seperti pesan dan email. Ia mempertanyakan dorongan mengganti barang yang masih berfungsi, sambil mengakui kekhawatiran soal pembaruan keamanan.

Ini pengalaman seorang penulis, bukan uji daya tahan untuk semua perangkat. Meski begitu, pertanyaannya relevan bagi pembaca yang sedang mempertimbangkan upgrade: apakah masalahnya benar-benar kebutuhan sehari-hari, baterai, keamanan, atau sekadar keinginan mengikuti perangkat baru? Jawabannya bisa berbeda bagi setiap orang.

[Esai Tadaima](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/) · [Diskusi Hacker News](https://news.ycombinator.com/item?id=50964784)

## 🗣️ Pendapat saya

Saya suka benang merah hari ini: kontrol pengguna sering kali baru terasa penting ketika akses, privasi, atau dukungan perangkat berubah. Untuk situs web, saya lebih percaya pada pengujian nyata daripada tampilan banner saja. Untuk perangkat dan perangkat lunak, saya juga ingin tahu batas dukungan serta jalan keluar sebelum menjadikannya bagian penting dari pekerjaan.

Menurut kalian, isu mana yang paling dekat dengan pengalaman sehari-hari: banner privasi, akses kode, atau umur pakai perangkat?

## 🔗 Sumber

- [OpenDingo — laporan pengujian situs](https://opendingo.com/research/2026-11-popular-websites)
- [Cockroach Labs — perubahan akses kode](https://www.cockroachlabs.com/blog/source-code-protection/)
- [PureDarwin — status proyek](https://puredarwin.org/)
- [Tadaima — The wastefulness of tech](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/)
- [Hacker News — halaman depan](https://news.ycombinator.com/)
