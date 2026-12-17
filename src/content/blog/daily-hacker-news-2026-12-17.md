---
title: 'Daily Hacker News 17 Desember 2026: Privasi Kanada dan kendali perangkat'
description: 'Windscribe berencana pindah dari Kanada, sementara komunitas menyoroti kebebasan perangkat dan kerentanan Linux.'
pubDate: 2026-12-17T13:00:00Z
tags: ['Daily Update', 'Hacker News']
---

## 🔍 TL;DR

- Windscribe mengumumkan rencana keluar dari Kanada setelah undang-undang C-22 disahkan, dengan alasan perlindungan privasi.
- Kampanye Own Your Phone sedang menyusun usulan untuk kebebasan mengganti perangkat lunak ponsel di Uni Eropa.
- Peneliti mengungkap celah eskalasi hak akses di Linux; perbaikan sudah tersedia di sejumlah cabang kernel stabil.
- Tim Anna’s Archive mengatakan kehilangan akses ke server dan kemungkinan tidak dapat melanjutkan operasinya.

Angka poin dan komentar berikut adalah **potret saat halaman Hacker News diperiksa**, bukan angka tetap.

## Windscribe akan pindah dari Kanada

**1.990 poin | 784 komentar** untuk diskusi utama C-22; pengumuman Windscribe sendiri memperoleh **594 poin | 136 komentar**.

Windscribe menyatakan akan memindahkan kantor pusatnya dari Kanada. Penyedia VPN itu mengatakan keputusan tersebut berkaitan dengan C-22, yang menurut perusahaan dapat membuka jalan bagi perintah penyimpanan metadata pengguna.

Ada perbedaan penting antara pengesahan dan penerapan kewajiban. Dalam pengumumannya, Windscribe menyebut ketentuan yang berdampak padanya belum langsung berlaku dan pengumpulan metadata masih memerlukan perintah pemerintah atau peraturan baru yang mencakup perusahaan. Jadi, pengumuman ini **bukan bukti bahwa Windscribe sudah mengumpulkan metadata pengguna**.

Perusahaan juga belum mengumumkan negara tujuan atau jadwal perpindahannya. Windscribe menyatakan layanan bagi pengguna diharapkan tetap berjalan seperti sebelumnya. Penjelasan mengenai dampak hukum di atas merupakan interpretasi dan posisi perusahaan, bukan putusan pengadilan yang sudah diuji dalam artikel ini.

Buat kamu yang memilih VPN berdasarkan yurisdiksi, kabar ini mengingatkan bahwa lokasi perusahaan dan perubahan hukum patut dipantau bersama kebijakan privasinya. Namun rencana pindah saja belum menjawab semua pertanyaan tentang detail pelaksanaan dan perlindungan hukum di tempat baru.

## Siapa yang mengendalikan ponsel?

**1.449 poin | 400 komentar.** Own Your Phone menyuarakan kebebasan pemilik perangkat untuk memasang sistem operasi alternatif dan mengeluhkan akses aplikasi penting pada sistem nonbawaan yang dapat dibatasi.

Salah satu tuntutannya adalah pembukaan dan penguncian ulang _bootloader_ dengan kunci khusus. Bootloader adalah perangkat lunak awal yang membantu menjalankan sistem saat ponsel dinyalakan. Kampanye itu juga meminta jaminan agar perangkat lunak dapat dirawat secara independen dari produsen.

Tapi… ada tapinya: halaman kampanye menyebut inisiatif warga Eropa tersebut masih dalam tahap **penyusunan**. Pendaftaran resmi dan pengumpulan tanda tangan adalah tahap berikutnya, bukan sesuatu yang sudah selesai. Dukungan yang didaftarkan melalui situs juga bukan tanda tangan petisi resmi.

Persoalannya tidak sesederhana memilih antara terbuka dan aman. Pembatasan akses dapat dipandang sebagai masalah kendali pengguna; di sisi lain, perubahan sistem perlu mempertimbangkan keamanan perangkat dan layanan yang dipakai. Usulan ini adalah posisi kampanye, bukan hukum yang sudah berlaku.

## Dirty Wrap: cek pembaruan kernel

**519 poin | 213 komentar.** Dalam pengumuman di milis keamanan oss-sec, peneliti menjelaskan CVE-2026-145930, dijuluki Dirty Wrap, pada modul kTLS Linux. Menurut pengumuman tersebut, pengguna tanpa hak istimewa dapat mengeksploitasi celah untuk memperoleh hak root dalam kondisi yang dijelaskan peneliti.

Pengumuman mencantumkan perbaikan di beberapa rilis stabil dan mengingatkan bahwa kernel distribusi bisa memiliki kode rentan melalui _backport_, meskipun nomor versinya tampak lebih lama. Karena itu, administrator sebaiknya memeriksa advisori distribusi masing-masing dan memperbarui kernel sesuai panduan penyedia, bukan mengandalkan nomor versi utama saja.

Laporan teknis juga membahas mitigasi sementara. Penerapannya perlu diuji terhadap kebutuhan sistem: perubahan modul di server produksi bisa memengaruhi layanan. Pembaca yang mengelola lingkungan sendiri sebaiknya membaca pengumuman lengkap sebelum mengubah konfigurasi.

## Anna’s Archive menyatakan kehilangan akses server

**3.517 poin | 878 komentar.** Pesan pada situs Anna’s Archive menyebut tim terkunci dari server akibat sesuatu yang tampak seperti tindakan penegakan hukum. Tim mengatakan tanpa akses ke server atau data, mereka tidak dapat melanjutkan operasi dan kemungkinan ini menjadi akhir layanan.

Kata **kemungkinan** penting: penyebab tindakan dan rincian kejadiannya tidak dijelaskan secara independen dalam pesan tersebut. Tim juga mengatakan sebagian besar data telah dicadangkan oleh sukarelawan dan sejumlah perusahaan, serta akan mengeksplorasi opsi pelestarian jangka panjang. Pernyataan itu tidak menjamin kapan atau bagaimana akses publik akan kembali.

## 💡 Insight hari ini

Privasi layanan, kebebasan mengubah perangkat, keamanan kernel, dan ketahanan arsip tampak berbeda. Benang merahnya adalah pertanyaan tentang kendali: siapa yang menentukan bagaimana teknologi digunakan, diperbarui, dan dipertahankan ketika keadaan berubah?

## 🗣️ Pendapat saya

Saya melihat berita hari ini sebagai pengingat untuk memisahkan janji, rencana, dan kondisi yang sudah terjadi. Rencana pindah bukan perpindahan yang selesai; kampanye bukan undang-undang; dan pesan tentang dugaan tindakan bukan bukti lengkap mengenai penyebabnya. Bagi pengguna, langkah paling berguna adalah mengikuti pembaruan sumber dan menjaga perangkat lunak tetap mutakhir tanpa membuat asumsi lebih jauh.

Menurut kalian, mana yang paling penting: kebebasan mengendalikan perangkat atau kemudahan layanan yang sudah disiapkan produsen?

## 🔗 Sumber

- [Diskusi Hacker News tentang C-22](https://news.ycombinator.com/item?id=50927980)
- [Pengumuman Windscribe](https://windscribe.com/blog/windscribe-is-leaving-canada/)
- [Own Your Phone](https://www.ownyourphone.org/)
- [Pengumuman Dirty Wrap di oss-sec](https://seclists.org/oss-sec/2026/q4/1214)
- [Pernyataan Anna’s Archive](https://annas-archive.gl/)
