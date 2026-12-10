# LOMBOK KURIR — MVP PWA

Prototipe PWA responsif untuk pemesanan ojek dan antar barang di Pulau Lombok.

## Yang ada di demo

- Halaman masuk dan pendaftaran dengan pemilihan peran **Konsumen** atau **Mitra Kurir**.
- Dashboard berbeda: konsumen melihat riwayat/membuat pesanan; kurir melihat antrean, menerima pesanan dan memperbarui status.
- Dashboard admin disediakan sebagai rancangan, tetapi akun/admin tidak dapat dibuat dari pendaftaran publik.
- Estimasi tarif contoh Rp5.000 + Rp2.000/km.
- Tampilan PWA dan ekspor CSV untuk Google Sheets (perlu akun admin/backend untuk diaktifkan dengan aman).

## Jalankan lokal

Dari folder proyek:

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`. Daftar sebagai konsumen atau mitra kurir. Untuk mencoba kedua dashboard, gunakan browser/profil terpisah; catatan bahwa data tetap lokal per browser dan tidak tersinkron ke perangkat lain.

## Hosting

Aktifkan GitHub Pages pada branch `main`, folder `/ (root)`, atau hubungkan repository ke hosting static HTTPS. Di Android Chrome, buka URL hosting lalu pilih **Tambahkan ke layar utama**.

## Batasan keamanan dan operasional

Ini **hanya prototipe UI, bukan sistem akun privat atau aplikasi yang siap menerima transaksi**. Akun dan pesanan disimpan di `localStorage`; hash kata sandi di browser tidak menggantikan autentikasi server. Pengguna dapat memodifikasi data lokal melalui browser. Role UI bukan kontrol akses yang aman.

Dashboard admin belum dapat digunakan dan tidak ada admin publik. Jangan simpan data atau kata sandi sungguhan. Sebelum peluncuran perlu backend seperti Supabase: Auth, tabel database, Row Level Security yang diuji, aturan akses admin/kurir/konsumen di sisi server, verifikasi identitas/kurir, kebijakan privasi, serta backup dan pemulihan akun. Pesanan lintas perangkat, GPS, notifikasi dan sinkronisasi Google Sheets otomatis belum tersedia.
