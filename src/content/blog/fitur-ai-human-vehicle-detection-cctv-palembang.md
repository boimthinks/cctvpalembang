---
title: "Fitur AI Human dan Vehicle Detection pada CCTV Palembang"
description: "Cara kerja AI human dan vehicle detection pada CCTV, bedanya dengan deteksi gerak biasa, setting zona, sampai batasannya di ruko dan gudang Palembang."
publishDate: 2026-12-17
author: "Martha Rhino"
category: "Panduan Teknis"
tags: ["cctv ai human detection", "vehicle detection cctv", "cctv ruko palembang", "alarm palsu cctv"]
image: "/images/blog/fitur-ai-human-vehicle-detection-cctv-palembang.webp"
featured: false
draft: false
faq:
  - question: "Apa beda deteksi gerak biasa dengan AI human detection?"
    answer: "Deteksi gerak biasa bereaksi pada perubahan piksel, jadi daun bergerak atau hujan bisa memicu alarm. AI human detection memeriksa bentuk objek dan hanya mengirim notifikasi bila yang terdeteksi menyerupai manusia."
  - question: "Apakah kamera AI bisa mengenali wajah orang?"
    answer: "Sebagian kamera punya fitur itu, tetapi bukan untuk jarak jauh. Pengenalan wajah butuh gambar frontal dengan jarak dekat dan pencahayaan cukup. Untuk kebanyakan ruko, klasifikasi manusia dan kendaraan sudah lebih berguna."
  - question: "Apakah fitur AI membuat rekaman lebih hemat?"
    answer: "Bisa. Kamera dan perekam yang mendukung H.265 plus smart codec menekan bitrate saat tidak ada objek bergerak. Dampaknya rekaman bisa lebih panjang pada kapasitas harddisk yang sama."
  - question: "Kenapa notifikasi AI masih sering muncul saat ada kucing?"
    answer: "Biasanya karena sensitivitas terlalu tinggi atau zona deteksi terlalu lebar. Perkecil zona, naikkan ambang minimal ukuran objek, dan pastikan target deteksi sudah dipilih manusia, bukan semua gerakan."
  - question: "Apakah AI detection butuh internet stabil?"
    answer: "Perekaman tetap jalan tanpa internet karena AI bekerja di kamera atau perekam. Yang butuh internet hanya pengiriman notifikasi dan akses live dari HP. Notifikasi yang tertunda biasanya soal koneksi, bukan kemampuan AI."
---

Notifikasi CCTV yang berbunyi setiap kali ada gerakan sering berakhir diabaikan. Pemilik toko mematikan alarm karena terus terganggu, lalu kejadian penting justru lolos tanpa diperiksa. Di sinilah fitur AI human dan vehicle detection dipakai: kamera tidak lagi bereaksi pada semua perubahan gambar, tetapi pada objek yang bentuknya menyerupai manusia atau kendaraan.

Fitur ini sekarang bukan barang mewah. Banyak kamera 2MP kelas menengah sudah membawanya, dan sebagian DVR baru bisa menjalankannya di sisi perekam. Namun hasil di lapangan sangat bergantung pada penempatan kamera dan pengaturan zona, bukan hanya pada tulisan AI di kotak kemasan.

## Beda deteksi gerak biasa dan deteksi berbasis AI

Deteksi gerak konvensional bekerja dengan membandingkan piksel antar frame. Apa pun yang berubah, mulai dari ranting, bayangan pohon, hujan, sampai serangga di depan lensa, dianggap gerakan. Karena itu alarm mudah terpicu pada malam hari saat lampu infra merah menyala dan bayangan bergerak cepat.

Deteksi AI menambahkan lapisan klasifikasi. Perangkat memeriksa bentuk objek yang bergerak, lalu memutuskan apakah bentuk itu masuk kategori manusia, kendaraan, atau bukan keduanya. Hasilnya, notifikasi yang dikirim ke HP jauh lebih sedikit, dan yang masuk biasanya memang layak diperiksa.

Perlu dipahami bahwa AI di kamera CCTV bukan kecerdasan umum. Ia dilatih untuk mengenali pola tertentu pada sudut dan jarak tertentu. Kamera yang dipasang terlalu tinggi atau terlalu jauh dari objek akan menghasilkan klasifikasi yang lemah, meskipun spesifikasi di brosur terlihat bagus.

## Tiga bentuk implementasi

Bentuk pertama adalah kamera dengan AI bawaan. Proses klasifikasi berjalan di dalam kamera, lalu hasilnya dikirim ke perekam. Ini yang paling praktis karena tidak membebani perekam, tetapi harganya biasanya lebih tinggi.

Bentuk kedua adalah AI di perekam. DVR atau NVR menerima gambar dari kamera biasa, lalu menjalankan analisis di sisi perekam. Cara ini lebih murah karena kamera lama masih bisa dipakai, tetapi jumlah kanal yang bisa dianalisis biasanya terbatas dan kinerja perekam ikut terbebani.

Bentuk ketiga adalah analisis di server atau layanan cloud. Model AI berjalan di luar perangkat, dan kamera hanya mengirim gambar. Modelnya bisa lebih canggih, tetapi ketergantungan pada internet menjadi tinggi. Untuk Palembang, pilihan ini sebaiknya hanya dipakai bila koneksi memang stabil dan nilainya sepadan.

## Perbandingan singkat

| Aspek | Deteksi gerak biasa | AI human detection | AI human dan vehicle |
| :--- | :--- | :--- | :--- |
| Pemicu notifikasi | Semua perubahan piksel | Objek mirip manusia | Manusia dan kendaraan |
| Alarm palsu | Tinggi, terutama malam | Rendah sampai sedang | Rendah, bila zona tepat |
| Kebutuhan perangkat | Semua kamera | Kamera atau DVR ber-AI | Kamera atau DVR ber-AI |
| Cocok untuk | Halaman kecil, pengawasan umum | Teras, kasir, pintu masuk | Area parkir, gerbang, gudang |
| Kelemahan | Mudah terganggu cuaca | Kurang akurat bila objek jauh | Butuh setting zona lebih teliti |

Untuk ruko, kombinasi yang paling masuk akal biasanya kamera AI di pintu masuk dan area kasir, lalu kamera biasa di lorong atau gudang. Tidak semua titik perlu AI karena biayanya menambah dan manfaatnya tidak selalu terasa.

## Yang berubah di lapangan

Di Palembang, gangguan terbesar notifikasi CCTV datang dari hujan, pohon yang bergerak, dan kendaraan yang melintas di jalan depan ruko. Ketiganya sulit diatasi dengan deteksi gerak biasa, terutama pada kamera yang menghadap jalan raya.

Dengan AI vehicle detection, kendaraan yang berhenti di depan toko bisa dibedakan dari kendaraan yang hanya lewat, asalkan zona deteksi diatur pada area parkir, bukan seluruh jalan. Ini penting untuk ruko di jalur ramai seperti Jalan Sudirman, Kolonel Atmo, atau Basuki Rahmat, di mana kendaraan lewat terus sepanjang hari.

Pada malam hari, AI juga membantu menyaring gerakan yang tidak relevan. Kamera dengan lampu IR akan menangkap banyak gerakan kecil, dari kelelawar sampai plastik yang tertiup angin. Tanpa klasifikasi, notifikasi malam hampir tidak bisa dipakai.

Namun AI tidak memperbaiki gambar yang buruk. Kalau lensa kotor, sudut terlalu melebar, atau objek berada di luar jangkauan pandangan, klasifikasi akan gagal. Pemilihan lensa tetap menentukan. Perbandingan lensa 2.8mm dan 3.6mm dibahas di artikel [lensa CCTV 2.8mm vs 3.6mm untuk ruko](/blog/lensa-cctv-2-8mm-vs-3-6mm-ruko-palembang/).

## Setting yang menentukan hasil

Zona deteksi adalah pengaturan pertama yang perlu dibereskan. Gambar kamera dibagi menjadi area yang dipantau dan area yang diabaikan. Untuk ruko, zona dibuat mengikuti jalur masuk orang dan kendaraan, bukan seluruh bidang pandang.

Sensitivitas adalah pengaturan kedua. Sensitivitas tinggi membuat kamera lebih peka, tetapi juga lebih mudah salah klasifikasi. Turunkan sedikit demi sedikit sampai notifikasi yang masuk benar-benar relevan.

Ambang ukuran objek membantu menyaring gerakan kecil. Bila perangkat menyediakan pilihan ini, atur agar objek seukuran manusia dewasa pada jarak pandang normal tetap terdeteksi, sementara gerakan lebih kecil diabaikan.

Jadwal notifikasi juga berguna. Untuk rumah, notifikasi penuh pada malam hari dan notifikasi terbatas pada siang hari sering lebih nyaman. Untuk toko, notifikasi bisa diaktifkan di luar jam operasional, sementara pada jam buka cukup rekaman biasa.

Garis maya atau line crossing dipakai untuk memantau arah pergerakan, misalnya orang yang masuk ke area kasir dari arah yang tidak semestinya. Fitur ini lebih tepat untuk area dengan satu jalur masuk yang jelas daripada untuk halaman terbuka.

## Batasan yang perlu diketahui

AI tidak menggantikan pemilihan sudut kamera. Kamera yang dipasang terlalu tinggi akan melihat kepala dan bahu, bukan wajah. Kamera yang menghadap cahaya matahari langsung akan kesulitan membedakan objek pada sore hari.

Deteksi kendaraan juga tidak selalu mengenali jenis kendaraan. Sebagian perangkat hanya membedakan kendaraan bermotor dari manusia, tanpa membedakan mobil, motor, atau truk. Untuk kebutuhan pelat nomor, kamera khusus ANPR dengan lensa sempit lebih tepat.

Jarak jangkauan klasifikasi biasanya lebih pendek daripada jarak jangkauan gambar. Kamera bisa menampilkan objek pada 30 meter, tetapi klasifikasi manusia hanya akurat sampai belasan meter. Ini perlu dipertimbangkan saat merancang titik kamera di gudang atau halaman luas.

## Dampak ke penyimpanan dan jaringan

Kamera ber-AI umumnya mendukung H.265 dan smart codec. Bitrate diturunkan saat tidak ada objek penting, sehingga rekaman bisa lebih panjang pada kapasitas harddisk yang sama. Pada paket 4 kamera dengan harddisk 1TB, masa rekam sekitar 20 hari masih bisa dicapai.

Dari sisi jaringan, AI mengurangi beban notifikasi dan lalu lintas data. Kamera tidak perlu mengirim gambar ke cloud untuk dianalisis karena prosesnya berjalan di perangkat. Ini menghemat kuota dan menjaga rekaman tetap berjalan meski internet mati.

Yang perlu diperhatikan adalah kapasitas perekam. Menjalankan analisis AI di banyak kanal sekaligus membebani prosesor DVR atau NVR. Bila semua kanal diaktifkan, perangkat bisa melambat dan notifikasi tertunda. Aktifkan AI hanya pada kanal yang memang perlu.

## Biaya dan pilihan yang masuk akal

Untuk ruko atau toko kecil, mulai dari empat kamera dengan AI di dua titik terdepan sudah cukup. Paket 4 kamera Rp 2.850.000 bisa menjadi basis, dengan penyesuaian bila kamera AI dipilih untuk titik tertentu. Paket full color Rp 3.190.000 memberi keuntungan tambahan berupa gambar berwarna pada malam hari, yang membuat klasifikasi lebih mudah diverifikasi secara visual.

Rincian paket dan cakupan pekerjaan ada di halaman [paket CCTV Palembang murah](/layanan/paket-cctv-palembang-murah/). Untuk kebutuhan pengawasan area parkir dan gerbang, pendekatan titiknya dibahas di halaman [pasang CCTV ruko dan toko Palembang](/layanan/pasang-cctv-ruko-toko-palembang/) serta artikel [CCTV area parkir ruko dan kantor](/blog/cctv-area-parkir-ruko-kantor-palembang/).

Kalau ingin memastikan kamera AI yang dipilih benar-benar cocok dengan sudut dan jarak di lokasi, kirim foto lokasi ke WhatsApp 0851-0171-8690. Kami bantu menentukan titik dan setting awal, dengan pembayaran setelah sistem terbukti berjalan dan garansi resmi satu tahun ganti baru.
