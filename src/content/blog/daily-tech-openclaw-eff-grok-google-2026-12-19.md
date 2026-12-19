---
title: 'OpenClaw siapkan akses model, EFF tawarkan pilihan pencarian tanpa ringkasan AI'
description: 'OpenClaw menyiapkan beta akses model, EFF merilis ekstensi pencarian, dan Grok Build menambah lingkungan pengembangan mobile.'
pubDate: 2026-12-19T00:00:00Z
tags: ['berita', 'Google', 'Android', 'Apple', 'AI', 'Tech']
---

## 🔍 TL;DR

- OpenClaw Foundation menyiapkan **beta privat** untuk akses model yang dijalankan penyedia, bukan pada komputer pengguna.
- EFF memperkenalkan ekstensi Just the Links untuk menyembunyikan ringkasan AI dalam pencarian Google dan Bing.
- Grok Build menambah mesin virtual macOS dalam beta dan emulator Android pada lingkungan Linux.
- Google Research memperkenalkan prototipe riset untuk membantu penyesuaian model, sementara peneliti Neel Nanda meninggalkan DeepMind dan menyerukan perlambatan pengembangan AI.

## 🤖 OpenClaw: akses lebih luas, syarat privasi belum final

OpenClaw Foundation sedang menyiapkan layanan akses model melalui beta privat. Menurut Superpower Daily, gagasannya adalah membiarkan OpenClaw tetap berjalan di komputer pengguna, sementara model yang terlalu besar untuk memori perangkat diproses menggunakan GPU penyedia.

Bagi kamu yang tidak memiliki perangkat dengan memori besar, pemisahan ini menarik: aplikasi lokal dan tempat model bekerja tidak harus berada pada mesin yang sama. Namun, ini **bukan** pengumuman bahwa model akan berjalan seluruhnya di laptop. Penyedia menerima materi yang dikirim untuk diproses.

Foundation berharap dapat menggunakan daya tawar komunitas untuk memperoleh tarif lebih rendah. Pilihan pembayaran berdasarkan pemakaian, langganan bulanan, atau kombinasi keduanya masih dipertimbangkan. Harganya belum ditetapkan, dan pendaftaran minat tidak menjamin undangan beta.

Tapi… ada tapinya: kebijakan khusus setiap model tentang retensi dan penggunaan data masih dijanjikan, belum final. Target zero data retention bukan jaminan menyeluruh. Sebelum mengirim catatan pribadi atau dokumen kerja, periksa ketentuan model dan penyedia yang benar-benar berlaku nanti.

## 🔎 EFF ingin kendali pencarian untuk semua

Sebagai perkembangan dari rencana kontrol AI untuk sekolah yang sudah dibahas sebelumnya, Electronic Frontier Foundation atau EFF meminta Google memberikan pilihan serupa kepada semua pengguna. Sambil menunggu, organisasi hak digital itu memperkenalkan **Just the Links**.

Menurut TechCrunch, ekstensi gratis tersebut menyembunyikan ringkasan AI di Google dan Bing. Dukungan mencakup Chrome, Safari, Firefox, Edge, serta browser berbasis Chrome lain; pada perangkat seluler, TechCrunch menyebut Firefox dan Safari.

Ini solusi di sisi browser, bukan tombol resmi dari Google untuk mematikan seluruh pemrosesan AI. EFF menyebut ekstensi itu tidak mengumpulkan atau membagikan data pengguna, tetapi tetap melihatnya sebagai solusi sementara: orang harus tahu bahwa alat tersebut tersedia dan memasangnya sendiri.

Buat kamu yang ingin kembali melihat daftar tautan tanpa ringkasan di atasnya, perbedaan antara menyembunyikan tampilan dan mengubah cara mesin pencari bekerja perlu dipahami sebelum memasang ekstensi.

## 📱 Grok Build menambah lingkungan mobile

Grok Build mengumumkan mesin virtual macOS untuk Cloud Agents dalam status beta. Menurut pengumuman produknya, lingkungan tersebut dilengkapi Xcode dan iOS Simulator; menjalankan simulator tidak memerlukan akun Apple atau penandatanganan aplikasi.

Di Linux, dukungan nested virtualization memungkinkan emulator Android berjalan di lingkungan cloud. Pengembang dapat menggunakan emulator untuk mereproduksi masalah dan memeriksa perubahan, dengan tangkapan layar atau rekaman sebagai bahan peninjauan pull request.

Janji alur kerja yang lebih ringkas tetap perlu dibedakan dari hasil yang sudah disetujui. Pengumuman tersebut menjelaskan kemampuan produk, bukan bukti bahwa setiap perubahan agen otomatis benar. Kode dan hasil pengujian tetap harus diperiksa sebelum digabungkan.

## 🧪 Model Specializer masih prototipe riset

Google Research memperkenalkan Model Specializer, sistem agen eksperimental untuk membantu ahli domain menyesuaikan model bahasa dengan data mereka. Alurnya mencakup pemeriksaan data, optimasi prompt, serta pemilihan pendekatan fine-tuning jika sesuai.

Dalam evaluasi simulasi terhadap 13 dataset, Google melaporkan sistem mengikuti praktik pembelajaran mesin yang baik dan menyusun strategi pada 98 persen kesempatan. Itu **hasil yang dilaporkan peneliti dalam pengujian mereka**, bukan jaminan performa di semua lingkungan produksi.

Salah satu masalah yang ingin dicegah adalah kebocoran data antara kelompok pelatihan dan pengujian. Peneliti memberi contoh catatan pasien yang dapat tersebar di kedua kelompok jika pembagiannya keliru. Pengawasan ahli tetap penting, apalagi untuk data dan keputusan yang sensitif.

## ⚠️ Peneliti DeepMind menyerukan perlambatan

The Guardian melaporkan Neel Nanda, peneliti yang memimpin pekerjaan interpretabilitas di Google DeepMind, telah mengundurkan diri karena khawatir perkembangan AI bergerak lebih cepat daripada mekanisme keselamatannya. Ia mendukung pengaturan laju pengembangan, bukan moratorium tanpa batas.

Menurut laporan yang sama, Nanda akan bekerja di organisasi evaluasi risiko AI METR. Google menolak berkomentar kepada The Guardian mengenai pengunduran diri dan penilaiannya. Kekhawatiran tersebut adalah pandangan Nanda tentang risiko, bukan kepastian bahwa skenario terburuk akan terjadi.

## 🗣️ Pendapat saya

Saya melihat benang merahnya pada kontrol: siapa yang menjalankan model, siapa yang menerima data, dan siapa yang memeriksa hasilnya. Beta OpenClaw menarik, tetapi saya ingin melihat harga dan kebijakan privasi per model sebelum menganggapnya pilihan aman untuk dokumen pribadi.

Ekstensi EFF juga memberi pilihan praktis, meski saya lebih suka pengaturan yang jelas tersedia langsung di layanan. Untuk agen coding dan riset, demo yang rapi tetap perlu diikuti pemeriksaan manusia dan pengujian sesuai kebutuhan nyata.

Menurut kalian, kendali apa yang paling penting: harga, privasi data, atau kemampuan mematikan fitur AI?

## 🔗 Sumber

- [Superpower Daily — rencana beta akses model OpenClaw](https://superpowerdaily.com/posts/openclaw-prepares-hosted-access-to-ai-models-too-large-for-users-computers)
- [TechCrunch — EFF dan Just the Links](https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/)
- [Grok Build — macOS VM dan emulator Android](https://grok.com/news/grok-build-adds-mac-vms)
- [Google Research — Model Specializer](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/)
- [The Guardian — pengunduran diri Neel Nanda](https://www.theguardian.com/technology/2026/dec/18/google-ai-researcher-resigns-slowdown)
