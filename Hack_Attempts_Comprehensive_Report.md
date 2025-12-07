# Laporan Komprehensif – Insiden "Hack Attempts"

## Lingkup & Langkah Analisis
1) Referensi awal: membaca README.md untuk konteks lab/alat.  
2) Inventaris artefak: Apache access/error (compromised user), AppServer.log, Squid proxy, pcap.  
3) Analisis log web/proxy: identifikasi kronologi, sumber IP, user-agent, pola serangan (Nmap, php-cgi exploit, SQLi).  
4) Analisis pcap: protokol dominan, percakapan, endpoint, indikasi RCE/eksfil, SSH/TLS handshake.  
5) Sintesis: timeline, dampak, dan rekomendasi mitigasi.

## Timeline Terpadu (zona waktu lokal log, kecuali pcap +0700)
- 22 Apr 2018 14:43–14:45 -0400: 192.168.116.146 probe Nmap (`Nmap Scripting Engine`) ke `/sdk`, `/HNAP1`, `nmaplowercheck...` (AppServer.log).
- 14 Mei 2018 16:02 -0400: 192.168.10.105 probe Nmap serupa (AppServer.log).
- 30 Des 2018 06:43–06:44 -0500: 192.168.174.150 browse `phpMyAdmin/`, `twiki/` (AppServer.log).
- 30 Des 2018 06:51–06:59 -0500: 192.168.174.157 browse `phpMyAdmin/`, login DVWA, akses WebDAV (AppServer.log).
- 30 Des 2018 07:01 -0500: 192.168.174.157 akses `phpinfo.php` (AppServer.log).
- 30 Des 2018 07:02 & 07:05 -0500: 192.168.174.157 POST dengan argumen `allow_url_include`/`auto_prepend_file=php://input` → pola exploit php-cgi CVE-2012-1823 (AppServer.log).
- 30 Des 2018 07:12 -0500: 192.168.174.150 login DVWA lalu injeksi manual `id=12'` (AppServer.log).
- 30 Des 2018 07:13 -0500: 192.168.174.157 menjalankan `sqlmap/1.1.11#stable` ke `dvwa/vulnerabilities/sqli/` (AppServer.log).
- 30 Des 2018 07:34 -0500: 192.168.174.150 kirim ratusan request UNION/ORDER BY random ke endpoint SQLi (AppServer.log); Squid log menunjukkan GET ke endpoint yang sama oleh 192.168.174.157 (epoch 1546173268).
- 30 Des 2018 08:14–08:17 -0500: 192.168.174.152 probing `/site/` (403/404, 408) dan `php-utility-belt` (Apache access/error logs).
- 30 Des 2018 08:12 UTC (~03:12 -0500): 192.168.174.138 probe `http://192.168.174.157/site` → 301/403/404 (Squid).
- 30 Des 2018 20:32:01 +0700 (~08:32 -0500): SSH handshake singkat 192.168.174.1 ↔ 192.168.174.150 (pcap).

## Temuan Per Artefak
### AppServer.log
- Recon: Nmap probes pada Apr/Mei 2018 ke `/sdk`, `/HNAP1`, `nmaplowercheck...`.
- Enumeration & misuse: akses `phpMyAdmin`, `twiki`, `phpinfo.php`, WebDAV.
- RCE attempt: dua POST php-cgi exploit (CVE-2012-1823 signature).
- SQLi: login DVWA, injeksi manual, lalu otomatisasi `sqlmap` dan brute-force UNION/ORDER BY.

### Apache Access/Error (Compromised User)
- 192.168.174.152 probing `/site/` menghasilkan 301→403 dan 408; error log menunjukkan `Permission denied` ke berbagai `index.*` di `/var/www/html/site/` → izin mencegah akses.

### Squid Proxy
- Verifikasi serangan internal: GET berulang ke `http://192.168.174.142/dvwa/vulnerabilities/sqli/?` oleh 192.168.174.157 (selaras AppServer.log).
- Probing `/site` oleh 192.168.174.138 (301/403/404).
- Trafik besar ke layanan drift/chat dan OCSP; tidak terkait serangan utama.

### HackAttempts_Network_Capture.pcap
- 2.8k frame, dominan TLS via proxy (3128) dan ke 100.24.165.74/34.197.37.232; payload terenkripsi.
- SSDP multicast dari 192.168.174.152; hampir tidak ada HTTP cleartext.
- SSH handshake singkat antara proxy (192.168.174.1) dan 192.168.174.150.
- Tidak terlihat eksfiltrasi besar; volume per host rendah (puluhan KB–70 kB).

## Assessment
- Sumber serangan utama: 192.168.174.150 dan 192.168.174.157 (internal). 192.168.174.152 dan 192.168.174.138 melakukan probing terbatas.
- Vektor: SQL injection (DVWA) dan php-cgi argument injection (CVE-2012-1823) berpotensi RCE.
- Data exposure: DVWA adalah aplikasi uji, tetapi php-cgi exploit dapat memberi eksekusi kode pada server jika rentan. Tidak ada bukti eksfil besar di pcap/proxy, namun log TLS tidak cukup untuk menafikan.
- Kontrol yang membantu: izin direktori `/site` mencegah akses; namun area lain (DVWA/phpinfo/php-cgi) tetap terbuka.

## Rekomendasi
1) Isolasi & forensik host 192.168.174.150/157; cabut akses jaringan sampai bersih.  
2) Patch PHP: nonaktifkan arg parsing php-cgi (CVE-2012-1823); gunakan php-fpm/mod_php; pastikan `cgi.fix_pathinfo=0`, batasi `auto_prepend_file`, `allow_url_include=Off`.  
3) Segmen/ACL: lindungi `phpMyAdmin`, `DVWA`, `twiki`, WebDAV di belakang VPN atau matikan jika tidak perlu; pindahkan DVWA ke lab terisolasi.  
4) WAF/ModSecurity: aktifkan rule blok SQLi/RCE; logging penuh untuk POST body bila sesuai kebijakan.  
5) Hardening proxy: wajibkan autentikasi, logging SNI/JA3/URL, dan batasi akses internal.  
6) Audit host 192.168.174.150 terkait SSH 08:32 -0500; rotasi kredensial/kunci bila ada akses tidak sah.  
7) Hunting pasca-eksploitasi: cari webshell, file aneh di docroot, akun baru DB/system, cron/backdoor.  
8) Sinkronisasi waktu & sentralisasi log agar korelasi insiden lebih mudah ke depan.

## Indikator Kunci (IOC)
- IP internal penyerang: 192.168.174.150, 192.168.174.157; probing: 192.168.174.152, 192.168.174.138.
- UA: `sqlmap/1.1.11#stable`, `Nmap Scripting Engine`, `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)` (php-cgi exploit).
- URL target: `/dvwa/vulnerabilities/sqli/`, `/phpinfo.php`, `/?-%64+allow_url_include...` (php-cgi payload), `/phpMyAdmin/`, `/twiki/`, `/dav/`, `/site/`.

## Tools & Cara Pakai untuk Analisis
- `cat`, `head`, `tail`, `wc -l`: membaca dan cepat melihat isi log teks. Contoh: `head -n 40 "Hack Attempts/Apache_Access_Logs_Compromised_User.log"` untuk cuplikan awal; `wc -l file.log` untuk hitung baris.
- `tshark` (Wireshark CLI): parsing pcap.
  - Lihat percakapan IP: `tshark -r "Hack Attempts/HackAttempts_Network_Capture.pcap" -q -z conv,ip`
  - Lihat endpoint: `tshark -r ... -q -z endpoints,ip`
  - Filter protokol tertentu: `tshark -r ... -Y "ssh"` atau `-Y "http.request"` lalu `-T fields -e frame.time -e ip.src -e http.host -e http.request.uri`
  - Statistik hierarki protokol: `tshark -r ... -q -z io,phs`
  - Ekstrak DNS: `tshark -r ... -Y "dns.qry.name" -T fields -e frame.time -e ip.src -e dns.qry.name`
- Penyaringan & korelasi: gunakan opsi `-Y` untuk display filter (sintaks Wireshark), `-T fields` untuk output terstruktur, `head`/`sort|uniq -c` untuk ringkas hasil. 
