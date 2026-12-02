# Portofolio Data Analyst

Situs portofolio Shadiq Athallah. Situs ini memakai HTML, CSS, dan JavaScript tanpa framework, plus [Chart.js](https://www.chartjs.org/) untuk grafik.

## Fitur dan animasi

- **Preloader**: bar chart bergerak dan angka persen yang naik sampai 100.
- **Kursor dan progress bar**: kursor lingkaran mengikuti mouse, garis di atas layar menunjukkan posisi scroll.
- **Navbar**: berubah blur saat Anda scroll, sembunyi saat scroll ke bawah, dan menandai bagian yang sedang dibuka. Di HP, menu terbuka lewat tombol burger.
- **Hero**: titik-titik di latar menjauh dari mouse, teks peran terketik sendiri, dan kartu dashboard miring mengikuti mouse sambil menggambar grafiknya.
- **Tentang**: avatar berubah bentuk dan tiga titik mengorbit di sekitarnya.
- **Keahlian**: progress bar terisi saat muncul di layar, lalu radar chart menyusul.
- **Proyek**: filter dengan indikator geser, kartu dengan mini chart, dan popup studi kasus.
- **Dashboard interaktif**: pilih tahun, wilayah, atau acak data. Grafik, KPI, dan empat insight ikut berubah.
- **Timeline**: garis terisi mengikuti scroll Anda.
- **Form kontak**: label naik saat Anda mengetik, kolom yang salah bergetar, dan notifikasi muncul setelah kirim.
- **Tema**: mode gelap dan terang, tersimpan di browser. Situs mematikan animasi besar kalau pengunjung mengaktifkan "kurangi gerakan".

## Struktur

```
index.html
css/style.css
js/main.js
assets/        # foto dan file CV
```

## Menjalankan

Buka `index.html` di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

## Mengubah isi

- Nama, email, LinkedIn, dan teks lain ada di `index.html`.
- Data proyek ada di array `projects` di `js/main.js`.
- Warna tema ada di variabel CSS `:root` di `css/style.css`.
- Form kontak belum mengirim pesan. Sambungkan ke Formspree atau EmailJS agar pesan sampai ke inbox Anda.
