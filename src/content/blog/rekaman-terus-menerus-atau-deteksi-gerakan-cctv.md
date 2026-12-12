---
title: "Rekaman Terus Menerus atau Deteksi Gerakan pada CCTV"
description: "Perbandingan rekaman terus menerus dan rekaman deteksi gerakan pada CCTV: masa simpan, keandalan bukti, beban harddisk, dan pengaturan zona yang tepat."
publishDate: 2026-12-20
author: "Martha Rhino"
category: "Panduan Pemasangan"
tags: ["deteksi gerakan cctv", "mode rekaman cctv", "masa rekam cctv", "pasang cctv palembang"]
image: "/images/blog/rekaman-terus-menerus-atau-deteksi-gerakan-cctv.webp"
featured: false
draft: true
faq:
  - question: "Apakah rekaman deteksi gerakan selalu lebih hemat harddisk?"
    answer: "Hemat hanya kalau zona gerakan diatur dengan benar. Kalau seluruh layar dijadikan area deteksi, lampu berkedip, hujan, atau bayangan pohon bisa memicu rekaman terus menerus sehingga hasilnya sama borosnya dengan rekaman penuh."
  - question: "Kenapa rekaman deteksi gerakan sering tidak menangkap kejadian penting?"
    answer: "Karena perekam mulai merekam setelah gerakan terdeteksi, dan sebagian model punya jeda sebelum menulis ke harddisk. Kejadian yang berlangsung singkat di tepi area deteksi bisa terlewat."
  - question: "Apakah rekaman terus menerus membuat harddisk cepat rusak?"
    answer: "Harddisk surveillance dirancang untuk menulis terus menerus. Yang memperpendek umurnya adalah panas, getaran, dan kualitas daya yang buruk, bukan semata durasi penulisan."
  - question: "Bisakah dua mode rekaman dipakai bersamaan?"
    answer: "Sebagian DVR mendukung jadwal berbeda per kanal. Kamera kasir bisa merekam terus menerus, sementara kamera halaman memakai deteksi gerakan untuk menghemat ruang."
---

Setiap DVR punya pilihan mode rekaman. Ada yang merekam sepanjang hari tanpa henti, ada yang hanya merekam saat mendeteksi gerakan. Pilihan ini terlihat teknis, tetapi efeknya langsung terasa ketika rekaman dibutuhkan sebagai bukti.

Pilihan yang salah bisa membuat kejadian penting tidak terekam, atau sebaliknya, membuat harddisk penuh dalam waktu singkat tanpa ada kejadian berarti. Karena itu, mode rekaman sebaiknya ditentukan berdasarkan fungsi kamera, bukan berdasarkan penghematan semata.

## Cara kerja rekaman terus menerus

Pada mode ini, perekam menulis data sepanjang waktu, termasuk saat tidak ada apa pun yang terjadi. Hasilnya adalah rekaman yang utuh tanpa celah.

Keunggulannya jelas. Kejadian apa pun yang masuk ke area pandang kamera pasti terekam. Tidak ada ketergantungan pada sensitivitas deteksi, pencahayaan, atau cuaca.

Kekurangannya, data yang ditulis banyak. Masa simpan menjadi lebih pendek untuk kapasitas harddisk yang sama. Pada sistem dengan banyak kamera, mode ini menuntut harddisk besar dan ventilasi yang baik.

## Cara kerja rekaman deteksi gerakan

Pada mode ini, perekam hanya menulis saat ada perubahan gambar yang dianggap sebagai gerakan. Saat halaman sepi, tidak ada data yang disimpan, sehingga ruang harddisk lebih hemat.

Sebagian DVR memakai pra-rekaman, yaitu menyimpan beberapa detik sebelum gerakan terdeteksi. Fitur ini sangat penting untuk bukti, karena kejadian sering dimulai sebelum perekam menyadarinya.

Tanpa pra-rekaman, rekaman bisa dimulai setelah orang sudah masuk ke area. Hasilnya, momen orang mendekat atau kendaraan berhenti bisa hilang.

## Kelemahan deteksi gerakan yang jarang dibahas

Deteksi gerakan bukan sensor gerak sungguhan. Ia menganalisis perubahan piksel antar frame. Apa pun yang mengubah gambar bisa dianggap gerakan.

Hujan deras, lampu yang berkedip, bayangan pohon tertiup angin, dan bahkan serangga di depan lensa bisa memicu rekaman. Pada kamera yang menghadap jalan, kendaraan lewat setiap beberapa detik membuat mode ini hampir sama borosnya dengan rekaman penuh.

Sebaliknya, gerakan yang terlalu halus bisa tidak terdeteksi. Orang yang bergerak perlahan di area gelap, atau perubahan yang terjadi di bagian layar dengan sensitivitas rendah, bisa terlewat.

Ada juga jeda. Setelah gerakan berhenti, perekam menunggu beberapa detik sebelum berhenti merekam. Jeda ini bisa diatur, tetapi pengaturan yang terlalu pendek membuat rekaman terpotong-potong dalam banyak berkas kecil.

## Pengaruh terhadap bukti dan penyelidikan

Ketika terjadi kejadian, yang dicari biasanya bukan hanya gambar pelaku, tetapi urutan kejadian. Kapan orang itu masuk, ke mana ia pergi, dan berapa lama ia berada di lokasi.

Rekaman terus menerus memberi urutan yang utuh. Rekaman deteksi gerakan memberi potongan-potongan yang harus disusun ulang, dan kadang ada bagian yang hilang di antara potongan.

Untuk usaha, perbedaan ini penting. Rekaman yang terputus bisa menimbulkan pertanyaan saat dipakai sebagai bukti, misalnya dalam sengketa dengan pelanggan atau laporan ke pihak berwenang.

## Kapasitas harddisk dan masa simpan

| Mode rekaman | 4 kamera 2MP, 1TB | 8 kamera 2MP, 1TB |
| :--- | :--- | :--- |
| Terus menerus | sekitar 15 sampai 20 hari | sekitar 8 sampai 10 hari |
| Deteksi gerakan, area sepi | bisa 40 hari ke atas | bisa 20 hari ke atas |
| Deteksi gerakan, area ramai | hampir sama dengan terus menerus | hampir sama dengan terus menerus |
| Terus menerus dengan H.265 | sekitar 25 hari | sekitar 14 hari |

Angka ini perkiraan pada bitrate normal. Perbedaan paling besar terlihat pada kamera yang menghadap area sepi, seperti halaman belakang atau gudang yang jarang dibuka.

Untuk kamera yang menghadap jalan raya, penghematan dari deteksi gerakan kecil. Pada kondisi ini, rekaman terus menerus dengan codec hemat ruang lebih masuk akal.

## Mengatur zona deteksi dengan benar

Kunci deteksi gerakan yang berguna adalah zona. Jangan biarkan seluruh layar menjadi area deteksi.

Tentukan area yang benar-benar penting, misalnya pintu masuk, pagar, atau jalur menuju mesin ATM. Area lain seperti langit-langit, jalan raya, atau pohon di tepi layar dikeluarkan dari zona.

Setelah zona diatur, sesuaikan sensitivitas. Sensitivitas tinggi menangkap gerakan halus tetapi mudah memicu alarm palsu. Sensitivitas rendah mengurangi alarm palsu tetapi berisiko melewatkan kejadian.

Lakukan uji coba. Berjalanlah di area yang seharusnya terdeteksi, lalu periksa apakah rekaman muncul. Ulangi pada malam hari, karena sensitivitas kamera berubah saat infra merah aktif.

## Jadwal rekaman per kanal

Sebagian DVR memungkinkan jadwal berbeda untuk setiap kanal dan setiap jam. Fitur ini jarang dipakai, padahal sangat berguna.

Kamera kasir bisa diatur merekam terus menerus pada jam operasional, lalu memakai deteksi gerakan di luar jam toko. Kamera halaman bisa memakai deteksi gerakan sepanjang hari, kecuali pada jam rawan tertentu.

Jadwal seperti ini memberi keseimbangan antara kelengkapan bukti dan penghematan ruang. Yang dibutuhkan hanya waktu untuk mengatur sekali di awal, lalu memeriksanya secara berkala.

## Kesalahan pengaturan yang sering ditemui

Kesalahan pertama adalah membiarkan deteksi gerakan aktif tanpa mengatur zona. Hasilnya rekaman hampir penuh, tetapi banyak potongan yang tidak berguna.

Kesalahan kedua adalah mematikan pra-rekaman demi menghemat ruang. Rekaman menjadi lebih pendek dan sering kehilangan awal kejadian.

Kesalahan ketiga adalah mengatur sensitivitas terlalu tinggi di area yang banyak serangga. Pada malam hari, rekaman dipenuhi potongan singkat akibat serangga yang terbang di depan lensa.

Kesalahan keempat adalah tidak pernah memeriksa hasil rekaman. Pengaturan terlihat benar di menu, tetapi hasilnya bisa berbeda saat diterapkan. Periksa rekaman seminggu sekali pada awal pemasangan.

## Rekomendasi berdasarkan jenis lokasi

Untuk rumah tinggal, rekaman terus menerus pada kamera pintu masuk dan deteksi gerakan pada kamera halaman belakang biasanya cukup. Pintu masuk adalah titik yang paling sering dipakai sebagai bukti.

Untuk ruko dan toko, area kasir sebaiknya merekam terus menerus selama jam operasional. Area parkir dan halaman bisa memakai deteksi gerakan dengan zona yang sudah diatur.

Untuk gudang dan pabrik, rekaman terus menerus lebih aman untuk area dengan barang berharga. Deteksi gerakan cocok untuk lorong yang jarang dilewati.

Untuk kantor, kombinasi keduanya masuk akal. Area penerimaan tamu merekam terus menerus, sementara ruang kerja memakai deteksi gerakan.

## Hubungan dengan mode rekaman lain

Sebagian DVR punya mode rekaman berdasarkan alarm, misalnya saat sensor pintu terbuka atau saat input alarm aktif. Mode ini berguna untuk area yang benar-benar terbatas aksesnya, tetapi tidak menggantikan rekaman visual.

Ada juga mode rekaman berbasis deteksi manusia atau kendaraan, yang memakai analisis bentuk, bukan sekadar perubahan piksel. Mode ini lebih akurat, tetapi tidak semua DVR mendukungnya. Pembahasannya ada di [sistem CCTV NVR PoE untuk kantor dan gudang](/blog/sistem-cctv-nvr-poe-kantor-gudang-palembang/).

## Cara memeriksa hasil pengaturan

Buka daftar rekaman pada tanggal tertentu. Perhatikan apakah ada celah yang tidak wajar pada jam sibuk. Celah pada jam sibuk menandakan deteksi tidak menangkap gerakan yang seharusnya.

Periksa juga durasi tiap potongan rekaman. Potongan yang sangat pendek dan berulang menandakan alarm palsu. Potongan yang terlalu panjang pada mode deteksi menandakan zona terlalu luas.

Terakhir, periksa apakah awal kejadian benar-benar terekam. Uji dengan berjalan melewati area pandang, lalu cari rekaman mulai dari beberapa detik sebelum Anda masuk. Kalau awal kejadian hilang, pra-rekaman perlu diaktifkan atau diperpanjang.

## Menyeimbangkan kelengkapan dan biaya

Tidak ada satu pengaturan yang cocok untuk semua lokasi. Yang paling masuk akal adalah menyesuaikan mode rekaman dengan nilai bukti di tiap area.

Area yang sering menjadi sumber sengketa, seperti kasir dan pintu masuk, layak merekam terus menerus. Area yang jarang dilewati bisa memakai deteksi gerakan untuk menghemat ruang.

Kalau kapasitas harddisk terbatas, codec hemat ruang seperti H.265 memberi tambahan masa simpan tanpa mengorbankan kelengkapan rekaman di area penting. Perbandingan harddisk khusus surveillance dan harddisk komputer ada di [harddisk CCTV surveillance vs harddisk komputer biasa](/blog/harddisk-cctv-surveillance-vs-harddisk-komputer/).

Untuk kebutuhan pengaturan rekaman dan kapasitas harddisk yang sesuai, kirim jumlah kamera dan lokasi pemasangan ke WhatsApp 0851-0171-8690. Kami atur mode rekaman per kanal saat pemasangan, dengan pembayaran setelah sistem terbukti berjalan dan garansi resmi satu tahun ganti baru.
