---
title: 'Google uji pengawas agen AI, Aurora bawa Linux ke Mac dan Fast Switch terungkap'
description: 'Pengawasan tindakan agen mulai diterapkan terbatas, Aurora merilis beta Linux, dan kode Android memberi petunjuk perpindahan nomor.'
pubDate: 2026-12-23T00:00:00Z
tags: ['berita', 'Google', 'Android', 'Apple', 'AI', 'Tech']
---

## 🔍 TL;DR

- Google DeepMind memaparkan sistem yang memeriksa tindakan agen sebelum dijalankan dan mulai menerapkannya pada produk tertentu.
- Aurora Silicon membuka beta Linux untuk sejumlah Mac Apple silicon, dengan dukungan yang berbeda menurut model.
- Temuan kode Android 18 memberi gambaran Fast Switch, tetapi fitur tersebut belum berfungsi dalam pengujian Android Authority.

## 🤖 Pengawas memeriksa tindakan agen sebelum berjalan

Google DeepMind memaparkan **security oversight agent**, lapisan keamanan yang memeriksa tindakan agen AI sebelum tindakan itu dijalankan. Ini berbeda dari sekadar memeriksa pertanyaan pengguna: yang diperiksa adalah aktivitas dalam alur kerja, seperti menjalankan perintah atau mengakses tautan.

Menurut penjelasan DeepMind, sistem menggabungkan aturan berbasis kode, perangkat keamanan, dan penalaran AI yang dipanggil secara selektif. Tindakan rutin dirancang lewat tanpa gangguan, sedangkan tindakan berisiko dapat dihentikan atau memerlukan persetujuan. DeepMind memberi contoh pengiriman data ke situs yang tidak dikenal dan penghapusan pekerjaan yang belum disimpan.

Perusahaan mengatakan penerapan awal sudah dimulai untuk individu yang memakai **Auto mode di Google Antigravity**, serta eksekusi kode di aplikasi Gemini. Jadi, ini bukan pengumuman bahwa semua produk Google sudah memakai perlindungan tersebut dengan kemampuan yang sama.

Dalam pengujian pihak ketiga Gray Swan AI pada agen yang menggunakan Gemini 3.8 Flash, Google menyebut gabungan sistem baru dan perlindungan yang ada menurunkan serangan prompt injection yang berhasil hampir tiga kali dibandingkan perlindungan lama saja. Pada alur internal Google, hampir 99 persen tindakan disebut lewat tanpa interupsi. Angka tersebut berasal dari konteks pengujian dan penerapan yang berbeda; keduanya bukan jaminan keamanan universal.

**Tapi… ada tapinya:** DeepMind sendiri menyatakan tidak ada satu perlindungan yang menghentikan setiap serangan. Bagi kamu yang memakai agen, izin akses dan persetujuan untuk tindakan sensitif tetap layak diperhatikan. Tambahan lapisan ini bukan alasan menyerahkan seluruh kendali tanpa melihat apa yang akan dijalankan.

## 💻 Aurora beta: Linux berdampingan dengan macOS

Aurora Silicon membuka **beta publik** untuk menjalankan Linux secara native pada sejumlah Mac dengan Apple silicon. Pengembang menyebut Aurora dipasang berdampingan dengan macOS, bukan mengharuskan pengguna mengganti sistem yang sudah ada.

Menurut Aurora, dukungan mencakup sebagian besar Mac dengan chip M1 hingga M6 dan MacBook Neo. Syaratnya macOS 27.2 atau lebih baru. Pilihan distribusi mencakup Fedora, Debian, NixOS, Arch Linux ARM, Omarchy, dan edisi berbasis Ubuntu. Proyek ini dibangun di atas pekerjaan Asahi Linux.

MacRumors melaporkan pemasang sudah diuji pada MacBook Neo dan Mac mini M6, tetapi tidak semua kombinasi perangkat dan distribusi memiliki dukungan perangkat keras yang identik. Sebagai contoh, Wi-Fi pada MacBook Neo bekerja di distribusi yang diuji Aurora kecuali Omarchy. Daftar validasi model dan catatan masalah perlu dibaca sebelum mencoba.

Pengembang mengingatkan bahwa ini beta: bug, perubahan perilaku, dan masalah boot Linux masih mungkin terjadi. **Cadangkan Mac sebelum instalasi** dan jangan anggap daftar fitur umum sebagai jaminan bahwa seluruh fitur bekerja pada model kamu. Bagi pengguna yang butuh komputer selalu siap kerja, status beta patut menjadi pertimbangan tersendiri.

## 📱 Fast Switch masih berupa petunjuk kode

Android Authority menemukan rincian tambahan tentang **Fast Switch** dalam kode Android 18. Gagasannya adalah memudahkan perpindahan layanan untuk satu nomor antara dua ponsel. Teks yang ditemukan mengarah pada kemungkinan pemberitahuan ketika nomor sedang aktif di perangkat lain, serta instruksi mengunci dan membuka perangkat untuk berpindah.

Ada pula referensi yang mengisyaratkan pembatasan panggilan, SMS, dan data pada perangkat yang sedang pasif. Referensi sinkronisasi pengaturan telepon juga ditemukan, tetapi belum jelas pengaturan apa saja yang akan dibawa atau apakah riwayat panggilan dan pesan termasuk di dalamnya.

Yang paling penting: Android Authority menyatakan fitur utama **belum berfungsi saat diuji**, dan Google belum mengumumkan perangkat maupun operator yang mendukungnya. Temuan kode adalah petunjuk pekerjaan yang sedang berlangsung, bukan janji bahwa fitur pasti dirilis atau tampil persis seperti dugaan saat ini.

## 🗣️ Pendapat saya

Saya paling tertarik pada persamaan dari tiga kabar ini: semuanya menawarkan kendali lebih, tetapi tingkat kesiapan masing-masing berbeda. Pengawas agen sudah mulai diterapkan secara terbatas, Aurora terbuka sebagai beta, sedangkan Fast Switch masih berupa petunjuk yang belum bisa dicoba. Label itu penting supaya ekspektasi ngga melampaui kenyataan.

Untuk Mac yang dipakai bekerja setiap hari, saya akan memprioritaskan backup dan memeriksa model spesifik sebelum bereksperimen. Sementara untuk agen AI, persetujuan tindakan berisiko terasa sama pentingnya dengan kecerdasan model itu sendiri.

Bagaimana menurut kalian: fitur mana yang paling ingin kalian coba setelah lebih matang?

## 🔗 Sumber

- [Google DeepMind — security oversight agent](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
- [Aurora Silicon — pengumuman beta](https://aurorasilicon.org/blog/aurora-beta/)
- [MacRumors — dukungan Linux untuk MacBook Neo dan Mac M6](https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/)
- [Android Authority — temuan Fast Switch di Android 18](https://www.androidauthority.com/android-18-fast-switch-multi-device-handling-teardown-3749271/)
