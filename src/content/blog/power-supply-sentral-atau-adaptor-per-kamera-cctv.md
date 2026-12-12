---
title: "Power Supply Sentral atau Adaptor per Kamera CCTV Palembang"
description: "Perbandingan power supply sentral dan adaptor per kamera CCTV: hitungan daya, drop tegangan jalur panjang, kerapian kabel, dan kemudahan perawatan."
publishDate: 2026-12-19
author: "Martha Rhino"
category: "Panduan Pemasangan"
tags: ["power supply cctv", "adaptor cctv", "daya kamera cctv", "pasang cctv palembang"]
image: "/images/blog/power-supply-sentral-atau-adaptor-per-kamera-cctv.webp"
featured: false
draft: true
faq:
  - question: "Apakah satu adaptor 12V 2A cukup untuk empat kamera?"
    answer: "Tidak cukup. Empat kamera 2MP menarik sekitar 1,5 sampai 2 ampere pada siang hari, dan naik saat lampu infra merah menyala. Adaptor 2A akan bekerja di batas kemampuan dan cepat panas."
  - question: "Kenapa gambar kamera meredup saat malam hari?"
    answer: "Paling sering karena daya kurang atau drop tegangan pada kabel. Saat lampu infra merah menyala, arus naik, tegangan di ujung kabel turun, dan kamera kekurangan pasokan."
  - question: "Bisakah power supply sentral dipakai untuk kamera IP PoE?"
    answer: "Tidak. Kamera PoE mendapat daya dari switch atau injektor PoE melalui kabel UTP. Power supply 12V hanya untuk kamera analog yang punya jack DC."
  - question: "Apakah power supply murah cukup untuk pemakaian harian?"
    answer: "Untuk beberapa bulan mungkin terlihat normal. Masalahnya muncul saat musim panas atau saat semua lampu infra merah menyala bersamaan. Power supply tanpa proteksi bisa menurunkan tegangan ke semua kamera sekaligus."
---

Pada pemasangan CCTV, keputusan soal daya sering diambil paling akhir. Teknisi menghitung jumlah kamera, lalu membeli adaptor sesuai perkiraan. Kalau salah hitung, gejalanya tidak muncul saat pemasangan, tetapi beberapa minggu kemudian ketika malam dan cuaca panas.

Ada dua cara memberi daya kamera analog: satu power supply sentral yang membagi daya ke semua kamera, atau satu adaptor untuk setiap kamera. Keduanya punya tempat, tergantung jumlah titik dan panjang jalur.

## Cara kerja dua model daya

Power supply sentral adalah satu kotak yang mengubah listrik 220 volt menjadi 12 volt, lalu membaginya ke beberapa keluaran. Setiap keluaran dihubungkan ke satu kamera melalui kabel daya. Kotak ini biasanya dipasang di dekat DVR dan diberi ventilasi.

Adaptor per kamera adalah unit kecil yang ditancapkan ke stopkontak dan dihubungkan ke satu kamera. Pada pemasangan yang tidak rapi, adaptor ini menumpuk di satu strip dan menjadi sumber panas.

Perbedaan utamanya bukan sekadar jumlah kotak. Power supply sentral membagi arus dari satu titik, sedangkan adaptor per kamera memberi arus dari titik yang berbeda-beda.

## Menghitung kebutuhan daya

Kamera analog 2MP umumnya menarik arus sekitar 0,3 sampai 0,5 ampere pada 12 volt. Saat lampu infra merah menyala, arus bisa naik mendekati 0,5 ampere per kamera.

Untuk empat kamera, kebutuhan siang hari sekitar 1,5 ampere, dan malam hari bisa mendekati 2 ampere. Power supply 12V 2A yang dijual murah akan bekerja tepat di batas kemampuan. Pada suhu ruang yang panas, kemampuan itu turun.

Aturan praktis yang dipakai di lapangan: sediakan cadangan 30 sampai 50 persen. Untuk empat kamera dengan kebutuhan malam 2 ampere, pilih power supply minimal 3 ampere. Untuk delapan kamera, minimal 6 ampere.

Ini bukan angka mutlak. Kamera dengan IR lebih kuat, motorized lens, atau fitur tambahan bisa menarik arus lebih besar. Periksa spesifikasi kamera, bukan hanya jumlah titik.

## Drop tegangan pada jalur panjang

Kabel punya resistansi. Semakin panjang kabel dan semakin kecil penampangnya, semakin besar tegangan yang hilang di sepanjang jalur.

Kamera yang dipasang 40 meter dari power supply sentral bisa menerima tegangan jauh di bawah 12 volt, apalagi saat arus naik di malam hari. Gejalanya khas: gambar normal siang, meredup atau bergetar malam, dan kamera kadang restart sendiri.

| Panjang jalur | Penampang kabel | Perkiraan tegangan tiba pada 0,5A |
| :--- | :--- | :--- |
| 15 meter | 0,5 mm | sekitar 11,8 volt |
| 30 meter | 0,5 mm | sekitar 11,6 volt |
| 45 meter | 0,5 mm | sekitar 11,3 volt |
| 45 meter | 0,75 mm | sekitar 11,6 volt |
| 60 meter | 0,75 mm | sekitar 11,4 volt |

Angka ini perkiraan untuk ilustrasi. Yang perlu dipahami, penurunan tegangan bertambah seiring panjang kabel dan arus yang mengalir. Kamera yang sensitif terhadap tegangan rendah akan menunjukkan gejala lebih dulu.

Solusinya bisa beberapa: memperbesar penampang kabel, memindahkan power supply lebih dekat ke kamera, atau memakai power supply dengan tegangan keluaran yang bisa disetel sedikit di atas 12 volt.

## Kerapian dan perawatan

Power supply sentral menang pada kerapian. Satu kotak, satu jalur kabel, dan satu titik yang perlu diperiksa saat ada masalah daya. Kabel daya bisa dimasukkan ke pipa conduit bersama kabel video.

Adaptor per kamera membuat instalasi lebih mudah untuk titik tunggal, misalnya satu kamera tambahan di gudang. Tetapi untuk enam atau delapan kamera, adaptor menumpuk di stopkontak, kabelnya bersilangan, dan tidak ada satu titik yang bisa dimatikan untuk memeriksa seluruh sistem.

Dari sisi perawatan, power supply sentral lebih mudah dipantau. Sebagian unit punya indikator per kanal atau sekring per keluaran. Kalau satu kamera mati karena korsleting, kanal lain tetap berjalan.

## Risiko yang perlu diwaspadai

Power supply murah tanpa proteksi adalah risiko paling umum. Saat terjadi korsleting di satu jalur, unit bisa turun tegangannya untuk semua kamera, atau mati total. Kamera yang tadinya sehat ikut terpengaruh.

Adaptor per kamera punya risiko berbeda. Setiap adaptor adalah titik panas kecil. Adaptor yang ditumpuk di satu strip dan tertutup perabot akan cepat panas, dan pada kualitas rendah bisa meleleh.

Kedua model sama-sama butuh ventilasi. Power supply sentral sebaiknya tidak dimasukkan ke dalam kotak tertutup rapat tanpa lubang udara.

## Kapan memilih sentral dan kapan memilih adaptor

Pilih power supply sentral bila jumlah kamera empat atau lebih, jalur kabel bisa dirapikan dalam satu rute, dan ada tempat untuk memasang kotak dengan ventilasi layak.

Pilih adaptor per kamera bila titiknya hanya satu atau dua, posisinya berjauhan, dan masing-masing punya stopkontak dekat kamera. Ini sering terjadi pada penambahan kamera ke sistem yang sudah berjalan.

Untuk sistem campuran, misalnya empat kamera utama dengan sentral dan satu kamera tambahan di gudang, adaptor tunggal masih masuk akal. Yang penting, jalur daya kamera tambahan diberi proteksi sendiri.

## Tanda daya tidak mencukupi

Ada beberapa gejala yang hampir selalu mengarah ke masalah daya, bukan ke kerusakan kamera.

Gambar meredup atau bergetar saat malam, terutama ketika lampu infra merah menyala. Kamera lain di sistem yang sama bisa ikut terganggu.

Kamera restart sendiri beberapa kali dalam sehari tanpa sebab yang jelas. Pada DVR, kanal tersebut tampak hilang lalu muncul lagi.

Adaptor atau power supply terasa sangat panas saat disentuh. Panas berlebih menandakan unit bekerja di atas kemampuan rancangannya.

Gambar bergaris halus yang hilang saat kamera dipindah ke adaptor lain. Ini pola yang menunjukkan masalah pasokan, bukan masalah kabel video.

## Hubungan daya dengan kualitas rekaman

Daya yang tidak stabil tidak hanya membuat gambar meredup. Pada kamera dengan lampu infra merah, tegangan rendah membuat lampu bekerja tidak optimal. Hasilnya jangkauan malam memendek, dan rekaman di area gelap menjadi tidak berguna.

Pada DVR, kamera yang sering kehilangan daya bisa memicu peringatan terus menerus. Sebagian pengguna mengira DVR-nya rusak dan mengganti perekam, padahal sumbernya di pasokan daya.

Karena itu, saat muncul keluhan gambar atau kamera hilang, pemeriksaan daya sebaiknya dilakukan lebih dulu sebelum mengganti kamera. [Penyebab kamera CCTV mati total](/blog/penyebab-kamera-cctv-mati-total-palembang/) menguraikan urutan pemeriksaan dari daya, kabel, sampai kamera.

## Praktik pemasangan di Palembang

Pada pemasangan rumah dan ruko di Palembang, kami umumnya memakai power supply sentral dengan cadangan daya di atas kebutuhan malam. Kabel daya ditarik dalam pipa conduit bersama kabel video, sehingga jalurnya rapi dan terlindung dari gigitan tikus.

Untuk kamera yang jalurnya sangat panjang, kami menambah penampang kabel atau menempatkan titik suplai lebih dekat ke kamera. Ini menghindari drop tegangan yang gejalanya baru muncul saat musim hujan dan malam lebih panjang.

Untuk bangunan dengan kamera IP, dayanya berasal dari switch PoE, bukan dari power supply 12 volt. Rincian sistemnya ada di halaman [instalasi IP camera gedung dan pabrik Palembang](/layanan/instalasi-ip-camera-gedung-pabrik-palembang/).

## Langkah memutuskan sebelum membeli

Pertama, hitung jumlah kamera dan periksa arus masing-masing dari spesifikasi. Jangan memakai angka rata-rata tanpa memeriksa model yang akan dipasang.

Kedua, ukur panjang jalur dari titik suplai ke kamera terjauh. Kalau lebih dari 40 meter, pertimbangkan penampang kabel lebih besar atau titik suplai tambahan.

Ketiga, sediakan cadangan daya minimal 30 persen. Power supply yang bekerja di batas kemampuan akan cepat panas dan berumur pendek.

Keempat, pastikan kotak power supply punya ventilasi dan tidak tertutup perabot. Panas adalah penyebab kerusakan yang paling sering terlewat.

Kalau Anda ingin memastikan kebutuhan daya untuk sistem yang akan dipasang, kirim jumlah titik dan perkiraan panjang jalur ke WhatsApp 0851-0171-8690. Kami hitung kapasitas power supply sebelum pemasangan, dengan pembayaran setelah sistem terbukti berjalan dan garansi resmi satu tahun ganti baru.
