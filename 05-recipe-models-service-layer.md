# DapurKu — Commit 05/13

**Recipe Models & Service Layer | Hari kedua — 13 Desember 2026**

Prasyarat: empat commit sebelumnya sudah diterapkan. Gunakan project, Publishable Key, tabel `resep`, tabel `bahan`, RPC `simpan_resep`, dan autentikasi yang sudah tersedia. Tidak perlu membuat project atau menjalankan ulang schema SQL.

Pada commit ini, fokusnya adalah model data, komunikasi dengan database, dependency injection, dan pengujian model. Tampilan Material 3 serta navigasi tetap seperti commit sebelumnya; data pada UI belum dihubungkan ke service.

## 1. Struktur file

Jalankan dari root project melalui Bash:

```bash
mkdir -p lib/app/models lib/app/services test/models
touch lib/app/models/ingredient_model.dart lib/app/models/recipe_model.dart
touch lib/app/services/recipe_service.dart
touch test/models/ingredient_model_test.dart test/models/recipe_model_test.dart
```

File yang ditambahkan dan diperbarui:

```text
lib/app/models/ingredient_model.dart
lib/app/models/recipe_model.dart
lib/app/services/recipe_service.dart
lib/app/bindings/home_binding.dart
test/models/ingredient_model_test.dart
test/models/recipe_model_test.dart
README.md
```

Tidak ada dependency tambahan. Seluruh query menggunakan `supabase_flutter` 2.x yang telah dipasang pada commit pertama.

## 2. IngredientModel

### `lib/app/models/ingredient_model.dart`

```dart
class IngredientModel {
  final int? id;
  final int? recipeId;
  final String name;
  final String amount;
  final DateTime? createdAt;

  const IngredientModel({
    this.id,
    this.recipeId,
    required this.name,
    required this.amount,
    this.createdAt,
  });

  factory IngredientModel.fromJson(Map<String, dynamic> json) {
    return IngredientModel(
      id: (json['id'] as num?)?.toInt(),
      recipeId: (json['resep_id'] as num?)?.toInt(),
      name: json['nama'] as String,
      amount: json['jumlah'] as String,
      createdAt: json['created_at'] == null
          ? null
          : DateTime.parse(json['created_at'] as String),
    );
  }

  Map<String, dynamic> toJson() {
    return {
      if (id != null) 'id': id,
      if (recipeId != null) 'resep_id': recipeId,
      'nama': name,
      'jumlah': amount,
      if (createdAt != null)
        'created_at': createdAt!.toUtc().toIso8601String(),
    };
  }

  Map<String, dynamic> toRpcJson() {
    return {
      'nama': name.trim(),
      'jumlah': amount.trim(),
    };
  }

  IngredientModel copyWith({
    int? id,
    int? recipeId,
    String? name,
    String? amount,
    DateTime? createdAt,
  }) {
    return IngredientModel(
      id: id ?? this.id,
      recipeId: recipeId ?? this.recipeId,
      name: name ?? this.name,
      amount: amount ?? this.amount,
      createdAt: createdAt ?? this.createdAt,
    );
  }
}
```

| Database | Dart | Tipe |
|---|---|---|
| id | id | int? |
| resep_id | recipeId | int? |
| nama | name | String |
| jumlah | amount | String |
| created_at | createdAt | DateTime? |

ID dan tanggal boleh null pada bahan baru yang belum disimpan. `jumlah` tetap String karena satuan seperti `2 butir`, `500 gram`, atau `secukupnya` bukan angka murni. `toRpcJson()` hanya mengirim nama dan jumlah karena ID bahan dan relasi dibuat oleh database.

## 3. RecipeModel

### `lib/app/models/recipe_model.dart`

```dart
import 'ingredient_model.dart';

class RecipeModel {
  final int? id;
  final String? userId;
  final String name;
  final String category;
  final int minutes;
  final int servings;
  final String difficulty;
  final bool isFavorite;
  final String? steps;
  final String? photoUrl;
  final DateTime? createdAt;
  final List<IngredientModel> ingredients;

  RecipeModel({
    this.id,
    this.userId,
    required this.name,
    required this.category,
    required this.minutes,
    required this.servings,
    required this.difficulty,
    this.isFavorite = false,
    this.steps,
    this.photoUrl,
    this.createdAt,
    List<IngredientModel> ingredients = const [],
  }) : ingredients = List<IngredientModel>.unmodifiable(ingredients);

  factory RecipeModel.fromJson(Map<String, dynamic> json) {
    final rawIngredients = json['bahan'] as List<dynamic>?;

    return RecipeModel(
      id: (json['id'] as num?)?.toInt(),
      userId: json['user_id'] as String?,
      name: json['nama'] as String,
      category: json['kategori'] as String,
      minutes: (json['waktu_menit'] as num).toInt(),
      servings: (json['porsi'] as num).toInt(),
      difficulty: json['tingkat'] as String,
      isFavorite: json['favorit'] as bool? ?? false,
      steps: json['langkah'] as String?,
      photoUrl: json['foto_url'] as String?,
      createdAt: json['created_at'] == null
          ? null
          : DateTime.parse(json['created_at'] as String),
      ingredients: rawIngredients
              ?.map(
                (item) => IngredientModel.fromJson(
                  Map<String, dynamic>.from(item as Map),
                ),
              )
              .toList() ??
          const [],
    );
  }

  Map<String, dynamic> toJson() {
    return {
      if (id != null) 'id': id,
      if (userId != null) 'user_id': userId,
      'nama': name,
      'kategori': category,
      'waktu_menit': minutes,
      'porsi': servings,
      'tingkat': difficulty,
      'favorit': isFavorite,
      'langkah': steps,
      'foto_url': photoUrl,
      if (createdAt != null)
        'created_at': createdAt!.toUtc().toIso8601String(),
      'bahan': ingredients.map((item) => item.toJson()).toList(),
    };
  }

  Map<String, dynamic> toRpcParams() {
    final cleanSteps = steps?.trim();
    final cleanPhotoUrl = photoUrl?.trim();

    return {
      'p_nama': name.trim(),
      'p_kategori': category,
      'p_waktu_menit': minutes,
      'p_porsi': servings,
      'p_tingkat': difficulty.toLowerCase(),
      'p_bahan': ingredients.map((item) => item.toRpcJson()).toList(),
      'p_langkah': cleanSteps == null || cleanSteps.isEmpty
          ? null
          : cleanSteps,
      'p_foto_url': cleanPhotoUrl == null || cleanPhotoUrl.isEmpty
          ? null
          : cleanPhotoUrl,
      'p_id': id,
    };
  }

  String get difficultyLabel {
    return switch (difficulty.toLowerCase()) {
      'mudah' => 'Mudah',
      'sedang' => 'Sedang',
      'sulit' => 'Sulit',
      _ => difficulty,
    };
  }

  RecipeModel copyWith({
    int? id,
    String? userId,
    String? name,
    String? category,
    int? minutes,
    int? servings,
    String? difficulty,
    bool? isFavorite,
    String? steps,
    String? photoUrl,
    bool clearSteps = false,
    bool clearPhotoUrl = false,
    DateTime? createdAt,
    List<IngredientModel>? ingredients,
  }) {
    return RecipeModel(
      id: id ?? this.id,
      userId: userId ?? this.userId,
      name: name ?? this.name,
      category: category ?? this.category,
      minutes: minutes ?? this.minutes,
      servings: servings ?? this.servings,
      difficulty: difficulty ?? this.difficulty,
      isFavorite: isFavorite ?? this.isFavorite,
      steps: clearSteps ? null : steps ?? this.steps,
      photoUrl: clearPhotoUrl ? null : photoUrl ?? this.photoUrl,
      createdAt: createdAt ?? this.createdAt,
      ingredients: ingredients ?? this.ingredients,
    );
  }
}
```

| Database | Dart | Tipe |
|---|---|---|
| id | id | int? |
| user_id | userId | String? |
| nama | name | String |
| kategori | category | String |
| waktu_menit | minutes | int |
| porsi | servings | int |
| tingkat | difficulty | String |
| favorit | isFavorite | bool |
| langkah | steps | String? |
| foto_url | photoUrl | String? |
| created_at | createdAt | DateTime? |
| bahan | ingredients | List<IngredientModel> |

`fromJson()` menangani hasil daftar biasa maupun hasil detail dengan relasi `bahan(*)`. `toJson()` adalah representasi model lengkap, bukan payload insert/update langsung. `toRpcParams()` menghasilkan parameter yang cocok dengan signature RPC pada `schema.sql`, tanpa mengirim `user_id`, `favorit`, atau ID bahan. Kepemilikan resep ditentukan oleh session melalui `auth.uid()`. `copyWith()` mengembalikan objek baru, termasuk ketika mengubah favorit. Untuk mengosongkan langkah atau foto, gunakan `clearSteps: true` atau `clearPhotoUrl: true`.

Nilai tingkat disimpan sebagai `mudah`, `sedang`, atau `sulit`; gunakan `difficultyLabel` untuk tampilan. Daftar bahan pada model bersifat immutable untuk mencegah perubahan tidak sengaja.

## 4. RecipeService

### `lib/app/services/recipe_service.dart`

```dart
import 'dart:async';
import 'dart:io';

import 'package:flutter/foundation.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

import '../models/recipe_model.dart';

class RecipeFailure implements Exception {
  final String message;
  final String? code;

  const RecipeFailure(this.message, {this.code});

  @override
  String toString() => message;
}

class RecipeService {
  final SupabaseClient? _injectedClient;

  RecipeService({SupabaseClient? client}) : _injectedClient = client;

  SupabaseClient get _client => _injectedClient ?? Supabase.instance.client;

  static const int pageSize = 10;

  Future<List<RecipeModel>> fetchRecipes({
    int page = 0,
    int limit = pageSize,
    String search = '',
    String? category,
    int? maxMinutes,
    bool favoritesOnly = false,
  }) {
    return _execute(() async {
      if (page < 0 || limit < 1 || limit > 100) {
        throw const RecipeFailure('Parameter halaman tidak valid.');
      }

      final start = page * limit;
      final end = start + limit - 1;
      final keyword = search.trim();

      var query = _client.from('resep').select();

      if (keyword.isNotEmpty) {
        query = query.ilike('nama', '%$keyword%');
      }

      if (category != null && category != 'Semua') {
        query = query.eq('kategori', category);
      }

      if (maxMinutes != null) {
        query = query.lte('waktu_menit', maxMinutes);
      }

      if (favoritesOnly) {
        query = query.eq('favorit', true);
      }

      final rows = await query
          .order('created_at', ascending: false)
          .order('id', ascending: false)
          .range(start, end);

      return rows.map(RecipeModel.fromJson).toList();
    });
  }

  Future<RecipeModel> fetchRecipeById(int id) {
    return _execute(() async {
      final row = await _client
          .from('resep')
          .select('*, bahan(*)')
          .eq('id', id)
          .order('id', referencedTable: 'bahan', ascending: true)
          .maybeSingle();

      if (row == null) {
        throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
      }

      return RecipeModel.fromJson(row);
    });
  }

  Future<int> saveRecipe(RecipeModel recipe) {
    return _execute(() async {
      if (recipe.ingredients.isEmpty) {
        throw const RecipeFailure('Minimal harus ada satu bahan.');
      }

      final result = await _client.rpc(
        'simpan_resep',
        params: recipe.toRpcParams(),
      );

      if (result is! num) {
        throw const RecipeFailure('Respons penyimpanan resep tidak valid.');
      }

      return result.toInt();
    });
  }

  Future<void> updateFavorite(int id, bool isFavorite) {
    return _execute<void>(() async {
      final row = await _client
          .from('resep')
          .update({'favorit': isFavorite})
          .eq('id', id)
          .select('id')
          .maybeSingle();

      if (row == null) {
        throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
      }
    });
  }

  Future<void> deleteRecipe(int id) {
    return _execute<void>(() async {
      final row = await _client
          .from('resep')
          .delete()
          .eq('id', id)
          .select('id')
          .maybeSingle();

      if (row == null) {
        throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
      }
    });
  }

  Future<T> _execute<T>(Future<T> Function() operation) async {
    try {
      if (_client.auth.currentSession == null) {
        throw const RecipeFailure(
          'Sesi login tidak tersedia. Silakan masuk kembali.',
        );
      }

      return await operation();
    } on RecipeFailure {
      rethrow;
    } on PostgrestException catch (error) {
      if (kDebugMode) {
        debugPrint('[RECIPE ERROR] Code: ${error.code}');
      }

      throw RecipeFailure(
        _translateError(error),
        code: error.code,
      );
    } on AuthException catch (error) {
      if (kDebugMode) {
        debugPrint('[RECIPE AUTH ERROR] Code: ${error.code}');
      }

      throw RecipeFailure(
        'Autentikasi bermasalah. Periksa koneksi atau masuk kembali.',
        code: error.code,
      );
    } on SocketException {
      throw const RecipeFailure('Koneksi bermasalah. Periksa internet kamu.');
    } on TimeoutException {
      throw const RecipeFailure('Permintaan terlalu lama. Silakan coba lagi.');
    } on FormatException {
      throw const RecipeFailure('Format data dari server tidak valid.');
    } catch (error) {
      if (kDebugMode) {
        debugPrint('[RECIPE ERROR] ${error.runtimeType}');
      }

      throw const RecipeFailure('Terjadi kesalahan. Silakan coba lagi.');
    }
  }

  String _translateError(PostgrestException error) {
    switch (error.code) {
      case '23502':
        return 'Lengkapi seluruh data yang wajib diisi.';
      case '23503':
        return 'Data resep atau bahan terkait tidak ditemukan.';
      case '23505':
        return 'Data tersebut sudah terdaftar.';
      case '23514':
        if (error.message.toLowerCase().contains('minimal satu bahan')) {
          return 'Resep harus memiliki minimal satu bahan.';
        }
        return 'Data tidak sesuai dengan ketentuan resep atau bahan.';
      case '22023':
        return 'Periksa kembali data dan daftar bahan resep.';
      case '22003':
      case '22P02':
        return 'Nilai yang dimasukkan tidak valid.';
      case '42501':
        return 'Kamu tidak memiliki akses untuk melakukan tindakan ini.';
      case 'PGRST116':
        return 'Resep tidak ditemukan.';
      case 'PGRST301':
        return 'Sesi tidak valid. Silakan masuk kembali.';
      case 'PGRST202':
        return 'Layanan penyimpanan resep belum tersedia.';
      default:
        return 'Gagal memproses data resep. Silakan coba lagi.';
    }
  }
}
```

### Cara kerja service

| Method | Fungsi |
|---|---|
| fetchRecipes() | Daftar resep, pencarian, kategori, durasi, favorit, pagination |
| fetchRecipeById(id) | Detail resep beserta daftar bahan |
| saveRecipe(recipe) | Tambah atau edit resep dan bahan secara atomik |
| updateFavorite(id, value) | Mengubah kolom favorit secara langsung |
| deleteRecipe(id) | Menghapus resep dan bahan melalui cascade |

Seluruh akses `Supabase.instance.client` berada di service. View dan model tidak melakukan query. Session diperiksa sebelum request dan database tetap memeriksa RLS pada setiap operasi. Pemeriksaan session lokal bukan pengganti RLS.

Pencarian memakai `ilike` (case-insensitive) dan memperlakukan karakter wildcard seperti `%` dan `_` sebagai pola. Kategori dan durasi disaring di server, bukan dengan `.where()` pada hasil daftar. Pagination memakai indeks halaman mulai dari 0: halaman 0 mengambil range 0–9, halaman 1 mengambil 10–19. Urutan `created_at` dan `id` mengurangi ketidakstabilan ketika beberapa resep memiliki waktu pembuatan sama. Jika data berubah saat pagination, refresh daftar dari halaman pertama.

Daftar biasa sengaja tidak mengambil relasi bahan untuk mengurangi payload. Sebelum edit resep, ambil detail lengkap melalui `fetchRecipeById()`; jangan menyimpan model ringkasan yang belum memiliki bahan. `saveRecipe()` memanggil RPC yang sudah tersedia: `id == null` untuk tambah, ID terisi untuk edit. Jika RPC gagal, perubahan database dibatalkan. Jika koneksi terputus setelah request dikirim, cek ulang daftar sebelum mengulang simpan agar tidak membuat duplikasi.

Update favorit dan delete meminta ID yang terdampak agar operasi tanpa baris (misalnya karena RLS) tidak dilaporkan berhasil. Foto saat ini hanya direpresentasikan sebagai URL opsional; belum ada upload Storage.

## 5. Dependency injection

### `lib/app/bindings/home_binding.dart`

Ganti seluruh isi file dengan:

```dart
import 'package:get/get.dart';

import '../controllers/home_controller.dart';
import '../services/recipe_service.dart';

class HomeBinding extends Bindings {
  @override
  void dependencies() {
    Get.lazyPut<RecipeService>(() => RecipeService());
    Get.lazyPut<HomeController>(() => HomeController());
  }
}
```

RecipeService tersedia melalui `Get.find<RecipeService>()` selama route home aktif. Tidak perlu mengubah `AppBinding`, `AuthController`, `app.dart`, `main.dart`, ataupun UI yang sudah dibuat. HomeController pada commit ini masih menggunakan data lokal. Service dibuat lazy agar widget test navigasi sebelumnya tetap bisa dijalankan tanpa Supabase aktif.

## 6. Pengujian model

### `test/models/ingredient_model_test.dart`

```dart
import 'package:dapurku/app/models/ingredient_model.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('IngredientModel membaca JSON database', () {
    final model = IngredientModel.fromJson({
      'id': 1,
      'resep_id': 10,
      'nama': 'Telur',
      'jumlah': '2 butir',
      'created_at': '2026-12-13T00:00:00Z',
    });

    expect(model.id, 1);
    expect(model.recipeId, 10);
    expect(model.name, 'Telur');
    expect(model.amount, '2 butir');
    expect(model.createdAt, DateTime.utc(2026, 12, 13));
    expect(model.toJson()['resep_id'], 10);
  });

  test('Bahan baru tidak mengirim ID pada payload RPC', () {
    const model = IngredientModel(name: ' Telur ', amount: ' 2 butir ');

    expect(model.toJson().containsKey('id'), isFalse);
    expect(model.toRpcJson(), {'nama': 'Telur', 'jumlah': '2 butir'});
  });

  test('IngredientModel copyWith tidak mengubah objek awal', () {
    const original = IngredientModel(name: 'Telur', amount: '2 butir');
    final updated = original.copyWith(amount: '4 butir');

    expect(original.amount, '2 butir');
    expect(updated.amount, '4 butir');
    expect(updated.name, original.name);
  });
}
```

### `test/models/recipe_model_test.dart`

```dart
import 'package:dapurku/app/models/ingredient_model.dart';
import 'package:dapurku/app/models/recipe_model.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  Map<String, dynamic> recipeJson() => {
        'id': 10,
        'user_id': '11111111-1111-4111-8111-111111111111',
        'nama': 'Nasi Goreng Spesial',
        'kategori': 'Makan Berat',
        'waktu_menit': 20,
        'porsi': 2,
        'tingkat': 'mudah',
        'favorit': true,
        'langkah': 'Aduk hingga matang.',
        'foto_url': null,
        'created_at': '2026-12-13T00:00:00Z',
        'bahan': [
          {'id': 1, 'resep_id': 10, 'nama': 'Telur', 'jumlah': '2 butir'},
        ],
      };

  test('RecipeModel membaca resep dan relasi bahan', () {
    final model = RecipeModel.fromJson(recipeJson());

    expect(model.id, 10);
    expect(model.name, 'Nasi Goreng Spesial');
    expect(model.minutes, 20);
    expect(model.servings, 2);
    expect(model.isFavorite, isTrue);
    expect(model.difficultyLabel, 'Mudah');
    expect(model.ingredients.single.name, 'Telur');
    expect(model.ingredients.single.recipeId, model.id);
  });

  test('RecipeModel membaca daftar tanpa relasi bahan', () {
    final json = recipeJson()..remove('bahan');
    final model = RecipeModel.fromJson(json);

    expect(model.ingredients, isEmpty);
  });

  test('RecipeModel dapat diserialisasi dan dibaca kembali', () {
    final original = RecipeModel.fromJson(recipeJson());
    final restored = RecipeModel.fromJson(original.toJson());

    expect(restored.id, original.id);
    expect(restored.name, original.name);
    expect(restored.createdAt, original.createdAt);
    expect(restored.ingredients.single.amount, '2 butir');
  });

  test('RecipeModel copyWith memperbarui favorit dan mengosongkan langkah', () {
    final original = RecipeModel.fromJson(recipeJson());
    final updated = original.copyWith(isFavorite: false, clearSteps: true);

    expect(original.isFavorite, isTrue);
    expect(updated.isFavorite, isFalse);
    expect(updated.steps, isNull);
    expect(updated.name, original.name);
    expect(updated.ingredients.length, original.ingredients.length);
  });

  test('Payload RPC resep baru sesuai dengan signature database', () {
    final model = RecipeModel(
      name: ' Omelet ',
      category: 'Sarapan',
      minutes: 10,
      servings: 1,
      difficulty: 'mudah',
      ingredients: const [
        IngredientModel(name: 'Telur', amount: '2 butir'),
      ],
    );

    expect(model.toRpcParams(), {
      'p_nama': 'Omelet',
      'p_kategori': 'Sarapan',
      'p_waktu_menit': 10,
      'p_porsi': 1,
      'p_tingkat': 'mudah',
      'p_bahan': [
        {'nama': 'Telur', 'jumlah': '2 butir'},
      ],
      'p_langkah': null,
      'p_foto_url': null,
      'p_id': null,
    });
  });

  test('Payload RPC edit hanya memakai ID resep dan data yang diperlukan', () {
    final model = RecipeModel.fromJson(recipeJson());
    final payload = model.toRpcParams();

    expect(payload['p_id'], 10);
    expect(payload.containsKey('favorit'), isFalse);
    expect(payload.containsKey('user_id'), isFalse);
    expect(payload['p_bahan'], [
      {'nama': 'Telur', 'jumlah': '2 butir'},
    ]);
  });

  test('Daftar bahan model tidak dapat dimutasi langsung', () {
    final model = RecipeModel.fromJson(recipeJson());

    expect(
      () => model.ingredients.add(
        const IngredientModel(name: 'Garam', amount: '1 sdt'),
      ),
      throwsUnsupportedError,
    );
  });
}
```

Total pengujian tambahan: 10 unit test model (3 IngredientModel, 7 RecipeModel). Tiga widget test yang sudah dibuat pada commit sebelumnya tetap dipertahankan. Pengujian controller dan validasi form akan ditambahkan saat implementasinya tersedia.

## 7. Verifikasi

Periksa ruang penyimpanan terlebih dahulu karena sebelumnya build Flutter mengalami `No space left on device`.

```bash
df -h / /home /tmp
dart format lib test
flutter analyze
flutter test test/models
flutter test
flutter run
```

Target `flutter test test/models`: 10 unit test lulus. Target `flutter test`: 13 test lulus jika ketiga widget test sebelumnya masih tersedia dan lulus. Tampilan aplikasi belum berubah; login dan navigasi tetap berjalan. Tidak perlu menjalankan `flutter clean` jika tidak ada masalah cache.

Untuk verifikasi service dengan data nyata, integrasi UI akan dilakukan pada commit 06. Sebagai pemeriksaan database sebelum melanjutkan, pastikan tabel, relasi, seed, dan RPC pada commit 02 tersedia. Jalankan query berikut di SQL Editor:

```sql
select r.id, r.nama, count(b.id) as jumlah_bahan
from public.resep r
left join public.bahan b on b.resep_id = r.id
group by r.id, r.nama
order by r.id;
```

Pada database yang hanya berisi seed awal, akun demo mempunyai 10 resep dan 36 bahan. Akun baru tidak otomatis mempunyai data tersebut. Pengujian SQL Editor dengan role admin tidak membuktikan isolasi RLS; gunakan simulasi role authenticated dari commit 02 dan uji melalui aplikasi setelah service terhubung ke UI.

## 8. Update README

Tambahkan bagian berikut:

```markdown
## Recipe Models and Services

RecipeModel dan IngredientModel merepresentasikan data resep dan bahan dengan fromJson, toJson, dan copyWith. Nama kolom PostgreSQL dipetakan ke properti Dart.

RecipeService menangani daftar resep, pencarian, pagination, filter, detail relasi, penyimpanan melalui RPC simpan_resep, favorit, dan penghapusan. Seluruh query mengikuti session Supabase dan Row Level Security. Penyimpanan resep dan bahan bersifat atomik.

Dependency RecipeService dikelola melalui HomeBinding. Unit test model tersedia pada test/models/.
```

## 9. Commit

Setelah semua pengujian lokal berhasil:

```bash
git status
git add lib/app/models/ lib/app/services/recipe_service.dart lib/app/bindings/home_binding.dart test/models/ README.md
git diff --cached --stat
git diff --cached
git commit -m "feat: implement recipe models and service layer"
git push origin main
git log --oneline -5
```

## 10. Definition of Done

- [ ] RecipeModel dan IngredientModel tersedia dengan fromJson, toJson, dan copyWith.
- [ ] Nama kolom dan parameter RPC sesuai schema yang sudah dibuat.
- [ ] RecipeService tersedia dan terdaftar melalui HomeBinding.
- [ ] Query pencarian, filter, pagination, detail, save, favorit, dan delete tersedia pada service.
- [ ] 10 unit test model lulus dan widget test sebelumnya tetap lulus.
- [ ] Flutter analyze tanpa error.
- [ ] Aplikasi masih dapat login, logout, dan berpindah tab.
- [ ] README diperbarui dan commit kelima di-push.

Tidak ada perubahan schema, dependency, atau tampilan pada commit ini. Flutter SDK tidak tersedia pada lingkungan penyusunan panduan sehingga kode belum dikompilasi atau diuji terhadap Supabase milikmu; seluruh target pengujian harus diverifikasi secara lokal.

Referensi API: [Supabase select](https://supabase.com/docs/reference/dart/select), [filter](https://supabase.com/docs/reference/dart/using-filters), [order](https://supabase.com/docs/reference/dart/using-modifiers-order), [RPC](https://supabase.com/docs/reference/dart/rpc), [update](https://supabase.com/docs/reference/dart/update), [delete](https://supabase.com/docs/reference/dart/delete).
