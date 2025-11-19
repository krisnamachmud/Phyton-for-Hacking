# Laporan Analisa Socket Programming: TCP vs UDP

Nama: Krisna Machmud Irfandi
NRP: 3124521009

## Pendahuluan
Laporan ini mencatat hasil riset mendasar tentang *Socket Programming* menggunakan Python. Penelitian ini bertujuan untuk menganalisis perbedaan signifikan antara protokol **TCP (Transmission Control Protocol)** dan **UDP (User Datagram Protocol)**, termasuk cara implementasinya dalam model *Client-Server*. Pengetahuan ini merupakan dasar yang vital untuk mempelajari keamanan jaringan (*Cyber Security*) dan teknik *Network Hacking*.

## 1. Implementasi TCP (Connection-Oriented)

TCP merupakan protokol yang berbasis koneksi (*connection-oriented*), sehingga koneksi harus terjalin lebih dulu melalui proses handshake sebelum pertukaran data dimulai. TCP memberikan jaminan bahwa data tiba dengan tertib dan dalam kondisi utuh.

### File yang dianalisa:
* **Lokasi Folder:** `tcp/`
* **Server:** `tcp/server.py`
* **Client:** `tcp/client.py`

### Analisa Kode

#### A. Server (`tcp/server.py`)
Server TCP menggunakan tipe socket `socket.SOCK_STREAM`.
1.  **Binding & Listening:** Server mengikat alamat IP `127.0.0.1` pada port `6677`, kemudian mulai mendengarkan (*listen*) permintaan koneksi dengan kapasitas antrian 5 klien maksimal.
2.  **Accepting Connection:** Perintah `server.accept()` menghentikan eksekusi hingga ada klien yang melakukan koneksi. Ketika klien terhubung, server menampilkan informasi IP dan Port klien.
3.  **Processing:**
    * Menerima string data dari klien menggunakan `client.recv`.
    * Mengubah string tersebut menjadi format huruf besar dengan fungsi `string.upper()`.
    * Mengirimkan kembali data yang telah diubah ke arah klien.
4.  **Closing:** Menutup hubungan koneksi setelah satu siklus pertukaran pesan selesai.

#### B. Client (`tcp/client.py`)
1.  **Connection:** Klien membuat socket baru lalu segera melakukan koneksi (`connect()`) menuju IP dan Port server.
2.  **Input & Send:** Mengambil input string dari pengguna melalui `input()` dan mengirimkannya ke server.
3.  **Receive:** Menanti respons dari server dan menampilkan hasilnya kepada pengguna.

### Alur Eksekusi TCP
1.  Server dijalankan -> Menunggu permintaan koneksi.
2.  Klien dijalankan -> Memulai proses *handshake* -> Koneksi terbangun ("Connection Established").
3.  Klien mengirimkan: "halo dunia" -> Server menerima, mengubahnya menjadi "HALO DUNIA" -> Mengirimkan balasan.
4.  Klien menerima hasil "HALO DUNIA".
5.  Koneksi ditutup.

![server.py](tcpServer.png)

![client.py](tcpClient.png)
---

## 2. Implementasi UDP (Connectionless)

UDP merupakan protokol yang tidak memerlukan koneksi sebelumnya (*connectionless*). Tidak terdapat tahap *handshake* awal; pengirim hanya perlu "mengirimkan" paket data ke alamat tujuan tanpa verifikasi apakah penerima sudah siap atau paket benar-benar diterima.

### File yang dianalisa:
* **Server:** `udpServer.py`
* **Client:** `udpSocket.py`

### Analisa Kode

#### A. Server (`udpServer.py`)
Server UDP menggunakan jenis socket `socket.SOCK_DGRAM`.
1.  **Binding:** Server mengikat diri pada IP `127.0.0.1` dengan port `9997`. Tidak seperti TCP, tidak ada fungsi `.listen()` atau `.accept()` yang digunakan.
2.  **Receive Loop:** Menggunakan perulangan `while(True)` untuk terus-menerus menerima paket yang masuk.
3.  **Data Handling:**
    * `recvfrom(buffer)` menerima paket data beserta informasi pengirim secara bersamaan.
    * Server menampilkan pesan yang diterima dan alamat IP dari pengirim.
    * Server segera mengirimkan balasan balik ke pengirim menggunakan `sendto()`.

#### B. Client (`udpSocket.py`)
1.  **No Connection:** Klien **tidak perlu** melakukan `connect()` terlebih dahulu.
2.  **Send:** Langsung mengirimkan data ("Halo Firda") ke alamat tujuan menggunakan `sendto`.
3.  **Receive:** Menunggu jawaban dari server dengan `recvfrom` kemudian menampilkan hasilnya.

### Alur Eksekusi UDP
1.  Server dijalankan -> Menunggu paket masuk.
2.  Klien mengirimkan paket berisi "Halo Firda" menuju server.
3.  Server menerima paket, menampilkan isi pesan, dan segera mengirim balasan "Selamat datang di UDP Server".
4.  Klien menerima respons tersebut dan menampilkannya.

![udpServer.py](udpServer.png)

![udpSocket.py](udpClient.png)
---

## 3. Perbandingan & Kesimpulan (Perspektif Keamanan)

Di bawah ini disajikan tabel perbandingan hasil penelitian di atas:

| Fitur | TCP (`SOCK_STREAM`) | UDP (`SOCK_DGRAM`) |
| :--- | :--- | :--- |
| **Koneksi** | Butuh koneksi (*Handshake*) | Tanpa koneksi (*Fire and Forget*) |
| **Keandalan** | Tinggi (Data dijamin sampai & urut) | Rendah (Paket bisa hilang/acak) |
| **Kecepatan** | Lebih lambat (overhead tinggi) | Sangat cepat (overhead rendah) |
| **Kode Python** | `connect()`, `listen()`, `accept()` | `sendto()`, `recvfrom()` |

### Implikasi dalam Keamanan (*Security Context*)

1.  **TCP (Keandalan):**
    * Diterapkan untuk membuat **Reverse Shell** atau **Bind Shell** sebab diperlukan jaminan setiap instruksi yang diketik berhasil dieksekusi korban dan hasilnya kembali utuh. Apabila menggunakan UDP, instruksi terminal kemungkinan hilang dalam perjalanan.
    * Dimanfaatkan untuk aktivitas transfer file atau pengambilan data (eksfiltrasi).

2.  **UDP (Kecepatan & Keamanan):**
    * Umumnya digunakan untuk melakukan **DoS (Denial of Service)** attack karena penyerang dapat mengirimkan paket tanpa batas tanpa mempedulikan apakah paket diterima atau tidak.
    * Dioptimalkan untuk **Scanning** jaringan dengan kecepatan tinggi.
    * Sulit untuk dilacak karena tidak mempertahankan status koneksi yang konsisten (bersifat stateless).

## Penutup
Riset ini telah berhasil menunjukkan perbedaan esensial antara mekanisme komunikasi TCP dan UDP melalui implementasi Python. Keputusan untuk memilih protokol yang sesuai sangat dipengaruhi oleh kebutuhan aplikasi, baik itu mengutamakan integritas data (TCP) atau prioritas pada kecepatan pengiriman (UDP).