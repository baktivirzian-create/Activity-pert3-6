ACT3 – Konsep MVC (Pertemuan 3)
Aplikasi data mahasiswa yang kodenya dipisah menjadi tiga bagian. Model menyimpan data (ModelMahasiswa, MahasiswaDAO untuk akses database SQLite), View mengatur tampilan, dan Controller menghubungkan keduanya. Fiturnya adalah cek koneksi database serta tampil, tambah, ubah dan hapus data mahasiswa.

ACT4 – ORM (Pertemuan 4)
Aplikasi yang sama, tapi database-nya dikelola dengan Hibernate (ORM). Tabel diperlakukan sebagai objek Java, jadi tidak perlu menulis SQL manual. Isinya pom.xml, hibernate.cfg.xml, HibernateUtil, entity, DAO, Service dan Controller, plus screenshot outputnya.

ACT5 – Spring Boot dan Hibernate (Pertemuan 5)
Project dibuat ulang dengan framework Spring Boot. Koneksi database diatur lewat application.properties, dan akses data memakai MahasiswaRepository. Isinya juga kode pom.xml, class utama, Model dan Controller, dengan screenshot hasil program.

ACT6 – AOP (Pertemuan 6)
Project AplikasiMahasiswa ditambah Spring AOP. Fungsi tambahan seperti logging dipisah ke LoggingAspect, jadi tidak bercampur dengan logika utama. Struktur package-nya app, aspect, config, controller, dao, model, service dan view.
