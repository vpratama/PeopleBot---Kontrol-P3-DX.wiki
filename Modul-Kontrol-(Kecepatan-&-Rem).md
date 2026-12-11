Dokumen ini menjelaskan arsitektur, fitur, dan panduan penggunaan untuk script utama kontrol robot Pioneer 3-DX (p3dx_control_python3.py). Script ini bertanggung jawab untuk menerima perintah kecepatan, mengatur pergerakan motor, menerapkan logika pengereman adaptif, dan berkomunikasi dengan RabbitMQ.

📌 Ringkasan Fitur Terbaru (Update Terakhir)
1. Kontrol Kecepatan Per Roda (VEL2 / Command 32)
Sebelumnya, script menggunakan perintah set_velocity (cmd 11) dan set_rot_velocity (cmd 21). Hal ini menyebabkan robot hanya bisa bergerak lurus atau berputar di tempat, tidak bisa berbelok sambil melaju.

Solusi: Kita mengimplementasikan perintah VEL2 (Command 32) bawaan protokol ARCOS.

Perbaikan Tipe Argumen: Angka positif kini menggunakan tipe 0x3B, sedangkan angka negatif menggunakan 0x1B (sebelumnya salah menggunakan 0x1B untuk semua angka).

Fungsi Baru: set_wheel_velocity(left, right) mengirimkan nilai kecepatan roda kiri dan kanan secara independen. Robot sekarang bisa melakukan manuver berbelok (misal: perintah 50,20).

2. Batas Kecepatan Statis (Clamp)
Untuk menjaga keamanan, kecepatan roda dibatasi secara statis sebelum diproses lebih lanjut.

MIN_SPEED = -50

MAX_SPEED = 50
Jika operator mengirim perintah ekstrem (misal 100,100), sistem akan memotong nilainya menjadi 50,50. (Bisa disesuaikan)

3. Logika Perlambatan & Pengereman (PID & Speed Ramp)
Untuk mencegah pengereman mendadak (hard braking) yang menyebabkan robot "njeglek" atau selip, kami menambahkan dua kelas pendukung:

SpeedRamp: Membatasi seberapa cepat perubahan kecepatan (akselerasi/deselerasi) per siklus waktu (50ms).

PIDController: Menghitung koreksi error antara target kecepatan dan kecepatan aktual.
(Catatan: Saat ini PID menggunakan nilai output SpeedRamp sebagai umpan balik karena sensor encoder belum terintegrasi. Fungsi ini sudah siap menerima input dari encoder di masa depan).

4. Anti-Looping Command (Mencegah Banjir Data)
Sebelumnya, control_loop mengirim perintah ke port serial setiap 50ms, meskipun nilainya sama. Ini membanjiri jalur RabbitMQ dengan paket identik.
Solusi: Ditambahkan variabel state last_sent_left dan last_sent_right. Sistem hanya akan mengirim paket ke robot jika dan hanya jika ada perubahan nilai kecepatan target.

5. Kompatibilitas RabbitMQ 4.x & SSL Localhost
Web STOMP Heartbeat: Menambahkan parameter heart-beat:10000,10000 pada koneksi Web STOMP agar tidak diputus paksa oleh RabbitMQ versi 4.x.

Inkonsistensi SSL: Parameter sslopt={'ca_certs': certifi.where()} kini dibungkus dengan pengecekan. Jika host adalah localhost atau 127.0.0.1, SSL dinonaktifkan secara otomatis agar koneksi lokal berjalan lancar. Jika menggunakan server kampus (wss://), SSL tetap aktif.

🛠️ Cara Menjalankan (Mode Simulasi & Fisik)
Persiapan File .env
Pastikan file .env sudah dikonfigurasi. Untuk mode simulasi (tanpa robot fisik):
SERIAL_SIMULATION=true
RABBITMQ_WS_URL=ws://localhost:15674/ws
RABBITMQ_HOST=localhost
RABBITMQ_USER=radhen
RABBITMQ_PASSWORD=password_kamu

Menjalankan Server Kontrol
Buka terminal, aktifkan virtual environment, lalu jalankan:
python p3dx_control_python3.py

Mengirim Perintah
Buka terminal baru, jalankan remote control:
python remote_control.py

Format perintah yang dikirim ke RabbitMQ adalah kiri,kanan (contoh: 30,30 untuk maju, 0,0 untuk berhenti). Ketik RESET untuk membersihkan status emergency.