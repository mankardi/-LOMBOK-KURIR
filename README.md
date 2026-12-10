# LOMBOK KURIR — MVP PWA

Prototipe aplikasi pemesanan ojek dan antar barang untuk Pulau Lombok. Dibuat sebagai PWA ringan tanpa framework build, sehingga mudah dicoba dan di-host sebagai situs statis.

## Fitur yang tersedia

- Form pemesanan ojek atau antar barang.
- Estimasi tarif demo: Rp5.000 + Rp2.000/km.
- Tampilan antrean mitra kurir dan pembaruan status pesanan.
- Ringkasan operasional admin.
- Ekspor CSV untuk diimpor ke Google Sheets.
- Layout responsif dan PWA/offline shell.
- Data demo tersimpan di `localStorage` browser.

## Jalankan lokal

Service worker/PWA memerlukan localhost atau HTTPS. Dari folder proyek:

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000` di browser. Untuk melihat demo, buat pesanan di tab **Pesan layanan**, lalu buka **Mitra kurir** atau **Admin**. Pasang melalui menu browser **Install app / Tambahkan ke layar utama**.

## Publikasikan

Cara paling sederhana: aktifkan GitHub Pages untuk branch `main`, folder `/ (root)`, atau hubungkan repository ke Vercel sebagai static site. Gunakan HTTPS untuk instalasi PWA. Setelah hosting aktif, buka URL dari Android Chrome dan pilih **Tambahkan ke layar utama**.

## Ekspor ke Google Sheets

Pada tab **Admin**, klik **Unduh CSV untuk Google Sheets**. Di Google Sheets pilih **File → Impor → Upload** lalu unggah file CSV.

## Batasan penting sebelum operasional nyata

Versi ini **belum siap menerima transaksi sungguhan**. Ini hanya front-end demo:

- Tidak ada backend/database bersama; data hanya ada di browser/perangkat yang membuatnya.
- Tidak ada login pelanggan, verifikasi kurir/admin, atau otorisasi.
- Tab kurir dan admin hanyalah tampilan demo, bukan sistem akses aman.
- Tidak ada pemesanan online lintas perangkat, GPS/live tracking, notifikasi, pembayaran, atau sinkronisasi Google Sheets otomatis.
- Estimasi tarif hanya nilai contoh; tetapkan tarif, komisi, area, jam layanan, biaya pembatalan, dan prosedur keselamatan resmi sebelum peluncuran.
- Font eksternal memerlukan internet; aplikasi inti tidak membutuhkan API key.

Jangan masukkan informasi pribadi atau data pelanggan sungguhan ke demo ini. Untuk peluncuran publik, tahap selanjutnya adalah memasang backend (misalnya Supabase), autentikasi dan kebijakan akses, proteksi data pribadi, serta integrasi peta/notifikasi yang sudah diuji.
