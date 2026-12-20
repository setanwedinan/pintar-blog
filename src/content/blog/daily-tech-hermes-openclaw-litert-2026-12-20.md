---
title: 'Hermes 1.0.7 hadir, OpenClaw tambah kendali agen dan Google dorong LiteRT'
description: 'Pembaruan Hermes dan OpenClaw membawa perubahan berbeda, sementara Google menjelaskan migrasi runtime AI di perangkat.'
pubDate: 2026-12-20T00:00:00Z
tags: ['berita', 'Google', 'Android', 'AI', 'Tech']
---

## 🔍 TL;DR

- **Hermes Agent 1.0.7** menggabungkan perubahan sejak versi sebelumnya ke rilis stabil di berbagai kanal.
- OpenClaw menjelaskan koreksi langsung untuk agen coding yang kompatibel, dengan batasan penting: perubahan sebelumnya tidak otomatis dibatalkan.
- Google menerbitkan panduan migrasi dari TensorFlow Lite ke LiteRT untuk pengembang aplikasi.

Tiga kabar ini sama-sama berkaitan dengan alat AI, tetapi menyasar kebutuhan yang berbeda. Ada pembaruan agen, pengendalian pekerjaan yang sedang berjalan, dan runtime untuk menjalankan model pada perangkat. Masing-masing punya syarat yang perlu diperiksa sebelum dicoba.

## 🤖 Hermes Agent 1.0.7: rilis stabil lintas kanal

Catatan resmi GitHub menyebut **Hermes Agent 1.0.7** sebagai pembaruan patch yang menggabungkan 148 pull request sejak 1.0.6. Rilis stabil ini mencakup aplikasi desktop, CLI, Docker, Microsoft Store, dan Hermes Cloud.

Di antara perubahan yang disebut pengembang adalah saran prompt berupa teks bayangan di desktop, pembukaan chat dan pergantian sesi yang lebih cepat, serta opsi runtime lokal Inkling 2 Mini untuk perangkat dengan spesifikasi yang disebut dalam catatan rilis. Ada juga perubahan terkait akses plugin ke Nous Portal.

Tapi… ada tapinya: pengembang mengatakan **catatan terkurasi lengkap baru akan disertakan pada 1.1.0**. Jadi daftar ringkas tersebut bukan penjelasan menyeluruh untuk setiap perubahan. Sebelum memperbarui instalasi yang dipakai bekerja, periksa kanal instalasi dan catatan resminya; cara pembaruan desktop, Store, dan Docker berbeda.

Pembaruan ini melengkapi kabar Hermes Mobile dan komunitas yang sudah dibahas sebelumnya, bukan pengumuman aplikasi mobile baru. Pengguna sebaiknya membedakan rilis stabil dengan build canary ketika memeriksa nomor versi.

## 🛠️ OpenClaw: mengarahkan ulang bukan membatalkan perubahan

OpenClaw menjelaskan fitur koreksi langsung pada versi **2026.12.15**. Dengan aplikasi coding yang mendukung, aktif, dan sudah masuk akun, pengguna dapat mengirim koreksi teks ketika agen masih bekerja. Dokumentasi memberikan contoh meminta agen hanya memperbaiki tombol dan tidak mengubah layout.

Yang penting, perintah tersebut **tidak membatalkan edit yang sudah terlanjur dibuat**. Gambar dan pesan ke agen yang tidak mendukung koreksi langsung menunggu sebagai tindak lanjut. Akun model milik aplikasi coding juga dapat dikenai biaya penggunaan sesuai ketentuannya.

Fitur lain memungkinkan satu percobaan ulang setelah batas penggunaan tercapai, tetapi hanya jika penyedia memberi waktu reset. Chat harus tetap terbuka dan tersambung. Keluar dari chat, mengubah draft, mengganti model, atau mengirim pesan baru membatalkan timer tersebut.

Administrator juga dapat meminta unduhan model dari pengaturan pada server Ollama atau llmman yang memenuhi syarat. Unduhan memakai jaringan dan ruang penyimpanan server. Pada llmman, berhenti memantau progres belum tentu menghentikan unduhannya. Ini berbeda dari kabar akses model OpenClaw yang dibahas kemarin.

## 📱 Google jelaskan migrasi ke LiteRT

Google menerbitkan panduan untuk pengembang yang masih menggunakan TensorFlow Lite. Menurut Google, TensorFlow Lite berganti menjadi **LiteRT pada 2024**; artikel terbaru bukan pengumuman bahwa nama itu baru berubah hari ini.

Google menyatakan sebagian besar model berformat `.tflite` dapat berjalan tanpa perubahan. Pengembang bisa mempertahankan kode Interpreter pada CPU sambil memindahkan model secara bertahap ke API CompiledModel. API tersebut juga menyediakan jalur untuk akselerasi GPU dan NPU pada perangkat yang didukung.

Google melaporkan hasil pengujiannya sendiri untuk performa dan ukuran aplikasi, tetapi hasil nyata tetap bergantung pada model, perangkat, dan cara integrasi. Panduan migrasi dan contoh resmi lebih berguna sebagai titik awal daripada menganggap semua aplikasi otomatis lebih cepat.

Bagi pengguna biasa, kabar ini bukan berarti setiap aplikasi Android langsung berubah. Dampaknya bergantung pada keputusan pengembang aplikasi untuk memperbarui runtime dan menguji kompatibilitasnya.

## 🗣️ Pendapat saya

Saya suka arah pembaruan yang membuat batas alat lebih terlihat. Koreksi agen terdengar praktis, tetapi saya tetap ingin memeriksa diff karena mengarahkan ulang pekerjaan berbeda dari membatalkan edit. Untuk Hermes, daftar perubahan stabil menarik, sementara rincian lengkap masih perlu ditunggu. Dan untuk LiteRT, klaim performa sebaiknya diuji pada aplikasi sendiri, bukan langsung diperlakukan sebagai janji untuk semua perangkat.

Kalau kalian memakai agen coding atau membangun aplikasi AI, perubahan mana yang paling ingin kalian coba?

## 🔗 Sumber

- [Catatan rilis resmi Hermes Agent 1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)
- [Dokumentasi resmi OpenClaw 2026.12.15](https://docs.openclaw.ai/releases/2026.12.15)
- [Google Developers Blog: migrasi ke LiteRT](https://developers.googleblog.com/upgrading-from-tensorflow-lite-to-litert-for-faster-smaller-more-capable-apps/)
