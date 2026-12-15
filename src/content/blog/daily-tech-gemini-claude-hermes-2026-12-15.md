---
title: 'Gemini hadir sebagai agen proaktif, Claude buat widget dan Hermes 1.0.3 dirilis'
description: 'Google membedakan peluncuran agen dan Gemini Live, sementara widget Claude masih beta dan Hermes membawa catatan pembaruan Windows.'
pubDate: 2026-12-15T00:00:00Z
tags: ['berita', 'Google', 'Android', 'Apple', 'AI', 'Tech']
---

## 🔍 TL;DR

- Google memperkenalkan Gemini agent dalam satu percakapan berkelanjutan, tetapi wilayah awalnya terbatas. Pembaruan Gemini Live punya peluncuran berbeda.
- Claude dapat membuat widget khusus untuk layar utama, dengan syarat paket berbayar dan batas penggunaan.
- Hermes Agent 1.0.3 membawa pembaruan suara dan catatan khusus untuk pengguna aplikasi Windows versi lama.
- iOS 27.3 memperluas tindakan Siri dan menghadirkan desain baru aplikasi Health.

## 🤖 Gemini agent: percakapan yang terus berlanjut

Google memperkenalkan **Gemini agent** yang menggabungkan pertanyaan singkat, rencana, dan tugas latar belakang dalam satu percakapan. Contoh yang diberikan Google adalah mencari jam buka museum, menyerahkan urusan tiket kepada agen, lalu melanjutkan percakapan ke topik lain sambil pekerjaan berlangsung.

Agen juga dirancang menyusun ringkasan pagi dari prioritas, benturan jadwal, dan informasi penting di kotak masuk serta kalender. Pengguna bisa meminta perubahan cara agen berkomunikasi. Informasi pribadi diambil dari aplikasi Google yang dipilih melalui Personal Intelligence; itu berarti izin dan aplikasi yang terhubung tetap perlu diperhatikan.

Google menyatakan tindakan penting seperti mengirim pesan atau menyelesaikan pembelian memerlukan konfirmasi. Progres dapat diperiksa di Activity, dan pengguna bisa mengambil alih layar. Ini penting: agen yang mampu mengerjakan tugas bukan berarti semua keputusan akhir perlu diserahkan tanpa pemeriksaan.

**Tapi… ada tapinya:** tab agen baru dimulai di Amerika Serikat, Kanada, Australia, dan Korea Selatan. Google menyebut ekspansi ke negara lain pada awal tahun berikutnya, tanpa menyatakan Indonesia sudah mendapat akses. Jangan samakan peluncuran terbatas ini dengan ketersediaan semua fungsi Gemini yang sudah ada.

## 📱 Gemini Live dan widget Claude punya batas berbeda

Google juga mengumumkan pembaruan Gemini Live di Android dan iOS secara global, di wilayah tempat Live tersedia. Kamera atau berbagi layar dapat digunakan sebagai konteks untuk tugas, misalnya membuat daftar barang atau membandingkan produk. Menurut Google, tugas yang dimulai bisa berlanjut ketika percakapan ditutup atau ponsel dikunci. Peluncurannya bertahap, jadi ketersediaan pada akun masing-masing tetap perlu dicek.

Sementara itu, Anthropic memungkinkan Claude membuat widget layar utama berdasarkan deskripsi. Contohnya menampilkan rapat berikutnya atau daftar tugas, lalu mengubah tampilannya lewat percakapan. Satu widget dapat memakai satu aplikasi yang sudah dihubungkan atau situs yang disetujui pengguna.

Fiturnya masih **beta untuk paket Pro, Max, dan Ultra**; perangkat membutuhkan iOS 26.4 atau lebih baru, atau Android 12 ke atas. Widget biasanya diperbarui setiap 15–60 menit, tetapi pembuatan dan permintaan ke Claude tetap menghitung pemakaian paket. Jika aplikasi tidak dibuka selama tujuh hari, pembaruan tertentu berhenti sampai aplikasi dibuka kembali. Widget belum bisa dibagikan, dan sebagian besar konektor kesehatan serta keuangan belum didukung.

## 🛠️ Hermes 1.0.3: suara dan pembaruan Windows

Catatan rilis resmi Hermes Agent menyebut versi 1.0.3 sebagai rilis patch yang merangkum perubahan sejak 1.0.2. Di antara sorotannya ada pilihan mikrofon dan speaker untuk suara di CLI/TUI, Gemini Transcribe 1, serta mesin suara langsung ElevenLabs Realtime dan Grok. Catatan terkurasi lengkap dijanjikan bersama versi 1.1.0.

Pengguna aplikasi Windows bergaya Store atau App Installer yang masih memakai versi 1.0.0–1.0.2 perlu membaca catatan khusus: pembaruan dalam aplikasi dapat gagal dengan kode **0x80073D02** jika gateway latar belakang masih berjalan. Rilis resmi menjelaskan prosedur menutup proses gateway Hermes sebelum mencoba lagi; pastikan proses yang dihentikan benar-benar milik Hermes, bukan sembarang proses Python. Mulai 1.0.3, pembaruan dalam aplikasi menangani gateway tersebut sendiri menurut catatan rilis.

Ada juga catatan bahwa satu pengujian end-to-end desktop Linux gagal dalam proses rilis dan dikecualikan saat publikasi. Itu bukan bukti seluruh build rusak, tetapi informasi yang layak diketahui sebelum memperbarui sistem penting.

## 🍎 iOS 27.3 memperluas Siri

The Verge melaporkan iOS 27.3 memperluas tindakan Siri AI di aplikasi Apple, termasuk pengelolaan acara kalender, daftar putar, pesan, folder Files, dan tab Safari. Aplikasi Health yang didesain ulang menghadirkan tab Insights serta Longevity dengan ukuran yang disebut health age.

Angka kesehatan seperti ini perlu dibaca sebagai informasi aplikasi, bukan diagnosis medis. Ketersediaan fitur individual juga tidak otomatis sama dengan ketersediaan pembaruan sistem pada setiap perangkat.

## 🗣️ Pendapat saya

Saya suka arah alat yang membantu pekerjaan kecil tanpa memaksa kita membuka banyak aplikasi. Namun, izin data, wilayah peluncuran, dan biaya penggunaan justru bagian yang paling mudah luput ketika melihat demo. Saya akan memeriksa tiga hal itu dulu sebelum mempercayakan tugas yang melibatkan jadwal, pesan, atau pembelian.

Kalau kalian, lebih tertarik agen yang bekerja di belakang layar atau widget sederhana yang bisa diperiksa sekilas?

## 🔗 Sumber

- [Google: Gemini agent dan Gemini Live](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)
- [Anthropic: widget buatan Claude](https://claude.com/resources/articles/make-widgets)
- [Catatan rilis Hermes Agent 1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)
- [The Verge: iOS 27.3 dan Siri AI](https://www.theverge.com/tech/1055610/apple-ios-27-3-update-availability)
