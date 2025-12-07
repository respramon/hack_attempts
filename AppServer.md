A. Temuan Utama
a. Aktivitas berbahaya utama pada 22 Apr, 14 Mei, dan puncak 30 Des 2018; sumber internal 192.168.174.150 & 192.168.174.157.
b. Vektor serangan:
   - Recon Nmap (`Nmap Scripting Engine`) ke `/sdk`, `/HNAP1`, `nmaplowercheck...`.
   - Enumeration aplikasi: `phpMyAdmin`, `twiki`, `WebDAV`, `phpinfo.php`.
   - RCE attempt: dua POST php-cgi exploit (CVE-2012-1823 signature) dengan argumen `allow_url_include`/`auto_prepend_file=php://input`.
   - SQL injection: login DVWA, injeksi manual `id=12'`, otomatisasi `sqlmap/1.1.11#stable`, brute-force UNION/ORDER BY massal.
c. Dampak potensial: eksekusi kode jarak jauh jika php-cgi rentan; kompromi database DVWA jika terhubung ke DB nyata.

B. Langkah Pengerjaan
a. Pembacaan log berurutan: `head/tail` atau viewer untuk seluruh AppServer.log guna menangkap kronologi lengkap.
   Temuan: segmentasi waktu menunjukkan lonjakan aktivitas 30 Des 2018 dengan dua aktor utama (192.168.174.150/157).
b. Pencarian pola UA/URL: `grep "sqlmap" AppServer.log`, `grep "Nmap"`, `grep "allow_url_include"`.
   Temuan: UA `sqlmap/1.1.11#stable`, `Nmap Scripting Engine`, argumen php-cgi eksploitasi.
c. Korelasi waktu & target: identifikasi blok waktu (06:43–07:34 -0500) dan path sensitif (`phpinfo.php`, `/dvwa/`, `/phpMyAdmin/`).
   Temuan: urutan akses → informasi (phpinfo) → exploit php-cgi → SQLi intensif.

C. Kesimpulan
AppServer.log menunjukkan serangan terkoordinasi dari host internal: recon, enumerasi aplikasi, percobaan RCE via php-cgi, dan SQLi masif pada DVWA. Jika server rentan, risiko RCE dan kompromi DB signifikan; perlu isolasi host penyerang dan hardening layanan web.
