ARRafficialFinance — PATCH LOGIN ADMIN/NASABAH v2.36.2
======================================================

TUJUAN PAKET
------------
Paket ini memperbaiki sambungan autentikasi frontend ke proyek Supabase baru:
- Project ref: qratustrliiovbotrbpl
- URL: https://qratustrliiovbotrbpl.supabase.co
- Login memakai RPC cpo_login(p_hp, p_password, p_device_id).
- Pemeriksaan sesi memakai cpo_touch_session dan hasil valid=true.
- Menghapus panel aktivasi admin pertama yang berasal dari sistem lama.
- Tidak membuat admin baru dan tidak menjalankan/mengubah SQL database.
- Tidak menyertakan SQL lama agar tidak dijalankan secara tidak sengaja.

CARA DEPLOY DARI HP
-------------------
1. Unduh ZIP ini dan ekstrak.
2. Buka Netlify untuk situs cpomobile.netlify.app.
3. Deploy ulang dengan mengunggah isi folder hasil ekstrak (index.html, _redirects,
   manifest.json, sw.js, version.json, dan ikon) sebagai satu paket.
4. Setelah deploy selesai, buka Chrome lalu kunjungi https://cpomobile.netlify.app/admin.
5. Jika masih melihat versi lama, tutup tab, hapus data situs/cache untuk cpomobile.netlify.app,
   lalu buka kembali alamat /admin.
6. Login memakai nomor HP dan password akun admin yang SUDAH ADA.

JANGAN DILAKUKAN
----------------
- Jangan jalankan SQL tahap 1 atau SQL lama dari ZIP sebelumnya.
- Jangan membuat admin kedua.
- Jangan memasukkan service_role key ke website.
- Jangan mengirim password atau service_role key melalui chat.

BATAS VERIFIKASI — HARAP DIBACA
-------------------------------
Pemeriksaan sintaks JavaScript pada file HTML berhasil. Pencarian statis memastikan
cpo_login_verify, cpo_bootstrap_admin, dan panel aktivasi lama sudah tidak ada.
Namun paket ini BELUM diuji langsung terhadap akun Supabase/Netlify Anda.

Ini adalah PATCH AUTENTIKASI, bukan pernyataan bahwa seluruh modul aplikasi sudah
selesai terintegrasi. Modul lama lain (misalnya pembacaan/penulisan pinjaman,
pembayaran, chat, promo, dan pengelolaan nasabah) masih perlu diaudit dan disambungkan
ke kebijakan/RPC database baru sebelum dipakai untuk transaksi nyata.

Jangan gunakan untuk transaksi keuangan riil sampai login, sesi, RLS, dan setiap alur
transaksi diuji satu per satu.
