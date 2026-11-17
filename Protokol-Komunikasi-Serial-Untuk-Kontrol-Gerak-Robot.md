# Panduan Lengkap Protokol Komunikasi, Perhitungan Velocity, dan Serial I/O P3-DX (ARCOS)

Dokumen ini menyajikan panduan komprehensif mengenai struktur perintah biner robot Pioneer 3-DX (ARCOS), cara mengonversi dan menghitung nilai kecepatan (*velocity*), serta tata cara pengiriman dan penerimaan data serial secara manual menggunakan aplikasi pihak ketiga di Windows dan Linux.

---

## 1. Tabel Lengkap Perintah Protokol P2OS / ARCOS

Berikut adalah tabel lengkap perintah inti yang digunakan untuk menginisialisasi, mengontrol, dan memonitor robot P3-DX.

| Nama Perintah / Fungsi | CMD (Hex/Dec) | Argumen / Data yang Dikirim | Format / Struktur Paket (Hexadecimal) | Deskripsi Lengkap & Fungsi | Respons yang Diterima dari Robot |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Sync / Pulse (Watchdog)** | `0x00` (0) | Opsional (Counter Byte) | `0xFA 0xFB [Length] 0x00 [Checksum]` | Menjaga agar koneksi tidak terputus (*timeout*). Harus dikirim secara periodik (100ms - 500ms). | Paket **SIP** (*Server Information Packet*) yang berisi status umum robot. |
| **Open Connection / Sync** | `0x01` (1) | Tidak ada | `0xFA 0xFB 0x01 0x01 [Checksum]` | Membuka sesi komunikasi dan meminta sinkronisasi awal dengan mikrokontroler ARCOS. | Respons konfirmasi sinkronisasi dan paket SIP awal. |
| **Enable / Disable Motor** | `0x04` (4) | `0x01` (Enable) atau `0x00` (Disable) | `0xFA 0xFB 0x02 0x04 [Arg] [Checksum]` | Menyalakan atau mematikan catu daya (*motor power*). Motor tidak akan bergerak jika argumen bernilai `0`. | Status motor ter-update di dalam paket SIP berkala. |
| **Velocity Control (VEL / Translasi & Rotasi)** | `0x0B` (11) | Kecepatan Linear & Kecepatan Rotasi | `0xFA 0xFB 0x05 0x0B [Vel_L] [Vel_H] [Rot_L] [Rot_H] [Checksum]` | Mengontrol robot menggunakan model kecepatan linear (mm/s) dan sudut (deg/s atau rad/s). | Paket SIP yang mencerminkan kecepatan aktual encoder. |
| **Independent Wheel Velocity (VEL2)** | `0x20` (32) | Kecepatan Roda Kanan & Kiri (mm/s) | `0xFA 0xFB 0x05 0x20 [R_L] [R_H] [L_L] [L_H] [Checksum]` | Mengatur kecepatan roda kanan dan kiri secara terpisah. Menggunakan format Integer 16-bit *Little-Endian*. | Paket SIP yang mencerminkan pembacaan encoder roda kiri dan kanan. |
| **Request Server Info Packet (SIP)** | `0xFA` (250) | `0x00` atau konfigurasi paket | `0xFA 0xFB 0x02 0xFA [Config] [Checksum]` | Meminta pengiriman paket data sensor dan status robot secara berkala atau satu kali jalan. | Paket data biner SIP berisi orientasi, baterai, motor, dan status bumper. |

---

## 2. Perhitungan Velocity dan Konversi Satuan (Lengkap dengan Rumus & Contoh)

Dalam komunikasi dengan mikrokontroler P3-DX, data kecepatan yang dikirimkan maupun diterima menggunakan satuan **milimeter per detik ($mm/s$)** untuk kecepatan linier, dan format integer bertanda (*signed integer 16-bit*).

### A. Konversi Satuan Dasar (Linear & Angular ke mm/s)

#### 1. Konversi Kecepatan Linier ($m/s$ ke $mm/s$)
Robot P3-DX menerima parameter kecepatan dalam bentuk integer milimeter per detik. Jika Anda merancang perintah berdasarkan kecepatan dalam meter per detik ($v_{ms}$), Anda harus mengalikannya dengan $1000$.

* **Rumus:**
  $$v_{mms} = v_{ms} \times 1000$$
* **Contoh Perhitungan:**
  * Jika Anda ingin menggerakkan robot maju dengan kecepatan $0.5 \text{ m/s}$:
    $$v_{mms} = 0.5 \times 1000 = 500 \text{ mm/s}$$
  * Nilai integer yang dikirim ke byte perintah kecepatan adalah `500`.

#### 2. Konversi Kecepatan Sudut / Putar ($rad/s$ ke Selisih Kecepatan Roda)
Untuk mengontrol arah belokan (*differential drive*), pengendali sering kali menghitung kecepatan roda kiri ($v_L$) dan roda kanan ($v_R$) berdasarkan kecepatan linier ($v$) dan kecepatan sudut ($\omega$).

* **Parameter Geometris P3-DX:**
  * Lebar jejak roda (*track width* / $L$) $\approx 381 \text{ mm}$ (atau $0.381 \text{ m}$).
* **Rumus Kinematika Selisih Roda:**
  Jika kecepatan linier adalah $v$ ($mm/s$) dan kecepatan sudut adalah $\omega$ ($rad/s$):
  $$v_R = v + \left(\frac{L \cdot \omega}{2}\right)$$
  $$v_L = v - \left(\frac{L \cdot \omega}{2}\right)$$
* **Contoh Perhitungan:**
  * Diketahui: Kecepatan linier $v = 200 \text{ mm/s}$, kecepatan sudut $\omega = 0.5 \text{ rad/s}$, dan lebar roda $L = 381 \text{ mm}$.
  * Hitung komponen putar:
    $$\frac{L \cdot \omega}{2} = \frac{381 \times 0.5}{2} = \frac{190.5}{2} = 95.25 \text{ mm/s}$$
  * Kecepatan Roda Kanan ($v_R$):
    $$v_R = 200 + 95.25 = 295.25 \rightarrow \text{dibulatkan } 295 \text{ mm/s}$$
  * Kecepatan Roda Kiri ($v_L$):
    $$v_L = 200 - 95.25 = 104.75 \rightarrow \text{dibulatkan } 105 \text{ mm/s}$$

### B. Pemecahan Data Menjadi Format 2-Byte (*Little-Endian*)

Karena protokol serial P3-DX menggunakan format biner berbasis *Little-Endian* (Byte Rendah dikirim terlebih dahulu sebelum Byte Tinggi) untuk nilai bertanda (*signed integer 16-bit*), nilai kecepatan positif maupun negatif harus dipecah menjadi 2 *byte*.

* **Rumus Pemisahan Byte:**
  * **Low Byte:** `Value & 0xFF`
  * **High Byte:** `(Value >> 8) & 0xFF`
* **Contoh Perhitungan (Kecepatan $500 \text{ mm/s}$):**
  * Angka desimal: `500` (dalam HEX: `0x01F4`)
  * **Low Byte:** `0xF4` ($244$)
  * **High Byte:** `0x01` ($1$)
  * Urutan byte yang dikirim ke serial: `[0xF4, 0x01]`

### C. Perhitungan Checksum (Fletcher-16)

Integritas paket dihitung menggunakan algoritma *Checksum* khusus P2OS (mirip Fletcher-16):

```python
def calculate_checksum(msg):
    csum = 0
    n = len(msg)
    i = 0
    while n > 1:
        csum += (msg[i] << 8) | msg[i+1]
        csum = (csum + (csum >> 16)) & 0xFFFF
        i += 2
        n -= 2
    if n > 0:
        csum += msg[i] << 8
        csum = (csum + (csum >> 16)) & 0xFFFF
    return (~csum) & 0xFFFF
```

---

## 3. Aplikasi Pihak Ketiga untuk Pengiriman & Penerimaan Data Serial (Binary/Hex)

Karena komunikasi P3-DX berbasis biner mentah, Anda memerlukan aplikasi terminal serial yang mendukung fitur **Hex Display (melihat respons dalam bentuk heksadesimal)** dan **Hex Input (mengirim perintah dalam bentuk string hex)** tanpa perlu menulis kode program manual.

### A. Rekomendasi Aplikasi Lintas Platform
1. **RealTerm (Windows):** Sangat handal untuk komunikasi biner/hexadecimal, mendukung tampilan port dalam bentuk hex, int, dan ascii secara bersamaan. Dilengkapi panel input hex kustom untuk mengirim byte secara langsung.
2. **CuteCom / CoolTerm (Linux & Windows):** Antarmuka grafis yang ramah pengguna, mendukung mode input HEX, serta memiliki opsi tampilan log dalam format HEX (*Hex View*) untuk memantau paket data yang masuk dari robot dengan mudah.
3. **MobaXterm / Bray++ Terminal (Windows):** Menyediakan tab terminal serial dengan makro pengiriman data berbasis byte/hexadecimal secara berkala.

---

## 4. Tata Cara Debugging Manual Menggunakan Aplikasi Serial

### A. Persiapan Koneksi Dasar
1. **Hubungkan Perangkat:** Sambungkan kabel serial/USB konverter dari komputer ke port UCP (*User Control Panel*) di robot P3-DX.
2. **Pengaturan Port (Baud Rate):** Buka aplikasi pilihan Anda (misal: RealTerm atau CuteCom), lalu atur parameter port serial:
   * **Baud Rate:** `9600` atau `38400` bps (sesuaikan dengan konfigurasi ARCOS).
   * **Data Bits:** `8`
   * **Parity:** `None`
   * **Stop Bits:** `1`
   * **Flow Control:** `None`

### B. Menerima Respons dari Robot (Monitoring SIP)
* **Tampilan Terminal:** Segera setelah koneksi dibuka (*Open Port*), pastikan mode tampilan (*Display Mode*) diatur ke **HEX** atau **Hex+ASCII**.
* **Analisis Respons:** Anda akan melihat aliran data biner masuk secara berkala (*streaming packet*). Paket valid selalu diawali dengan *Sync Bytes* heksadesimal:
  ```text
  FA FB ...
  ```
  Jika data ini muncul, berarti komunikasi fisik dan sinkronisasi baud rate dengan mikrokontroler robot sudah berhasil.

### C. Mengirim Perintah Manual (Hex Input)
Gunakan fitur **Send Hex** pada aplikasi terminal untuk mengirimkan perintah biner secara langsung.

1. **Mengirim Perintah Sinkronisasi / Pulse (Keep-Alive):**
   * *Format Kirim:* `FA FB 01 00 00 00` (disesuaikan dengan kalkulasi checksum paket kosong).
   * *Fungsi:* Mencegah robot masuk ke mode *timeout* darurat.
2. **Mengirim Perintah Mengaktifkan Motor (`ENABLE` - CMD `0x04`):**
   * *Perintah Kirim (Hex):* `FA FB 02 04 01 [Checksum_High] [Checksum_Low]`
   * *Respons Diterima:* Paket SIP balasan dari robot akan menunjukkan bahwa status *motor power* berubah menjadi aktif (`1`).
3. **Mengirim Perintah Gerak Roda Kanan & Kiri (`VEL2` - CMD `0x20`):**
   * *Contoh Kasus:* Menggerakkan roda kanan $200\text{ mm/s}$ (`0x00C8` $\rightarrow$ Low: `C8`, High: `00`) dan roda kiri $200\text{ mm/s}$ (`0x00C8` $\rightarrow$ Low: `C8`, High: `00`).
   * *Perintah Kirim (Hex):*
     ```text
     FA FB 05 20 C8 00 C8 00 [Checksum_High] [Checksum_Low]
     ```
   * *Respons Diterima:* Robot mulai bergerak maju, dan aplikasi terminal akan menerima rentetan paket SIP yang berisi pembaruan data sensor dan encoder roda secara real-time.