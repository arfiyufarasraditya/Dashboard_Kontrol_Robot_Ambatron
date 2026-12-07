# AMBATRON – Robot Control Dashboard

## 1. Deskripsi Proyek

AMBATRON Robot Control Dashboard merupakan antarmuka berbasis web yang digunakan untuk mengendalikan dan memantau robot AMBATRON melalui Firebase Realtime Database. Dashboard dirancang agar dapat diakses melalui laptop maupun smartphone dan mendukung tampilan landscape pada perangkat mobile.

Dashboard ini berkomunikasi dengan ESP32 melalui Firebase, bukan melalui alamat IP lokal ESP32.

## 2. Fitur Utama

- **Kontrol pergerakan robot:** mengirim perintah maju, mundur, kiri, kanan, dan berhenti.
- **Hold-to-move:** robot bergerak selama tombol arah ditekan. Ketika tombol dilepas, perintah berhenti dikirim.
- **Pengaturan kecepatan motor:** mengatur nilai kecepatan melalui slider.
- **Kontrol servo:** mengatur sudut servo capit dan servo lift.
- **Monitoring sensor:** menampilkan suhu objek dari MLX90614 dan suhu lingkungan.
- **Monitoring status robot:** menampilkan waktu, tanggal, kondisi motor, MicroSD, MLX90614, dan RTC sesuai data yang diterima dari Firebase.
- **Grafik suhu:** menampilkan riwayat pembacaan suhu hingga 60 data terakhir.
- **PWA:** manifest mengatur nama aplikasi, tampilan standalone, dan orientasi landscape. JavaScript mendaftarkan service worker.

## 3. Teknologi dan Platform

- HTML – struktur halaman dashboard.
- CSS – tampilan dan tata letak dashboard.
- JavaScript – interaksi kontrol, pembacaan status, dan komunikasi Firebase.
- Firebase Realtime Database – perantara komunikasi antara dashboard dan ESP32.
- GitHub Pages – platform hosting dashboard web.
- Progressive Web App (PWA) – dukungan instalasi dashboard pada perangkat yang kompatibel.

## 4. Struktur File

Berkas dashboard yang telah disiapkan:

```text
Robot-Arfiyu/
├── index.html
├── manifest.json
├── script.js
├── style.css
├── service-worker.js
├── ambatron-icon-192.png
└── ambatron-icon-512.png
```

Keterangan:
- `index.html` berisi struktur dan elemen antarmuka dashboard.
- `manifest.json` berisi identitas dan konfigurasi PWA.
- `script.js` mengatur kontrol robot, komunikasi Firebase, pembaruan status, dan grafik suhu.
- `style.css` mengatur tampilan visual dan responsivitas.
- `service-worker.js` digunakan untuk dukungan PWA/offline jika implementasinya disediakan.
- `ambatron-icon-192.png` dan `ambatron-icon-512.png` merupakan ikon PWA.

**Catatan:** struktur di atas merupakan susunan file yang diperlukan. Pada berkas yang diperiksa saat README ini disusun, `manifest.json`, JavaScript, dan CSS telah tersedia. `index.html`, `service-worker.js`, serta kedua ikon perlu disertakan pada repositori jika belum ada.

## 5. Konfigurasi PWA

Konfigurasi pada `manifest.json` yang telah disiapkan:

- Nama aplikasi: `AMBATRON Robot Control`
- Nama singkat: `AMBATRON`
- Deskripsi: `AMBATRON ESP32 Robot Control Center`
- Mode tampilan: `standalone`
- Orientasi: `landscape`
- Warna latar dan tema: `#050b18`
- Scope dan start URL: `/Robot-Arfiyu/`
- Ikon: ukuran 192 × 192 dan 512 × 512 piksel.

JavaScript juga mencoba mengaktifkan fullscreen dan mengunci orientasi landscape apabila browser dan perangkat mendukungnya.

## 6. Komunikasi dengan Firebase

Dashboard menggunakan Firebase Realtime Database dengan basis URL:

```text
https://ambatron-control-default-rtdb.asia-southeast1.firebasedatabase.app
```

### Data kontrol

| Path Firebase | Fungsi |
|---|---|
| `/control/command` | Mengirim perintah gerakan robot |
| `/control/speed` | Mengirim nilai kecepatan motor |
| `/control/servo/capit` | Mengirim sudut servo capit |
| `/control/servo/lift` | Mengirim sudut servo lift |

Dashboard mengirim data kontrol menggunakan HTTP `PUT` ke endpoint Firebase Realtime Database.

### Data monitoring

| Path Firebase | Fungsi |
|---|---|
| `/status` | Membaca data kondisi dan sensor robot |

Dashboard mengambil data dari `/status.json` secara berkala. Informasi yang ditampilkan meliputi:

- `temperature` – suhu objek.
- `ambient` – suhu lingkungan.
- `time` – waktu.
- `date` – tanggal.
- `motor` – status motor.
- `sd` – status MicroSD.
- `mlx` – status sensor MLX90614.
- `rtc` – status RTC sebagaimana dilaporkan oleh firmware.

Nama dan format field harus tetap disesuaikan antara dashboard dan program ESP32 agar data dapat ditampilkan dengan benar.

## 7. Perintah Gerakan Robot

Perintah gerakan yang digunakan dashboard:

| Perintah | Fungsi |
|---|---|
| `W` | Maju |
| `S` | Mundur |
| `A` | Belok kiri |
| `D` | Belok kanan |
| `WA` | Maju sambil belok kiri |
| `WD` | Maju sambil belok kanan |
| `X` | Berhenti |

Dashboard menggunakan mekanisme tombol tekan dan tahan. Saat tombol dilepas, kehilangan pointer, atau jendela browser kehilangan fokus, dashboard mengosongkan tombol yang sedang ditekan dan memperbarui perintah gerakan untuk menghentikan robot.

## 8. Monitoring Suhu

Dashboard membaca nilai suhu dari Firebase dan menampilkannya pada bagian monitoring. Grafik suhu menyimpan hingga 60 data terakhir pada sisi dashboard. Grafik akan direset ketika fungsi koneksi robot dijalankan.

## 9. Cara Menjalankan Dashboard

1. Pastikan seluruh file dashboard tersedia dalam satu repositori GitHub.
2. Periksa kembali konfigurasi Firebase pada `script.js`.
3. Pastikan struktur HTML memiliki elemen dan ID yang dibutuhkan oleh JavaScript.
4. Aktifkan GitHub Pages pada repositori melalui pengaturan Pages.
5. Buka alamat GitHub Pages menggunakan browser.
6. Pada smartphone, gunakan orientasi landscape untuk mendapatkan tampilan dashboard yang sesuai.
7. Pastikan ESP32 telah terhubung ke Wi-Fi dan Firebase Realtime Database.
8. Uji kontrol gerakan, slider kecepatan, servo, serta tampilan status dan suhu.

## 10. Hubungan Dashboard dengan ESP32

Alur komunikasi sistem:

```text
Dashboard AMBATRON
        |
        | Kirim perintah / baca status
        v
Firebase Realtime Database
        |
        | Data kontrol dan monitoring
        v
ESP32 pada Robot AMBATRON
        |
        +---- Motor DC dan driver L298N
        +---- Servo capit
        +---- Servo lift
        +---- Sensor suhu MLX90614
        +---- MicroSD dan pencatatan data
```

Dashboard mengirim perintah ke Firebase. ESP32 menerima data kontrol dari Firebase, menjalankan perintah pada perangkat robot, lalu mengirimkan data status kembali ke Firebase agar dapat dibaca oleh dashboard.

## 11. Keamanan

- Jangan mempublikasikan Firebase API key, token, atau kredensial Wi-Fi pada repositori publik.
- Atur Firebase Realtime Database Security Rules agar akses baca dan tulis tidak terbuka untuk semua orang.
- Untuk penggunaan lebih aman, gunakan autentikasi dan aturan akses sesuai kebutuhan proyek.
- Jangan menganggap URL database yang diketahui sebagai pengganti pengamanan database.

## 12. Catatan Pengembangan

README ini disusun berdasarkan berkas dashboard AMBATRON yang telah dibagikan, khususnya `manifest.json`, JavaScript, dan CSS. Detail elemen HTML, konfigurasi service worker, serta aset ikon perlu diperbarui setelah berkas-berkas tersebut tersedia dan diperiksa.

Dashboard AMBATRON merupakan antarmuka kontrol robot. Dashboard CAMVISION untuk ESP32-CAM merupakan bagian antarmuka yang terpisah dan didokumentasikan pada README tersendiri.
