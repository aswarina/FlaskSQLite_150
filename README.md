# Aplikasi Manajemen Daftar Buku (CRUD Python Flask + SQLite)

Repository ini berisi kode aplikasi web **CRUD (_Create, Read, Update, Delete_)** sederhana buat ngelola data buku (judul dan penulis) pakai **Python Flask** dan database lokal **SQLite** (`books.db`), disusun sesuai kode `app.py` . ini merangkum alur kerja aplikasi, struktur tabel database, daftar endpoint, serta penjelasan detail tiap bagian kode biar gampang dipahami dan dipelajari ulang.

---

## Gambaran Umum & Alur Aplikasi

Aplikasi ini jalan dengan alur _request-response_ web berbasis Python Flask dan SQLite:

1. User buka URL tertentu di browser pakai metode HTTP `GET` atau `POST`.
2. Flask di file `app.py` nangkep permintaan itu dan ngejalanin fungsi _route_ yang cocok.
3. Kalau butuh akses data, fungsi bakal buka koneksi ke `books.db` lewat `connect_db()`, ngejalanin query SQL (`SELECT`, `INSERT`, `UPDATE`, atau `DELETE`), manggil `commit()` buat nyimpen perubahan data, lalu nutup koneksi pakai `close()`.
4. Hasilnya dikembalikan berupa halaman HTML dari template (`index.html`, `add.html`, atau `edit.html`), respon `404` kalau datanya nggak ketemu, atau `redirect` balik ke halaman utama.

---

## Teknologi & Komponen Utama

- **Python & `sqlite3`**: Bahasa pemrograman backend dan modul bawaan buat ngurus database relasional berbasis file (`books.db`).
- **Flask**: Framework web Python buat ngatur _routing_, baca request/form, ngelakuin redirect, dan ngerender template HTML.
- **Template Jinja2**: Dipakai di dalam file HTML yang dipanggil lewat `render_template()` buat nampilin data dinamis seperti judul, penulis, dan tombol aksi tiap buku[cite: 1, 2, 3].

---

## Cara Menjalankan Aplikasi

1. Pastikan **Flask** sudah terpasang di environment Python :
   ```bash
   pip install flask
   ```
