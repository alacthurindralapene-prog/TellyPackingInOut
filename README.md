# Packing Flow — Database IN / OUT

Aplikasi database packing sederhana berbasis HTML, CSS, dan JavaScript vanilla.

## Cara menjalankan

Buka `index.html` langsung di browser. Tidak membutuhkan server atau instalasi.

## Fitur

- Tab transaksi IN dan OUT.
- Tambah, edit, hapus, pencarian, dan filter tanggal.
- Ringkasan total MC dan kg untuk IN, OUT, saldo berjalan, dan total record.
- Penyimpanan otomatis di `localStorage` browser.
- Export seluruh data ke CSV.
- Scan QR/barcode melalui kamera perangkat; kode juga bisa diketik manual.
- Field tambahan `Quantity (inner) MCO` dan `Keterangan` pada setiap transaksi.
- Tampilan responsif untuk desktop dan mobile.

Data hanya tersimpan di browser/perangkat yang digunakan. Gunakan Export CSV secara berkala untuk backup.

Catatan scanner: akses kamera biasanya memerlukan halaman HTTPS atau `localhost`. Jika dibuka langsung sebagai file dan kamera ditolak, masukkan kode secara manual atau jalankan folder ini melalui server lokal.
