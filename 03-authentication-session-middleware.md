# DapurKu — Commit 03/13

**Authentication & Session Middleware | Hari pertama**

Prasyarat: Commit 01 dan 02 selesai. Implementasi mencakup login, register, logout, auto-login, GetMiddleware, form validation, loading state, dan error handling. Tidak diperlukan dependency tambahan atau perubahan schema database.

Alur registrasi: pengguna membuat akun → sesi otomatis dari Supabase diakhiri → kembali ke halaman login → pengguna login secara manual. Auto-login tetap berlaku setelah login biasa selama sesi tersimpan masih berlaku.

## 1. Konfigurasi Supabase Auth

Buka Supabase Dashboard → Authentication → Sign In / Providers → Email. Aktifkan Email provider dan Allow new users to sign up; nonaktifkan Confirm email, gunakan minimum password 6 karakter, dan nonaktifkan Anonymous sign-ins. Simpan perubahan.

Confirm email dinonaktifkan khusus untuk project ujian agar registrasi tidak memerlukan email verifikasi. Ini juga menghindari batas pengiriman email layanan bawaan yang sebelumnya menghasilkan `429 / over_email_send_rate_limit`. Untuk produksi, aktifkan konfirmasi email dan gunakan SMTP yang sesuai. Akun lama yang belum dikonfirmasi mungkin tetap perlu dikonfirmasi dari dashboard atau melalui email; gunakan email baru untuk menguji registrasi.

## 2. Buat file

```bash
mkdir -p lib/app/views/{auth,home}
touch lib/app/services/auth_service.dart
touch lib/app/controllers/auth_controller.dart
touch lib/app/bindings/app_binding.dart
touch lib/app/middlewares/auth_middleware.dart
touch lib/app/routes/{app_routes,app_pages}.dart
touch lib/app/utils/auth_validator.dart
touch lib/app/views/auth/{auth_form_view,login_view,register_view}.dart
touch lib/app/views/home/home_view.dart
```

## 3. AuthService

### `lib/app/services/auth_service.dart`

Service menjadi satu-satunya lapisan yang memanggil Supabase client. Error asli dicetak pada mode debug untuk diagnosis tanpa mencetak password atau token. Pesan error berbahasa Indonesia dikirim ke controller. Rate limit diperiksa sebelum pesan error jaringan.

```dart
import 'package:flutter/foundation.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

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
    } on AuthException catch (e) {
      throw AuthFailure(_translateError(e));
    }
  }

  Future<bool> register({
    required String email,
    required String password,
  }) async {
    try {
      if (kDebugMode) debugPrint('[AUTH] Memulai registrasi');

      final response = await _client.auth.signUp(
        email: email.trim(),
        password: password,
      );

      if (kDebugMode) {
        debugPrint('[AUTH] User created: ${response.user != null}');
        debugPrint('[AUTH] Session available: ${response.session != null}');
      }

      return response.session != null;
    } on AuthException catch (e) {
      throw AuthFailure(_translateError(e));
    }
  }

  Future<void> logout() async {
    try {
      await _client.auth.signOut(scope: SignOutScope.local);
    } on AuthException catch (e) {
      throw AuthFailure(_translateError(e));
    }
  }

  String _translateError(AuthException error) {
    if (kDebugMode) {
      debugPrint('[AUTH ERROR] Message: ${error.message}');
      debugPrint('[AUTH ERROR] Status: ${error.statusCode}');
      debugPrint('[AUTH ERROR] Code: ${error.code}');
    }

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

    if (code == 'invalid_credentials' ||
        message.contains('invalid login credentials')) {
      return 'Email atau password salah.';
    }

    if (code == 'email_not_confirmed' ||
        message.contains('email not confirmed')) {
      return 'Email belum diverifikasi.';
    }

    if (code == 'user_already_exists' ||
        code == 'email_exists' ||
        message.contains('already registered') ||
        message.contains('already exists')) {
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

    if (message.contains('network') ||
        message.contains('socket') ||
        message.contains('fetch') ||
        message.contains('timeout') ||
        message.contains('failed host lookup')) {
      return 'Koneksi bermasalah. Periksa internet kamu.';
    }

    return 'Autentikasi gagal. Silakan coba lagi.';
  }
}
```

## 4. AuthValidator

### `lib/app/utils/auth_validator.dart`

```dart
class AuthValidator {
  AuthValidator._();

  static String? email(String? value) {
    final email = value?.trim() ?? '';

    if (email.isEmpty) return 'Email wajib diisi.';

    if (!RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$').hasMatch(email)) {
      return 'Format email tidak valid.';
    }

    return null;
  }

  static String? password(String? value) {
    if (value == null || value.isEmpty) return 'Password wajib diisi.';
    if (value.length < 6) return 'Password minimal 6 karakter.';
    return null;
  }

  static String? confirmPassword(String? value, String password) {
    if (value == null || value.isEmpty) {
      return 'Konfirmasi password wajib diisi.';
    }

    if (value != password) return 'Konfirmasi password tidak sesuai.';
    return null;
  }
}
```

## 5. AppRoutes

### `lib/app/routes/app_routes.dart`

```dart
abstract class AppRoutes {
  static const login = '/login';
  static const register = '/register';
  static const home = '/home';
}
```

## 6. AuthController

### `lib/app/controllers/auth_controller.dart`

Controller menangani reactive loading, perubahan sesi dan navigasi. Registrasi yang menghasilkan sesi otomatis akan diikuti logout sebelum menuju halaman login. Jika registrasi berhasil tanpa sesi karena Confirm email masih aktif, pengguna tetap diarahkan ke login dengan pemberitahuan verifikasi.

```dart
import 'dart:async';

import 'package:flutter/foundation.dart';
import 'package:get/get.dart';

import '../routes/app_routes.dart';
import '../services/auth_service.dart';

class AuthController extends GetxController {
  final AuthService _authService;

  AuthController(this._authService);

  final isLoading = false.obs;

  StreamSubscription<bool>? _sessionSubscription;

  bool get isAuthenticated => _authService.isAuthenticated;
  String get email => _authService.email ?? '';
  String? get userId => _authService.userId;

  @override
  void onReady() {
    super.onReady();

    _sessionSubscription = _authService.sessionChanges.listen(
      _handleSessionChange,
      onError: (Object error, StackTrace stackTrace) {
        if (kDebugMode) debugPrint('[AUTH] Gangguan pada sesi pengguna.');
      },
    );

    _handleSessionChange(_authService.isAuthenticated);
  }

  void _handleSessionChange(bool hasSession) {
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
    if (isLoading.value) return;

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
    if (isLoading.value) return;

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
    if (isLoading.value) return;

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

Jika sign-out sesudah registrasi gagal dan sesi benar-benar masih aktif, controller tidak mengklaim registrasi gagal atau memaksa route guest yang akan ditolak middleware. Pada alur normal register tetap kembali ke login.

## 7. AppBinding

### `lib/app/bindings/app_binding.dart`

```dart
import 'package:get/get.dart';

import '../controllers/auth_controller.dart';
import '../services/auth_service.dart';

class AppBinding extends Bindings {
  @override
  void dependencies() {
    if (!Get.isRegistered<AuthService>()) {
      Get.put<AuthService>(AuthService(), permanent: true);
    }

    if (!Get.isRegistered<AuthController>()) {
      Get.put<AuthController>(
        AuthController(Get.find<AuthService>()),
        permanent: true,
      );
    }
  }
}
```

## 8. Middleware

### `lib/app/middlewares/auth_middleware.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../routes/app_routes.dart';
import '../services/auth_service.dart';

class AuthMiddleware extends GetMiddleware {
  @override
  RouteSettings? redirect(String? route) {
    if (!Get.find<AuthService>().isAuthenticated) {
      return const RouteSettings(name: AppRoutes.login);
    }
    return null;
  }
}

class GuestMiddleware extends GetMiddleware {
  @override
  RouteSettings? redirect(String? route) {
    if (Get.find<AuthService>().isAuthenticated) {
      return const RouteSettings(name: AppRoutes.home);
    }
    return null;
  }
}
```

Middleware menjaga akses halaman, sedangkan RLS menjaga data di server.

## 9. Reusable authentication form

### `lib/app/views/auth/auth_form_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/auth_controller.dart';
import '../../routes/app_routes.dart';
import '../../utils/auth_validator.dart';

class AuthFormView extends StatefulWidget {
  final bool isRegister;

  const AuthFormView({super.key, this.isRegister = false});

  @override
  State<AuthFormView> createState() => _AuthFormViewState();
}

class _AuthFormViewState extends State<AuthFormView> {
  final _controller = Get.find<AuthController>();
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  final _confirmPasswordController = TextEditingController();

  bool _obscurePassword = true;
  bool _obscureConfirmPassword = true;

  bool get isRegister => widget.isRegister;

  void _submit() {
    if (_controller.isLoading.value) return;
    if (!(_formKey.currentState?.validate() ?? false)) return;

    FocusScope.of(context).unfocus();

    if (isRegister) {
      _controller.register(
        email: _emailController.text.trim(),
        password: _passwordController.text,
      );
    } else {
      _controller.login(
        email: _emailController.text.trim(),
        password: _passwordController.text,
      );
    }
  }

  InputDecoration _decoration({
    required String label,
    required String hint,
    required IconData icon,
    Widget? suffixIcon,
  }) {
    return InputDecoration(
      labelText: label,
      hintText: hint,
      prefixIcon: Icon(icon),
      suffixIcon: suffixIcon,
      border: OutlineInputBorder(borderRadius: BorderRadius.circular(12)),
    );
  }

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    final colors = theme.colorScheme;

    return Scaffold(
      body: SafeArea(
        child: Center(
          child: SingleChildScrollView(
            padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 32),
            child: ConstrainedBox(
              constraints: const BoxConstraints(maxWidth: 420),
              child: Form(
                key: _formKey,
                autovalidateMode: AutovalidateMode.onUserInteraction,
                child: Obx(() {
                  final loading = _controller.isLoading.value;

                  return Column(
                    crossAxisAlignment: CrossAxisAlignment.stretch,
                    children: [
                      Center(
                        child: Container(
                          width: 80,
                          height: 80,
                          decoration: BoxDecoration(
                            color: colors.primaryContainer,
                            borderRadius: BorderRadius.circular(24),
                          ),
                          child: Icon(
                            Icons.restaurant_menu_rounded,
                            size: 40,
                            color: colors.onPrimaryContainer,
                          ),
                        ),
                      ),
                      const SizedBox(height: 16),
                      Text(
                        'DapurKu',
                        textAlign: TextAlign.center,
                        style: theme.textTheme.headlineMedium?.copyWith(
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                      const SizedBox(height: 8),
                      Text(
                        'Simpan resep, ciptakan rasa.',
                        textAlign: TextAlign.center,
                        style: theme.textTheme.bodyMedium?.copyWith(
                          color: colors.onSurfaceVariant,
                        ),
                      ),
                      const SizedBox(height: 40),
                      Text(
                        isRegister ? 'Buat akun' : 'Selamat datang',
                        style: theme.textTheme.headlineSmall?.copyWith(
                          fontWeight: FontWeight.w600,
                        ),
                      ),
                      const SizedBox(height: 8),
                      Text(
                        isRegister
                            ? 'Mulai menyimpan resep favoritmu.'
                            : 'Masuk untuk mengakses resep kamu.',
                        style: theme.textTheme.bodyMedium?.copyWith(
                          color: colors.onSurfaceVariant,
                        ),
                      ),
                      const SizedBox(height: 24),
                      TextFormField(
                        controller: _emailController,
                        enabled: !loading,
                        keyboardType: TextInputType.emailAddress,
                        textInputAction: TextInputAction.next,
                        autocorrect: false,
                        validator: AuthValidator.email,
                        decoration: _decoration(
                          label: 'Email',
                          hint: 'nama@email.com',
                          icon: Icons.email_outlined,
                        ),
                      ),
                      const SizedBox(height: 16),
                      TextFormField(
                        controller: _passwordController,
                        enabled: !loading,
                        obscureText: _obscurePassword,
                        autocorrect: false,
                        enableSuggestions: false,
                        textInputAction: isRegister
                            ? TextInputAction.next
                            : TextInputAction.done,
                        validator: AuthValidator.password,
                        decoration: _decoration(
                          label: 'Password',
                          hint: 'Masukkan password',
                          icon: Icons.lock_outline_rounded,
                          suffixIcon: IconButton(
                            tooltip: _obscurePassword
                                ? 'Tampilkan password'
                                : 'Sembunyikan password',
                            onPressed: loading
                                ? null
                                : () => setState(() {
                                      _obscurePassword = !_obscurePassword;
                                    }),
                            icon: Icon(_obscurePassword
                                ? Icons.visibility_off_outlined
                                : Icons.visibility_outlined),
                          ),
                        ),
                        onFieldSubmitted: isRegister ? null : (_) => _submit(),
                      ),
                      if (isRegister) ...[
                        const SizedBox(height: 16),
                        TextFormField(
                          controller: _confirmPasswordController,
                          enabled: !loading,
                          obscureText: _obscureConfirmPassword,
                          autocorrect: false,
                          enableSuggestions: false,
                          textInputAction: TextInputAction.done,
                          validator: (value) => AuthValidator.confirmPassword(
                            value,
                            _passwordController.text,
                          ),
                          decoration: _decoration(
                            label: 'Konfirmasi password',
                            hint: 'Ulangi password',
                            icon: Icons.lock_outline_rounded,
                            suffixIcon: IconButton(
                              tooltip: _obscureConfirmPassword
                                  ? 'Tampilkan password'
                                  : 'Sembunyikan password',
                              onPressed: loading
                                  ? null
                                  : () => setState(() {
                                        _obscureConfirmPassword =
                                            !_obscureConfirmPassword;
                                      }),
                              icon: Icon(_obscureConfirmPassword
                                  ? Icons.visibility_off_outlined
                                  : Icons.visibility_outlined),
                            ),
                          ),
                          onFieldSubmitted: (_) => _submit(),
                        ),
                      ],
                      const SizedBox(height: 24),
                      FilledButton(
                        onPressed: loading ? null : _submit,
                        style: FilledButton.styleFrom(
                          minimumSize: const Size.fromHeight(52),
                        ),
                        child: loading
                            ? const SizedBox(
                                width: 22,
                                height: 22,
                                child: CircularProgressIndicator(strokeWidth: 2),
                              )
                            : Text(isRegister ? 'Daftar' : 'Masuk'),
                      ),
                      const SizedBox(height: 16),
                      Wrap(
                        alignment: WrapAlignment.center,
                        crossAxisAlignment: WrapCrossAlignment.center,
                        children: [
                          Text(isRegister ? 'Sudah punya akun?' : 'Belum punya akun?'),
                          TextButton(
                            onPressed: loading
                                ? null
                                : () => Get.offNamed(isRegister
                                    ? AppRoutes.login
                                    : AppRoutes.register),
                            child: Text(isRegister ? 'Masuk sekarang' : 'Daftar sekarang'),
                          ),
                        ],
                      ),
                    ],
                  );
                }),
              ),
            ),
          ),
        ),
      ),
    );
  }

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    _confirmPasswordController.dispose();
    super.dispose();
  }
}
```

### `lib/app/views/auth/login_view.dart`

```dart
import 'package:flutter/material.dart';

import 'auth_form_view.dart';

class LoginView extends StatelessWidget {
  const LoginView({super.key});

  @override
  Widget build(BuildContext context) => const AuthFormView();
}
```

### `lib/app/views/auth/register_view.dart`

```dart
import 'package:flutter/material.dart';

import 'auth_form_view.dart';

class RegisterView extends StatelessWidget {
  const RegisterView({super.key});

  @override
  Widget build(BuildContext context) => const AuthFormView(isRegister: true);
}
```

## 10. HomeView

### `lib/app/views/home/home_view.dart`

Halaman ini membuktikan sesi login dan logout bekerja sebelum UI utama diterapkan.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/auth_controller.dart';

class HomeView extends GetView<AuthController> {
  const HomeView({super.key});

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    final colors = theme.colorScheme;

    return Scaffold(
      appBar: AppBar(
        title: const Text('DapurKu'),
        actions: [
          Obx(() => IconButton(
                tooltip: 'Keluar',
                onPressed: controller.isLoading.value ? null : _confirmLogout,
                icon: const Icon(Icons.logout_rounded),
              )),
        ],
      ),
      body: SafeArea(
        child: Center(
          child: Padding(
            padding: const EdgeInsets.all(24),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Container(
                  width: 80,
                  height: 80,
                  decoration: BoxDecoration(
                    color: colors.primaryContainer,
                    borderRadius: BorderRadius.circular(24),
                  ),
                  child: Icon(Icons.check_circle_outline_rounded,
                      color: colors.onPrimaryContainer, size: 42),
                ),
                const SizedBox(height: 24),
                Text('Login berhasil!', style: theme.textTheme.headlineSmall),
                const SizedBox(height: 8),
                Text(controller.email,
                    textAlign: TextAlign.center, style: theme.textTheme.bodyLarge),
                const SizedBox(height: 8),
                Text('Selamat datang di DapurKu.', style: theme.textTheme.bodyMedium),
                const SizedBox(height: 24),
                Obx(() {
                  final loading = controller.isLoading.value;
                  return OutlinedButton.icon(
                    onPressed: loading ? null : _confirmLogout,
                    icon: const Icon(Icons.logout),
                    label: Text(loading ? 'Memproses...' : 'Keluar dari akun'),
                  );
                }),
              ],
            ),
          ),
        ),
      ),
    );
  }

  Future<void> _confirmLogout() async {
    final confirmed = await Get.dialog<bool>(
      AlertDialog(
        title: const Text('Keluar dari akun?'),
        content: const Text('Kamu perlu login kembali untuk mengakses resep.'),
        actions: [
          TextButton(onPressed: () => Get.back(result: false), child: const Text('Batal')),
          FilledButton(onPressed: () => Get.back(result: true), child: const Text('Keluar')),
        ],
      ),
    );

    if (confirmed == true) await controller.logout();
  }
}
```

## 11. Named routes

### `lib/app/routes/app_pages.dart`

```dart
import 'package:get/get.dart';

import '../middlewares/auth_middleware.dart';
import '../views/auth/login_view.dart';
import '../views/auth/register_view.dart';
import '../views/home/home_view.dart';
import 'app_routes.dart';

abstract class AppPages {
  static final routes = <GetPage>[
    GetPage(
      name: AppRoutes.login,
      page: () => const LoginView(),
      middlewares: [GuestMiddleware()],
    ),
    GetPage(
      name: AppRoutes.register,
      page: () => const RegisterView(),
      middlewares: [GuestMiddleware()],
    ),
    GetPage(
      name: AppRoutes.home,
      page: () => const HomeView(),
      middlewares: [AuthMiddleware()],
    ),
  ];
}
```

## 12. Root application dan bootstrap

### `lib/app.dart`

Ganti seluruh isi file.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import 'app/routes/app_pages.dart';
import 'app/routes/app_routes.dart';
import 'app/services/auth_service.dart';

class DapurKuApp extends StatelessWidget {
  const DapurKuApp({super.key});

  @override
  Widget build(BuildContext context) {
    final authService = Get.find<AuthService>();

    return GetMaterialApp(
      title: 'DapurKu',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        useMaterial3: true,
        fontFamily: 'Roboto',
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF2E7D32),
          brightness: Brightness.light,
        ),
        scaffoldBackgroundColor: const Color(0xFFFAFBF7),
      ),
      initialRoute: authService.isAuthenticated ? AppRoutes.home : AppRoutes.login,
      getPages: AppPages.routes,
    );
  }
}
```

### `lib/main.dart`

Ganti seluruh isi file.

```dart
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

import 'app.dart';
import 'app/bindings/app_binding.dart';
import 'app/config/env_config.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await EnvConfig.initialize();

  await Supabase.initialize(
    url: EnvConfig.supabaseUrl,
    publishableKey: EnvConfig.supabasePublishableKey,
  );

  AppBinding().dependencies();
  runApp(const DapurKuApp());
}
```

Session dikelola oleh SDK Supabase dan dipulihkan pada saat inisialisasi. Middleware dapat mengakses service karena AppBinding dijalankan sebelum routing. Session lokal yang tersedia belum tentu berarti token diterima server; SDK mengelola refresh dan RLS menjaga akses database.

## 13. Widget test

### `test/widget_test.dart`

Ganti seluruh isi file. FakeAuthService menghindari request jaringan pada widget test.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:get/get.dart';

import 'package:dapurku/app.dart';
import 'package:dapurku/app/bindings/app_binding.dart';
import 'package:dapurku/app/services/auth_service.dart';

class FakeAuthService extends AuthService {
  final bool loggedIn;

  FakeAuthService({this.loggedIn = false});

  @override
  bool get isAuthenticated => loggedIn;

  @override
  String? get email => loggedIn ? 'demo@dapurku.test' : null;

  @override
  Stream<bool> get sessionChanges => const Stream<bool>.empty();
}

void main() {
  tearDown(() => Get.reset());

  testWidgets('Menampilkan login jika belum login', (tester) async {
    Get.put<AuthService>(FakeAuthService(), permanent: true);
    AppBinding().dependencies();

    await tester.pumpWidget(const DapurKuApp());
    await tester.pumpAndSettle();

    expect(find.text('Selamat datang'), findsOneWidget);
    expect(find.text('Masuk'), findsOneWidget);

    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Menampilkan home jika session tersedia', (tester) async {
    Get.put<AuthService>(FakeAuthService(loggedIn: true), permanent: true);
    AppBinding().dependencies();

    await tester.pumpWidget(const DapurKuApp());
    await tester.pumpAndSettle();

    expect(find.text('Login berhasil!'), findsOneWidget);
    expect(find.text('demo@dapurku.test'), findsOneWidget);

    await tester.pumpWidget(const SizedBox.shrink());
  });
}
```

## 14. Verifikasi

```bash
df -h / /home /tmp
flutter pub get
dart format lib test
flutter analyze
flutter test
flutter run
```

Target: analyzer tanpa error, dua widget test lulus. Pengujian autentikasi nyata tetap harus dilakukan pada perangkat Android.

| Skenario | Hasil yang diharapkan |
|---|---|
| Login form kosong | Validasi muncul |
| Email tidak valid | Validasi email muncul |
| Password login salah | Pesan email/password salah |
| Register password pendek | Validasi muncul |
| Konfirmasi password tidak sama | Validasi muncul |
| Register email baru | Akun tercatat di Authentication → Users; kembali ke login dengan pesan berhasil |
| Login akun demo / akun baru | Masuk ke halaman utama |
| Tutup dan buka kembali aplikasi setelah login | Auto-login |
| Logout | Dialog konfirmasi, lalu kembali ke login |
| Buka aplikasi setelah logout | Halaman login |
| Koneksi gagal | Error berbahasa Indonesia |
| Tap submit berulang | Loading mencegah submit berulang |

Uji auto-login dengan menutup aplikasi sepenuhnya atau force-stop lalu buka kembali, bukan hot reload.

### Troubleshooting registrasi

- Log Android MIUI seperti `InsetsController` dan `ViewRootImpl` bukan error Supabase.
- Cek terminal untuk `[AUTH ERROR] Message`, `Status`, `Code`.
- Jika `429 / over_email_send_rate_limit`, periksa kembali Confirm email dan Save pada dashboard project yang benar. Jangan melakukan register berulang saat rate limit masih aktif.
- Jika koneksi gagal, periksa permission internet pada manifest utama dan kecocokan URL dengan Publishable Key. Buka `https://PROJECT_ID.supabase.co/auth/v1/health` dari browser HP untuk menguji jangkauan server; respons HTTP termasuk pesan API key yang tidak tersedia tetap menunjukkan server dapat dijangkau. Periksa Auth Logs di dashboard.
- Jika register menghasilkan pesan verifikasi, `session` tidak tersedia. Confirm email mungkin masih aktif atau akun memerlukan konfirmasi; cek Authentication → Users.

## 15. README dan screenshot

Tambahkan ke README:

```markdown
## Authentication

Supabase Auth menggunakan email dan password. Aplikasi mendukung register, login, logout, auto-login, validasi form, dan pemantauan sesi. Setelah registrasi, pengguna diarahkan ke login secara manual. Konfirmasi email dinonaktifkan khusus untuk pengujian.

AuthService menangani komunikasi Supabase. AuthController mengelola state dan navigasi, sedangkan AppBinding dan GetMiddleware mengatur dependency serta akses halaman. Session dikelola oleh Supabase SDK dan akses database dilindungi RLS.
```

Ambil screenshot aktual: `screenshots/login.png`, `screenshots/register.png`, `screenshots/authenticated-home.png`.

## 16. Commit

```bash
git status
git add lib/ test/ screenshots/ README.md
git diff --cached --stat
git commit -m "feat: implement authentication and session middleware"
git push origin main
git log --oneline
```

Referensi: [Supabase sign up](https://supabase.com/docs/reference/dart/auth-signup), [Auth rate limits](https://supabase.com/docs/guides/auth/rate-limits), [GetX](https://pub.dev/packages/get).
