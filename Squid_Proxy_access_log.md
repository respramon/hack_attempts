A. Temuan Utama
a. Trafik dominan CONNECT HTTPS dari 192.168.174.1 ke CDN/iklan/YouTube; banyak OCSP.
b. Korelasi serangan web:
   - Epoch 1546173268 (≈30 Des 2018 07:34 UTC): 192.168.174.157 GET berulang ke `http://192.168.174.142/dvwa/vulnerabilities/sqli/?` via proxy (selaras SQLi di AppServer.log).
   - Epoch 1546175141 (≈30 Des 2018 08:12 UTC): 192.168.174.138 probing `http://192.168.174.157/site` → 301/403/404 (cerminan probing `/site` di log Apache).
c. Trafik besar ke `36981-31.live.api.drift.com` dan `js.driftt.com` (telemetri/chat), tidak terkait serangan utama.

B. Langkah Pengerjaan
a. Pembacaan sampel: `head/tail` untuk memahami format dan rentang waktu.
   Temuan: mayoritas CONNECT TLS dengan sedikit HTTP GET internal.
b. Pencarian target internal: `grep "192.168.174.142/dvwa" Squid_Proxy_access_log.log` dan `grep "/site"`.
   Temuan: permintaan ke endpoint SQLi dan probing `/site` dari host internal tertentu.
c. Konversi epoch ke waktu: gunakan kalkulator epoch atau `date -d @1546173268`.
   Temuan: waktu kejadian cocok dengan serangan pada AppServer log.

C. Kesimpulan
Log proxy menguatkan bahwa 192.168.174.157 dan 192.168.174.138 melakukan akses ke endpoint SQLi dan `/site` melalui proxy. Konten TLS tidak terlihat, tetapi jejak URL internal mencocokkan serangan di log aplikasi. Perlu pembatasan/proteksi akses proxy untuk mencegah penyalahgunaan.
