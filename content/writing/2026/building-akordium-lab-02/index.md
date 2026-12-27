---
title: "Building Akordium Lab #2: Bulan Pertama yang Sebenarnya"
description: "Catatan bulan kedua membangun Akordium Lab, dari jadwal yang sempat mundur sampai awal Desember, progres ebook dan artikel, sampai hal-hal yang perlu saya benahi."
author: "Faiq Najib Al-Aziz"
date: 2026-11-26
lastmod: 2026-12-02
draft: false
toc: true
comments: true
images:
  - og.png
tags:
  - akordium
  - building-in-public
  - bisnis
pillar: "akordium"
series: "building-akordium-lab"
series_part: 2
---

> **Catatan tanggal:** Draf awal ditulis 26 November 2026 dan diperbarui 2 Desember 2026 untuk mencerminkan jadwal rilis aktual sampai awal Desember.

Di [BAL #1](/writing/2026/building-akordium-lab-01/) saya menjanjikan laporan bulanan dengan format tetap: konten vs rencana, progres produk, metrik, satu kesalahan, dan satu keputusan. Ini laporan pertama setelah kalender 12 minggu benar-benar berjalan. Angkanya belum besar, tapi saya tetap catat apa adanya supaya bisa dibandingkan bulan depan.

## Konten vs Rencana

Ini jadwal Oktober-November yang saya taruh di roadmap beserta realisasinya sampai awal Desember:

| Item                   | Jadwal | Realisasi                                             |
| ---------------------- | ------ | ----------------------------------------------------- |
| AI-1 Workflow AI       | 13 Okt | Terbit 25 Okt (telat 12 hari)                         |
| GPS-3 Decode Packet    | 14 Okt | Terbit 25 Okt (telat 11 hari)                         |
| GPS-4 TimescaleDB      | 28 Okt | Terbit 2 Des (telat 5 minggu)                         |
| AI-2 Apps Script       | 10 Nov | Terbit 2 Des (telat 3 minggu)                         |
| GPS-5 Geofencing       | 11 Nov | Terbit 2 Des (telat 3 minggu)                         |
| OPS-1 Monolith Modular | 24 Nov | Terbit 2 Des (telat 8 hari)                           |
| GPS-6 Dashboard        | 25 Nov | Terbit 2 Des (telat 7 hari)                           |

Secara jadwal, gelombang Oktober-November memang banyak mundur. Naskah keenam part seri GPS, AI-2, dan OPS-1 sebenarnya sudah selesai ditulis sejak September, tapi tertahan di fase revisi gaya bahasa, terjemahan Inggris, dan audit *anti-slop* sebelum akhirnya di-flip serentak di awal Desember.

Di luar tujuh item di tabel itu, ada pekerjaan lain yang tetap keluar selama Oktober-November:

- **najib.id**: `BAL #1` terbit 9 Oktober beserta versi bahasa Inggris untuk seluruh artikel 2026, disusul artikel baru [Reliability Pipeline GPS Real-Time](/writing/2026/realtime-pipeline-reliability/) pada 11 November. Di sisi situs, saya menambah kotak newsletter (Web3Forms), halaman indeks seri, serta `llms.txt` dan output JSON.
- **akordium.id**: empat artikel bisnis armada dan logistik terbit pada 11 November, lalu dua artikel sisa (`Dashboard Armada` dan `Checklist Pilot Sistem Armada`) menyusul di awal Desember setelah pasangan teknisnya terbit.

## Progres Produk

**DukunGPS**: masih berhenti di Fase 0. Belum ada kode produk yang dibuka ke repo publik karena dua bulan terakhir waktu saya habis untuk pekerjaan klien, merapikan seri tutorial GPS, dan membangun pondasi konten Akordium Lab.

**Seri GPS sebagai pipeline produk**: keenam artikel teknis di blog kini sudah lengkap terbit. Di sisi aset turunan, manuskrip kompilasi ebook (78 KB, 6 bab + 2 lampiran) dan PDF v1 dengan cover (429 KB) sudah tergenerasi, sementara repo kode pendamping `gps-backend` sudah tersusun lokal (Go, pgx, Redis, Docker Compose). Yang belum beres tinggal halaman unduh khusus, penyambungan ke alur newsletter sebagai lead magnet, dan push repo contoh ke GitHub.

## Metrik

| Metrik                                 | Target 12 bulan | Nilai sekarang                                          |
| -------------------------------------- | --------------- | ------------------------------------------------------- |
| Newsletter subscriber                  | 50              | 0 (kotak daftar baru dipasang 12 Okt)                   |
| Ranking keyword GPS (hal. 1-2)         | 3 keyword       | Belum masuk 20 besar (artikel seri baru lengkap terbit) |
| Trafik organik writing/                | tumbuh          | Belum diukur rutin (baseline mulai dicatat bulan depan) |
| Lead yang menyebut "baca blognya dulu" | ≥1              | 0 (belum ada yang masuk lewat jalur artikel)            |

## Kesalahan Bulan Ini

Menahan naskah yang sudah jadi terlalu lama di fase poles. Naskah seri GPS dan artikel pendukungnya sebenarnya sudah selesai sejak September, tetapi tertunda rilisnya karena saya menumpuk pekerjaan audit bahasa, revisi gaya, dan pembaruan fitur situs sebelum membalik status `draft`. Akibatnya ritme mingguan yang saya targetkan di BAL #1 bolong lebih dari dua minggu.

Pelajarannya cukup sederhana: audit dan perbaikan template situs jangan dijadikan alasan menunda rilis artikel yang secara teknis sudah teruji. Rilis dulu sesuai jadwal, rapikan sisanya bertahap.

## Keputusan Penting

1. **Menstandarkan klaim teknis dan audit *anti-slop* sebelum rilis massal**: semua angka performa di artikel 2026 harus punya konteks uji yang jelas, atau diganti penjelasan batasannya tanpa angka tebakan.
2. **Menyiapkan pondasi agen & distribusi**: menambahkan `llms.txt` dan output JSON di blog serta memisahkan artikel bisnis `akordium.id` dari tutorial teknis `najib.id` supaya tiap situs berbicara ke audiensnya masing-masing.
3. **Memisahkan rilis ebook dari rilis repo DukunGPS**: kompilasi ebook GPS saya targetkan rilis lebih dulu di minggu kedua Desember sebagai lead magnet, tanpa menunggu core DukunGPS siap dibuka.

---

Menulis laporan kedua tetap butuh usaha ekstra untuk jujur pada jadwal yang meleset. Bulan depan saya akan menulis laporan ketiga setelah rilis ebook GPS dan meninjau topik kuartal berikutnya: antrean pesan, API layer, atau deployment.

Kalau kamu juga sedang membangun sesuatu dan ingin saling menjaga komitmen, [hubungi saya](/contact/). Laporan berikutnya bisa diikuti lewat [RSS](/writing/index.xml).

Sekian. Salam.
