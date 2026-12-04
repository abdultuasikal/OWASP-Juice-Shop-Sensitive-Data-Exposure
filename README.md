# OWASP-Juice-Shop-Sensitive-Data-Exposure

Deskripsi: Sensitive Data Exposure terjadi ketika aplikasi mengekspos informasi sensitif, berkas konfigurasi/dokumen internal, log, atau rincian perilaku internal aplikasi kepada pihak yang tidak berwenang akibat kontrol akses yang kurang tepat atau validasi jalur/ekstensi berkas yang lemah. Pada pengujian OWASP Juice Shop (`http://192.168.1.20:3000`) di Kali Linux menggunakan peramban Firefox, Burp Suite Professional, dan `curl`, ditemukan keterbukaan direktori `/ftp`, akses langsung ke dokumen internal rahasia, serta pemintasan pembatasan ekstensi berkas menggunakan *null byte* (`%2500.md`).

OWASP-Juice-Shop-Sensitive-Data-Expose
Dokumentasi pengujian kerentanan Sensitive Data Exposure pada direktori `/ftp` di OWASP Juice Shop (`http://192.168.1.20:3000`) di Kali Linux menggunakan peramban Firefox, Burp Suite Professional, dan `curl`.

Ringkasan Temuan

- Jenis Kerentanan: Sensitive Data Exposure / Improper Access Control & Path/Extension Validation Bypass (CWE-200 / CWE-538)
- Tingkat Keparahan Bug Ini: Medium
- Aplikasi Target: OWASP Juice Shop (`http://192.168.1.20:3000`)
- Endpoint dan Path Terdampak: `GET /ftp`, `GET /ftp/acquisitions.md`, dan `GET /ftp/suspicious_errors.yml%2500.md`
- Payload Bukti Konsep: `/ftp/suspicious_errors.yml%2500.md` serta akses langsung `/ftp/acquisitions.md`
- Perilaku yang Diamati: Direktori `/ftp` menampilkan daftar berkas internal pada peramban Firefox; permintaan `GET /ftp/acquisitions.md` mengembalikan `HTTP/1.1 200 OK` beserta isi dokumen rahasia *Planned Acquisitions*; dan permintaan `GET /ftp/suspicious_errors.yml%2500.md` melalui `curl -i` mengembalikan `HTTP/1.1 200 OK` (`Content-Type: text/yaml; charset=UTF-8`) yang memuat daftar kata kunci deteksi error internal aplikasi.

## Tingkat Keparahan (Critical, High, Medium, Low)

- Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
- High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau akses tidak sah berskala luas.
- Medium: Kerentanan yang memberikan dampak moderat atau mengekspos informasi internal, konfigurasi, maupun dokumen terbatas yang dapat membantu tahap serangan lanjutan atau pelanggaran informasi sensitif terbatas. Bug Sensitive Data Exposure pada temuan ini berada pada tingkat Medium.
- Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug Sensitive Data Exposure pada direktori `/ftp` diklasifikasikan sebagai Medium karena berkas internal rahasia (`acquisitions.md`) dan konfigurasi deteksi error internal (`suspicious_errors.yml` via `%2500.md`) dapat diakses tanpa otorisasi dan membuka wawasan perilaku internal aplikasi.

## Catatan Teknis dan Rekognisi

- Directory Listing `/ftp`: Akses ke `http://192.168.1.20:3000/ftp` pada peramban Firefox menampilkan daftar berkas dan direktori seperti `quarantine`, `acquisitions.md`, `announcement_encrypted.md`, `coupons_2013.md.bak`, `eastere.gg`, `encrypt.pyc`, `incident-support.kdbx`, `legal.md`, `package-lock.json.bak`, `package.json.bak`, dan `suspicious_errors.yml`.
- Akses Dokumen Internal (`acquisitions.md`): Permintaan `curl -i "http://192.168.1.20:3000/ftp/acquisitions.md"` mengembalikan `HTTP/1.1 200 OK` (`Content-Type: text/markdown; charset=UTF-8`) dengan isi dokumen *Planned Acquisitions* yang ditandai sebagai rahasia.
- Bypass Pembatasan Ekstensi (`suspicious_errors.yml%2500.md`): Permintaan `curl -i "http://192.168.1.20:3000/ftp/suspicious_errors.yml%2500.md"` berhasil memintas pembatasan ekstensi dan mengembalikan `HTTP/1.1 200 OK` (`Content-Type: text/yaml; charset=UTF-8`) berisi konfigurasi *Suspicious error messages specific to the application* (seperti `'Blocked illegal activity'`, `'Unrecognized target URL for redirect: *'`, `'Infinite loop detected'`, dan `'Detected an entity reference loop'`).
- Pengamatan Burp Suite Pro: Tab Logger dan Repeater merekam permintaan `GET /ftp` ke `192.168.1.20:3000` dengan respons `HTTP/1.1 200 OK` (`title: listing directory /ftp`) beserta header seperti `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, dan `X-Recruiting: /#/jobs`.

## Dampak

- Kebocoran Informasi Bisnis & Internal: Dokumen internal berlabel rahasia serta berkas konfigurasi pesan error dapat memberikan informasi rencana bisnis dan petunjuk perilaku validasi/penanganan galat pada aplikasi.
- Pemetaan Permukaan Serangan Lanjutan: Informasi dari berkas konfigurasi error (seperti indikasi pengalihan URL, pengunggahan berkas, atau loop/XML) dapat membantu penguji keamanan memetakan area fungsi yang perlu diperiksa lebih lanjut.

## Log Bukti

- Screenshot_2026-12-04_11_08_21.png: Tampilan antarmuka utama OWASP Juice Shop pada `http://192.168.1.20:3000/#/` di peramban Firefox.
- Screenshot_2026-12-04_11_08_28.png: Tab Logger pada Burp Suite Professional yang merekam permintaan `GET /ftp` ke `192.168.1.20:3000` beserta respons `HTTP/1.1 200 OK` (`listing directory /ftp`).
- Screenshot_2026-12-04_11_08_36.png: Tab Repeater pada Burp Suite Professional untuk `GET /ftp` yang menampilkan respons `HTTP/1.1 200 OK` dan struktur HTML direktori `/ftp`.
- Screenshot_2026-12-04_11_08_40.png: Dialog *Show response in browser* pada tab Repeater Burp Suite Professional untuk permintaan `GET /ftp`.
- Screenshot_2026-12-04_11_08_46.png: Tampilan *directory listing* pada `http://192.168.1.20:3000/ftp` di peramban Firefox yang memperlihatkan berkas dan direktori internal target.
- Screenshot_2026-12-04_11_08_58.png: Output terminal Kali Linux saat menjalankan `curl -i "http://192.168.1.20:3000/ftp/suspicious_errors.yml%2500.md"` yang mengembalikan `HTTP/1.1 200 OK` dan bagian awal isi YAML.
- Screenshot_2026-12-04_11_09_03.png: Lanjutan output terminal Kali Linux untuk `curl -i "http://192.168.1.20:3000/ftp/suspicious_errors.yml%2500.md"` yang memperlihatkan daftar lengkap kata kunci deteksi error internal.
- Screenshot_2026-12-04_11_09_19.png: Output terminal Kali Linux saat menjalankan `curl -i "http://192.168.1.20:3000/ftp/acquisitions.md"` yang mengembalikan `HTTP/1.1 200 OK` dan bagian awal dokumen *Planned Acquisitions*.
- Screenshot_2026-12-04_11_09_22.png: Lanjutan output terminal Kali Linux untuk `curl -i "http://192.168.1.20:3000/ftp/acquisitions.md"` yang menampilkan keseluruhan isi dokumen rahasia *Planned Acquisitions*.

## Referensi

- Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
- CWE-200: Exposure of Sensitive Information to an Unauthorized Actor (https://cwe.mitre.org/data/definitions/200.html)
- CWE-538: Insertion of Sensitive Information into Externally-Accessible File or Directory (https://cwe.mitre.org/data/definitions/538.html)
- OWASP Top 10: Cryptographic Failures / Sensitive Data Exposure (https://owasp.org/Top10/)
- Dokumentasi OWASP Juice Shop (https://pwning.owasp-juice.shop/)
```[cite: 4, 5, 6, 7, 8, 9, 10, 11, 12]

Dengan ini repositori ke-6 (`OWASP-Juice-Shop-Sensitive-Data-Exposure`) sudah siap kamu buat dan *push* ke akun `abdultuasikal`. Mau lanjut merapikan repositori sebelumnya atau sudah cukup dulu nih bro?
