1. Tujuan dan Kebutuhan

Tujuan. Praktik ini merancang aplikasi katalog buku laboratorium dengan pembagian hak akses admin dan pembaca, sebagai persiapan implementasi pada Modul 14. Tidak ada kode fitur baru yang ditambahkan pada modul ini.

Kebutuhan pengguna. Sumber kebutuhan: Simulasi mandiri berdasarkan peran admin dan pembaca. Admin mengelola data buku saat diperlukan dan membutuhkan fitur pencarian, filter kategori, serta tambah, ubah, dan hapus buku untuk memudahkan pengelolaan ketika jumlah buku semakin banyak. Pengguna selain admin tidak diperbolehkan mengubah data. Sementara itu, pembaca mencari buku berdasarkan judul atau kategori dan membutuhkan fitur pencarian serta filter kategori tanpa memerlukan akses untuk menambah, mengubah, atau menghapus data.

Pengguna	Masalah	Kebutuhan
Admin	Daftar buku sulit ditelusuri	Cari judul, filter kategori, tambah, ubah, hapus
Pembaca	Sulit menemukan buku	Cari dan filter tanpa mengubah data

Matriks kebutuhan dan hak akses.

Fitur	Admin	Pembaca
Login dan logout	Ya	Ya
Lihat daftar buku	Ya	Ya
Cari judul dan filter kategori	Ya	Ya
Tambah, ubah, hapus buku	Ya	Tidak

Kriteria penerimaan.

No	Kriteria	Hasil yang diharapkan
1	Login dan logout	Kata sandi tersimpan sebagai hash, logout mengakhiri sesi
2	Cari kata Laravel	Hanya BK002 Belajar Laravel yang tampil
3	Pilih kategori Pemrograman	BK001 dan BK002 tampil
4	Admin tambah, ubah, hapus	Seluruh proses CRUD berhasil
5	Pembaca mengakses halaman CRUD langsung	HTTP 403

3. Rancangan/Perubahan MVC

Skema data (tiga tabel).

Tabel	Atribut	Aturan
users	id, name, email, password, role	Email unik; role admin atau pembaca
kategoris	id, nama	Satu kategori punya banyak buku
bukus	id, kode, judul, kategori_id	Kode unik; kategori_id adalah FK ke kategoris.id

Struktur nyata tabel terlihat pada Gambar 1 dan relasinya pada Gambar 2. Filter memakai kolom yang sudah ada, jadi tidak ada tabel baru.

Alur MVC pencarian. Pembaca mengirim GET /buku?cari=Laravel. BukuController@index memvalidasi query, Model Buku (berelasi dengan Kategori) mengambil data, lalu buku/index.blade.php menampilkan satu baris BK002 tanpa kolom Aksi.

Hak akses CRUD. Pembaca yang membuka /buku/create diperiksa middleware auth dan can:kelola-buku, lalu mendapat HTTP 403. Admin diizinkan.

Wireframe. Gambar 3 menunjukkan rancangan halaman admin dan pembaca. Ini rancangan antarmuka, bukan hasil program.

Product backlog Modul 14.

No	Langkah praktik	Bukti selesai
1	Validasi cari dan kategori_id	Input salah ditolak
2	index() memfilter dengan Eloquent	BK002 saja pada cari=Laravel
3	Blade daftar membedakan peran	Admin melihat aksi, pembaca tidak
4	Uji CRUD, larangan pembaca, relasi	Tabel uji terisi
5	Commit dan laporan	Riwayat Git dan screenshot asli

Rencana repository. Branch   main dipertahankan sebagai versi yang berjalan, dan Modul 14 memakai branch praktik/filter-buku. Perubahan dibatasi pada controller index, view daftar, serta tes dan dokumentasi.