A. Temuan Utama
a. Waktu & sumber: 30 Des 2018 08:14–08:17 -0500; semua request berasal dari 192.168.174.152.
b. Aktivitas utama: akses `/`, ikon, `php-utility-belt/` (200 OK); probing `/site` (301 → 403) dan dua request timeout `408`.
c. Indikator serangan: probing direktori tersembunyi `/site/` menunjukkan enumerasi; tidak ada eksploit terlihat di access log.

B. Langkah Pengerjaan
a. Pembacaan log: gunakan `head/tail` dan `wc -l` untuk melihat isi dan panjang log; contoh `head -n 40 "Hack Attempts/Apache_Access_Logs_Compromised_User.log"`.
   Temuan: waktu sempit, satu sumber IP, pola probing ke `/site`.
b. Korelasi izin: bandingkan dengan error log untuk melihat apakah akses ditolak; contoh `grep "/site" Apache_Error_Logs_Compromised_User.log`.
   Temuan: permission denied di error log, memperkuat bahwa probing diblokir di level filesystem.

C. Kesimpulan
Probing ringan oleh 192.168.174.152 terhadap `/site` dan akses umum lainnya; dampak terbatas karena proteksi izin mencegah akses lebih jauh. Tidak ada indikasi eksploit atau eksfiltrasi di access log ini.
