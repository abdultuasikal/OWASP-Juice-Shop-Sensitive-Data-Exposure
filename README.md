# OWASP-Juice-Shop-Sensitive-Data-Exposure

Dokumentasi pengujian kerentanan **Sensitive Data Exposure** dan *Null-Byte Extension Bypass* pada direktori `/ftp` di **OWASP Juice Shop** (`http://192.168.1.20:3000`) menggunakan peramban **Firefox**, **Burp Suite Professional**, dan utilitas `curl` di lingkungan Kali Linux.

Kerentanan ini muncul saat aplikasi mengekspos berkas internal, cadangan, atau rincian perilaku sistem kepada pihak luar akibat kontrol akses dan validasi ekstensi yang lemah. Dalam pengujian ini, direktori `/ftp` dan berkas rahasia `acquisitions.md` dapat diakses langsung, sementara filter ekstensi berhasil dipintas menggunakan *double-encoded null byte* (`%2500.md`) untuk membaca konfigurasi `suspicious_errors.yml`.

---

## Ringkasan Temuan

* **Jenis Kerentanan:** *Sensitive Data Exposure* / *Directory Listing* & *Null-Byte Extension Validation Bypass* ([CWE-200](https://mitre.org) / [CWE-538](https://mitre.org))
* **Tingkat Keparahan:** **Medium**
* **Aplikasi Target:** OWASP Juice Shop (`http://192.168.1.20:3000`)
* **Endpoint & Path Terdampak:** `GET /ftp`, `GET /ftp/acquisitions.md`, dan `GET /ftp/suspicious_errors.yml%2500.md`
* **Payload Bukti Konsep (PoC):** `/ftp/acquisitions.md` dan `/ftp/suspicious_errors.yml%2500.md`
* **Perilaku yang Diamati:** Direktori `/ftp` menampilkan daftar isi secara terbuka; `GET /ftp/acquisitions.md` mengembalikan `HTTP/1.1 200 OK` beserta isi dokumen *Planned Acquisitions*; serta `GET /ftp/suspicious_errors.yml%2500.md` mengembalikan `HTTP/1.1 200 OK` (`Content-Type: text/yaml`) berisi daftar pola deteksi galat internal.

---

## Penilaian Tingkat Keparahan

* **Critical:** Celah yang membuka akses penuh ke sistem atau kebocoran data masif tanpa langkah kompleks, seperti eksekusi perintah jarak jauh (RCE) langsung di server.
* **High:** Celah yang berdampak besar pada kerahasiaan, integritas, atau ketersediaan akun maupun data secara luas, seperti *bypass* autentikasi kritis atau pengambilan basis data pengguna.
* **Medium (Temuan Ini):** Celah dengan dampak menengah yang mengekspos berkas internal terbatas atau konfigurasi aplikasi sebagai pijakan serangan lanjutan.
* **Low:** Celah berdampak kecil atau bersifat informasional yang sulit dimanfaatkan secara mandiri tanpa dukungan kerentanan lain.

> **Kesimpulan:** Temuan ini dikategorikan sebagai **Medium** karena dokumen rencana bisnis internal (`acquisitions.md`) dan konfigurasi deteksi *error* (`suspicious_errors.yml` via `%2500.md`) dapat diakses tanpa otorisasi.

---

## Catatan Teknis & Langkah Reproduksi

### 1. Directory Listing pada Endpoint `/ftp`
Membuka `http://192.168.1` di Firefox menampilkan daftar 11 berkas dan folder internal, antara lain `quarantine/`, `acquisitions.md`, `announcement_encrypted.md`, `coupons_2013.md.bak`, `eastere.gg`, `encrypt.pyc`, `incident-support.kdbx`, `legal.md`, `package-lock.json.bak`, `package.json.bak`, serta `suspicious_errors.yml`.

### 2. Akses Langsung Dokumen Rahasia (`acquisitions.md`)
Permintaan via `curl` membuktikan dokumen rencana akuisisi dapat diunduh langsung tanpa autentikasi (`HTTP/1.1 200 OK`, `Content-Type: text/markdown; charset=UTF-8`):
```bash
curl -i "http://192.168.1"
```

### 3. Pemintasan Filter Ekstensi dengan Null Byte (`%2500.md`)
Pembatasan ekstensi `.yml` berhasil dipintas dengan menyisipkan karakter *null byte* (`%2500`) sebelum ekstensi `.md` yang diizinkan:
```bash
curl -i "http://192.168.1"
```
Server membalas dengan `HTTP/1.1 200 OK` (`Content-Type: text/yaml; charset=UTF-8`) yang memperlihatkan daftar kata kunci deteksi galat internal seperti `'Blocked illegal activity'`, `'Unrecognized target URL for redirect: *'`, `'Infinite loop detected'`, dan `'Detected an entity reference loop'`.

### 4. Pengamatan Lalu Lintas HTTP (Burp Suite Professional)
Tab **Logger** dan **Repeater** mencatat permintaan `GET /ftp` ke `192.168.1.20:3000` dengan respons `HTTP/1.1 200 OK` (`listing directory /ftp`) beserta *header* `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, dan `X-Recruiting: /#/jobs`.

---

## Dampak

* **Kebocoran Informasi Bisnis & Internal:** Berkas rahasia (*Planned Acquisitions*), cadangan konfigurasi (`.bak`), maupun basis data kata sandi (`.kdbx`) yang terbuka dapat membocorkan rencana bisnis dan aset sensitif perusahaan.
* **Pemetaan Permukaan Serangan Lanjutan:** Rincian pola galat pada `suspicious_errors.yml` memberi petunjuk teknis bagi penyerang mengenai cara aplikasi memvalidasi input, pengalihan URL, dan pemrosesan XML.

---

## Log Bukti Visual

* [`Screenshot_2026-12-04_11_08_21.png`](Screenshot_2026-12-04_11_08_21.png) — Tampilan beranda OWASP Juice Shop pada `http://192.168.1` di Firefox.
* [`Screenshot_2026-12-04_11_08_28.png`](Screenshot_2026-12-04_11_08_28.png) — Tab *Logger* Burp Suite yang merekam permintaan `GET /ftp` dengan respons `HTTP/1.1 200 OK` (`listing directory /ftp`).
* [`Screenshot_2026-12-04_11_08_36.png`](Screenshot_2026-12-04_11_08_36.png) — Tab *Repeater* Burp Suite untuk `GET /ftp` yang menampilkan struktur HTML daftar isi direktori.
* [`Screenshot_2026-12-04_11_08_40.png`](Screenshot_2026-12-04_11_08_40.png) — Dialog *Show response in browser* pada *Repeater* untuk permintaan `GET /ftp`.
* [`Screenshot_2026-12-04_11_08_46.png`](Screenshot_2026-12-04_11_08_46.png) — Tampilan *directory listing* `http://192.168.1` di Firefox yang mengekspos berkas internal.
* [`Screenshot_2026-12-04_11_08_58.png`](Screenshot_2026-12-04_11_08_58.png) — Eksekusi `curl -i "http://192.168.1"` di terminal yang mengembalikan `HTTP/1.1 200 OK` dan bagian awal YAML.
* [`Screenshot_2026-12-04_11_09_03.png`](Screenshot_2026-12-04_11_09_03.png) — Lanjutan keluaran `curl` untuk `suspicious_errors.yml%2500.md` yang menampilkan seluruh daftar deteksi *error*.
* [`Screenshot_2026-12-04_11_09_19.png`](Screenshot_2026-12-04_11_09_19.png) — Eksekusi `curl -i "http://192.168.1"` yang mengembalikan `HTTP/1.1 200 OK` dan awal dokumen *Planned Acquisitions*.
* [`Screenshot_2026-12-04_11_09_22.png`](Screenshot_2026-12-04_11_09_22.png) — Lanjutan keluaran `curl` yang menampilkan isi lengkap dokumen rahasia *Planned Acquisitions*.

---

## Referensi

* **Status CVE:** Tidak Berlaku (*OWASP Juice Shop merupakan aplikasi simulasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi standar CWE/OWASP*).
* [CWE-200: Exposure of Sensitive Information](https://mitre.org)
* [CWE-538: Externally-Accessible File or Directory](https://mitre.org)
* [OWASP Top 10:2025 — Broken Access Control](https://owasp.org)
* [Dokumentasi OWASP Juice Shop](https://owasp-juice.shop)
