# SCRIPT VIDEO DEMONSTRASI DAPURKU
### CPMK 04 — Pemrograman Mobile | Paket 4

## 1. Pembukaan (00:00–00:30)

*Tampilkan halaman utama aplikasi atau logo DapurKu.*

Assalamualaikum warahmatullahi wabarakatuh.

Perkenalkan, saya [Nama], dengan NIM [NIM]. Pada video ini, saya akan mendemonstrasikan aplikasi yang saya kembangkan untuk memenuhi Ujian CPMK 04 mata kuliah Pemrograman Mobile.

Saya mendapatkan Paket 4 dengan studi kasus Buku Resep Masakan. Aplikasi yang saya kembangkan bernama DapurKu.

DapurKu merupakan aplikasi buku resep pribadi yang memungkinkan pengguna menyimpan, mengelola, mencari, dan mengelompokkan resep masakan favorit.

Aplikasi ini dikembangkan menggunakan Flutter, GetX sebagai state management, serta Supabase sebagai layanan database dan autentikasi.

## 2. Implementasi Supabase (00:30–01:45)

*Buka Supabase Dashboard, kemudian Table Editor.*

Untuk penyimpanan data, saya menggunakan PostgreSQL yang disediakan oleh Supabase.

Pada aplikasi ini terdapat dua tabel utama, yaitu tabel resep dan tabel bahan.

Tabel resep menyimpan informasi seperti nama masakan, kategori, waktu memasak, jumlah porsi, tingkat kesulitan, status favorit, langkah memasak, dan foto.

Setiap resep memiliki user ID yang digunakan untuk menentukan kepemilikan data.

*Buka tabel bahan.*

Sementara itu, tabel bahan menyimpan nama bahan, jumlah bahan, dan resep ID sebagai foreign key yang menghubungkannya dengan tabel resep.

Relasi kedua tabel ini adalah one-to-many, karena satu resep dapat memiliki banyak bahan.

Saya juga menggunakan ON DELETE CASCADE, sehingga ketika sebuah resep dihapus, seluruh bahan yang berhubungan dengan resep tersebut akan ikut terhapus secara otomatis.

*Buka schema.sql dan seed.sql.*

Untuk konfigurasi database, saya menyediakan file schema.sql yang berisi struktur tabel, constraint, RLS policy, dan fungsi penyimpanan resep.

Selain itu, terdapat seed.sql yang menyediakan sepuluh contoh resep untuk kebutuhan pengujian.

*Buka halaman Policies.*

Pada kedua tabel, saya mengaktifkan Row Level Security atau RLS untuk memastikan setiap pengguna hanya dapat mengakses data miliknya sendiri.

Masing-masing tabel memiliki empat policy untuk operasi SELECT, INSERT, UPDATE, dan DELETE.

## 3. Struktur Project dan Arsitektur (01:45–02:30)

*Buka VS Code dan tampilkan struktur folder lib/app.*

Dalam pengembangan aplikasi ini, saya menggunakan pendekatan MVC yang dikombinasikan dengan service layer dan GetX.

Struktur project dibagi menjadi beberapa folder berdasarkan tanggung jawabnya.

Folder models digunakan untuk merepresentasikan data resep dan bahan.

Folder services menangani komunikasi dengan Supabase, sehingga query database tidak dilakukan secara langsung pada halaman aplikasi.

Folder controllers digunakan untuk mengatur logika aplikasi dan state.

Kemudian, folder views digunakan untuk menampilkan antarmuka pengguna.

Selain itu, terdapat bindings untuk dependency injection, routes untuk mengatur navigasi, dan middlewares untuk membatasi akses halaman berdasarkan status autentikasi.

Dengan pemisahan ini, source code menjadi lebih terstruktur, mudah dikembangkan, dan lebih mudah diuji.

## 4. Penjelasan Source Code (02:30–03:40)

*Buka recipe_model.dart.*

Pada bagian model, saya menggunakan RecipeModel dan IngredientModel.

Kedua model memiliki method fromJson untuk mengubah respons database menjadi objek Dart, toJson untuk melakukan serialisasi data, dan copyWith untuk membuat salinan objek dengan perubahan tertentu.

*Buka recipe_service.dart.*

Selanjutnya, pada RecipeService terdapat beberapa method utama, seperti fetchRecipes untuk mengambil daftar resep, fetchRecipeById untuk mengambil detail, saveRecipe untuk menyimpan resep, updateFavorite untuk memperbarui status favorit, dan deleteRecipe untuk menghapus resep.

Seluruh komunikasi dengan Supabase ditempatkan pada service ini.

*Buka recipe_form_controller.dart.*

Sebagai contoh, ketika pengguna menambahkan resep, input dari halaman form akan diproses oleh RecipeFormController.

Controller melakukan validasi, membentuk objek RecipeModel, kemudian memanggil RecipeService untuk menyimpan data melalui RPC.

*Buka recipe_form_view.dart dan tunjukkan penggunaan Obx.*

Untuk state management, saya menggunakan reactive state dari GetX melalui variabel observable dan widget Obx.

Dengan demikian, ketika terjadi perubahan state seperti loading, error, atau perubahan data, tampilan dapat diperbarui secara otomatis.

## 5. Demonstrasi Autentikasi (03:40–04:50)

*Buka aplikasi pada halaman login.*

Selanjutnya, saya akan mendemonstrasikan fitur yang terdapat pada aplikasi DapurKu.

Pada halaman awal, pengguna dapat masuk menggunakan email dan password. Apabila belum memiliki akun, pengguna dapat melakukan registrasi terlebih dahulu.

*Buka halaman register, kemudian buat akun pengujian.*

Pada halaman registrasi, terdapat validasi email, password, dan konfirmasi password.

Setelah registrasi berhasil, pengguna diarahkan kembali ke halaman login.

*Login menggunakan akun demo.*

Setelah berhasil masuk, pengguna akan diarahkan ke halaman utama aplikasi.

Aplikasi ini juga memiliki fitur auto-login dengan memanfaatkan session dari Supabase.

*Tutup aplikasi, kemudian buka kembali tanpa menghapus data aplikasi.*

Ketika aplikasi dibuka kembali dan sesi masih tersedia, pengguna tidak perlu melakukan login ulang.

Selain itu, saya menggunakan middleware untuk memastikan halaman utama dan halaman pengelolaan resep hanya dapat diakses oleh pengguna yang sudah melakukan autentikasi.

## 6. Demonstrasi CRUD dan Fitur F1 (04:50–06:30)

*Tampilkan halaman utama.*

Pada halaman utama, pengguna dapat melihat daftar resep yang tersimpan pada akun masing-masing.

Untuk menambahkan resep baru, pengguna dapat menekan tombol tambah pada bagian bawah halaman.

*Tekan tombol tambah dan isi form.*

Sebagai contoh, saya akan menambahkan resep Nasi Goreng Telur dengan kategori Makan Berat, waktu memasak 15 menit, dua porsi, dan tingkat kesulitan mudah.

Pada bagian bahan, pengguna dapat menambahkan beberapa bahan secara dinamis.

*Tambahkan nasi putih, telur, dan kecap manis.*

Pengguna juga dapat menghapus bahan yang tidak diperlukan, dengan ketentuan minimal terdapat satu bahan pada setiap resep.

Selanjutnya, pengguna dapat menambahkan langkah memasak dan URL foto jika diperlukan.

*Tekan Simpan.*

Setelah disimpan, resep akan muncul pada halaman utama.

Fitur ini merupakan implementasi F1, yaitu penyimpanan resep dan bahan yang memiliki relasi.

Saya menggunakan RPC bernama simpan_resep agar penyimpanan resep beserta bahan dilakukan dalam satu transaksi database.

*Buka detail resep yang baru dibuat.*

Pada halaman detail, pengguna dapat melihat informasi resep, daftar bahan, foto, dan langkah memasak.

Untuk melakukan pengeditan, pengguna dapat menekan tombol Edit Resep.

*Ubah nama resep dan tambahkan atau hapus salah satu bahan.*

Ketika proses edit dilakukan, data resep diperbarui dan daftar bahan lama diganti dengan daftar bahan yang baru dalam satu transaksi.

Setelah disimpan, perubahan dapat langsung terlihat pada halaman detail.

*Buka Table Editor Supabase dan tunjukkan perubahan data.*

Di sini dapat dilihat bahwa perubahan tersebut juga tersimpan pada database Supabase.

## 7. Demonstrasi F2 — Favorite Recipes (06:30–07:00)

*Kembali ke halaman utama.*

Fitur khusus yang kedua adalah Favorite Recipes.

Pengguna dapat menandai resep sebagai favorit dengan menekan ikon hati pada daftar resep maupun halaman detail.

*Tekan ikon hati, kemudian buka tab Favorit.*

Resep yang sudah ditandai akan muncul pada halaman Favorit.

Pada proses ini, aplikasi hanya memperbarui kolom favorit pada tabel resep, tanpa mengubah informasi resep lainnya.

Ketika pengguna menghapus tanda favorit, resep akan hilang dari halaman Favorit, tetapi tetap tersedia pada daftar resep utama.

## 8. Demonstrasi F3 — Search dan Filter (07:00–07:50)

*Kembali ke halaman Resep.*

Fitur khusus yang ketiga adalah filter kategori dan durasi memasak.

Pengguna dapat memilih kategori seperti Sarapan, Makan Berat, Camilan, dan Minuman.

Selain itu, pengguna dapat memfilter resep berdasarkan waktu memasak maksimal 15, 30, atau 60 menit.

*Pilih kategori Makan Berat dan durasi maksimal 30 menit.*

Filter kategori dan durasi dapat digunakan secara bersamaan dengan fitur pencarian.

Pada implementasinya, pencarian menggunakan ilike, filter kategori menggunakan eq, dan filter durasi menggunakan lte.

Seluruh proses tersebut dijalankan secara server-side pada Supabase, bukan hanya menyaring data yang sudah dimuat pada perangkat.

Aplikasi juga menggunakan pagination dengan maksimal sepuluh resep pada setiap halaman.

*Reset filter, tampilkan data lebih dari sepuluh resep, lalu tekan Muat Lebih Banyak.*

Selain itu, pengguna dapat melakukan pull-to-refresh untuk mengambil kembali data terbaru tanpa menghilangkan filter yang sedang digunakan.

## 9. Demonstrasi Hapus, Validasi, dan Error Handling (07:50–08:40)

*Buka detail resep pengujian.*

Untuk menghapus resep, aplikasi menyediakan dialog konfirmasi agar pengguna tidak menghapus data secara tidak sengaja.

*Tekan Hapus Resep, pilih Batal, kemudian ulangi dan konfirmasi.*

Setelah dikonfirmasi, resep akan dihapus dari database beserta seluruh bahan yang berhubungan dengannya.

*Buka form tambah resep dan masukkan data tidak valid.*

Aplikasi juga menerapkan validasi pada sisi client dan database.

Sebagai contoh, nama resep harus memiliki panjang antara tiga hingga enam puluh karakter, waktu memasak antara satu hingga tiga ratus menit, dan jumlah porsi antara satu hingga dua puluh.

Resep juga wajib memiliki minimal satu bahan.

*Matikan koneksi internet dan lakukan refresh.*

Untuk menangani kondisi ketika koneksi internet bermasalah, aplikasi menyediakan error handling dengan pesan berbahasa Indonesia dan tombol untuk mencoba kembali.

Gangguan jaringan tidak langsung dianggap sebagai sesi pengguna yang tidak valid.

*Aktifkan kembali internet dan tekan Coba Lagi.*

Setelah koneksi kembali tersedia, pengguna dapat mencoba memuat ulang data.

## 10. Demonstrasi Keamanan RLS (08:40–09:30)

*Tampilkan daftar resep pada akun pertama.*

Untuk membuktikan implementasi Row Level Security, saya akan menggunakan dua akun yang berbeda.

Pada akun pertama, terdapat beberapa resep yang sudah disimpan sebelumnya.

*Buka halaman Profil, logout, kemudian login menggunakan akun kedua.*

Setelah masuk menggunakan akun kedua, data resep milik akun pertama tidak dapat ditampilkan.

Akun kedua hanya dapat melihat resep yang dimilikinya sendiri.

Hal ini terjadi karena Supabase memeriksa identitas pengguna melalui auth.uid() dan membandingkannya dengan user ID pemilik resep.

*Buka verify_rls.sql dan tampilkan hasil pengujian SQL yang sebenarnya.*

Saya juga menyediakan script pengujian RLS untuk memverifikasi bahwa pengguna tidak dapat membaca, mengubah, atau menghapus data milik pengguna lain.

Pengujian dilakukan menggunakan role authenticated agar policy RLS benar-benar diterapkan.

## 11. Jawaban Pertanyaan Konsep (09:30–10:50)

### Pertanyaan pertama

Bagaimana membuat RLS policy pada tabel anak yang tidak memiliki kolom user ID?

*Buka policy tabel bahan pada schema.sql.*

Pada tabel bahan, saya menggunakan EXISTS untuk memeriksa kepemilikan resep induk melalui foreign key resep ID.

Policy tersebut memastikan bahwa resep yang berhubungan dengan bahan memiliki user ID yang sama dengan auth.uid().

Saya menggunakan USING untuk memeriksa akses terhadap data yang sudah ada, dan WITH CHECK untuk memeriksa data baru yang akan disimpan atau diperbarui.

Dengan demikian, tabel bahan tetap dapat diamankan meskipun tidak memiliki kolom user ID sendiri.

### Pertanyaan kedua

Bagaimana mengambil data resep beserta bahan dan memetakan hasilnya menjadi objek Dart?

*Buka fetchRecipeById pada RecipeService, kemudian RecipeModel.*

Saya menggunakan relational query Supabase dengan select bintang dan bahan bintang.

Query tersebut menghasilkan data resep beserta daftar bahan dalam bentuk JSON yang bersarang.

Kemudian, RecipeModel.fromJson mengubah informasi utama resep menjadi objek RecipeModel.

Setiap elemen pada array bahan dikonversi melalui IngredientModel.fromJson sehingga menghasilkan List of IngredientModel.

Dengan begitu, data relasional dapat digunakan secara terstruktur pada aplikasi Flutter.

### Pertanyaan ketiga

Apa risiko jika insert resep berhasil tetapi insert bahan gagal, dan bagaimana cara mengatasinya?

*Buka fungsi simpan_resep pada schema.sql.*

Risikonya adalah terbentuknya resep yang tidak memiliki bahan, sehingga data menjadi tidak konsisten.

Untuk mengatasinya, saya menggunakan RPC PostgreSQL agar penyimpanan resep dan bahan berlangsung dalam satu transaksi.

Fungsi tersebut menyimpan resep terlebih dahulu, mengambil ID resep yang dihasilkan, kemudian menggunakan ID tersebut untuk menyimpan seluruh bahan.

Apabila salah satu proses gagal, transaksi akan mengalami rollback sehingga tidak ada perubahan data yang tersimpan sebagian.

Mekanisme ini juga digunakan ketika melakukan pengeditan resep.

## 12. Pengujian Aplikasi (10:50–11:30)

*Buka folder test dan terminal.*

Untuk memastikan aplikasi berjalan sesuai kebutuhan, saya melakukan pengujian menggunakan unit test dan widget test.

Pengujian mencakup model, controller, validasi form, error handling, pencarian, pagination, favorit, serta navigasi aplikasi.

Selain itu, terdapat pengujian database untuk memastikan RLS, constraint, cascade delete, dan transaksi penyimpanan berjalan sesuai kebutuhan.

*Jalankan flutter analyze dan flutter test, kemudian tampilkan hasil aktual.*

Berdasarkan hasil pengujian, terdapat [jumlah test berhasil] pengujian yang berhasil dan [jumlah test gagal] pengujian yang gagal.

Hasil Flutter Analyze menunjukkan [hasil aktual analyzer].

Seluruh dokumentasi, source code, schema database, dan panduan menjalankan aplikasi tersedia pada repository GitHub.

## 13. Penutup (11:30–11:50)

*Tampilkan halaman utama aplikasi atau README repository.*

Demikian demonstrasi aplikasi DapurKu yang saya kembangkan untuk memenuhi Ujian CPMK 04 Pemrograman Mobile.

Aplikasi ini mengimplementasikan autentikasi, pengelolaan resep, relasi database, fitur favorit, pencarian, filter server-side, serta keamanan data menggunakan Row Level Security.

Terima kasih atas waktu dan perhatiannya.

Wassalamualaikum warahmatullahi wabarakatuh.