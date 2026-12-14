# Commit 11 — Validation, Error Handling & UI Polishing

Hari ketiga, Senin, 14 Desember 2026. Lanjutan dari commit 10. Panduan ini mempertahankan CRUD, bahan dinamis, favorit, filter kategori/durasi, pagination, AuthMiddleware, desain Material 3, dan RLS. Tidak ada dependency baru, perubahan schema, atau komentar dalam kode yang disediakan.

## 1. Persiapan

Gunakan repository yang sehat. Karena sebelumnya Git lokal mengalami korupsi, pastikan hasil pemulihan menyertakan riwayat commit sampai commit 10 dan perubahan lokal yang diperlukan. Jangan menghapus repository lama, melakukan reset hard, atau membuat Git dari awal.

```bash
git status
git fsck --full
git log --oneline -12
flutter pub get
```

Jika Git masih rusak, kode di panduan ini tetap dapat dipelajari, tetapi selesaikan pemulihan sebelum membuat commit. Pastikan `.env` tetap diabaikan oleh Git. Jangan menyalin token ke README atau screenshot.

```bash
mkdir -p lib/app/utils lib/app/widgets test/utils
touch lib/app/utils/app_error_message.dart lib/app/widgets/error_message.dart test/utils/app_error_message_test.dart test/utils/recipe_payload_validation_test.dart
```

## 2. Scope

- Terjemahkan AuthException, PostgrestException, StorageException, timeout, SocketException, dan ClientException jaringan ke pesan bahasa Indonesia.
- Bedakan kegagalan DNS saat refresh token dari sesi yang benar-benar tidak valid. Tidak ada logout paksa atau retry mutasi otomatis.
- Validasi payload resep sekali lagi di service sebelum RPC, selain validasi form dan constraint database.
- Gunakan error banner Material 3 yang konsisten dengan warna tema dan live region untuk aksesibilitas.
- Pertahankan input ketika gagal menyimpan, tombol retry yang sudah ada, serta navigasi `Get.toNamed<dynamic>()`.
- Rapikan lint kurung kurawal. Targetkan 77 pengujian (60 sebelumnya + 17 baru), bukan klaim hasil pengujian aktual.

## 3. File yang dibuat dan diperbarui

Ganti isi file berikut dengan kode lengkap pada bagian masing-masing. File lainnya dipertahankan. Tidak ada perubahan pada `RecipeFeed`, `HomeController`, routing, schema SQL, atau fake service dari commit 10.

- `lib/app/utils/app_error_message.dart`
- `lib/app/services/auth_service.dart`
- `lib/app/controllers/auth_controller.dart`
- `lib/app/utils/recipe_validator.dart`
- `lib/app/services/recipe_service.dart`
- `lib/app/controllers/recipe_form_controller.dart`
- `lib/app/controllers/recipe_detail_controller.dart`
- `lib/app/widgets/error_message.dart`
- `lib/app/widgets/recipe_feed_view.dart`
- `lib/app/views/recipe/recipe_form_view.dart`
- `lib/app/views/recipe/recipe_detail_view.dart`
- `test/utils/app_error_message_test.dart`
- `test/utils/recipe_payload_validation_test.dart`

## 4. Source code

### `lib/app/utils/app_error_message.dart`

Pusat pemetaan error. Supabase Auth memakai `AuthRetryableFetchException` untuk kegagalan yang bisa dicoba lagi; error tersebut merupakan turunan `AuthException`. Storage ditangani secara defensif, walaupun foto aplikasi masih memakai URL HTTPS dan belum menggunakan upload Storage.

```dart
import 'dart:async';
import 'dart:io';

import 'package:supabase_flutter/supabase_flutter.dart';

class AppErrorMessage {
  AppErrorMessage._();

  static const network =
      'Tidak dapat terhubung ke server. Periksa koneksi internet lalu coba lagi.';
  static const timeout = 'Permintaan terlalu lama. Silakan coba lagi.';
  static const unavailable = 'Layanan sedang tidak tersedia. Silakan coba lagi nanti.';
  static const session = 'Sesi login tidak valid. Silakan masuk kembali.';
  static const unexpected = 'Terjadi kesalahan. Silakan coba lagi.';

  static String? transport(Object error) {
    if (error is TimeoutException) {
      return timeout;
    }
    if (error is SocketException || error is HttpException) {
      return network;
    }
    final message = error.toString().toLowerCase();
    if (message.contains('timed out') || message.contains('timeout')) {
      return timeout;
    }
    if (message.contains('failed host lookup') ||
        message.contains('socketexception') ||
        message.contains('clientexception') ||
        message.contains('connection refused') ||
        message.contains('connection reset') ||
        message.contains('network is unreachable') ||
        message.contains('failed to fetch')) {
      return network;
    }
    return null;
  }

  static String auth(AuthException error) {
    final code = error.code;
    final message = error.message.toLowerCase();
    if (code == 'over_email_send_rate_limit') {
      return 'Batas pengiriman email tercapai. Silakan coba lagi nanti.';
    }
    if (error.statusCode == '429' ||
        message.contains('rate limit') ||
        message.contains('too many requests')) {
      return 'Terlalu banyak percobaan. Silakan coba lagi nanti.';
    }
    final connection = transport(error);
    if (connection != null) {
      return connection;
    }
    if (error is AuthRetryableFetchException) {
      return unavailable;
    }
    final status = int.tryParse(error.statusCode ?? '');
    if (status != null && status >= 500) {
      return unavailable;
    }
    if (code == 'invalid_credentials' || message.contains('invalid login credentials')) {
      return 'Email atau password salah.';
    }
    if (code == 'email_not_confirmed' || message.contains('email not confirmed')) {
      return 'Email belum diverifikasi.';
    }
    if (code == 'user_already_exists' || code == 'email_exists' ||
        message.contains('already registered') || message.contains('already exists')) {
      return 'Email sudah terdaftar.';
    }
    if (code == 'signup_disabled' || code == 'email_provider_disabled') {
      return 'Registrasi email tidak tersedia.';
    }
    if (message.contains('password') && message.contains('at least')) {
      return 'Password tidak memenuhi panjang minimum.';
    }
    if (code == 'weak_password' || message.contains('weak password')) {
      return 'Password terlalu lemah.';
    }
    if (code == 'email_address_not_authorized') {
      return 'Alamat email tidak diizinkan untuk pengiriman verifikasi.';
    }
    if (code == 'email_address_invalid' || message.contains('invalid email')) {
      return 'Alamat email tidak valid.';
    }
    if (code == 'refresh_token_not_found' || code == 'refresh_token_already_used' ||
        code == 'session_not_found' || code == 'session_expired' ||
        code == 'bad_jwt' || error is AuthSessionMissingException ||
        error is AuthInvalidJwtException) {
      return session;
    }
    return 'Autentikasi gagal. Silakan coba lagi.';
  }

  static String database(PostgrestException error) {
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
      case 'PGRST303':
        return session;
      case 'PGRST202':
        return 'Layanan penyimpanan resep belum tersedia.';
      case '57014':
        return timeout;
      case 'PGRST000':
      case 'PGRST001':
      case 'PGRST002':
      case 'PGRST003':
        return unavailable;
      default:
        return 'Gagal memproses data resep. Silakan coba lagi.';
    }
  }

  static String storage(StorageException error) {
    final connection = transport(error);
    if (connection != null) {
      return connection;
    }
    switch (error.statusCode) {
      case '401':
        return session;
      case '403':
        return 'Kamu tidak memiliki akses ke file tersebut.';
      case '404':
        return 'File tidak ditemukan.';
      case '413':
        return 'Ukuran file terlalu besar.';
      case '429':
        return 'Terlalu banyak percobaan. Silakan coba lagi nanti.';
      default:
        final status = int.tryParse(error.statusCode ?? '');
        if (status != null && status >= 500) {
          return unavailable;
        }
        return 'Gagal mengakses file. Silakan coba lagi.';
    }
  }

  static String from(Object error) {
    if (error is AuthException) {
      return auth(error);
    }
    if (error is PostgrestException) {
      return database(error);
    }
    if (error is StorageException) {
      return storage(error);
    }
    if (error is FormatException || error is TypeError) {
      return 'Format data dari server tidak valid.';
    }
    return transport(error) ?? unexpected;
  }
}
```

### `lib/app/services/auth_service.dart`

Pertahankan signature lama agar fake auth service dan widget test tidak perlu diubah. Log hanya tipe error dan status registrasi, bukan token, password, atau respons mentah.

```dart
import 'package:flutter/foundation.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

import '../utils/app_error_message.dart';

class AuthFailure implements Exception {
  final String message;

  const AuthFailure(this.message);

  @override
  String toString() => message;
}

class AuthService {
  SupabaseClient get _client => Supabase.instance.client;

  bool get isAuthenticated => _client.auth.currentSession != null;

  String? get email => _client.auth.currentUser?.email;

  String? get userId => _client.auth.currentUser?.id;

  Stream<bool> get sessionChanges => _client.auth.onAuthStateChange.map(
        (data) => data.session != null,
      );

  Future<void> login({
    required String email,
    required String password,
  }) async {
    try {
      await _client.auth.signInWithPassword(
        email: email.trim(),
        password: password,
      );
    } catch (error) {
      if (kDebugMode) {
        debugPrint('[AUTH ERROR] ${error.runtimeType}');
      }
      throw AuthFailure(AppErrorMessage.from(error));
    }
  }

  Future<bool> register({
    required String email,
    required String password,
  }) async {
    try {
      if (kDebugMode) {
        debugPrint('[AUTH] Memulai registrasi');
      }

      final response = await _client.auth.signUp(
        email: email.trim(),
        password: password,
      );

      if (kDebugMode) {
        debugPrint('[AUTH] User created: ${response.user != null}');
        debugPrint('[AUTH] Session available: ${response.session != null}');
      }

      return response.session != null;
    } catch (error) {
      if (kDebugMode) {
        debugPrint('[AUTH ERROR] ${error.runtimeType}');
      }
      throw AuthFailure(AppErrorMessage.from(error));
    }
  }

  Future<void> logout() async {
    try {
      await _client.auth.signOut(scope: SignOutScope.local);
    } catch (error) {
      if (kDebugMode) {
        debugPrint('[AUTH ERROR] ${error.runtimeType}');
      }
      throw AuthFailure(AppErrorMessage.from(error));
    }
  }

}
```

### `lib/app/controllers/auth_controller.dart`

Error stream tidak dianggap sebagai event logout. Pesan debug identik dibatasi satu kali setiap 30 detik sampai terjadi perubahan sesi. Log internal SDK Supabase mungkin masih muncul; perbaikan ini tidak memperbaiki DNS dan tidak mematikan retry SDK.

```dart
import 'dart:async';

import 'package:flutter/foundation.dart';
import 'package:get/get.dart';

import '../routes/app_routes.dart';
import '../services/auth_service.dart';
import '../utils/app_error_message.dart';

class AuthController extends GetxController {
  final AuthService _authService;

  AuthController(this._authService);

  final isLoading = false.obs;

  StreamSubscription<bool>? _sessionSubscription;
  DateTime? _lastSessionErrorAt;
  String? _lastSessionError;

  bool get isAuthenticated => _authService.isAuthenticated;
  String get email => _authService.email ?? '';
  String? get userId => _authService.userId;

  @override
  void onReady() {
    super.onReady();

    _sessionSubscription = _authService.sessionChanges.listen(
      _handleSessionChange,
      onError: (Object error, StackTrace stackTrace) {
        final message = AppErrorMessage.from(error);
        final now = DateTime.now();
        final previous = _lastSessionErrorAt;
        if (message != _lastSessionError || previous == null ||
            now.difference(previous) >= const Duration(seconds: 30)) {
          _lastSessionError = message;
          _lastSessionErrorAt = now;
          if (kDebugMode) {
            debugPrint('[AUTH SESSION] $message');
          }
        }
      },
    );

    _handleSessionChange(_authService.isAuthenticated);
  }

  void _handleSessionChange(bool hasSession) {
    if (hasSession) {
      _lastSessionError = null;
      _lastSessionErrorAt = null;
    }
    final route = Get.currentRoute;
    final isGuestRoute = route == AppRoutes.login || route == AppRoutes.register;

    if (!hasSession &&
        !_authService.isAuthenticated &&
        !isLoading.value &&
        route.isNotEmpty &&
        !isGuestRoute) {
      Get.offAllNamed(AppRoutes.login);
    }
  }

  Future<void> login({
    required String email,
    required String password,
  }) async {
    if (isLoading.value) {
      return;
    }

    try {
      isLoading.value = true;
      await _authService.login(email: email, password: password);
      Get.offAllNamed(AppRoutes.home);
    } on AuthFailure catch (e) {
      _showError(e.message);
    } catch (e, stackTrace) {
      _logError(e, stackTrace);
      _showError('Login gagal. Periksa koneksi dan coba lagi.');
    } finally {
      isLoading.value = false;
    }
  }

  Future<void> register({
    required String email,
    required String password,
  }) async {
    if (isLoading.value) {
      return;
    }

    try {
      isLoading.value = true;

      final hasSession = await _authService.register(
        email: email,
        password: password,
      );

      if (hasSession) {
        try {
          await _authService.logout();
        } catch (e, stackTrace) {
          _logError(e, stackTrace);
          if (_authService.isAuthenticated) {
            Get.offAllNamed(AppRoutes.home);
            Get.snackbar(
              'Registrasi berhasil',
              'Akun berhasil dibuat dan sesi login masih aktif.',
              snackPosition: SnackPosition.BOTTOM,
            );
            return;
          }
        }
      }

      Get.offAllNamed(AppRoutes.login);

      Get.snackbar(
        hasSession ? 'Registrasi berhasil' : 'Verifikasi email',
        hasSession
            ? 'Akun berhasil dibuat. Silakan login.'
            : 'Verifikasi email kamu sebelum login.',
        snackPosition: SnackPosition.BOTTOM,
        duration: const Duration(seconds: 3),
      );
    } on AuthFailure catch (e) {
      _showError(e.message);
    } catch (e, stackTrace) {
      _logError(e, stackTrace);
      _showError('Registrasi gagal. Silakan coba lagi.');
    } finally {
      isLoading.value = false;
    }
  }

  Future<void> logout() async {
    if (isLoading.value) {
      return;
    }

    try {
      isLoading.value = true;
      await _authService.logout();
      Get.offAllNamed(AppRoutes.login);
    } on AuthFailure catch (e) {
      if (!_authService.isAuthenticated) {
        Get.offAllNamed(AppRoutes.login);
      } else {
        _showError(e.message);
      }
    } catch (e, stackTrace) {
      _logError(e, stackTrace);
      if (!_authService.isAuthenticated) {
        Get.offAllNamed(AppRoutes.login);
      } else {
        _showError('Logout gagal. Silakan coba lagi.');
      }
    } finally {
      isLoading.value = false;
    }
  }

  void _logError(Object error, StackTrace stackTrace) {
    if (kDebugMode) {
      debugPrint('[AUTH ERROR] ${error.runtimeType}');
      debugPrintStack(stackTrace: stackTrace);
    }
  }

  void _showError(String message) {
    Get.snackbar(
      'Terjadi kesalahan',
      message,
      snackPosition: SnackPosition.BOTTOM,
      duration: const Duration(seconds: 3),
    );
  }

  @override
  void onClose() {
    _sessionSubscription?.cancel();
    super.onClose();
  }
}
```

### `lib/app/utils/recipe_validator.dart`

Pemeriksaan input angka menggunakan digit desimal, sesuai keyboard form. `model()` memeriksa payload yang akan dikirim service tanpa mengubah schema atau model.

```dart
import '../models/recipe_model.dart';

class RecipeValidator {
  RecipeValidator._();

  static const categories = ['Sarapan', 'Makan Berat', 'Camilan', 'Minuman'];
  static const difficulties = ['mudah', 'sedang', 'sulit'];

  static String? name(String? value) {
    final length = (value ?? '').trim().runes.length;
    if (length < 3 || length > 60) {
      return 'Nama resep harus 3–60 karakter.';
    }
    return null;
  }

  static String? category(String? value) {
    return categories.contains(value) ? null : 'Pilih kategori yang valid.';
  }

  static String? difficulty(String? value) {
    return difficulties.contains(value) ? null : 'Pilih tingkat kesulitan.';
  }

  static String? minutes(String? value) {
    final text = (value ?? '').trim();
    final number = RegExp(r'^[0-9]+$').hasMatch(text) ? int.tryParse(text) : null;
    return number != null && number >= 1 && number <= 300
        ? null
        : 'Waktu harus 1–300 menit.';
  }

  static String? servings(String? value) {
    final text = (value ?? '').trim();
    final number = RegExp(r'^[0-9]+$').hasMatch(text) ? int.tryParse(text) : null;
    return number != null && number >= 1 && number <= 20
        ? null
        : 'Porsi harus 1–20.';
  }

  static String? ingredientName(String? value) {
    return (value ?? '').trim().isEmpty ? 'Nama bahan wajib diisi.' : null;
  }

  static String? ingredientAmount(String? value) {
    return (value ?? '').trim().isEmpty ? 'Jumlah bahan wajib diisi.' : null;
  }

  static String? photoUrl(String? value) {
    final text = (value ?? '').trim();
    if (text.isEmpty) {
      return null;
    }
    final uri = Uri.tryParse(text);
    if (uri == null || uri.scheme != 'https' || uri.host.isEmpty ||
        uri.userInfo.isNotEmpty || RegExp(r'\s').hasMatch(text)) {
      return 'Gunakan URL foto HTTPS yang valid.';
    }
    return null;
  }
  static String? model(RecipeModel recipe) {
    final error = name(recipe.name) ??
        category(recipe.category) ??
        minutes(recipe.minutes.toString()) ??
        servings(recipe.servings.toString()) ??
        difficulty(recipe.difficulty) ??
        photoUrl(recipe.photoUrl);
    if (error != null) {
      return error;
    }
    if (recipe.id != null && recipe.id! <= 0) {
      return 'ID resep tidak valid.';
    }
    if (recipe.ingredients.isEmpty) {
      return 'Minimal harus ada satu bahan.';
    }
    for (final item in recipe.ingredients) {
      final ingredientError = ingredientName(item.name) ?? ingredientAmount(item.amount);
      if (ingredientError != null) {
        return ingredientError;
      }
    }
    return null;
  }
}
```

### `lib/app/services/recipe_service.dart`

Signature publik tetap sama. Seluruh query, filter, pagination, dan RPC tetap berada di service. Tidak ada retry otomatis untuk insert, edit, favorit, atau delete karena hasil request yang terputus bisa saja telah tersimpan di server.

```dart
import 'package:flutter/foundation.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

import '../models/recipe_model.dart';
import '../utils/app_error_message.dart';
import '../utils/recipe_validator.dart';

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

      if (category != null && category != 'Semua' &&
          RecipeValidator.category(category) != null) {
        throw const RecipeFailure('Pilih kategori yang valid.');
      }
      if (maxMinutes != null && (maxMinutes < 1 || maxMinutes > 300)) {
        throw const RecipeFailure('Batas durasi tidak valid.');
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
      _validateId(id);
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
      final validation = RecipeValidator.model(recipe);
      if (validation != null) {
        throw RecipeFailure(validation);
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
      _validateId(id);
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
      _validateId(id);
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

  void _validateId(int id) {
    if (id <= 0) {
      throw const RecipeFailure('ID resep tidak valid.');
    }
  }

  Future<T> _execute<T>(Future<T> Function() operation) async {
    try {
      if (_client.auth.currentSession == null) {
        throw const RecipeFailure(AppErrorMessage.session);
      }
      return await operation();
    } on RecipeFailure {
      rethrow;
    } catch (error) {
      if (kDebugMode) {
        debugPrint('[RECIPE ERROR] ${error.runtimeType}');
      }
      final code = error is PostgrestException
          ? error.code
          : error is AuthException
              ? error.code
              : error is StorageException
                  ? error.statusCode
                  : null;
      throw RecipeFailure(AppErrorMessage.from(error), code: code);
    }
  }
}
```

### `lib/app/controllers/recipe_form_controller.dart`

Pertahankan draft ketika request gagal. Semua statement if memiliki kurung kurawal.

```dart
import 'dart:async';

import 'package:get/get.dart';

import '../models/ingredient_model.dart';
import '../models/recipe_model.dart';
import '../services/recipe_service.dart';
import '../utils/recipe_validator.dart';

class IngredientDraft {
  String name;
  String amount;

  IngredientDraft({this.name = '', this.amount = ''});
}

class RecipeFormController extends GetxController {
  final RecipeService _service;
  final int? recipeId;

  RecipeFormController(this._service, {this.recipeId});

  bool get isEditing => recipeId != null;

  String name = '';
  String minutes = '';
  String servings = '';
  String steps = '';
  String photoUrl = '';

  final category = 'Sarapan'.obs;
  final difficulty = 'mudah'.obs;
  final ingredients = <IngredientDraft>[IngredientDraft()].obs;
  final isLoading = false.obs;
  final isSaving = false.obs;
  final loadError = RxnString();
  final saveError = RxnString();

  RecipeModel? _original;

  @override
  void onInit() {
    super.onInit();
    if (isEditing) {
      unawaited(loadRecipe());
    }
  }

  Future<void> loadRecipe() async {
    final id = recipeId;
    if (id == null || isClosed || isLoading.value || isSaving.value) {
      return;
    }

    isLoading.value = true;
    loadError.value = null;
    saveError.value = null;

    try {
      final recipe = await _service.fetchRecipeById(id);
      if (isClosed) {
        return;
      }
      _original = recipe;
      name = recipe.name;
      category.value = recipe.category;
      minutes = recipe.minutes.toString();
      servings = recipe.servings.toString();
      difficulty.value = recipe.difficulty;
      steps = recipe.steps ?? '';
      photoUrl = recipe.photoUrl ?? '';
      ingredients.assignAll([
        for (final item in recipe.ingredients)
          IngredientDraft(name: item.name, amount: item.amount),
      ]);
      if (ingredients.isEmpty) {
        ingredients.add(IngredientDraft());
      }
    } on RecipeFailure catch (failure) {
      if (!isClosed) {
        loadError.value = failure.message;
      }
    } catch (_) {
      if (!isClosed) {
        loadError.value = 'Gagal memuat resep. Silakan coba lagi.';
      }
    } finally {
      if (!isClosed) {
        isLoading.value = false;
      }
    }
  }

  void addIngredient() {
    if (!isSaving.value) {
      ingredients.add(IngredientDraft());
    }
  }

  void removeIngredient(IngredientDraft ingredient) {
    if (!isSaving.value && ingredients.length > 1) {
      ingredients.remove(ingredient);
    }
  }

  String? validateDraft() {
    final error = RecipeValidator.name(name) ??
        RecipeValidator.category(category.value) ??
        RecipeValidator.minutes(minutes) ??
        RecipeValidator.servings(servings) ??
        RecipeValidator.difficulty(difficulty.value) ??
        RecipeValidator.photoUrl(photoUrl);
    if (error != null) {
      return error;
    }
    if (ingredients.isEmpty) {
      return 'Minimal harus ada satu bahan.';
    }

    for (final item in ingredients) {
      final error = RecipeValidator.ingredientName(item.name) ??
          RecipeValidator.ingredientAmount(item.amount);
      if (error != null) {
        return error;
      }
    }
    return null;
  }

  Future<int?> save() async {
    if (isClosed || isSaving.value || isLoading.value || loadError.value != null) {
      return null;
    }
    if (isEditing && _original == null) {
      return null;
    }
    saveError.value = validateDraft();
    if (saveError.value != null) {
      return null;
    }

    final recipe = RecipeModel(
      id: recipeId,
      userId: _original?.userId,
      name: name.trim(),
      category: category.value,
      minutes: int.parse(minutes.trim()),
      servings: int.parse(servings.trim()),
      difficulty: difficulty.value,
      isFavorite: _original?.isFavorite ?? false,
      steps: steps.trim().isEmpty ? null : steps.trim(),
      photoUrl: photoUrl.trim().isEmpty ? null : photoUrl.trim(),
      createdAt: _original?.createdAt,
      ingredients: [
        for (final item in ingredients)
          IngredientModel(name: item.name.trim(), amount: item.amount.trim()),
      ],
    );

    isSaving.value = true;
    try {
      final id = await _service.saveRecipe(recipe);
      return isClosed ? null : id;
    } on RecipeFailure catch (failure) {
      if (!isClosed) {
        saveError.value = failure.message;
      }
      return null;
    } catch (_) {
      if (!isClosed) {
        saveError.value = 'Gagal menyimpan resep. Silakan coba lagi.';
      }
      return null;
    } finally {
      if (!isClosed) {
        isSaving.value = false;
      }
    }
  }
}
```

### `lib/app/controllers/recipe_detail_controller.dart`

Pertahankan detail, edit, hapus, dan favorit. Named route tetap menggunakan dynamic.

```dart
import 'dart:async';

import 'package:get/get.dart';

import '../models/recipe_model.dart';
import '../routes/app_routes.dart';
import '../services/recipe_service.dart';

class RecipeDetailController extends GetxController {
  final RecipeService _service;
  final int recipeId;

  RecipeDetailController(this._service, {required this.recipeId});

  final recipe = Rxn<RecipeModel>();
  final isLoading = false.obs;
  final isDeleting = false.obs;
  final isEditing = false.obs;
  final isUpdatingFavorite = false.obs;
  final favoriteError = RxnString();
  final loadError = RxnString();
  final deleteError = RxnString();

  @override
  void onInit() {
    super.onInit();
    unawaited(loadRecipe());
  }

  Future<void> loadRecipe() async {
    if (isClosed || isLoading.value || isDeleting.value || isUpdatingFavorite.value) {
      return;
    }
    isLoading.value = true;
    loadError.value = null;
    deleteError.value = null;
    favoriteError.value = null;
    try {
      final result = await _service.fetchRecipeById(recipeId);
      if (!isClosed) {
        recipe.value = result;
      }
    } on RecipeFailure catch (error) {
      if (!isClosed) {
        loadError.value = error.message;
      }
    } catch (_) {
      if (!isClosed) {
        loadError.value = 'Gagal memuat resep. Silakan coba lagi.';
      }
    } finally {
      if (!isClosed) {
        isLoading.value = false;
      }
    }
  }

  Future<void> toggleFavorite() async {
    final current = recipe.value;
    if (isClosed || current == null || isLoading.value || isDeleting.value ||
        isEditing.value || isUpdatingFavorite.value || loadError.value != null) {
      return;
    }
    isUpdatingFavorite.value = true;
    favoriteError.value = null;
    try {
      final next = !current.isFavorite;
      await _service.updateFavorite(recipeId, next);
      if (!isClosed) {
        recipe.value = current.copyWith(isFavorite: next);
      }
    } on RecipeFailure catch (error) {
      if (!isClosed) {
        favoriteError.value = error.message;
      }
    } catch (_) {
      if (!isClosed) {
        favoriteError.value = 'Gagal memperbarui favorit. Silakan coba lagi.';
      }
    } finally {
      if (!isClosed) {
        isUpdatingFavorite.value = false;
      }
    }
  }

  Future<void> openEdit() async {
    if (isClosed || isEditing.value || isDeleting.value || isUpdatingFavorite.value ||
        isLoading.value || recipe.value == null || loadError.value != null) {
      return;
    }
    isEditing.value = true;
    try {
      final saved = await Get.toNamed<dynamic>(
        AppRoutes.recipeForm,
        arguments: recipeId,
      );
      if (saved == true && !isClosed) {
        await loadRecipe();
      }
    } finally {
      if (!isClosed) {
        isEditing.value = false;
      }
    }
  }

  Future<bool> deleteRecipe() async {
    if (isClosed || isDeleting.value || isLoading.value || isUpdatingFavorite.value ||
        isEditing.value || recipe.value == null || loadError.value != null) {
      return false;
    }
    isDeleting.value = true;
    deleteError.value = null;
    try {
      await _service.deleteRecipe(recipeId);
      return !isClosed;
    } on RecipeFailure catch (error) {
      if (!isClosed) {
        deleteError.value = error.message;
      }
      return false;
    } catch (_) {
      if (!isClosed) {
        deleteError.value = 'Gagal menghapus resep. Silakan coba lagi.';
      }
      return false;
    } finally {
      if (!isClosed) {
        isDeleting.value = false;
      }
    }
  }
}
```

### `lib/app/widgets/error_message.dart`

Widget baru dengan warna error dari tema, teks fleksibel, dan Semantics liveRegion.

```dart
import 'package:flutter/material.dart';

class ErrorMessage extends StatelessWidget {
  final String message;

  const ErrorMessage({super.key, required this.message});

  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;
    return Semantics(
      liveRegion: true,
      child: Container(
        width: double.infinity,
        padding: const EdgeInsets.all(14),
        decoration: BoxDecoration(
          color: colors.errorContainer,
          borderRadius: BorderRadius.circular(16),
        ),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Icon(Icons.error_outline_rounded, color: colors.onErrorContainer),
            const SizedBox(width: 10),
            Expanded(
              child: Text(
                message,
                style: TextStyle(color: colors.onErrorContainer),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

### `lib/app/widgets/recipe_feed_view.dart`

Banner dipakai untuk kegagalan favorit dan load more. Tombol Coba lagi tetap memakai operasi yang sesuai.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../controllers/recipe_feed.dart';
import '../models/recipe_model.dart';
import 'empty_state.dart';
import 'error_message.dart';
import 'recipe_card.dart';

class RecipeFeedView extends StatelessWidget {
  final RecipeFeed feed;
  final Future<void> Function() onRefresh;
  final Future<void> Function() onLoadMore;
  final String storageKey;
  final Rxn<int> updatingFavoriteId;
  final RxnString favoriteError;
  final ValueChanged<RecipeModel> onFavorite;
  final ValueChanged<int>? onEdit;
  final ValueChanged<int>? onDetail;
  final IconData emptyIcon;
  final String emptyTitle;
  final String emptyDescription;

  const RecipeFeedView({
    super.key,
    required this.feed,
    required this.onRefresh,
    required this.onLoadMore,
    required this.storageKey,
    required this.updatingFavoriteId,
    required this.favoriteError,
    required this.onFavorite,
    this.onEdit,
    this.onDetail,
    required this.emptyIcon,
    required this.emptyTitle,
    required this.emptyDescription,
  });

  @override
  Widget build(BuildContext context) {
    return RefreshIndicator(
      onRefresh: onRefresh,
      child: Obx(() {
        final recipes = feed.items.toList();
        final loading = feed.isLoading.value;
        final loadingMore = feed.isLoadingMore.value;
        final hasMore = feed.hasMore.value;
        final error = feed.error.value;
        final activeId = updatingFavoriteId.value;
        final actionError = favoriteError.value;
        final children = <Widget>[];

        if (actionError != null) {
          children.add(
            Padding(
              padding: const EdgeInsets.only(bottom: 12),
              child: ErrorMessage(message: actionError),
            ),
          );
        }

        if (loading) {
          children.add(
            const Padding(
              padding: EdgeInsets.symmetric(vertical: 72),
              child: Center(child: CircularProgressIndicator()),
            ),
          );
        } else if (recipes.isEmpty) {
          children.add(
            EmptyState(
              icon: error == null ? emptyIcon : Icons.cloud_off_outlined,
              title: error == null ? emptyTitle : 'Gagal memuat resep',
              description: error ?? emptyDescription,
            ),
          );

          if (error != null) {
            children.add(
              Center(
                child: FilledButton.tonalIcon(
                  onPressed: onRefresh,
                  icon: const Icon(Icons.refresh_rounded),
                  label: const Text('Coba lagi'),
                ),
              ),
            );
          }
        } else {
          for (final recipe in recipes) {
            children.add(
              RecipeCard(
                key: ValueKey(recipe.id),
                name: recipe.name,
                minutes: recipe.minutes,
                servings: recipe.servings,
                difficulty: recipe.difficultyLabel,
                isFavorite: recipe.isFavorite,
                imageUrl: recipe.photoUrl,
                isFavoriteLoading: activeId != null && activeId == recipe.id,
                onFavoritePressed: recipe.id == null || activeId != null
                    ? null
                    : () => onFavorite(recipe),
                onTap: recipe.id == null || onDetail == null || activeId != null
                    ? null
                    : () => onDetail!(recipe.id!),
                onEditPressed: recipe.id == null || onEdit == null || activeId != null
                    ? null
                    : () => onEdit!(recipe.id!),
              ),
            );
          }

          if (loadingMore) {
            children.add(
              const Padding(
                padding: EdgeInsets.all(16),
                child: Center(child: CircularProgressIndicator()),
              ),
            );
          } else if (error != null) {
            children.add(
              Padding(
                padding: const EdgeInsets.symmetric(vertical: 12),
                child: Column(
                  children: [
                    ErrorMessage(message: error),
                    const SizedBox(height: 8),
                    FilledButton.tonalIcon(
                      onPressed: onLoadMore,
                      icon: const Icon(Icons.refresh_rounded),
                      label: const Text('Coba lagi'),
                    ),
                  ],
                ),
              ),
            );
          } else if (hasMore) {
            children.add(
              Center(
                child: OutlinedButton(
                  onPressed: onLoadMore,
                  child: const Text('Muat lebih banyak'),
                ),
              ),
            );
          }
        }

        return ListView.builder(
          key: PageStorageKey(storageKey),
          primary: false,
          physics: const AlwaysScrollableScrollPhysics(),
          keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag,
          padding: const EdgeInsets.fromLTRB(16, 4, 16, 88),
          itemCount: children.length,
          itemBuilder: (context, index) => children[index],
        );
      }),
    );
  }
}
```

### `lib/app/views/recipe/recipe_form_view.dart`

Banner kegagalan simpan dan perlindungan validasi ketika FormState tidak tersedia. Key dan field sebelumnya tetap dipertahankan.

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:get/get.dart';

import '../../controllers/recipe_form_controller.dart';
import '../../themes/app_colors.dart';
import '../../utils/recipe_validator.dart';
import '../../widgets/empty_state.dart';
import '../../widgets/error_message.dart';

class RecipeFormView extends GetView<RecipeFormController> {
  const RecipeFormView({super.key});

  @override
  Widget build(BuildContext context) {
    return Obx(() {
      final loading = controller.isLoading.value;
      final saving = controller.isSaving.value;
      final error = controller.loadError.value;

      return PopScope(
        canPop: !saving,
        child: Scaffold(
          appBar: AppBar(
            title: Text(controller.isEditing ? 'Edit resep' : 'Tambah resep'),
            leading: IconButton(
              tooltip: 'Kembali',
              onPressed: saving ? null : () => Navigator.of(context).maybePop(),
              icon: const Icon(Icons.arrow_back_rounded),
            ),
          ),
          body: SafeArea(
            child: loading
                ? const Center(child: CircularProgressIndicator())
                : error != null
                    ? Center(
                        child: SingleChildScrollView(
                          padding: const EdgeInsets.all(20),
                          child: Column(
                            mainAxisSize: MainAxisSize.min,
                            children: [
                              EmptyState(
                                icon: Icons.cloud_off_outlined,
                                title: 'Gagal memuat resep',
                                description: error,
                              ),
                              FilledButton.tonalIcon(
                                onPressed: controller.loadRecipe,
                                icon: const Icon(Icons.refresh_rounded),
                                label: const Text('Coba lagi'),
                              ),
                            ],
                          ),
                        ),
                      )
                    : _RecipeFields(controller: controller),
          ),
        ),
      );
    });
  }
}

class _RecipeFields extends StatefulWidget {
  final RecipeFormController controller;

  const _RecipeFields({required this.controller});

  @override
  State<_RecipeFields> createState() => _RecipeFieldsState();
}

class _RecipeFieldsState extends State<_RecipeFields> {
  final _formKey = GlobalKey<FormState>();
  RecipeFormController get controller => widget.controller;

  Future<void> _submit() async {
    if (controller.isSaving.value) {
      return;
    }
    FocusScope.of(context).unfocus();
    if (!(_formKey.currentState?.validate() ?? false)) {
      return;
    }
    final id = await controller.save();
    if (!mounted || id == null) {
      return;
    }
    if (ModalRoute.of(context)?.isCurrent == true) {
      Navigator.of(context).pop(true);
    }
  }

  Widget _heading(String title, String description) {
    final theme = Theme.of(context);
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text(title, style: theme.textTheme.titleLarge?.copyWith(fontWeight: FontWeight.w600)),
        const SizedBox(height: 4),
        Text(description, style: theme.textTheme.bodySmall?.copyWith(color: AppColors.onSurfaceVariant)),
      ],
    );
  }

  Widget _field({
    required String keyName,
    required String label,
    required String value,
    required ValueChanged<String> onChanged,
    required bool enabled,
    String? hint,
    String? Function(String?)? validator,
    TextInputType? keyboardType,
    List<TextInputFormatter>? inputFormatters,
    int maxLines = 1,
  }) {
    return TextFormField(
      key: ValueKey(keyName),
      initialValue: value,
      enabled: enabled,
      onChanged: onChanged,
      validator: validator,
      keyboardType: keyboardType,
      inputFormatters: inputFormatters,
      maxLines: maxLines,
      textInputAction: maxLines == 1 ? TextInputAction.next : TextInputAction.newline,
      decoration: InputDecoration(labelText: label, hintText: hint),
    );
  }

  Widget _ingredientRow(IngredientDraft item, int index, bool saving, bool canRemove) {
    return Container(
      key: ObjectKey(item),
      margin: const EdgeInsets.only(bottom: 12),
      padding: const EdgeInsets.all(12),
      decoration: BoxDecoration(
        color: AppColors.surfaceVariant,
        borderRadius: BorderRadius.circular(16),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Row(
            children: [
              Text('Bahan ${index + 1}', style: Theme.of(context).textTheme.titleSmall),
              const Spacer(),
              IconButton(
                tooltip: 'Hapus bahan ${index + 1}',
                onPressed: saving || !canRemove ? null : () => controller.removeIngredient(item),
                icon: const Icon(Icons.close_rounded),
              ),
            ],
          ),
          _field(
            keyName: 'ingredient-name-$index',
            label: 'Nama bahan',
            hint: 'Contoh: Telur',
            value: item.name,
            enabled: !saving,
            onChanged: (value) => item.name = value,
            validator: RecipeValidator.ingredientName,
          ),
          const SizedBox(height: 10),
          _field(
            keyName: 'ingredient-amount-$index',
            label: 'Jumlah dan satuan',
            hint: 'Contoh: 2 butir',
            value: item.amount,
            enabled: !saving,
            onChanged: (value) => item.amount = value,
            validator: RecipeValidator.ingredientAmount,
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Obx(() {
      final saving = controller.isSaving.value;
      final category = controller.category.value;
      final difficulty = controller.difficulty.value;
      final ingredients = controller.ingredients.toList();
      final error = controller.saveError.value;

      return Form(
        key: _formKey,
        autovalidateMode: AutovalidateMode.onUserInteraction,
        child: SingleChildScrollView(
          keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag,
          padding: const EdgeInsets.fromLTRB(20, 12, 20, 24),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
            _heading('Informasi resep', 'Lengkapi informasi masakanmu.'),
            const SizedBox(height: 16),
            _field(
              keyName: 'recipe-name',
              label: 'Nama resep',
              hint: 'Contoh: Nasi goreng',
              value: controller.name,
              enabled: !saving,
              onChanged: (value) => controller.name = value,
              validator: RecipeValidator.name,
            ),
            const SizedBox(height: 16),
            InputDecorator(
              decoration: const InputDecoration(labelText: 'Kategori'),
              child: DropdownButtonHideUnderline(
                child: DropdownButton<String>(
                  value: category,
                  isDense: true,
                  isExpanded: true,
                  items: [
                    for (final item in RecipeValidator.categories)
                      DropdownMenuItem(value: item, child: Text(item)),
                  ],
                  onChanged: saving ? null : (value) {
                    if (value != null) {
                      controller.category.value = value;
                    }
                  },
                ),
              ),
            ),
            const SizedBox(height: 16),
            Row(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Expanded(
                  child: _field(
                    keyName: 'recipe-minutes',
                    label: 'Waktu (menit)',
                    value: controller.minutes,
                    enabled: !saving,
                    onChanged: (value) => controller.minutes = value,
                    validator: RecipeValidator.minutes,
                    keyboardType: TextInputType.number,
                    inputFormatters: [FilteringTextInputFormatter.digitsOnly],
                  ),
                ),
                const SizedBox(width: 12),
                Expanded(
                  child: _field(
                    keyName: 'recipe-servings',
                    label: 'Porsi',
                    value: controller.servings,
                    enabled: !saving,
                    onChanged: (value) => controller.servings = value,
                    validator: RecipeValidator.servings,
                    keyboardType: TextInputType.number,
                    inputFormatters: [FilteringTextInputFormatter.digitsOnly],
                  ),
                ),
              ],
            ),
            const SizedBox(height: 18),
            Text('Tingkat kesulitan', style: Theme.of(context).textTheme.titleSmall),
            const SizedBox(height: 8),
            Wrap(
              spacing: 8,
              runSpacing: 8,
              children: [
                for (final item in RecipeValidator.difficulties)
                  ChoiceChip(
                    label: Text(item[0].toUpperCase() + item.substring(1)),
                    selected: difficulty == item,
                    showCheckmark: false,
                    selectedColor: AppColors.primaryContainer,
                    shape: const StadiumBorder(),
                    onSelected: saving ? null : (_) => controller.difficulty.value = item,
                  ),
              ],
            ),
            const SizedBox(height: 16),
            _field(
              keyName: 'recipe-photo',
              label: 'URL foto (opsional)',
              hint: 'https://...',
              value: controller.photoUrl,
              enabled: !saving,
              onChanged: (value) => controller.photoUrl = value,
              validator: RecipeValidator.photoUrl,
              keyboardType: TextInputType.url,
            ),
            const SizedBox(height: 28),
            _heading('Bahan masakan', 'Tambahkan minimal satu bahan beserta jumlahnya.'),
            const SizedBox(height: 14),
            for (var index = 0; index < ingredients.length; index++)
              _ingredientRow(ingredients[index], index, saving, ingredients.length > 1),
            OutlinedButton.icon(
              onPressed: saving ? null : controller.addIngredient,
              icon: const Icon(Icons.add_rounded),
              label: const Text('Tambah bahan'),
            ),
            const SizedBox(height: 28),
            _heading('Langkah memasak', 'Tuliskan cara membuat masakan jika diperlukan.'),
            const SizedBox(height: 14),
            _field(
              keyName: 'recipe-steps',
              label: 'Cara memasak (opsional)',
              hint: '1. Siapkan bahan...\n2. Masak hingga matang...',
              value: controller.steps,
              enabled: !saving,
              onChanged: (value) => controller.steps = value,
              maxLines: 5,
              keyboardType: TextInputType.multiline,
            ),
            const SizedBox(height: 24),
            if (error != null) ...[
              ErrorMessage(message: error),
              const SizedBox(height: 12),
            ],
            FilledButton(
              onPressed: saving ? null : _submit,
              style: FilledButton.styleFrom(minimumSize: const Size.fromHeight(52)),
              child: saving
                  ? const SizedBox(
                      width: 22,
                      height: 22,
                      child: CircularProgressIndicator(strokeWidth: 2),
                    )
                  : const Text('Simpan resep'),
            ),
            ],
          ),
        ),
      );
    });
  }
}
```

### `lib/app/views/recipe/recipe_detail_view.dart`

Banner favorit dan hapus memakai widget yang sama. Key pengujian tetap dipertahankan.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/recipe_detail_controller.dart';
import '../../models/recipe_model.dart';
import '../../themes/app_colors.dart';
import '../../widgets/empty_state.dart';
import '../../widgets/error_message.dart';

class RecipeDetailView extends GetView<RecipeDetailController> {
  const RecipeDetailView({super.key});

  Future<void> _confirmDelete(BuildContext context, RecipeModel recipe) async {
    if (controller.isDeleting.value || controller.isEditing.value || controller.isUpdatingFavorite.value) {
      return;
    }
    final confirmed = await showDialog<bool>(
      context: context,
      builder: (dialogContext) => AlertDialog(
        icon: const Icon(Icons.delete_outline_rounded, color: AppColors.error),
        title: const Text('Hapus resep?'),
        content: Text('Resep ${recipe.name} beserta seluruh bahannya akan dihapus. Tindakan ini tidak dapat dibatalkan.'),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(dialogContext).pop(false),
            child: const Text('Batal'),
          ),
          FilledButton(
            style: FilledButton.styleFrom(backgroundColor: AppColors.error, foregroundColor: Colors.white),
            onPressed: () => Navigator.of(dialogContext).pop(true),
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
      Navigator.of(context).pop(true);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Obx(() {
      final recipe = controller.recipe.value;
      final loading = controller.isLoading.value;
      final deleting = controller.isDeleting.value;
      final editing = controller.isEditing.value;
      final updatingFavorite = controller.isUpdatingFavorite.value;
      final favoriteError = controller.favoriteError.value;
      final error = controller.loadError.value;
      final deleteError = controller.deleteError.value;
      final ready = !loading && error == null;
      final busy = loading || deleting || editing || updatingFavorite;

      return PopScope(
        canPop: !deleting && !updatingFavorite,
        child: Scaffold(
          appBar: AppBar(
            leading: IconButton(
              tooltip: 'Kembali',
              onPressed: deleting || updatingFavorite ? null : () => Navigator.of(context).maybePop(),
              icon: const Icon(Icons.arrow_back_rounded),
            ),
            title: const Text('Detail resep'),
            actions: [
              if (ready && recipe != null)
                Padding(
                  padding: const EdgeInsets.only(right: 12),
                  child: IconButton(
                    tooltip: updatingFavorite
                        ? 'Memperbarui favorit'
                        : (recipe.isFavorite ? 'Hapus dari favorit' : 'Tambahkan ke favorit'),
                    onPressed: busy ? null : controller.toggleFavorite,
                    icon: updatingFavorite
                        ? const SizedBox(width: 20, height: 20, child: CircularProgressIndicator(strokeWidth: 2))
                        : Icon(
                            recipe.isFavorite ? Icons.favorite_rounded : Icons.favorite_border_rounded,
                            color: recipe.isFavorite ? AppColors.primary : AppColors.onSurfaceVariant,
                          ),
                  ),
                ),
            ],
          ),
          body: SafeArea(
            bottom: false,
            child: loading
                ? const Center(child: CircularProgressIndicator())
                : !ready || recipe == null
                    ? Center(
                        child: SingleChildScrollView(
                          padding: const EdgeInsets.all(20),
                          child: Column(
                            mainAxisSize: MainAxisSize.min,
                            children: [
                              EmptyState(
                                icon: Icons.cloud_off_outlined,
                                title: 'Gagal memuat resep',
                                description: error ?? 'Resep tidak ditemukan.',
                              ),
                              FilledButton.tonalIcon(
                                onPressed: busy ? null : controller.loadRecipe,
                                icon: const Icon(Icons.refresh_rounded),
                                label: const Text('Coba lagi'),
                              ),
                            ],
                          ),
                        ),
                      )
                    : _RecipeContent(recipe: recipe, deleteError: deleteError, favoriteError: favoriteError, onRefresh: controller.loadRecipe),
          ),
          bottomNavigationBar: ready && recipe != null
              ? SafeArea(
                  top: false,
                  child: Padding(
                    padding: const EdgeInsets.fromLTRB(16, 12, 16, 16),
                    child: Row(
                      children: [
                        Expanded(
                          child: FilledButton.icon(
                            onPressed: busy ? null : controller.openEdit,
                            icon: const Icon(Icons.edit_outlined),
                            label: const Text('Edit resep'),
                          ),
                        ),
                        const SizedBox(width: 12),
                        OutlinedButton.icon(
                          onPressed: busy ? null : () => _confirmDelete(context, recipe),
                          style: OutlinedButton.styleFrom(
                            foregroundColor: AppColors.error,
                            side: const BorderSide(color: AppColors.error),
                          ),
                          icon: deleting
                              ? const SizedBox(width: 18, height: 18, child: CircularProgressIndicator(strokeWidth: 2))
                              : const Icon(Icons.delete_outline_rounded),
                          label: Text(deleting ? 'Menghapus...' : 'Hapus resep'),
                        ),
                      ],
                    ),
                  ),
                )
              : null,
        ),
      );
    });
  }
}

class _RecipeContent extends StatelessWidget {
  final RecipeModel recipe;
  final String? deleteError;
  final String? favoriteError;
  final Future<void> Function() onRefresh;

  const _RecipeContent({required this.recipe, required this.deleteError, required this.favoriteError, required this.onRefresh});

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    final steps = recipe.steps?.trim();

    return RefreshIndicator(
      onRefresh: onRefresh,
      child: ListView(
        physics: const AlwaysScrollableScrollPhysics(),
        padding: const EdgeInsets.fromLTRB(16, 8, 16, 24),
        children: [
          if (favoriteError != null) ...[
            ErrorMessage(
              key: const ValueKey('favorite-error'),
              message: favoriteError!,
            ),
            const SizedBox(height: 16),
          ],
          if (deleteError != null) ...[
            ErrorMessage(
              key: const ValueKey('delete-error'),
              message: deleteError!,
            ),
            const SizedBox(height: 16),
          ],
          ClipRRect(
            borderRadius: BorderRadius.circular(24),
            child: ConstrainedBox(
              constraints: const BoxConstraints(maxHeight: 280),
              child: AspectRatio(aspectRatio: 16 / 10, child: _RecipePhoto(url: recipe.photoUrl)),
            ),
          ),
          const SizedBox(height: 20),
          Align(
            alignment: Alignment.centerLeft,
            child: Container(
              padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 7),
              decoration: BoxDecoration(color: AppColors.primaryContainer, borderRadius: BorderRadius.circular(30)),
              child: Text(recipe.category, style: theme.textTheme.labelMedium?.copyWith(color: AppColors.onPrimaryContainer)),
            ),
          ),
          const SizedBox(height: 12),
          Text(recipe.name, style: theme.textTheme.headlineMedium?.copyWith(fontWeight: FontWeight.w700)),
          const SizedBox(height: 20),
          Row(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Expanded(child: _DetailMetric(icon: Icons.schedule_rounded, value: '${recipe.minutes} menit', label: 'Waktu')),
              const SizedBox(width: 8),
              Expanded(child: _DetailMetric(icon: Icons.people_outline_rounded, value: '${recipe.servings} porsi', label: 'Porsi')),
              const SizedBox(width: 8),
              Expanded(child: _DetailMetric(icon: Icons.bar_chart_rounded, value: recipe.difficultyLabel, label: 'Tingkat')),
            ],
          ),
          const SizedBox(height: 28),
          Text('Bahan masakan', style: theme.textTheme.titleLarge?.copyWith(fontWeight: FontWeight.w600)),
          const SizedBox(height: 6),
          Text('${recipe.ingredients.length} bahan', style: theme.textTheme.bodyMedium?.copyWith(color: AppColors.onSurfaceVariant)),
          const SizedBox(height: 12),
          if (recipe.ingredients.isEmpty)
            const Text('Belum ada bahan yang tercatat.')
          else
            Container(
              decoration: BoxDecoration(color: AppColors.surfaceVariant, borderRadius: BorderRadius.circular(20)),
              child: Column(
                children: [
                  for (var i = 0; i < recipe.ingredients.length; i++) ...[
                    if (i > 0) const Divider(indent: 16, endIndent: 16),
                    Padding(
                      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 14),
                      child: Row(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          const Icon(Icons.circle, size: 10, color: AppColors.primary),
                          const SizedBox(width: 10),
                          Expanded(child: Text(recipe.ingredients[i].name, style: theme.textTheme.bodyLarge)),
                          const SizedBox(width: 12),
                          Flexible(child: Text(recipe.ingredients[i].amount, textAlign: TextAlign.end, style: theme.textTheme.bodyMedium?.copyWith(color: AppColors.onSurfaceVariant))),
                        ],
                      ),
                    ),
                  ],
                ],
              ),
            ),
          const SizedBox(height: 28),
          Text('Langkah memasak', style: theme.textTheme.titleLarge?.copyWith(fontWeight: FontWeight.w600)),
          const SizedBox(height: 12),
          Text(
            steps == null || steps.isEmpty ? 'Belum ada langkah memasak.' : steps,
            style: theme.textTheme.bodyLarge?.copyWith(height: 1.6),
          ),
        ],
      ),
    );
  }
}

class _DetailMetric extends StatelessWidget {
  final IconData icon;
  final String value;
  final String label;

  const _DetailMetric({required this.icon, required this.value, required this.label});

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 14),
      decoration: BoxDecoration(color: AppColors.secondaryContainer, borderRadius: BorderRadius.circular(18)),
      child: Column(
        children: [
          Icon(icon, color: AppColors.primary),
          const SizedBox(height: 8),
          Text(value, textAlign: TextAlign.center, style: theme.textTheme.titleSmall?.copyWith(fontWeight: FontWeight.w600)),
          const SizedBox(height: 4),
          Text(label, textAlign: TextAlign.center, style: theme.textTheme.bodySmall?.copyWith(color: AppColors.onSurfaceVariant)),
        ],
      ),
    );
  }
}

class _RecipePhoto extends StatelessWidget {
  final String? url;

  const _RecipePhoto({this.url});

  Widget _placeholder() {
    return const ColoredBox(
      color: AppColors.primaryContainer,
      child: Center(child: Icon(Icons.restaurant_menu_rounded, size: 64, color: AppColors.primary)),
    );
  }

  @override
  Widget build(BuildContext context) {
    final uri = Uri.tryParse(url?.trim() ?? '');
    if (uri == null || uri.scheme != 'https' || uri.host.isEmpty) {
      return _placeholder();
    }
    return Image.network(
      uri.toString(),
      fit: BoxFit.cover,
      loadingBuilder: (context, child, progress) => progress == null ? child : _placeholder(),
      errorBuilder: (context, error, stackTrace) => _placeholder(),
    );
  }
}
```

### `test/utils/app_error_message_test.dart`

11 unit test pemetaan error. Tidak membutuhkan koneksi atau Supabase project.

```dart
import 'dart:async';
import 'dart:io';

import 'package:dapurku/app/utils/app_error_message.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

void main() {
  test('DNS gagal ketika refresh token menghasilkan pesan jaringan', () {
    final error = AuthRetryableFetchException(
      message: 'ClientException with SocketException: Failed host lookup',
    );
    expect(AppErrorMessage.from(error), AppErrorMessage.network);
  });

  test('SocketException menghasilkan pesan jaringan', () {
    expect(AppErrorMessage.from(const SocketException('Offline')), AppErrorMessage.network);
  });

  test('Timeout menghasilkan pesan tersendiri', () {
    expect(AppErrorMessage.from(TimeoutException('Timeout')), AppErrorMessage.timeout);
  });

  test('Auth server 503 berbeda dari sesi tidak valid', () {
    final error = AuthRetryableFetchException(message: 'Service unavailable', statusCode: '503');
    expect(AppErrorMessage.from(error), AppErrorMessage.unavailable);
  });

  test('Refresh token tidak valid memerlukan login kembali', () {
    final error = AuthException('Invalid refresh token', code: 'refresh_token_not_found');
    expect(AppErrorMessage.from(error), AppErrorMessage.session);
  });

  test('Kredensial salah tidak dianggap gangguan jaringan', () {
    final error = AuthException('Invalid login credentials', code: 'invalid_credentials');
    expect(AppErrorMessage.from(error), 'Email atau password salah.');
  });

  test('Rate limit email tetap ditangani', () {
    final error = AuthException('Too many requests', statusCode: '429', code: 'over_email_send_rate_limit');
    expect(AppErrorMessage.from(error), 'Batas pengiriman email tercapai. Silakan coba lagi nanti.');
  });

  test('RLS menghasilkan pesan akses ditolak', () {
    final error = PostgrestException(message: 'permission denied', code: '42501');
    expect(AppErrorMessage.from(error), 'Kamu tidak memiliki akses untuk melakukan tindakan ini.');
  });

  test('Constraint database menghasilkan pesan validasi', () {
    final error = PostgrestException(message: 'check violation', code: '23514');
    expect(AppErrorMessage.from(error), 'Data tidak sesuai dengan ketentuan resep atau bahan.');
  });

  test('Storage 403 menghasilkan pesan akses file', () {
    final error = StorageException('Forbidden', statusCode: '403');
    expect(AppErrorMessage.from(error), 'Kamu tidak memiliki akses ke file tersebut.');
  });

  test('Format data tidak valid tidak membocorkan respons mentah', () {
    expect(AppErrorMessage.from(const FormatException('raw response')), 'Format data dari server tidak valid.');
  });
}
```

### `test/utils/recipe_payload_validation_test.dart`

6 unit test validasi payload. Pengujian lama tetap digunakan.

```dart
import 'package:dapurku/app/models/ingredient_model.dart';
import 'package:dapurku/app/models/recipe_model.dart';
import 'package:dapurku/app/utils/recipe_validator.dart';
import 'package:flutter_test/flutter_test.dart';

RecipeModel validRecipe() => RecipeModel(
  name: 'Nasi telur',
  category: 'Sarapan',
  minutes: 15,
  servings: 2,
  difficulty: 'mudah',
  ingredients: [IngredientModel(name: 'Telur', amount: '2 butir')],
);

void main() {
  test('Model resep valid lolos pemeriksaan payload', () {
    expect(RecipeValidator.model(validRecipe()), isNull);
  });

  test('Payload tanpa bahan ditolak', () {
    expect(RecipeValidator.model(validRecipe().copyWith(ingredients: [])), isNotNull);
  });

  test('Payload dengan jumlah bahan kosong ditolak', () {
    final recipe = validRecipe().copyWith(
      ingredients: [IngredientModel(name: 'Telur', amount: ' ')],
    );
    expect(RecipeValidator.model(recipe), isNotNull);
  });

  test('Durasi dan porsi model harus sesuai batas database', () {
    expect(RecipeValidator.model(validRecipe().copyWith(minutes: 301)), isNotNull);
    expect(RecipeValidator.model(validRecipe().copyWith(servings: 21)), isNotNull);
  });

  test('Input numerik harus berupa digit desimal', () {
    expect(RecipeValidator.minutes('0x10'), isNotNull);
    expect(RecipeValidator.minutes('+15'), isNotNull);
    expect(RecipeValidator.servings('2.5'), isNotNull);
    expect(RecipeValidator.minutes(' 15 '), isNull);
  });

  test('Kategori dan tingkat model harus sesuai pilihan', () {
    expect(RecipeValidator.model(validRecipe().copyWith(category: 'Semua')), isNotNull);
    expect(RecipeValidator.model(validRecipe().copyWith(difficulty: 'Mudah')), isNotNull);
  });
}
```

## 5. Rapikan seluruh lint dan jalankan pengujian

Jalankan perbaikan lint juga pada file lama yang tidak diganti. Collection-if pada daftar widget berbeda dari statement if, jadi tidak perlu diberi kurung kurawal secara manual.

```bash
dart fix --dry-run --code=curly_braces_in_flow_control_structures
dart fix --apply --code=curly_braces_in_flow_control_structures
dart format lib test
flutter analyze
flutter test test/utils/app_error_message_test.dart
flutter test test/utils/recipe_payload_validation_test.dart
flutter test
flutter run
```

Target: `No issues found!` dan 77 test lulus jika 60 test sebelumnya tersedia. Jumlah aktual mengikuti test yang ada pada project. Jangan menonaktifkan lint. Jika ada kegagalan, periksa log dan jangan membuat commit sebelum diperbaiki.

### Pengujian manual

| Skenario | Hasil yang diharapkan |
|---|---|
| Login dengan password salah | Pesan email atau password salah |
| Mode pesawat saat daftar dimuat | Pesan jaringan atau timeout dan tombol Coba lagi setelah request gagal |
| Internet dipulihkan lalu retry | Daftar dimuat kembali, filter tetap aktif |
| Token kedaluwarsa saat jaringan terputus | Kegagalan jaringan/layanan, bukan logout paksa oleh controller |
| Sesi benar-benar dihapus oleh SDK | Middleware/controller mengarahkan ke login |
| Nama 2 karakter atau 61 karakter | Form menolak |
| Durasi 0/301, porsi 0/21 | Form menolak |
| Bahan kosong | Form atau service menolak |
| Gagal simpan saat offline | Input tetap ada, error banner tampil, tombol simpan aktif kembali setelah request selesai |
| Foto URL tidak valid | Validasi menolak |
| Foto URL valid tetapi tidak bisa diunduh | Placeholder tetap ditampilkan |
| Gagal mengubah favorit | Status lama tetap tampil dan pengguna dapat mencoba lagi |
| Gagal hapus | Detail tetap terbuka dan error banner tampil |
| Buka/edit resep dan filter setelah jaringan pulih | CRUD, favorit, pagination, dan filter tetap berjalan |

Jika jaringan putus ketika menyimpan resep baru, server mungkin telah menerima request sebelum respons hilang. Periksa daftar setelah koneksi pulih sebelum mengulangi simpan agar tidak terjadi duplikasi. Unit test mapper tidak membuktikan bahwa refresh token real atau RLS telah berfungsi; pengujian integrasi tetap harus dilakukan terhadap project Supabase.

### Diagnosis DNS

Jika muncul `Failed host lookup`, periksa domain sesuai `SUPABASE_URL` pada `.env`, status project dan DNS perangkat. Contoh Ubuntu (ganti domain sesuai project):

```bash
nslookup huhiwcpstuzubvbwgbrj.supabase.co
curl -I --connect-timeout 10 https://huhiwcpstuzubvbwgbrj.supabase.co
```

Jika Ubuntu berhasil tetapi emulator gagal, periksa jaringan emulator. Perubahan kode ini hanya memperbaiki penanganan error; tidak memperbaiki konfigurasi DNS atau koneksi fisik.

## 6. README dan screenshot

Tambahkan bagian berikut ke README yang sudah ada; jangan menimpa identitas dan setup sebelumnya.

```markdown
## Validation and Error Handling

- Validasi form dan payload sebelum RPC, dilengkapi constraint PostgreSQL.
- Pesan kesalahan berbahasa Indonesia untuk autentikasi, jaringan, timeout, database, dan Storage.
- Kegagalan sementara refresh token tidak memicu logout paksa dari controller.
- Input resep dipertahankan ketika penyimpanan gagal.
- Error banner Material 3 dan aksi coba lagi untuk kegagalan pemuatan data.
- Pengujian unit untuk validasi payload dan pemetaan error.
```

Simpan screenshot aktual bila diperlukan, misalnya `screenshots/form-validation.png` dan `screenshots/network-error.png`. Jangan membuat screenshot atau hasil tes fiktif. Pastikan enam screenshot aplikasi utama dan screenshot Supabase yang diwajibkan tetap tersedia untuk finalisasi.

## 7. Commit

Setelah pengujian berhasil dan Git sehat:

```bash
git status
git diff --check
git check-ignore .env
git add lib/ test/ README.md screenshots/
git diff --cached --stat
git commit -m "fix: improve validation and application error handling"
git push origin main
```

## 8. Definition of Done

- [ ] Error DNS dan refresh token sementara dibedakan dari error sesi tidak valid.
- [ ] Error Auth, PostgREST, Storage, dan jaringan menggunakan pesan Indonesia.
- [ ] Payload resep divalidasi sebelum RPC.
- [ ] Error banner konsisten dan dapat dibaca.
- [ ] Form mempertahankan data ketika gagal simpan.
- [ ] F1, F2, F3 tetap berjalan.
- [ ] Flutter analyze tanpa issues dan seluruh test lulus.
- [ ] Repository Git sehat, `.env` tidak di-track, commit berhasil di-push.

Referensi API: [AuthRetryableFetchException](https://pub.dev/documentation/gotrue/latest/gotrue/AuthRetryableFetchException-class.html), [AuthException](https://pub.dev/documentation/gotrue/latest/gotrue/AuthException-class.html), [StorageException](https://pub.dev/documentation/storage_client/latest/storage_client/StorageException-class.html).

Catatan verifikasi: source code disusun dari file Markdown commit 03, 05, 07 revisi, 09, dan 10. Pemeriksaan statis dilakukan terhadap struktur serta signature; Flutter SDK tidak tersedia di lingkungan penyusunan ini, sehingga kompilasi dan pengujian perangkat belum dijalankan.
