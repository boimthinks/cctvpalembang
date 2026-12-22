---
title: "Perbedaan Kompresi H.264 dan H.265 pada DVR CCTV Palembang"
description: "Beda H.264 dan H.265 pada DVR CCTV: ukuran rekaman, beban prosesor, kompatibilitas perangkat lama, dan cara memilih codec agar masa simpan lebih panjang."
publishDate: 2026-12-23
author: "Martha Rhino"
category: "Panduan Pemasangan"
tags: ["kompresi h265", "h264 vs h265 dvr", "masa rekam cctv", "pasang cctv palembang"]
image: "/images/blog/perbedaan-kompresi-h264-h265-dvr-cctv-palembang.webp"
featured: false
draft: false
faq:
  - question: "Apakah H.265 selalu lebih hemat ruang harddisk daripada H.264?"
    answer: "Pada kondisi gambar yang sama, H.265 umumnya menghasilkan berkas 30 sampai 50 persen lebih kecil. Namun penghematan itu berkurang saat gambar banyak bergerak atau saat kamera dipasang di area gelap dengan butiran noise tinggi."
  - question: "Bisakah DVR lama diubah agar mendukung H.265?"
    answer: "Tidak bisa. Dukungan codec melekat pada chipset perekam dan firmware-nya. Kalau DVR tidak mencantumkan H.265 di spesifikasinya, jumlah kanal dan masa rekamnya tidak bisa ditingkatkan lewat pengaturan."
  - question: "Apakah kamera H.265 bisa dipakai di DVR H.264?"
    answer: "Kamera akan menyala, tetapi rekaman disimpan dengan codec yang didukung DVR. Artinya penghematan ruang tidak terjadi karena beban kompresi tetap di perekam lama."
  - question: "Lebih baik ganti DVR H.265 atau tambah harddisk lebih besar?"
    answer: "Kalau DVR masih sehat dan jumlah kamera sedikit, menambah harddisk lebih murah. Kalau DVR sudah tua, jumlah kamera banyak, dan aplikasi ponsel sering bermasalah, mengganti ke unit H.265 lebih masuk akal dalam jangka panjang."
---

Dua DVR dengan jumlah kamera sama, harddisk sama, dan resolusi sama bisa punya masa rekam yang berbeda jauh. Penyebabnya sering bukan pada kamera atau harddisk, melainkan pada codec yang dipakai untuk memampatkan gambar.

Codec adalah cara perekam mengubah gambar bergerak menjadi data yang disimpan di harddisk. H.264 dan H.265 adalah dua standar yang paling umum pada DVR dan NVR saat ini. Selisih efisiensinya terlihat langsung pada jumlah hari rekaman yang bisa disimpan.

## Apa yang dilakukan codec pada rekaman CCTV

Satu frame kamera 2MP berisi sekitar dua juta titik gambar. Pada 15 frame per detik, satu kamera menghasilkan 900 ribu titik per detik. Menyimpan semua data itu apa adanya tidak mungkin untuk rekaman berhari-hari.

Codec bekerja dengan membuang bagian yang dianggap tidak penting bagi mata manusia. Bagian gambar yang tidak berubah antar frame tidak disimpan ulang. Bagian yang berubah, seperti orang berjalan atau kendaraan lewat, disimpan sebagai perbedaan dari frame sebelumnya.

H.264 dan H.265 melakukan hal yang sama, tetapi H.265 membagi gambar menjadi blok yang lebih fleksibel dan lebih besar. Blok besar cocok untuk area datar seperti dinding atau langit-langit. Blok kecil dipakai untuk area berdetail seperti wajah atau plat nomor.

## Selisih ukuran berkas di lapangan

Pada praktiknya, H.265 menghasilkan berkas 30 sampai 50 persen lebih kecil dibanding H.264 pada kualitas gambar yang setara. Angka pastinya bergantung pada adegan yang direkam.

Kamera yang menghadap halaman sepi dengan sedikit gerakan memberi penghematan paling besar. Kamera yang menghadap jalan ramai atau area dengan banyak lalu lalang orang memberi penghematan lebih kecil karena lebih banyak bagian gambar yang berubah setiap frame.

| Codec | 4 kamera 2MP, harddisk 1TB | 8 kamera 2MP, harddisk 1TB |
| :--- | :--- | :--- |
| H.264 | sekitar 12 sampai 15 hari | sekitar 6 sampai 8 hari |
| H.265 | sekitar 20 sampai 25 hari | sekitar 12 sampai 16 hari |
| H.265+ dengan smart codec | sekitar 25 sampai 35 hari | sekitar 18 sampai 24 hari |

Angka di tabel adalah perkiraan pada bitrate normal. Bitrate yang dinaikkan, resolusi lebih tinggi, atau frame rate lebih besar akan memendekkan masa rekam.

## H.265+ dan smart codec

Sebagian DVR mencantumkan H.265+ atau smart codec. Ini bukan standar baru, melainkan tambahan logika di atas H.265.

Cara kerjanya, perekam mengurangi bitrate pada area yang tidak bergerak dan menaikkannya saat ada gerakan. Pada malam hari ketika halaman sepi, bitrate bisa turun drastis. Saat ada orang lewat, bitrate naik lagi agar detail tetap tajam.

Efek sampingnya perlu dipahami. Karena detail di area diam dikompresi lebih agresif, kadang plat nomor kendaraan yang terparkir lama terlihat kurang tajam saat diperbesar. Untuk kebutuhan identifikasi, sebaiknya smart codec diatur pada level sedang, bukan paling agresif.

## Beban prosesor dan panas perekam

Kompresi yang lebih efisien menuntut perhitungan lebih berat. Chipset yang mendukung H.265 dirancang untuk beban itu, tetapi DVR kelas bawah kadang bekerja pada batas kemampuannya saat semua kanal aktif dengan resolusi tinggi.

Gejala perekam yang kepanasan mudah dikenali: kipas berbunyi lebih keras, bodi terasa panas, dan sesekali rekaman terputus atau aplikasi ponsel lambat membuka gambar. Pada DVR yang diletakkan di lemari tertutup tanpa ventilasi, masalah ini lebih sering muncul.

Karena itu, pemasangan DVR di ruang terbuka dengan sirkulasi udara tetap penting, apa pun codec yang dipakai. Jangan menaruh perekam di atas receiver atau dekat adaptor daya yang panas.

## Kompatibilitas dengan perangkat lama

Dukungan codec melekat pada perangkat keras. DVR yang hanya mendukung H.264 tidak bisa diubah menjadi H.265 lewat pembaruan firmware, karena chipset-nya tidak punya unit pemroses untuk standar itu.

Kamera dan perekam juga perlu dicocokkan. Kamera H.265 yang dipasang pada DVR H.264 akan menyala, tetapi rekaman disimpan dalam format yang didukung perekam. Penghematan ruang tidak terjadi karena kompresi akhirnya dilakukan di DVR lama.

Hal yang sama berlaku untuk pemutaran ulang. Rekaman H.265 membutuhkan pemutar yang mendukung codec tersebut. Sebagian aplikasi lawas di komputer tidak bisa membuka berkas hasil ekspor dari DVR H.265 tanpa pemutar tambahan.

## Kapan memilih H.265 dan kapan tidak perlu

H.265 masuk akal untuk pemasangan baru dengan jumlah kamera menengah sampai banyak. Selisih masa rekam yang besar membuatnya lebih hemat dalam jangka panjang, terutama bila kapasitas harddisk terbatas.

Untuk sistem 2 kamera di rumah yang hanya butuh rekaman beberapa hari, H.264 masih memadai. Selisih biaya perangkat bisa dialihkan ke kapasitas harddisk atau kualitas kamera.

Untuk usaha yang butuh rekaman 30 hari ke atas, H.265 hampir selalu lebih ekonomis. Menambah kapasitas harddisk tanpa mengubah codec akan menaikkan biaya, sementara mengganti ke perekam H.265 memberi penghematan berulang setiap hari.

## Cara memeriksa codec yang sedang dipakai

Buka menu pengaturan rekaman di DVR. Di sana biasanya ada pilihan tipe kompresi per kanal. Sebagian perekam mengatur codec secara global, sebagian lagi per kamera.

Perhatikan juga bitrate. Codec hemat ruang tidak berguna kalau bitrate diatur sangat tinggi. Untuk kamera 2MP, bitrate 2 sampai 4 Mbps sudah memadai. Untuk kamera 4MP, sekitar 4 sampai 6 Mbps.

Setelah mengubah pengaturan, periksa masa rekam di menu status. Bandingkan beberapa hari kemudian. Angka perkiraan di menu kadang tidak sama dengan hasil nyata karena bergantung pada adegan yang direkam.

## Kesalahan pengaturan yang memendekkan masa rekam

Kesalahan pertama adalah membiarkan frame rate di angka tertinggi. Untuk pemantauan umum, 15 frame per detik sudah cukup. Menaikkan ke 25 atau 30 frame per detik menambah data hampir dua kali lipat tanpa manfaat besar untuk pemantauan.

Kesalahan kedua adalah merekam audio di semua kamera. Audio menambah data dan, pada sebagian model, menaikkan bitrate. Aktifkan audio hanya pada kamera yang memang membutuhkannya, misalnya area kasir.

Kesalahan ketiga adalah mengaktifkan deteksi gerakan tanpa mengatur zona. Rekaman penuh sepanjang hari membuat harddisk bekerja terus dan lebih cepat aus.

## Hubungan codec dengan keandalan sistem

Codec yang tepat memperpanjang umur harddisk karena jumlah penulisan data berkurang. Harddisk surveillance dirancang untuk menulis terus menerus, tetapi tetap punya batas.

Pada sistem dengan masa rekam terlalu pendek, pengguna sering menambah kamera tanpa menyesuaikan codec. Hasilnya harddisk bekerja lebih keras, suhu naik, dan risiko kegagalan meningkat.

Karena itu, saat menambah titik kamera, periksa juga pengaturan kompresi dan bitrate. [Berapa lama rekaman CCTV tersimpan di harddisk 1TB](/blog/lama-rekaman-cctv-kapasitas-harddisk-palembang/) membahas hitungan masa simpan berdasarkan jumlah kamera dan kapasitas penyimpanan.

## Pengalaman di pemasangan Palembang

Pada pemasangan di rumah dan ruko Palembang, kami biasanya memakai H.265 sebagai pengaturan awal dan menyesuaikan bitrate sesuai kondisi. Untuk ruko dengan area kasir yang butuh detail wajah, bitrate kanal kasir dinaikkan, sementara kanal halaman diturunkan.

Pada bangunan dengan suhu ruang panas, kami memilih DVR yang ventilasinya baik dan menempatkannya jauh dari sumber panas. Codec hemat ruang tidak banyak berguna kalau perekam sering restart karena kepanasan.

Untuk kebutuhan yang lebih besar, misalnya kantor atau gudang dengan banyak kamera, pengaturan codec dibahas bersama kapasitas harddisk dan jumlah kamera. Rincian sistem NVR PoE untuk skala besar ada di halaman [instalasi IP camera gedung dan pabrik Palembang](/layanan/instalasi-ip-camera-gedung-pabrik-palembang/).

## Langkah praktis memilih codec

Pertama, tentukan berapa hari rekaman yang benar-benar dibutuhkan. Untuk rumah, 7 sampai 14 hari biasanya cukup. Untuk usaha, 30 hari ke atas lebih aman.

Kedua, hitung jumlah kamera dan resolusinya. Semakin banyak kamera dan semakin tinggi resolusi, semakin besar manfaat H.265.

Ketiga, periksa kemampuan DVR yang ada. Kalau sudah mendukung H.265, aktifkan dan atur bitrate yang wajar. Kalau belum, pertimbangkan apakah penggantian perekam sepadan dengan kebutuhan masa rekam.

Keempat, siapkan ruang ventilasi yang layak untuk perekam. Panas adalah penyebab kerusakan yang paling sering terlewat, dan codec apa pun tidak akan menolong kalau perangkat bekerja di luar suhu rancangannya.

Kalau Anda ingin memastikan pengaturan kompresi dan kapasitas rekaman di sistem yang akan dipasang, kirim denah singkat dan jumlah titik kamera ke WhatsApp 0851-0171-8690. Kami hitung kebutuhan harddisk dan codec yang sesuai sebelum pemasangan, dengan pembayaran setelah sistem terbukti berjalan dan garansi resmi satu tahun ganti baru.
