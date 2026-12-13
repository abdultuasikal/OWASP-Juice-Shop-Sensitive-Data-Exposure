# OWASP-Juice-Shop-Sensitive-Data-Exposure

Dokumentasi pengujian kerentanan **Sensitive Data Exposure** dan *Null-Byte Extension Bypass* pada direktori `/ftp` di **OWASP Juice Shop** (`http://192.168.1.20:3000`) menggunakan peramban **Firefox**, **Burp Suite Professional**, dan utilitas `curl` di lingkungan Kali Linux.

Kerentanan ini terjadi ketika aplikasi web mengekspos berkas internal rahasia, cadangan (*backup*), maupun konfigurasi perilaku internal sistem kepada pihak yang tidak berwenang akibat kontrol akses dan validasi ekstensi berkas yang lemah. Dalam pengujian ini, direktori `/ftp` dan dokumen rahasia `acquisitions.md` dapat diakses secara langsung, sementara pembatasan ekstensi berkas berhasil dipintas menggunakan teknik *double-encoded null byte* (`%2500.md`) untuk membaca berkas konfigurasi `suspicious_errors.yml`.

---

## Ringkasan Temuan

| Parameter | Detail Temuan |
| :--- | :--- |
| **Jenis Kerentanan** | *Sensitive Data Exposure* / *Directory Listing* & *Null-Byte Extension Validation Bypass* |
| **Klasifikasi Standar** | [CWE-200](https://mitre.org) (*Exposure of Sensitive Information*) / [CWE-538](https://mitre.org) (*Insertion of Sensitive Information into Externally-Accessible File or Directory*) |
| **Tingkat Keparahan** | **Medium** |
| **Aplikasi Target** | OWASP Juice Shop (`http://192.168.1.20:3000`) |
| **Endpoint & Path Terdampak** | `GET /ftp`, `GET /ftp/acquisitions.md`, dan `GET /ftp/suspicious_errors.yml%2500.md` |
| **Payload Bukti Konsep (PoC)** | `/ftp/acquisitions.md` dan `/ftp/suspicious_errors.yml%2500.md` |
| **Perilaku yang Diamati** | Direktori `/ftp` menampilkan daftar berkas internal secara terbuka; `GET /ftp/acquisitions.md` mengembalikan `HTTP/1.1 200 OK` (`Content-Length: 909`) berisi dokumen rahasia *Planned Acquisitions*; serta `GET /ftp/suspicious_errors.yml%2500.md` mengembalikan `HTTP/1.1 200 OK` (`Content-Type: text/yaml; charset=UTF-8`, `Content-Length: 723`) berisi daftar pola deteksi galat internal aplikasi. |

---

## Penilaian Tingkat Keparahan (*Severity Rating*)

| Tingkat | Definisi Kriteria |
| :--- | :--- |
| **Critical** | Kerentanan yang memungkinkan pengambilalihan sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti *Remote Code Execution* (RCE) langsung pada server atau akses data sensitif skala besar secara langsung. |
| **High** | Kerentanan yang berdampak besar terhadap kerahasiaan, integritas, atau ketersediaan akun/data secara luas, seperti eksfiltrasi data sensitif, *bypass* autentikasi kritis, atau akses tidak sah berskala luas. |
| **Medium** *(Temuan Ini)* | Kerentanan dengan dampak moderat atau mengekspos informasi internal, konfigurasi, maupun dokumen terbatas yang dapat membantu tahap serangan lanjutan atau pelanggaran informasi sensitif terbatas. |
| **Low** | Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain. |

> **Kesimpulan Tingkat Keparahan:** Bug Sensitive Data Exposure pada direktori `/ftp` diklasifikasikan sebagai **Medium** karena berkas internal rahasia (`acquisitions.md`) dan konfigurasi deteksi *error* internal (`suspicious_errors.yml` via `%2500.md`) dapat diakses tanpa otorisasi dan membuka wawasan perilaku internal aplikasi.

---

## Catatan Teknis & Langkah Reproduksi

### 1. Directory Listing pada Endpoint `/ftp`
Akses ke `http://192.168.1` pada peramban Firefox menampilkan daftar berkas dan direktori internal target, meliputi `quarantine/`, `acquisitions.md`, `announcement_encrypted.md`, `coupons_2013.md.bak`, `eastere.gg`, `encrypt.pyc`, `incident-support.kdbx`, `legal.md`, `package-lock.json.bak`, `package.json.bak`, dan `suspicious_errors.yml`.

### 2. Akses Langsung Dokumen Rahasia (`acquisitions.md`)
Permintaan melalui `curl` membuktikan dokumen *Planned Acquisitions* (bertanda `> This document is confidential! Do not distribute!`) dapat diunduh langsung tanpa autentikasi (`HTTP/1.1 200 OK`, `Content-Type: text/markdown; charset=UTF-8`):
```bash
curl -i "http://192.168.1"
```

### 3. Pemintasan Filter Ekstensi dengan Null Byte (`%2500.md`)
Pembatasan akses langsung terhadap berkas berekstensi `.yml` berhasil dipintas dengan menyisipkan *double-encoded null byte* (`%2500`) yang diikuti ekstensi `.md`:
```bash
curl -i "http://192.168.1"
```
Server membalas dengan `HTTP/1.1 200 OK` (`Content-Type: text/yaml; charset=UTF-8`) yang memuat konfigurasi *Suspicious error messages specific to the application* (seperti `'Blocked illegal activity'`, `'Unrecognized target URL for redirect: *'`, `'B2B customer complaints via file upload have been deprecated for security reasons'`, `'Infinite loop detected'`, dan `'Detected an entity reference loop'`).

### 4. Pengamatan Lalu Lintas HTTP (Burp Suite Professional)
Tab **Logger** dan **Repeater** merekam permintaan `GET /ftp` ke `192.168.1.20:3000` dengan respons `HTTP/1.1 200 OK` (`Content-Length: 11308`, `title: listing directory /ftp`) beserta *header* respons `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Permissions-Policy: payment=(self)`, dan `X-Recruiting: /#/jobs`.

---

## Dampak

* **Kebocoran Informasi Bisnis & Internal:** Dokumen internal berlabel rahasia (*Planned Acquisitions*), berkas cadangan konfigurasi (`.bak`), maupun basis data kata sandi (`.kdbx`) yang terekspos dapat membocorkan rencana bisnis dan aset sensitif perusahaan.
* **Pemetaan Permukaan Serangan Lanjutan:** Rincian kata kunci deteksi galat pada `suspicious_errors.yml` memberikan informasi berharga mengenai mekanisme validasi input, pengalihan URL (*open redirect*), pembatasan unggah berkas, serta pemrosesan XML pada aplikasi.

---

## Log Bukti Visual

* [`Screenshot_2026-12-04_11_08_21.png`](Screenshot_2026-12-04_11_08_21.png) — Tampilan antarmuka utama OWASP Juice Shop pada `http://192.168.1` di peramban Firefox.
* [`Screenshot_2026-12-04_11_08_28.png`](Screenshot_2026-12-04_11_08_28.png) — Tab *Logger* pada Burp Suite Professional yang merekam permintaan `GET /ftp` ke `192.168.1.20:3000` beserta respons `HTTP/1.1 200 OK` (`listing directory /ftp`).
* [`Screenshot_2026-12-04_11_08_36.png`](Screenshot_2026-12-04_11_08_36.png) — Tab *Repeater* pada Burp Suite Professional untuk `GET /ftp` yang menampilkan respons `HTTP/1.1 200 OK` (`Content-Length: 11308`) dan struktur HTML direktori `/ftp`.
* [`Screenshot_2026-12-04_11_08_40.png`](Screenshot_2026-12-04_11_08_40.png) — Dialog *Show response in browser* pada tab *Repeater* Burp Suite Professional untuk permintaan `GET /ftp`.
* [`Screenshot_2026-12-04_11_08_46.png`](Screenshot_2026-12-04_11_08_46.png) — Tampilan *directory listing* pada `http://192.168.1` di peramban Firefox yang memperlihatkan berkas dan direktori internal target.
* [`Screenshot_2026-12-04_11_08_58.png`](Screenshot_2026-12-04_11_08_58.png) — Output terminal Kali Linux saat menjalankan `curl -i "http://192.168.1"` yang mengembalikan `HTTP/1.1 200 OK` (`Content-Length: 723`) dan bagian awal isi YAML.
* [`Screenshot_2026-12-04_11_09_03.png`](Screenshot_2026-12-04_11_09_03.png) — Lanjutan output terminal Kali Linux untuk `curl -i "http://192.168.1"` yang memperlihatkan daftar lengkap kata kunci deteksi *error* internal.
* [`Screenshot_2026-12-04_11_09_19.png`](Screenshot_2026-12-04_11_09_19.png) — Output terminal Kali Linux saat menjalankan `curl -i "http://192.168.1"` yang mengembalikan `HTTP/1.1 200 OK` (`Content-Length: 909`) dan bagian awal dokumen *Planned Acquisitions*.
* [`Screenshot_2026-12-04_11_09_22.png`](Screenshot_2026-12-04_11_09_22.png) — Lanjutan output terminal Kali Linux untuk `curl -i "http://192.168.1"` yang menampilkan keseluruhan isi dokumen rahasia *Planned Acquisitions*.

---

## Referensi

* **Status CVE:** Tidak Berlaku (*OWASP Juice Shop merupakan aplikasi simulasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kelemahan perangkat lunak CWE/OWASP*).
* [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://mitre.org)
* [CWE-538: Insertion of Sensitive Information into Externally-Accessible File or Directory](https://mitre.org)
* [OWASP Top 10:2021 — A01:2021 Broken Access Control & A02:2021 Cryptographic Failures](https://owasp.org)
* [Dokumentasi Resmi OWASP Juice Shop](https://owasp-juice.shop)
