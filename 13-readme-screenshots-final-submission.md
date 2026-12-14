# DapurKu — Commit 13/13

**README, Screenshots & Final Submission | Senin, 14 Desember 2026**

Commit terakhir untuk Ujian CPMK 04 Pemrograman Mobile, Paket 4 — Buku Resep Masakan. Acuan pengumpulan: naskah soal halaman 1–5 dan 11, serta implementasi commit 01–12.

Batas pengumpulan: **Selasa, 15 Desember 2026, pukul 23.59 WIB**. Kumpulkan link repository GitHub private dan link YouTube melalui eldiru/LMS. Semua kode harus sudah berada di branch `main` sebelum batas tersebut.

## 1. Persiapan

Gunakan repository yang sudah dipulihkan apabila folder Git sebelumnya mengalami korupsi. Jangan membuat repository baru tanpa riwayat commit, mengubah tanggal commit, atau melakukan force push.

```bash
git status
git fsck --full
git branch --show-current
git log --oneline -15
flutter --version
flutter devices
```

Pastikan hasil `git fsck` tidak menunjukkan object rusak atau hilang. Pastikan project Supabase aktif, kedua akun pengujian tersedia, dan koneksi perangkat dapat menjangkau Supabase. Jangan menjalankan ulang `schema.sql` pada database yang sudah digunakan.

## 2. Pengecekan akhir terhadap ketentuan teknis

Semua fitur utama sudah disusun pada panduan sebelumnya. Ada dua perbedaan kecil dari redaksi soal yang perlu diperhatikan:

- Soal menyebut `SUPABASE_ANON_KEY`. Implementasi DapurKu menggunakan `SUPABASE_PUBLISHABLE_KEY`, pengganti resmi Anon Key dengan hak akses rendah yang sama untuk client. Pertahankan konfigurasi yang sudah berjalan dan jelaskan pilihan ini di README serta video. Jika dosen mewajibkan nama variabel atau key lama secara literal, konfirmasi sebelum menggantinya. Referensi: [Migrating to publishable and secret API keys](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys).
- Soal bagian 3.2 meminta dialog konfirmasi hapus dengan `Get.dialog` dan snackbar untuk aksi CRUD. Panduan sebelumnya menggunakan `showDialog` dan beberapa aksi berhasil hanya menutup halaman. Penyesuaian berikut menyelaraskan implementasi dengan ketentuan tersebut. Tidak perlu mengubah model, service, schema, dependency, atau controller.

### `lib/app/views/recipe/recipe_detail_view.dart`

Ganti method `_confirmDelete` saja dengan kode berikut. Import Flutter Material dan GetX sudah tersedia. Dialog mengembalikan hasil bertipe dynamic untuk menjaga konsistensi navigasi GetX; hasil tetap diperiksa secara eksplisit. Snackbar memakai ScaffoldMessenger yang sudah disediakan aplikasi Material.

```dart
Future<void> _confirmDelete(BuildContext context, RecipeModel recipe) async {
  if (controller.isDeleting.value ||
      controller.isEditing.value ||
      controller.isUpdatingFavorite.value) {
    return;
  }
  final confirmed = await Get.dialog<dynamic>(
    AlertDialog(
      icon: const Icon(Icons.delete_outline_rounded, color: AppColors.error),
      title: const Text('Hapus resep?'),
      content: Text(
        'Resep ${recipe.name} beserta seluruh bahannya akan dihapus. Tindakan ini tidak dapat dibatalkan.',
      ),
      actions: [
        TextButton(
          onPressed: () => Get.back<dynamic>(result: false),
          child: const Text('Batal'),
        ),
        FilledButton(
          style: FilledButton.styleFrom(
            backgroundColor: AppColors.error,
            foregroundColor: Colors.white,
          ),
          onPressed: () => Get.back<dynamic>(result: true),
          child: const Text('Hapus'),
        ),
      ],
    ),
  );
  if (confirmed != true || !context.mounted) {
    return;
  }
  final deleted = await controller.deleteRecipe();
  if (deleted && context.mounted && ModalRoute.of(context)?.isCurrent == true) {
    final messenger = ScaffoldMessenger.of(context);
    Navigator.of(context).pop(true);
    messenger.showSnackBar(
      const SnackBar(content: Text('Resep berhasil dihapus.')),
    );
  }
}
```

### `lib/app/views/recipe/recipe_form_view.dart`

Di dalam `_RecipeFieldsState`, ganti method `_submit` saja. Validasi, draft saat gagal, dan error banner tetap dipertahankan. Snackbar ditampilkan hanya setelah service menyatakan penyimpanan berhasil.

```dart
Future<void> _submit() async {
  if (controller.isSaving.value) {
    return;
  }
  FocusScope.of(context).unfocus();
  if (!(_formKey.currentState?.validate() ?? false)) {
    return;
  }
  final editing = controller.isEditing;
  final id = await controller.save();
  if (!mounted || id == null) {
    return;
  }
  if (ModalRoute.of(context)?.isCurrent == true) {
    final messenger = ScaffoldMessenger.of(context);
    Navigator.of(context).pop(true);
    messenger.showSnackBar(
      SnackBar(
        content: Text(
          editing ? 'Resep berhasil diperbarui.' : 'Resep berhasil ditambahkan.',
        ),
      ),
    );
  }
}
```

Jangan menimpa perubahan lain pada kedua file tersebut. Jika versi lokal telah menggunakan `Get.dialog` dan snackbar yang setara, tidak perlu menerapkan ulang patch. Jalankan widget test untuk memastikan navigasi, konfirmasi, dan tombol batal tetap bekerja. Jika widget test menguji transisi snackbar, tunggu animasi selesai menggunakan `pumpAndSettle`, tanpa melemahkan assertion. Error banner dan snackbar autentikasi yang sudah ada tetap digunakan.

## 3. Verifikasi akhir

```bash
dart fix --dry-run --code=curly_braces_in_flow_control_structures
dart format lib test
flutter pub get
flutter analyze
flutter test
flutter run
```

Jika lint kurung kurawal masih muncul, jalankan `dart fix --apply --code=curly_braces_in_flow_control_structures`, format ulang, dan ulangi analyzer serta test.

Target panduan: 83 automated test (77 sebelumnya + 6 regresi). Jumlah aktual mengikuti hasil di perangkat. Syarat soal adalah minimal 4 unit test lulus, seluruh `flutter test` lulus, dan analyzer tanpa error. Target proyek adalah tanpa issue.

Jalankan `supabase/verify_rls.sql` di SQL Editor sesuai panduan pengujian. Pastikan tidak ada error dan periksa pesan assertion. Seluruh fixture di-rollback; sequence ID dapat bertambah. Lengkapi `docs/testing.md` dengan hasil aktual, tanggal, perangkat, dan status PASS/FAIL. Jangan mengubah status NOT RUN menjadi PASS tanpa melakukan pengujian.

Untuk demonstrasi, pastikan akun demo memiliki lebih dari 10 resep agar fitur muat lebih banyak dapat diperlihatkan. Seeder menyediakan 10 resep, sehingga buat minimal satu resep tambahan lewat form jika jumlahnya masih tepat 10. Pastikan minimal satu resep memiliki foto HTTPS yang bisa diakses. Foto bersifat opsional dan tidak menggunakan upload galeri/Storage.

## 4. Screenshot final

```bash
mkdir -p screenshots
adb devices
```

Ambil screenshot dari emulator/HP yang menjalankan aplikasi asli. Pilih nama file berikut agar cocok dengan README. Jika hanya ada satu perangkat ADB, contoh perintah untuk halaman login:

```bash
adb exec-out screencap -p > screenshots/login.png
```

Untuk beberapa perangkat gunakan `adb -s SERIAL exec-out screencap -p` dan ganti `SERIAL` dengan serial yang sesuai. Jangan mengambil screenshot mockup sebagai bukti.

| File | Isi |
|---|---|
| `login.png` | Halaman login |
| `register.png` | Halaman registrasi |
| `home.png` | Daftar resep dari Supabase |
| `recipe-create.png` | Form tambah resep dan bahan dinamis |
| `recipe-detail.png` | Detail resep, bahan, dan langkah |
| `favorite.png` | Tab Favorit |
| `filter-combined.png` | Filter kategori dan durasi aktif |
| `delete-confirmation.png` | Dialog konfirmasi hapus |
| `supabase-resep.png` | Table Editor tabel resep |
| `supabase-bahan.png` | Table Editor tabel bahan |
| `supabase-rls.png` | Database / Policies yang memperlihatkan RLS kedua tabel |

Delapan screenshot aplikasi disarankan (minimal soal: enam). Ambil screenshot Table Editor dan Policies secara terpisah agar bukti keduanya jelas. Jika daftar policy kedua tabel tidak muat, tambah `supabase-rls-bahan.png` dan tampilkan di README. Screenshot analyzer/test boleh ditambahkan sebagai bukti opsional. Sembunyikan password, token, API key rahasia, dan data pribadi. Screenshot yang belum tersedia tidak boleh diganti file palsu.

## 5. README final

Ganti isi `README.md` dengan template berikut. Ganti semua placeholder identitas, link, status, dan hasil pengujian berdasarkan kondisi nyata. Nama repo menggunakan NIM asli, bukan literal `NIM`. Sesuaikan link gambar dengan file yang benar-benar tersedia. Pertahankan informasi tambahan yang relevan dari README lama jika diperlukan.

### `README.md`

````markdown
# DapurKu

DapurKu adalah aplikasi buku resep masakan pribadi berbasis Flutter dan Supabase. Aplikasi membantu pengguna menyimpan resep, bahan, langkah memasak, dan foto, serta mencari dan mengelompokkan resep favorit. Data disimpan di PostgreSQL dan dibatasi berdasarkan pemilik akun menggunakan Row Level Security (RLS).

## Identitas

| Keterangan | Informasi |
|---|---|
| Nama | [NAMA MAHASISWA] |
| NIM | [NIM] |
| Mata kuliah | Pemrograman Mobile |
| Ujian | CPMK 04 |
| Paket | 4 — Buku Resep Masakan |
| Program studi | Informatika, Fakultas Teknik, Universitas Jenderal Soedirman |

## Video demonstrasi

[Video demonstrasi DapurKu]([LINK_YOUTUBE])

## Fitur

- Register, login, logout, auto-login, dan proteksi halaman dengan middleware.
- Tambah, tampilkan, edit, dan hapus resep dengan konfirmasi.
- Bahan masakan dinamis, langkah memasak, dan URL foto HTTPS opsional.
- Pencarian server-side, filter kategori dan durasi, serta pagination 10 resep.
- Pull-to-refresh, loading, empty state, error state, dan retry.
- Resep favorit dari daftar maupun halaman detail.
- Validasi input di Flutter dan PostgreSQL.
- Isolasi data antar akun melalui RLS.

## Teknologi

Flutter 3.x, Dart 3, supabase_flutter 2.x, GetX 4.x, flutter_dotenv, Supabase Auth, PostgreSQL, Material Design 3. Versi dependency yang digunakan tercatat di `pubspec.yaml` dan `pubspec.lock`.

## Arsitektur

MVC dengan Service Layer dan GetX. Model memetakan data JSON; View menampilkan UI; Controller mengelola validasi dan state reaktif; Service menjalankan query Supabase. Binding mengatur dependency injection, Routes mendefinisikan navigasi, dan Middleware memeriksa sesi autentikasi. View tidak melakukan query Supabase secara langsung.

```text
lib/
├── main.dart
├── app.dart
└── app/
    ├── models/
    ├── services/
    ├── controllers/
    ├── views/
    ├── bindings/
    ├── middlewares/
    ├── routes/
    ├── themes/
    ├── widgets/
    ├── utils/
    └── config/
supabase/
├── schema.sql
├── seed.sql
└── verify_rls.sql
test/
docs/
└── testing.md
screenshots/
.env.example
pubspec.yaml
```

## Database

Tabel `resep` memiliki `user_id` yang merujuk ke `auth.users`. Tabel `bahan` memiliki foreign key `resep_id` yang merujuk ke `resep.id` dengan `ON DELETE CASCADE`. Satu pengguna dapat memiliki banyak resep, dan satu resep wajib memiliki minimal satu bahan. Tabel `bahan` tidak menyimpan `user_id` terpisah karena hak akses diturunkan dari resep induk.

| Data | Aturan |
|---|---|
| Nama resep | 3–60 karakter setelah trim |
| Kategori | Sarapan, Makan Berat, Camilan, Minuman |
| Waktu memasak | 1–300 menit |
| Porsi | 1–20 |
| Tingkat kesulitan | mudah, sedang, sulit |
| Favorit | boolean, default false |
| Bahan | Minimal 1; nama dan jumlah wajib terisi |
| Langkah dan foto | Opsional; URL foto HTTPS jika diisi |

RLS aktif pada kedua tabel dengan policy SELECT, INSERT, UPDATE, dan DELETE. Fungsi `simpan_resep` menggunakan `SECURITY INVOKER` agar policy pemilik tetap berlaku. Constraint trigger deferred menjaga minimal satu bahan pada akhir transaksi.

## Instalasi dan konfigurasi

### Prasyarat

Flutter SDK 3.x stable dengan Dart 3, Android SDK/emulator atau HP Android, Git, dan project Supabase sendiri.

### Setup Supabase

1. Buat project Supabase dengan paket Free.
2. Buka SQL Editor dan jalankan seluruh isi [`supabase/schema.sql`](supabase/schema.sql) sekali pada database baru.
3. Buka Authentication → Users dan buat akun `demo@dapurku.test` dengan password pilihan sendiri serta Auto confirm user aktif. Buat akun kedua `tester@dapurku.test` untuk pengujian RLS. Jangan menyimpan password di Git.
4. Jalankan [`supabase/seed.sql`](supabase/seed.sql). Script menyediakan 10 resep contoh beserta bahan untuk akun demo.
5. Salin Project URL dan Publishable Key dari dashboard Supabase.

Jika memakai project yang sudah disiapkan, tidak perlu menjalankan ulang schema. Untuk demo registrasi langsung pada lingkungan ujian, konfigurasi email confirmation dapat dinonaktifkan sesuai setup autentikasi sebelumnya; pada penggunaan nyata pertimbangkan mengaktifkan verifikasi email kembali.

### Setup Flutter

```bash
git clone https://github.com/USERNAME/mobile-cpmk04-NIM-paket4.git
cd mobile-cpmk04-NIM-paket4
cp .env.example .env
```

Isi `.env` dengan konfigurasi project:

```env
SUPABASE_URL=https://PROJECT_ID.supabase.co
SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxxx
```

Aplikasi memakai Publishable Key sebagai pengganti modern Anon Key untuk client Supabase. Key tersebut memiliki hak akses rendah, sementara akses data pengguna dibatasi oleh JWT dan RLS. File `.env` tidak disimpan di repository; `.env.example` hanya berisi nama variabel. Jangan gunakan `service_role`, Secret Key, atau password database pada aplikasi. [Referensi Supabase](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys).

```bash
flutter pub get
flutter devices
flutter run
```

Login menggunakan akun demo yang dibuat saat setup untuk melihat data seed. Akun baru tidak dapat melihat data demo karena RLS. Foto yang kosong atau gagal dimuat menggunakan placeholder.

## Status fitur khusus Paket 4

| Fitur | Implementasi | Status hasil uji |
|---|---|---|
| F1 | Simpan resep dan bahan melalui RPC `simpan_resep`; edit mengganti bahan lama dan mempertahankan kepemilikan | [PASS/FAIL/BELUM DIUJI] |
| F2 | Tombol favorit dari daftar dan detail, update satu kolom `favorit`, tab favorit | [PASS/FAIL/BELUM DIUJI] |
| F3 | ChoiceChip kategori dan durasi maksimal 15, 30, atau 60 menit melalui query server | [PASS/FAIL/BELUM DIUJI] |

F1 menggunakan transaksi PostgreSQL untuk mencegah penyimpanan parsial. F2 menjalankan update kolom `favorit` dan menyegarkan daftar setelah request berhasil. F3 menggunakan `.eq('kategori', ...)` dan `.lte('waktu_menit', ...)` yang dapat digabung dengan `.ilike('nama', ...)`. Pagination menggunakan `.range()` dengan ukuran halaman 10.

## Screenshot aplikasi

| Login | Register | Daftar resep |
|---|---|---|
| <img src="screenshots/login.png" width="230" alt="Login"> | <img src="screenshots/register.png" width="230" alt="Register"> | <img src="screenshots/home.png" width="230" alt="Daftar resep"> |

| Form resep | Detail resep | Favorit |
|---|---|---|
| <img src="screenshots/recipe-create.png" width="230" alt="Form resep"> | <img src="screenshots/recipe-detail.png" width="230" alt="Detail resep"> | <img src="screenshots/favorite.png" width="230" alt="Favorit"> |

| Filter kategori dan durasi | Konfirmasi hapus |
|---|---|
| <img src="screenshots/filter-combined.png" width="230" alt="Filter resep"> | <img src="screenshots/delete-confirmation.png" width="230" alt="Konfirmasi hapus"> |

### Screenshot Supabase

**Table Editor — resep**

![Tabel resep](screenshots/supabase-resep.png)

**Table Editor — bahan**

![Tabel bahan](screenshots/supabase-bahan.png)

**Policies — Row Level Security**

![Policy RLS](screenshots/supabase-rls.png)

## Jawaban pertanyaan konsep

### 1. Bagaimana menulis policy RLS untuk tabel anak (bahan) yang tidak punya kolom user_id sendiri?

Tabel `bahan` mempunyai foreign key `resep_id` yang mengarah ke resep induk. Kepemilikan diperiksa menggunakan `EXISTS` terhadap tabel `resep`, dengan mencocokkan `resep.id = bahan.resep_id` dan `resep.user_id = auth.uid()`. Dengan demikian, bahan hanya dapat diakses oleh pengguna yang memiliki resep tersebut, tanpa menduplikasi `user_id` ke tabel anak.

Contoh policy UPDATE yang digunakan di `schema.sql`:

```sql
create policy "bahan_update_own" on public.bahan
for update to authenticated
using (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id
        and resep.user_id = (select auth.uid())
))
with check (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id
        and resep.user_id = (select auth.uid())
));
```

`USING` memeriksa apakah baris lama boleh diakses, sedangkan `WITH CHECK` memeriksa kepemilikan resep induk pada nilai baru. Keduanya penting agar pengguna tidak dapat memindahkan bahan ke resep milik pengguna lain. SELECT dan DELETE menggunakan `USING`; INSERT menggunakan `WITH CHECK`. RLS bekerja di database, bukan hanya menyembunyikan data pada UI.

### 2. Jelaskan query relasi select('*, bahan(*)') di Supabase dan bentuk JSON yang dihasilkan; bagaimana memetakannya ke model Dart?

Query tersebut mengambil kolom resep dan koleksi bahan yang terhubung melalui foreign key `resep_id` dalam satu permintaan. Pada halaman detail, `RecipeService.fetchRecipeById()` menggunakan filter ID dan `.maybeSingle()` karena hanya membutuhkan satu resep. Bahan diurutkan berdasarkan ID. Berikut bentuk query dalam service:

```dart
final row = await _client
    .from('resep')
    .select('*, bahan(*)')
    .eq('id', id)
    .order('id', referencedTable: 'bahan', ascending: true)
    .maybeSingle();
```

Contoh JSON hasil query (nilai ilustrasi):

```json
{
  "id": 1,
  "user_id": "11111111-1111-4111-8111-111111111111",
  "nama": "Nasi Goreng Spesial",
  "kategori": "Makan Berat",
  "waktu_menit": 20,
  "porsi": 2,
  "tingkat": "mudah",
  "favorit": false,
  "langkah": "Tumis bumbu dan masukkan nasi.",
  "foto_url": null,
  "created_at": "2026-12-14T07:00:00Z",
  "bahan": [
    {
      "id": 1,
      "resep_id": 1,
      "nama": "Nasi putih",
      "jumlah": "2 piring",
      "created_at": "2026-12-14T07:00:00Z"
    },
    {
      "id": 2,
      "resep_id": 1,
      "nama": "Telur",
      "jumlah": "2 butir",
      "created_at": "2026-12-14T07:00:00Z"
    }
  ]
}
```

`RecipeModel.fromJson()` menerima `Map<String, dynamic>` dan memetakan nama kolom database ke properti Dart, misalnya `nama` menjadi `name` dan `waktu_menit` menjadi `minutes`. Field `bahan` berbentuk array sehingga setiap elemen dikonversi melalui `IngredientModel.fromJson()` menjadi `List<IngredientModel>`.

```dart
final rawIngredients = json['bahan'] as List<dynamic>?;
final ingredients = rawIngredients
        ?.map(
          (item) => IngredientModel.fromJson(
            Map<String, dynamic>.from(item as Map),
          ),
        )
        .toList() ??
    const <IngredientModel>[];
```

Pada query daftar tanpa relasi, `bahan` dapat tidak disertakan dan model menggunakan list kosong. Karena itu aplikasi mengambil detail lengkap sebelum edit. `toJson()` menyerialisasi model, `copyWith()` menghasilkan salinan dengan perubahan tertentu, dan `toRpcParams()` membentuk payload penyimpanan tanpa mengirim ulang ID bahan atau pemilik.

### 3. Apa risiko bila insert resep berhasil tetapi insert bahan gagal? Bagaimana menanganinya?

Jika penyimpanan resep dan bahan dilakukan sebagai dua request terpisah, insert resep bisa berhasil terlebih dahulu sementara insert bahan gagal akibat validasi, koneksi, atau policy RLS. Hasilnya adalah resep yang tidak lengkap dan melanggar aturan minimal satu bahan. Pada edit, kegagalan setelah bahan lama dihapus juga berisiko menghilangkan data bahan sebelumnya.

DapurKu menggunakan satu RPC PostgreSQL bernama `simpan_resep` untuk menjalankan seluruh operasi secara atomik. Untuk tambah, fungsi menyimpan resep dan mengambil ID dengan `RETURNING id`, lalu menggunakan ID tersebut ketika menyimpan daftar bahan. Untuk edit, fungsi memeriksa pemilik, memperbarui resep, menghapus bahan lama, dan menyimpan bahan baru dalam transaksi yang sama. Jika salah satu operasi gagal, exception membatalkan transaksi sehingga perubahan resep dan bahan tidak tersimpan sebagian. Bahan lama pada edit tetap utuh jika transaksi gagal.

RPC berjalan sebagai `SECURITY INVOKER` dan tetap mengikuti RLS. Constraint trigger yang bersifat deferred memeriksa minimal satu bahan pada akhir transaksi. Di sisi Flutter, validasi form dijalankan sebelum RPC, tombol simpan dinonaktifkan saat proses berlangsung, dan draft dipertahankan jika terjadi kegagalan. Jika koneksi putus setelah request dikirim, aplikasi tidak dapat memastikan apakah server telah melakukan commit; pengguna perlu memeriksa daftar resep sebelum mengulang penyimpanan untuk menghindari duplikasi.

## Pengujian

```bash
flutter analyze
flutter test
```

| Pengujian | Hasil aktual |
|---|---|
| Flutter analyze | [HASIL AKTUAL] |
| Unit dan widget test | [JUMLAH LULUS / GAGAL] |
| RLS dua akun | [HASIL AKTUAL] |
| Atomic transaction dan rollback | [HASIL AKTUAL] |
| Manual end-to-end | [HASIL AKTUAL] |

Unit test dan widget test menggunakan fake service untuk pengujian model, validasi, controller, dan UI. Pengujian tersebut tidak menggantikan verifikasi database asli. Script [`supabase/verify_rls.sql`](supabase/verify_rls.sql) menguji RLS dengan dua akun, role authenticated, constraint, cascade delete, dan atomic transaction. Data fixture di-rollback. Hasil rinci tersedia di [`docs/testing.md`](docs/testing.md).

## Keamanan

- RLS aktif pada kedua tabel untuk seluruh operasi CRUD.
- Akses bahan mengikuti pemilik resep induk.
- Middleware memeriksa sesi untuk membatasi navigasi, sedangkan database tetap menjadi batas keamanan utama.
- Key client dibaca dari `.env`; kredensial dengan hak akses tinggi tidak disertakan.
- Project Supabase dipertahankan aktif selama proses penilaian.
````

## 6. Video demonstrasi YouTube

Judul sesuai soal: `CPMK 04 Mobile - Paket 4 - [Nama] - [NIM]`.

Durasi minimal 5 menit. Soal menyarankan sekitar 5–12 menit. Target yang nyaman: 10–12 menit dengan suara sendiri, bukan AI/TTS. Wajah opsional. Pastikan kode, emulator/HP, dan Supabase Dashboard terlihat jelas. Jangan memperlihatkan kredensial atau password. Gunakan panduan ini sebagai bahan latihan, bukan pengganti pemahaman kode sendiri.

| Waktu | Segmen | Yang ditampilkan |
|---|---|---|
| 00:00–00:30 | Pembuka | Nama, NIM, Paket 4, tujuan aplikasi |
| 00:30–01:45 | Supabase | Tabel resep/bahan, schema, seed, constraint, 8 policy RLS dan RPC |
| 01:45–02:30 | MVC + GetX | Folder model, service, controller, view, binding, route, middleware |
| 02:30–03:40 | Telusur kode | Tambah/edit dari form, validasi, .obs, service RPC, refresh Obx |
| 03:40–04:50 | Auth | Register, login, tutup/buka aplikasi, auto-login, logout, redirect guest |
| 04:50–07:20 | CRUD & F1–F3 | Tambah bahan, detail, cari, muat lebih banyak, refresh, edit, favorit, filter durasi, batal/konfirmasi hapus |
| 07:20–08:10 | Validasi dan error | Input tidak valid, internet mati, pesan error, hidupkan internet dan retry; perubahan nyata Table Editor |
| 08:10–09:20 | Bukti RLS | Login akun A dan B; resep A tidak terlihat atau dapat diubah dari akun B; hasil SQL verifikasi role authenticated |
| 09:20–10:50 | Konsep dan pengujian | Jawab tiga konsep, jalankan flutter analyze dan flutter test, tunjukkan hasil aktual |
| 10:50–11:15 | Penutup | Ringkasan dan repository |

Urutan boleh disesuaikan dengan kelancaran demo; semua bagian wajib harus tercakup. Jangan hanya menyebut fitur tanpa memperlihatkan hasilnya.

### Catatan penjelasan kode

- `RecipeFormView` mengumpulkan input dan menampilkan validasi. `RecipeFormController.save()` menyusun `RecipeModel`, memanggil `RecipeService.saveRecipe()`, lalu RPC menyimpan resep dan bahan. Saat hasil sukses, daftar dimuat ulang melalui HomeController dan Obx membangun ulang UI.
- Untuk edit, form memuat detail beserta bahan terlebih dahulu. RPC mengubah resep dan mengganti bahan lama dengan bahan baru dalam satu transaksi. Untuk hapus, dialog harus dikonfirmasi sebelum controller memanggil service.
- `RecipeFeed` mengatur state daftar, loading, error, filter, dan pagination. `RecipeService.fetchRecipes()` membangun query server; pencarian tidak hanya memfilter list yang sudah dimuat.
- Jelaskan `USING`, `WITH CHECK`, role authenticated, dan hubungan foreign key. Bukti UI dua akun menunjukkan isolasi tampilan; bukti update/delete lintas akun dari SQL verifikasi menunjukkan enforcement di database. Jangan menganggap query Table Editor sebagai bukti RLS, karena dashboard dapat berjalan dengan hak administrator.
- Untuk demo auto-login, tutup dan buka aplikasi kembali tanpa menghapus data aplikasi. Untuk guest, logout dan tunjukkan redirect atau percobaan membuka protected route bila tersedia.

### Upload dan verifikasi

Unggah video ke YouTube sebagai **Unlisted atau Public**, bukan Private. Salin link dan coba buka di jendela incognito. Pastikan bisa diputar, suara jelas, durasi minimal lima menit, dan tidak ada informasi sensitif. Masukkan link aktual di README. Jangan mengumpulkan link video placeholder.

## 7. GitHub dan pemeriksaan keamanan

Pastikan nama repository `mobile-cpmk04-NIM-paket4` dengan NIM sebenarnya. Repository harus private dan menggunakan branch `main`.

Pada halaman repo, buka Settings → Collaborators → Add people, cari `mohammadirham37`, lalu kirim undangan. Pastikan undangan ditujukan ke akun yang tepat. Periksa status akses/undangan agar dosen dapat membuka repo. Jangan mengubah repo menjadi public sebagai pengganti collaborator.

```bash
git status
git fsck --full
git check-ignore .env
git ls-files -- .env .env.example pubspec.lock
git ls-files -- build/ .dart_tool/
git log --format='%as' main | sort | uniq -c
git rev-list --count main
git log --oneline -15
```

Hasil yang diharapkan: `.env.example` dan `pubspec.lock` dilacak, `.env` dan folder build tidak dilacak. Riwayat minimal 10 commit pada minimal 3 hari berbeda. Target roadmap 13 commit pada 12, 13, dan 14 Desember 2026; yang dinilai adalah riwayat aktual. Jika terjadi kehilangan commit lokal karena korupsi, pertahankan riwayat remote dan jangan memalsukan commit atau tanggalnya.

Periksa apakah `.env` pernah masuk riwayat:

```bash
git log --all --oneline -- .env
```

Jika ada hasil, periksa secara lokal tanpa memperlihatkan nilai kredensial. Menghapus file dari commit sekarang tidak menghapus riwayat lama. Jika secret key, service_role, atau password pernah terunggah, rotasi kredensial yang terpapar dan tangani riwayat dengan hati-hati. Jangan force push tanpa koordinasi. Jangan mengunggah panduan Markdown pengembangan ini sebagai pengganti README atau source code.

## 8. Commit ketiga belas

Setelah semua placeholder README sudah diganti, video terunggah, screenshot tersedia, dan pengujian lulus:

```bash
git add README.md docs/testing.md screenshots/
git add lib/app/views/recipe/recipe_form_view.dart lib/app/views/recipe/recipe_detail_view.dart
git diff --cached --stat
git diff --cached --name-only
git status
git commit -m "docs: finalize README screenshots and submission"
git push origin main
```

Perintah `git add` kedua hanya memasukkan patch kesesuaian rubrik jika memang diterapkan. Jika ada file pengujian atau perubahan lain, review dan tambahkan secara eksplisit sesuai kebutuhan. Tidak perlu membuat commit kosong jika semua perubahan sudah tersimpan.

Verifikasi hasil push:

```bash
git fetch origin
git status
git rev-parse main
git rev-parse origin/main
git rev-list --count origin/main
git log origin/main --format='%as' | sort | uniq -c
git log origin/main --oneline -15
```

Hash `main` dan `origin/main` harus sama setelah push terakhir. Buka README di GitHub untuk memastikan gambar, link video, dan dokumen pengujian dapat diakses.

## 9. Checklist pengumpulan

- [ ] Nama repository sesuai NIM dan paket; private; collaborator `mohammadirham37` sudah diundang dan akses diperiksa.
- [ ] Branch `main` berisi source terbaru, minimal 10 commit pada minimal tiga hari nyata.
- [ ] `.env.example`, `schema.sql`, `seed.sql`, source MVC/GetX, dan test tersedia.
- [ ] `.env`, build, dan kredensial rahasia tidak ikut di-commit.
- [ ] RLS kedua tabel aktif dan terbukti dengan dua akun.
- [ ] Register, login, logout, auto-login, middleware, CRUD, validasi, loading/empty/error/retry berfungsi.
- [ ] Search server-side, pagination, pull-to-refresh, F1, F2, F3 berfungsi.
- [ ] Konfirmasi hapus menggunakan Get.dialog dan snackbar aksi simpan/hapus berfungsi.
- [ ] Flutter analyze bersih, minimal empat unit test dan seluruh suite lulus.
- [ ] Hasil uji aktual di `docs/testing.md` dan README, tanpa status fiktif.
- [ ] README berisi identitas, deskripsi, setup, cara menjalankan, status F1–F3, jawaban tiga konsep, minimal enam screenshot aplikasi, Table Editor dan Policies, serta link video.
- [ ] Video minimal lima menit dengan narasi suara sendiri, Unlisted/Public, dapat diputar, mencakup bukti RLS dua akun, penjelasan kode, F1–F3, konsep, dan pengujian.
- [ ] Link repository dan video dikirim melalui eldiru/LMS sebelum Selasa, 15 Desember 2026 pukul 23.59 WIB.
- [ ] Project Supabase tetap aktif sampai nilai diumumkan.

Format link pengumpulan jika LMS menyediakan kolom teks bebas:

```text
Nama: [Nama]
NIM: [NIM]
Paket: 4 — Buku Resep Masakan
Repository: https://github.com/USERNAME/mobile-cpmk04-NIM-paket4
Video: https://youtu.be/VIDEO_ID
```

## 10. Rubrik acuan

| Komponen | Bobot |
|---|---:|
| CRUD dan fitur khusus | 30 |
| Supabase: skema, RLS, login | 20 |
| MVC dan GetX | 15 |
| Validasi dan penanganan error | 10 |
| Pengujian | 5 |
| Video | 15 |
| Repository dan README | 5 |
| Total | 100 |

Ini bobot dari soal, bukan prediksi nilai. Kode identik antarmahasiswa atau bagian yang tidak mampu dijelaskan dalam video dapat tidak dinilai sesuai ketentuan integritas akademik. Gunakan pemahaman sendiri saat menjelaskan implementasi.

Catatan akhir: panduan disusun berdasarkan file sebelumnya dan naskah soal. Identitas, NIM, link repo, link video, screenshot, status pengujian, dan akses collaborator belum dapat diverifikasi dari lingkungan penyusunan. Patch dialog/snackbar juga belum dikompilasi dengan Flutter SDK pengguna. Lengkapi dan uji sebelum commit dan pengumpulan.
