ZASKIA LIBRARY — Demo Sistem Informasi Perpustakaan
==================================================

FILE
- index.html  : struktur halaman
- style.css   : tampilan dan responsivitas
- script.js   : data demo, navigasi, dan seluruh logika aplikasi
- assets/     : folder aset gambar (cover unggahan tersimpan di LocalStorage)

CARA MENJALANKAN
1. Ekstrak ZIP ke folder zaskia_library.
2. Buka Visual Studio Code.
3. Pilih File > Open Folder, lalu pilih folder zaskia_library.
4. Buka index.html.
5. Klik kanan > Open with Default Browser (atau buka file index.html dari File Explorer/Finder).
6. Tidak membutuhkan PHP, XAMPP, MySQL, Node.js, framework, atau extension VS Code.

AKUN DEMO
- Admin      : admin / admin123
- Petugas    : petugas / petugas123
- Pengunjung : zaskia / zaskia123

CATATAN PENTING
- Aplikasi ini adalah simulasi sisi browser. Login dan role tidak aman untuk penggunaan sungguhan karena kredensial serta data berada di JavaScript/LocalStorage.
- Data tersimpan pada browser dan perangkat yang sama. Mode privat, penghapusan data situs, atau browser lain tidak berbagi data.
- Cover buku bawaan menggunakan desain tipografi placeholder, bukan reproduksi cover penerbit. Cover dapat diganti melalui fitur Edit Buku > Upload cover. Informasi penerbit/tahun pada data awal merupakan data katalog demonstrasi dan sebaiknya diverifikasi sebelum dijadikan rujukan bibliografi resmi.
- Upload cover dibatasi 3 MB sebelum kompresi. LocalStorage memiliki kapasitas terbatas; jika penuh, hapus cover unggahan atau gunakan Reset Data Demo.
- Fitur statistik grafik menampilkan agregasi transaksi berdasarkan bulan kalender Januari–Juni. Laporan CSV dapat dibuka dengan Excel.
- Registrasi membuat role Pengunjung. Role Admin/Petugas hanya tersedia pada akun demo.
- Data demo dapat dipulihkan melalui Profil & Pengaturan > Reset Data Demo (login sebagai Admin).

UPLOAD KE GITHUB PAGES
1. Buat repository baru di GitHub, misalnya zaskia-library.
2. Unggah index.html, style.css, script.js, dan folder assets ke root repository.
3. Buka Settings > Pages.
4. Pada Build and deployment, pilih Deploy from a branch.
5. Pilih branch main dan folder /(root), lalu Save.
6. Tunggu proses deployment. Buka alamat GitHub Pages yang ditampilkan pada halaman tersebut.

STRUKTUR
zaskia_library/
  index.html
  style.css
  script.js
  assets/
    images/
      covers/
      banners/
      icons/
