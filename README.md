# Hefaistos v5.6.0

Hefaistos adalah ekstensi Java untuk Burp Suite. Enam tabnya menyatukan tampilan HTTP, analisis JSON Web Token (JWT), pengelolaan koleksi, pengaturan trafik, privasi sesi, dan pemeriksaan versi.

**Status versi** — `v5.6.0` adalah versi kode sumber di repositori ini. Untuk mengetahui versi yang sedang berjalan, lihat **Update → Current Version**. Mengubah nomor versi di repositori tidak mengubah JAR yang sudah dimuat Burp.

[Daftar fitur](#daftar-fitur) · [Alur data](#alur-data) · [Privasi dan retensi](#privasi-dan-retensi) · [Pembaruan](#pembaruan) · [Pemecahan masalah](#pemecahan-masalah) · [Struktur proyek](#struktur-proyek) · [Changelog](CHANGELOG.md)

> Gunakan hanya pada sistem yang Anda kelola atau yang telah memberikan izin pengujian. Permintaan HTTP, JWT, log, dan koleksi dapat memuat kredensial atau data pribadi. Gunakan data contoh saat membagikan tangkapan layar atau laporan.

## Daftar fitur

| Tab | Isi utama | Hal yang perlu diperhatikan |
| --- | --- | --- |
| **Forge** | Tampilan HTTP, konfigurasi pengujian, pustaka data, hasil dan statistik | Sebagian preferensi tersimpan di Burp. Ekspor permintaan mentah dapat membuat berkas sensitif. |
| **Hammer** | Editor JWT, header, payload, status tanda tangan dan analisis struktur | Token yang dapat dibaca belum tentu memiliki tanda tangan yang valid. |
| **Misc** | DigiPwn, MyReshaper, pengaturan transport HTTP dan log | Kedua pengolah trafik memiliki batas cakupan tersendiri dan mulai dalam keadaan nonaktif. |
| **xRepeater** | cURL, koleksi Postman, variabel, penampil pesan dan riwayat | Menyembunyikan nilai di layar tidak menghapus data dari berkas asal. |
| **Privacy & Health** | Pembersihan sesi, batas retensi, status JVM dan diagnostik | Batas baru dapat langsung menghapus entri paling lama. |
| **Update** | Versi terpasang dan pemeriksaan rilis stabil di GitHub | Pemeriksaan dilakukan atas permintaan pengguna. |

### Peta navigasi

```mermaid
flowchart LR
    Home["Hefaistos"] --> F["Forge"]
    Home --> H["Hammer"]
    Home --> M["Misc"]
    Home --> X["xRepeater"]
    Home --> P["Privacy & Health"]
    Home --> U["Update"]
    F --> F1["HTTP dan hasil"]
    H --> H1["Editor JWT"]
    M --> M1["Trafik dan log"]
    X --> X1["Koleksi dan riwayat"]
    P --> P1["Sesi dan retensi"]
    U --> U1["Versi stabil"]
```

Header menampilkan tab, status pengolah trafik, dan **Stop activities** dalam satu baris. Pada jendela sempit, teks status dipersingkat. Arahkan kursor ke status untuk membaca detailnya. Tema mengikuti Burp. Editor pesan bawaan Burp dapat memiliki warna dan kontrol yang berbeda.

### Forge

- **Fuzzer** menampilkan konfigurasi permintaan, tabel hasil, filter, statistik, serta perbandingan permintaan dan respons asli dengan versi yang diubah.
- **Attack** mengelompokkan pengaturan umum dan khusus. Daftar pengaturan dapat dicari dan tata letaknya menyesuaikan lebar panel.
- **Payloads** menampilkan kategori, editor teks, jumlah entri, direktori dan daftar berkas lokal.
- **Ekspor dan integrasi eksternal** mencakup ekspor hasil serta integrasi SQLmap. Keduanya memiliki dampak privasi berbeda. Permintaan HTTP mentah dapat membawa cookie, header otorisasi, dan isi formulir ke disk atau proses lain.

### Hammer

**JWT editor** menampilkan token tersandi, header dan payload hasil dekode, ringkasan analisis, serta token hasil suntingan. Panel juga menyediakan status algoritme dan tanda tangan, salinan hasil, serta pengembalian suntingan ke kondisi awal.

**Security tests** mengelompokkan pemeriksaan terkait struktur JWT, referensi kunci, algoritme dan kekuatan rahasia. Panel keluaran menyajikan status dan catatan proses. Perlakukan token, kunci, isi clipboard, dan berkas log sebagai data sensitif.

### Misc

| Bagian | Fungsi |
| --- | --- |
| **DigiPwn** | Pengolahan enkripsi dan dekripsi trafik yang memenuhi kebijakan cakupan. |
| **MyReshaper** | Pengelolaan kunci sesi dan pilihan algoritme tanda tangan. Kolom kunci disamarkan. |
| **Transport HTTP** | Preferensi koneksi HTTP/1 dan HTTP/2, ALPN, normalisasi akhir baris, serta penanganan header koneksi. |
| **Log** | Catatan aktivitas dengan batas jumlah baris dan kontrol pembersihan. |

**Burp scope** mengikuti cakupan yang ditetapkan di Burp. **Local only** membatasi tujuan ke alamat loopback literal dengan protokol dan port yang sesuai. Tujuan yang tidak dapat diverifikasi ditolak. Melepas centang pembatas cakupan tidak memberikan akses ke semua tujuan.

### xRepeater

- **cURL** menyediakan editor perintah, penghitung karakter, status, dan penampil permintaan serta respons. Tampilan **Tabs** dan **Split** memakai pesan yang sama.
- **Postman collection** menampilkan daftar endpoint, metode, nama, URL dan pilihan baris. Checkbox di kepala tabel mencerminkan status pilihan seluruh daftar.
- **Variables** menampilkan nama variabel dalam mode hanya baca. Nilainya disembunyikan dari tampilan.
- **History** menampilkan metode, nama, dan status. Riwayat ini terpisah dari riwayat Burp.

| Batas impor koleksi JSON | Nilai maksimum |
| --- | ---: |
| Ukuran berkas | 5 MiB |
| Entri permintaan | 2.000 |
| Variabel koleksi | 2.000 |
| Kedalaman folder | 32 tingkat |

Koleksi baru diperiksa sebelum menggantikan koleksi aktif. Jika validasi gagal, tabel sebelumnya tetap tersedia. Jika penggantian berhasil, riwayat koleksi sebelumnya dibersihkan.

## Alur data

Diagram ini membedakan lokasi data agar Anda bisa menentukan apa yang perlu dibersihkan setelah sesi selesai.

```mermaid
flowchart LR
    App["Hefaistos"] --> Session["Memori sesi"]
    App --> Prefs["Pengaturan ekstensi di Burp"]
    App --> Files["Berkas lokal"]
    App --> Outside["Di luar ekstensi"]
    Session --> S1["Kunci sesi, log dan riwayat"] --> Clear["Bersihkan sesuai tab"]
    Prefs --> S2["Preferensi dan batas retensi"] --> Saved["Bertahan antarsesi"]
    Files --> S3["Ekspor dan diagnostik"] --> Review["Periksa secara terpisah"]
    Outside --> S4["Clipboard dan riwayat Burp"] --> Review
```

| Lokasi | Masa simpan dan cakupan |
| --- | --- |
| Memori sesi | Kunci MyReshaper yang diterapkan untuk sesi, log Misc, koleksi dan riwayat xRepeater dapat dibersihkan melalui **Privacy & Health**. |
| Pengaturan Burp | Preferensi Forge dapat mencakup teks konfigurasi, isi pustaka data, jalur dan pengaturan eksternal. Pilihan algoritme serta batas retensi juga dapat bertahan antarsesi. Jangan masukkan rahasia ke preferensi. |
| Disk | Berkas koleksi asal, laporan dan ekspor yang disimpan pengguna tetap berada di disk. Pembersihan berkas sementara hanya berlaku untuk ekspor yang memenuhi syarat. Kegagalan aplikasi dapat meninggalkan berkas. |
| Luar ekstensi | Clipboard, riwayat Burp, salinan cadangan dan proses eksternal memiliki siklus hidup sendiri. |

Forge memeriksa perubahan preferensi setiap 30 detik, saat berpindah tab utama, dan ketika ekstensi dilepas. Penyimpanan otomatis melewati konfigurasi yang tidak berubah. Jika pemuatan konfigurasi gagal, penyimpanan otomatis ditangguhkan untuk melindungi data sebelumnya.

## Privasi dan retensi

### Memilih tindakan pembersihan

| Kontrol | Dampak | Yang tetap ada |
| --- | --- | --- |
| **Stop activities** | Meminta pembatalan pekerjaan ekstensi, menonaktifkan kedua pengolah trafik dan membatalkan pemeriksaan pembaruan. | Data sesi, permintaan yang sudah diteruskan ke Burp, dan proses eksternal dapat tetap ada. |
| **Clear logs** | Membersihkan log Misc. | Riwayat xRepeater dan pengaturan. |
| **Clear history** | Membersihkan riwayat xRepeater. | Koleksi yang sedang terbuka dan log Misc. |
| **Clear Misc and xRepeater** | Setelah konfirmasi, menonaktifkan pengolah trafik, mengembalikan cakupan awal, membersihkan kunci sesi, log, koleksi, riwayat dan tampilan pesan xRepeater. | Data Forge dan Hammer, clipboard, berkas eksternal dan riwayat Burp. |
| **Delete legacy keys** | Setelah konfirmasi, menghapus pengaturan kunci MyReshaper dari versi lama. | Kunci sesi yang sedang dipakai dan cadangan di luar ekstensi. |

Kunci lama tidak dimuat kembali ke tabel sesi. Jika kontrol penghapusan kunci lama nonaktif, pengaturan lama mungkin sudah tidak ada. Pembersihan antarmuka tidak menjamin penghapusan fisik dari memori JVM, disk, atau cadangan.

### Batas retensi

| Pengaturan | Nilai awal | Rentang |
| --- | ---: | ---: |
| **Misc log lines** | 1.000 baris | 1–5.000 |
| **History rows** | 500 baris | 1–5.000 |

Gunakan **Import limits** untuk memuat draf atau ubah angka langsung. **Pending changes** berarti nilai belum berlaku. **Reset draft** mengisi kembali angka awal. **Apply limits** menyimpan dan menerapkan draf. **Export applied limits** mengekspor nilai yang sudah berlaku, termasuk saat ada draf baru.

> **Contoh** — Jika riwayat berisi 450 baris dan batas diturunkan menjadi 300, menekan **Apply limits** langsung menghapus 150 baris tertua. Menaikkan batas kembali tidak memulihkan baris tersebut.

```mermaid
flowchart TD
    Input["Edit angka atau impor JSON"] --> Draft["Draf"]
    Reset["Reset draft"] --> Draft
    Draft --> Apply["Apply limits"]
    Apply --> Saved{"Valid dan tersimpan?"}
    Saved -->|Tidak| Keep["Batas aktif tetap berlaku"]
    Saved -->|Ya| Active["Applied"]
    Active --> Trim["Pangkas entri terlama bila melebihi batas"]
    Active --> Export["Export applied limits"]
```

Berkas `hefaistos-limits.json` memakai UTF-8 dan berukuran maksimum 4 KiB saat diimpor. Isinya harus tepat tiga properti. Nilai `schema` harus berupa bilangan bulat `1`, sedangkan `logs` dan `history` harus berupa bilangan bulat dalam rentang tabel.

```json
{
  "schema": 1,
  "logs": 1000,
  "history": 500
}
```

### Diagnostik

**System health** memperbarui tampilan setiap dua detik selama tab terlihat. **Export diagnostics** membuat `hefaistos-health.json` yang memuat enam properti berikut.

| Properti | Arti |
| --- | --- |
| `version`, `java` | Versi ekstensi dan Java yang sedang berjalan. |
| `usedMiB`, `maxMiB` | Memori heap JVM yang terpakai dan batas maksimumnya dalam MiB. |
| `handlersEnabled` | Apakah setidaknya satu pengolah trafik aktif. |
| `forgePreferences` | Status penyimpanan preferensi Forge. |

Laporan ini tidak menyertakan isi permintaan, respons, kunci sesi, maupun nilai variabel koleksi. Periksa metadata sebelum membagikannya. Ekspor diagnostik dan retensi membutuhkan nama berkas yang belum digunakan.

## Pembaruan

Tab **Update** menampilkan **Current Version** dari ekstensi yang sedang dimuat. **Check for Updates** meminta metadata rilis stabil terbaru dari [GitHub Releases](https://github.com/joelindra/Hefaistos/releases). **View on GitHub** membuka halaman rilis di peramban.

```mermaid
flowchart TD
    Check["Check for Updates"] --> Meta{"Rilis stabil valid?"}
    Meta -->|Tidak| Unknown["Versi terbaru belum dapat diverifikasi"]
    Meta -->|Ya| Newer{"Lebih baru?"}
    Newer -->|Ya| Available["Pembaruan tersedia"]
    Newer -->|Tidak| Current["Tidak ada versi stabil yang lebih baru"]
    Check -->|Dibatalkan| Cancelled["Pemeriksaan dihentikan"]
```

Draf dan prarilis tidak dianggap rilis stabil. Pemeriksaan versi tidak mengunduh atau mengganti JAR, tidak memverifikasi tanda tangan artefak, dan tidak melakukan pemulihan versi otomatis.

## Pemecahan masalah

| Gejala | Penjelasan dan pemeriksaan |
| --- | --- |
| Versi di layar berbeda dari README | Bandingkan **Current Version** dengan `version` pada diagnostik. Keduanya menunjukkan versi yang dimuat. Nomor pada README menunjukkan versi sumber. |
| Layar menampilkan `vUNKNOWN` | Metadata versi tidak terbaca. Periksa keberadaan dan format [config.yaml](src/main/resources/config.yaml). |
| Warna tampak berbeda setelah tema berubah | Bedakan komponen ekstensi dari editor bawaan Burp. Catat versi Java, tema, skala layar dan urutan perubahan tema saat melaporkan masalah. |
| Impor koleksi ditolak | Periksa struktur JSON dan batas pada bagian [xRepeater](#xrepeater). Kegagalan impor tidak mengganti tabel yang sudah aktif. |
| Angka retensi belum berubah | Periksa indikator **Pending changes** dan pastikan nilai berupa bilangan bulat yang diizinkan. |
| Ekspor diagnostik atau retensi gagal | Pilih lokasi yang dapat ditulis dan nama berkas baru. |
| **Load failed - autosave suspended** | Preferensi lama gagal dibaca. Simpan salinan data yang masih diperlukan sebelum mengganti konfigurasi secara manual. |
| **Unavailable** pada Update | Versi stabil terbaru belum berhasil diverifikasi. Status ini tidak menyatakan bahwa versi saat ini sudah paling baru. |

## Struktur proyek

Proyek menggunakan Java Swing, Maven, dan Burp Extender API. [POM](pom.xml) menetapkan target kompilasi Java 11 dan dependensi API Burp 2.3 dengan cakupan `provided`. Versi Java yang diperlukan oleh aplikasi Burp dapat berbeda dari target kompilasi ekstensi.

| Lokasi | Tanggung jawab |
| --- | --- |
| [core](src/main/java/burp/core) | Siklus hidup ekstensi, registrasi tab, konfigurasi, dan pengelolaan ekspor. |
| [panels](src/main/java/burp/panels) | Enam panel utama dan perbandingan versi rilis. |
| [ui](src/main/java/burp/ui) | Navigasi, tata letak adaptif, serta penerapan warna komponen Swing. |
| [utils](src/main/java/burp/utils) | Tema, batas cakupan, validasi, pengelolaan sumber daya dan utilitas data. |
| [config.yaml](src/main/resources/config.yaml) | Nomor versi yang dibaca [ConfigManager](src/main/java/burp/core/ConfigManager.java). |
| [Pengujian](src/test/java/burp) | Tes regresi antarmuka, privasi, retensi, metadata rilis, cakupan dan pembersihan berkas. |
| [Changelog](CHANGELOG.md) | Riwayat perubahan per versi. |

Nomor proyek di `pom.xml` dan nilai `version` di `config.yaml` harus sama, tanpa awalan `v`. [BurpExtender](src/main/java/burp/core/BurpExtender.java) menambahkan awalan tersebut untuk tampilan versi dan diagnostik.

## Lisensi

Dokumentasi sebelumnya menyebut MIT License dan hak cipta © 2026 Hefaistos Security Suite. Berkas `LICENSE` belum tersedia di repositori ini. Konfirmasikan ketentuan lisensi kepada pemilik proyek sebelum mendistribusikan ulang.
