A. Temuan Utama
a. Waktu & sumber: 30 Des 2018 08:14:55 dan 08:14:58 -0500; klien 192.168.174.152:56622. Notice shutdown 28 Feb 2019.
b. Aktivitas: enam permintaan ke `/site/index.*` (html/cgi/pl/php/xhtml/htm) ditolak dengan AH00035 `Permission denied` karena search permissions hilang di path `/var/www/html/site/`.
c. Efek: permintaan tidak pernah dieksekusi/disajikan; proteksi filesystem aktif.

B. Langkah Pengerjaan
a. Inspeksi error: `cat`/`head` untuk seluruh error log; contoh `cat "Hack Attempts/Apache_Error_Logs_Compromised_User.log"`.
   Temuan: semua entri terkait satu IP/satu path, konsisten dengan probing yang gagal.
b. Korelasi access vs error: cek access log untuk IP/path yang sama; contoh `grep "/site" Apache_Access_Logs_Compromised_User.log`.
   Temuan: access log menunjukkan 301/403, error log menjelaskan alasan (izin).

C. Kesimpulan
Upaya enumerasi `/site/index.*` oleh 192.168.174.152 diblokir oleh izin direktori, sehingga tidak ada eksekusi atau data yang terpapar. Proteksi filesystem efektif menghentikan upaya ini.
