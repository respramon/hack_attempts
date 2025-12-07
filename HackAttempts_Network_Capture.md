A. Temuan Utama
a. Statistik: ~2.8k frame; dominan TLS lewat proxy, sedikit HTTP cleartext.
b. Endpoint kunci: 192.168.174.150 (71 kB), 192.168.174.152 (54 kB), 192.168.174.157 (66 kB), proxy 192.168.174.1, eksternal 100.24.165.74/34.197.37.232.
c. Aktivitas: TLS/HTTPS massal via 3128; SSDP multicast dari 192.168.174.152; DNS minimal; SSH handshake singkat 2018-12-30T20:32:01+0700 antara 192.168.174.1 ↔ 192.168.174.150.
d. Serangan: Host yang sama dengan log aplikasi muncul, tapi payload SQLi/RCE tidak terlihat karena TLS; tidak ada eksfil besar (volume rendah per host).

B. Langkah Pengerjaan
a. Statistik percakapan: `tshark -r "Hack Attempts/HackAttempts_Network_Capture.pcap" -q -z conv,ip` dan `-z endpoints,ip`.
   Temuan: daftar host dan volume; identifikasi IP dominan internal/eksternal.
b. Hierarki protokol: `tshark -r ... -q -z io,phs`.
   Temuan: mayoritas TCP/TLS, sedikit HTTP/SSH/SSDP.
c. Filter protokol: `tshark -r ... -Y "ssh"` untuk handshake SSH; `-Y "http.request"` (hasil nihil) dan `-Y "dns.qry.name"` untuk DNS.
   Temuan: SSH singkat antara proxy dan 192.168.174.150; DNS hanya hostname lokal/detectportal.
d. Sampel port: `tshark -r ... -T fields -e frame.time -e ip.src -e ip.dst -e tcp.dstport -Y "tcp" | head`.
   Temuan: lalu lintas melalui 3128 (proxy) ke host eksternal.

C. Kesimpulan
Pcap menunjukkan host internal 192.168.174.150/152/157 aktif melalui proxy dengan trafik TLS; tidak ada bukti eksfiltrasi besar atau HTTP jelas. SSH singkat perlu diverifikasi legitimasi. Untuk visibilitas lebih, perlu logging SNI/JA3 atau decrypt proxy; korelasi dengan log proxy/web diperlukan.
