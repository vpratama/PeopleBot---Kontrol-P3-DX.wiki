

# 🚀 Dokumentasi Modul Kontrol P3-DX

Dokumentasi modul kontrol robot Pioneer 3-DX. Halaman ini menjelaskan arsitektur, fitur, dan panduan penggunaan untuk *script* utama `p3dx_control_python3.py`.

## 📑 Daftar Isi
1. [Kontrol Kecepatan Per Roda (VEL2)](#1-kontrol-kecepatan-per-roda-vel2)
2. [Batas Kecepatan Statis (Clamp)](#2-batas-kecepatan-statis-clamp)
3. [Logika Perlambatan & Pengereman (PID)](#3-logika-perlambatan--pengereman-pid)
4. [Anti-Looping Command](#4-anti-looping-command)
5. [Kompatibilitas RabbitMQ & SSL](#5-kompatibilitas-rabbitmq--ssl)

---

## 1. Kontrol Kecepatan Per Roda (VEL2)
**Deskripsi:** 
Sebelumnya, robot hanya bisa bergerak lurus atau berputar di tempat karena menggunakan perintah `set_velocity` (cmd 11) dan `set_rot_velocity` (cmd 21). 

**Solusi:**
Kami mengimplementasikan perintah **VEL2 (Command 32)** bawaan protokol ARCOS.
*   **Perbaikan Tipe Argumen:** Angka positif menggunakan tipe `0x3B`, angka negatif menggunakan `0x1B`.
*   **Fungsi Baru:** `set_wheel_velocity(left, right)` mengirimkan nilai kecepatan roda kiri dan kanan secara independen. Robot sekarang bisa berbelok sambil melaju (misal perintah `50,20`).

## 2. Batas Kecepatan Statis (Clamp)
**Deskripsi:**
Untuk menjaga keamanan, kecepatan roda dibatasi secara statis sebelum diproses lebih lanjut.
*   `MIN_SPEED = -50`
*   `MAX_SPEED = 50`

**Cara Kerja:**
Jika operator mengirim perintah ekstrem (misal `100,100`), sistem akan otomatis memotong nilainya menjadi `50,50` sebelum dikirim ke motor.

## 3. Logika Perlambatan & Pengereman (PID)
**Deskripsi:**
Untuk mencegah pengereman mendadak (*hard braking*) yang menyebabkan robot "njeglek" atau selip, kami menambahkan dua kelas pendukung:
*   **`SpeedRamp`**: Membatasi seberapa cepat perubahan kecepatan per siklus waktu (50ms).
*   **`PIDController`**: Menghitung koreksi *error* antara target kecepatan dan kecepatan aktual. 

*(Catatan: Saat ini PID menggunakan nilai output `SpeedRamp` sebagai umpan balik karena sensor encoder belum terintegrasi).*

## 4. Anti-Looping Command
**Deskripsi:**
Sebelumnya, `control_loop` mengirim perintah ke port serial setiap 50ms, meskipun nilainya sama. Ini membanjiri jalur RabbitMQ dengan paket identik.

**Solusi:**
Ditambahkan variabel *state* `last_sent_left` dan `last_sent_right`. Sistem hanya akan mengirim paket ke robot **jika dan hanya jika** ada perubahan nilai kecepatan target.

## 5. Kompatibilitas RabbitMQ & SSL
**Deskripsi:**
*   **Web STOMP Heartbeat:** Menambahkan parameter `heart-beat:10000,10000` pada koneksi Web STOMP agar tidak diputus paksa oleh RabbitMQ versi 4.x.
*   **Inkonsistensi SSL:** Parameter `sslopt` kini dibungkus dengan pengecekan. Jika host adalah `localhost`, SSL dinonaktifkan secara otomatis agar koneksi lokal berjalan lancar.