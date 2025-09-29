Pelacakan dan Visualisasi Pose Robot P3DX di CoppeliaSim
Sebuah skrip Python yang berfungsi untuk mengontrol robot 

Pioneer P3DX di dalam simulator CoppeliaSim, melacak data posenya (posisi dan orientasi) secara real-time, dan memvisualisasikannya. Proyek ini dibuat sebagai tugas untuk mata kuliah 

Sistem Robot Otonom.

Skrip ini berperan sebagai 

client yang mengirimkan perintah kecepatan ke motor robot, sementara CoppeliaSim bertindak sebagai server yang menjalankan simulasi fisika. Data pose yang direkam kemudian diolah dan divisualisasikan menggunakan Matplotlib untuk analisis pergerakan.


## Fitur
Kontrol Robot: Mengirim perintah kecepatan langsung ke motor kiri dan kanan P3DX untuk menggerakkannya dalam lintasan tertentu.


Pelacakan Data Pose: Merekam data posisi (X, Y) dan orientasi (Yaw) robot secara periodik selama simulasi berjalan.


Visualisasi Temporal: Menghasilkan plot yang menampilkan perubahan posisi X, posisi Y, dan sudut Yaw terhadap waktu, berguna untuk menganalisis setiap variabel secara individual.


Visualisasi Spasial: Membuat plot lintasan 2D (X vs Y) yang memberikan gambaran intuitif tentang jejak pergerakan robot dari titik awal hingga akhir.

Penyimpanan Otomatis: Hasil plot secara otomatis disimpan sebagai file gambar temporal_plot.png dan spatial_plot.png untuk dokumentasi dan analisis lebih lanjut.

## Prasyarat
Python 3.x

CoppeliaSim

Library Python: NumPy, Matplotlib, dan coppeliasim_zmqremoteapi_client.

## Cara Menjalankan
Dapatkan Skrip
Pastikan Anda memiliki file jointvelocity.py di direktori kerja Anda.

Instal Dependensi
Buka terminal dan jalankan perintah berikut untuk menginstal library yang dibutuhkan:

Bash

pip install numpy matplotlib coppeliasim_zmqremoteapi_client
Siapkan Simulator

Buka aplikasi CoppeliaSim.

Muat sebuah scene yang berisi model robot Pioneer P3DX.

Pastikan nama objek robot dan motornya sesuai dengan yang ada di skrip (/PioneerP3DX, /PioneerP3DX/leftMotor, dan /PioneerP3DX/rightMotor).

Jalankan Skrip
Eksekusi skrip utama dari terminal. Skrip akan secara otomatis menghubungkan, menjalankan, dan menghentikan simulasi di CoppeliaSim.

Bash

python jointvelocity.py
Setelah eksekusi selesai, dua file gambar plot akan tersimpan di direktori Anda.

Author : Asy-Syifa Mahardika Ghofur 5022221111