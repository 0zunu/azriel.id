---
title: "Laravel Tak Lagi Hanya PHP: Resmi Rilis Framework Beta untuk Go dan Rust"
summary: "Pada awal Desember 2026, tim Laravel mengumumkan peluncuran dua framework beta baru: Laravel Rust dan Laravel Go. Kedua framework ini dirancang untuk membawa filosofi dan fitur Laravel (seperti routing, middleware, model, antrian, alur kerja durabel, autentikasi, dan Inertia) ke dalam ekosistem Rust dan Go. Menurut Taylor Otwell (pencipta Laravel), kedua bahasa ini dipilih karena kecepatan dan keamanan tipenya, sehingga memberikan lompatan performa signifikan dibanding Laravel PHP."
description: "Pada awal Desember 2026, tim Laravel mengumumkan peluncuran dua framework beta baru: Laravel Rust dan Laravel Go. Kedua framework ini dirancang untuk membawa filosofi dan fitur Laravel (seperti routing, middleware, model, antrian, alur kerja durabel, autentikasi, dan Inertia) ke dalam ekosistem Rust dan Go. Menurut Taylor Otwell (pencipta Laravel), kedua bahasa ini dipilih karena kecepatan dan keamanan tipenya, sehingga memberikan lompatan performa signifikan dibanding Laravel PHP."
categories: ["Laravel", "PHP", "Rust", "Go"]
tags: ["Frameworks", "Web Development"]
date: 2026-12-10T05:02:50+07:00
draft: false
---

Pada awal Desember 2026, tim Laravel mengumumkan peluncuran dua framework beta baru: Laravel Rust dan Laravel Go. Kedua framework ini dirancang untuk membawa filosofi dan fitur Laravel (seperti routing, middleware, model, antrian, alur kerja durabel, autentikasi, dan Inertia) ke dalam ekosistem Rust dan Go. Menurut Taylor Otwell (pencipta Laravel), kedua bahasa ini dipilih karena kecepatan dan keamanan tipenya, sehingga memberikan lompatan performa signifikan dibanding Laravel PHP. Laravel Rust dan Go dibangun secara idiomatik pada bahasa masing-masing (menggunakan Axum/Tokio untuk Rust dan `net/http` /goroutine untuk Go) dan dirancang untuk dunia komputasi modern yang semakin didominasi AI, di mana framework yang “batteries-included” membantu coding agents dan pengembang bekerja lebih cepat.

> [!NOTE] Catatan penting: Laravel PHP tradisional tidak digantikan. Otwell menegaskan bahwa Laravel PHP “tidak akan ke mana-mana” dan tetap aktif dikembangkan. Laravel Go/Rust hanyalah perluasan filosofi Laravel ke bahasa baru, bukan porting atau rewrite inti Laravel. Ini berarti tim Laravel akan mengembangkan ketiganya secara paralel: PHP, Rust, dan Go. Laravel Cloud - layanan platform komputasi Laravel - sekarang mendukung deploy aplikasi Go dan Rust di samping Rails, Django, Node, dan PHP.

## Pengumuman Resmi dan Fitur Utama

Dokumentasi resmi Laravel menjelaskan bahwa Laravel Rust (dirilis beta pada 1 Des 2026) dan Laravel Go (beta pada 2 Des 2026) menawarkan set fitur penuh seperti pada Laravel PHP. Misalnya, blog resmi menyatakan Laravel Rust “dalam beta, dengan routing, validasi bertipe, model, antrian, alur kerja durabel, mail, broadcasting, dan Inertia dalam idiomatik Rust”. Demikian pula, Laravel Go “membawa routing, validasi, model, antrian, alur kerja, mail, dan Inertia ke `net/http` Go dan goroutine”. Kedua framework menyertakan agent skills bawaan untuk membimbing AI coding agent menulis kode Laravel yang idiomatik.

Sebagaimana diuraikan dalam blog “Laravel Rust is here, and Laravel Cloud now runs your framework”, Laravel Rust dikembangkan sebagai framework web lengkap untuk Rust yang “batteries-included”. Taylor Otwell dan tim Laravel merancang seluruh API Laravel Rust dari awal, bukan menyalin syntax Laravel PHP secara langsung. Contohnya, migrasi database ditulis sebagai file Rust yang ter-compile dalam binary aplikasi; validasi form dideskripsikan dengan struct Rust ber-atribut; dan query builder menggunakan tipe kolom yang terverifikasi oleh kompilator. Laravel Go diklaim “100% idiomatic Go” tanpa third-party framework di bawahnya. Setiap request dijalankan dalam goroutine terpisah, memanfaatkan kejernihan `net/http` dan concurrency Go.

## Performa dan Perbandingan

Benchmark internal Laravel menunjukkan lonjakan performa besar. Pada Laravel Cloud, Laravel Rust menangani sekitar **1.774 request/detik**, ~18× lebih tinggi dari ~97 req/detik pada Laravel PHP dengan aplikasi yang sama. Penggunaan CPU Laravel Rust hanya sekitar 4% versus 52% untuk aplikasi PHP pada tingkat 50 req/detik. Laravel Go juga diklaim memberikan lompatan performa sekelas Rust – Otwell menyebutnya “order-of-magnitude jump” dibanding PHP. Keuntungan ini mengurangi biaya infrastruktur dan menambah headroom saat lonjakan trafik. Di sisi lain, build time Rust lebih lama (beberapa menit) dibanding ~30 detik PHP, sementara Go menawarkan waktu kompilasi super-cepat dan ukuran binari kecil.

Kedua framework integrasi penuh dengan ekosistem Laravel lain. Misalnya Inertia.js dan penyimpanan (database, Redis, S3) didukung di Laravel Rust/Go seperti di Laravel PHP. Otwell menekankan bahwa Laravel Rust/Go menjamin “compiler memeriksa setiap perubahan sebelum berjalan” (tiap perubahan kode diperiksa tipe dan validitasnya pada kompilasi). Di lain pihak, developer Laravel yang familiar akan langsung merasa ‘di rumah’: konsep routing, model, skema migrasi, dan penyusunan antarmuka tidak jauh berbeda.

## Laravel PHP Tetap Utama

Surat terbuka Taylor Otwell kepada komunitas menegaskan, Laravel PHP tetap dikembangkan penuh. Ia menulis bahwa Laravel PHP “tidak akan ke mana-mana” dan bukan dalam mode pemeliharaan. Pengembangan Laravel PHP akan terus berjalan seiring penambahan kemampuan baru, termasuk integrasi AI dan agent kits terbaru. Laravel PHP juga memiliki ekosistem matang dengan ribuan paket pihak ketiga, komunitas luas, dan jutaan aplikasi produktif. Dengan kata lain, pengumuman Go/Rust bukan berarti Laravel meninggalkan PHP, melainkan memperluas pilihan bahasa sambil tetap mendukung PHP. Para developer PHP Laravel dapat tenang bahwa framework kesayangan mereka tetap menjadi prioritas tim Laravel.

## Dukungan Ekosistem dan Proyek Pihak Ketiga

Selain framework resmi dari tim Laravel, komunitas juga menghadirkan berbagai inisiatif terkait. Misalnya Goravel adalah framework Go pihak ketiga yang terinspirasi Laravel, dengan sintaks dan struktur yang serupa (fasad, artisan, dsb). Goravel bersifat open-source (diprakarsai komunitas sejak 2021) dengan ribuan stars di GitHub. Meskipun tidak terafiliasi resmi dengan Laravel, Goravel menawarkan alternatif bagi pengembang Go yang menyukai pola Laravel. Di sisi Rust, belum banyak framework bernama Laravel lain selain yang resmi, karena framework Rust populer umumnya Axum, Actix, atau Rocket (yang juga dapat dijalankan di Laravel Cloud). Jadi, integrasi Laravel dengan Go/Rust sejauh ini didominasi oleh produk resmi Laravel itu sendiri serta beberapa alat komunitas.

> [!important] Penting dicatat: penggunaan Laravel Rust atau Go berarti menulis aplikasi baru dalam bahasa tersebut (ditulis ulang, bukan menjalankan kode PHP di Go). Ini berbeda dengan menjalankan servis Go/Rust terpisah dalam arsitektur mikroservis. Laravel Cloud memudahkan integrasi multi-bahasa: Anda bisa menyebarkan backend Go/Rust bersama aplikasi web lain di satu proyek. Namun, tidak ada mekanisme “port” otomatis dari Laravel PHP ke Laravel Go/Rust; paket atau plugin PHP tidak serta-merta bekerja di Go/Rust. Developer perlu mempelajari ulang sebagian API (meski banyak konsep serupa) dan menggunakan ekosistem crate Go/Rust.

Sebagai contoh arsitektur, tim dapat mempertimbangkan:

- Monolitik baru di Rust/Go: Membangun aplikasi full-stack baru sepenuhnya di Laravel Rust/Go, memanfaatkan Inertia untuk frontend reaktif dan satu binari tunggal di server.
- Mikroservis: Menulis bagian performa-krusial (misalnya antrian atau pengolah data berat) dengan Laravel Rust/Go sebagai layanan tersendiri, sementara bagian lain tetap di Laravel PHP.
- Hybrid via Cloud: Menyebarkan multi-repo di Laravel Cloud, misalnya satu repo Laravel PHP dan satu repo Laravel Go, menggunakan database atau antrian bersama jika diperlukan. Dalam semua kasus, komunikasi antar layanan bisa menggunakan API HTTP, queue, atau database umum.

## Rekomendasi untuk Developer

Bagi pengembang Laravel, berita ini membuka pilihan baru. Namun perlu diingat: Laravel Rust dan Go masih sangat baru (beta), jadi ada potensi bug atau kekurangan dokumentasi. Tim Laravel menargetkan menjadikan versi stabil dalam beberapa minggu setelah feedback beta. Sebelum mengadopsi, perhatikan hal berikut:

- Gunakan untuk kebutuhan khusus: Jika aplikasi kritikal membutuhkan throughput tinggi atau latensi rendah (misal layanan API publik berskala besar), Laravel Rust/Go bisa diuntungkan performanya. Untuk proyek standar, Laravel PHP mungkin sudah memadai.
- Pelajari fitur baru: Ada perbedaan pengembangan (kompilasi, manajemen dependensi, toolchain Rust/Go). Pastikan tim familiar dulu, karena ekosistem crate Go/Rust berbeda dengan composer PHP.
- Pertimbangkan ekosistem: Banyak paket Laravel PHP populer belum ada padanan langsung di Rust/Go. Mungkin perlu membuat ulang beberapa integrasi.
- Ikuti perkembangan: Karena masih beta, ikuti rilis mingguan Laravel (via blog atau GitHub) agar selalu update perbaikan dan dokumentasi terbaru.

Secara umum, pendekatan Laravel Rust/Go lebih cocok untuk “start new, build anew” daripada migrasi aplikasi lama. Ke depan, perusahaan besar yang mulai beralih dari PHP mungkin menjajal Laravel Rust/Go sebagai platform full-stack dengan tooling Laravel. Bagi tim PHP, berita ini dapat dilihat sebagai langkah strategis jangka panjang untuk menjaga relevansi framework Laravel di era AI, bukan sebagai sinyal pengabaian PHP.

## Kesimpulan

Pengumuman resmi Laravel Rust dan Laravel Go pada Desember 2026 menandai evolusi besar: Laravel tidak lagi eksklusif PHP, melainkan memposisikan filosofi dan konvensi Laravel ke Go dan Rust. Semua informasi ini bersumber dari blog dan situs resmi Laravel: Laravel Rust/Go diumumkan Taylor Otwell sebagai beta pertama mereka, Laravel Cloud kini mendukung deploy aplikasi Go dan Rust, dan Laravel PHP “tidak akan ke mana-mana” menurut jaminan Otwell. Sementara itu, ekosistem pihak ketiga (misalnya Goravel) juga hadir sebagai bukti antusiasme komunitas Go terhadap gaya Laravel. Para pengembang disarankan menelaah lebih lanjut dokumentasi resmi dan mencoba framework baru ini secara terpisah dari proyek produksi yang ada. Dengan demikian, meski Laravel telah melebar ke Go dan Rust, inti Laravel – filosofi “batteries-included” – tetap konsisten, hanya kini bisa dipilih melalui bahasa pemrograman yang berbeda.

_Referensi: Dokumentasi dan blog resmi Laravel (Des 2026); situs Goravel (framework Go mirip Laravel)._
