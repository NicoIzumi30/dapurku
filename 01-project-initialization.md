# DapurKu — Commit 01/13

**Project Initialization | Hari pertama**

Membangun fondasi Flutter Android dengan GetX, Supabase Flutter 2.x, Publishable Key, dan struktur MVC. Panduan menggunakan terminal Bash/Linux. Ganti `NIM` dan `USERNAME` pada perintah sesuai identitas sendiri. Jika project sudah dibuat, gunakan folder yang ada dan jangan menimpa project dengan `flutter create` ulang.

## 1. Periksa development environment

```bash
flutter --version
dart --version
flutter doctor -v
git --version
df -h / /home /tmp
df -i / /home /tmp
flutter devices
```

Gunakan Flutter 3.x stable dan Dart 3.x yang kompatibel dengan dependencies. Pastikan Android toolchain dan perangkat tersedia. Karena build sebelumnya gagal dengan `No space left on device`, sisakan ruang kosong yang cukup (disarankan 10–20 GB) sebelum build.

## 2. Buat project

```bash
flutter create --project-name dapurku --org id.dapurku --platforms android --android-language kotlin mobile-cpmk04-NIM-paket4
cd mobile-cpmk04-NIM-paket4
```

Nama package Dart adalah `dapurku`. Android application ID akan disesuaikan menjadi `id.dapurku.app` di bagian konfigurasi Android.

## 3. Pasang dependencies

```bash
flutter pub add 'supabase_flutter:^2.13.0'
flutter pub add 'get:^4.0.0'
flutter pub add flutter_dotenv
```

Supabase Flutter 2.13.0 memperkenalkan parameter `publishableKey`; constraint di atas tetap membatasi versi major ke 2.x. GetX tetap 4.x. Simpan `pubspec.lock` di repository aplikasi agar versi yang digunakan dapat direproduksi. Peringatan paket yang memiliki versi lebih baru bukan kegagalan instalasi jika dependency resolution berhasil.

Referensi: [Supabase Flutter changelog](https://pub.dev/packages/supabase_flutter/changelog), [Flutter Supabase quickstart](https://supabase.com/docs/guides/getting-started/quickstarts/flutter).

## 4. Siapkan struktur folder

```bash
mkdir -p lib/app/{models,services,controllers,views,bindings,middlewares,routes,themes,widgets,utils,config}
mkdir -p supabase screenshots assets/images
find lib/app supabase screenshots assets -type d -empty -exec touch {}/.gitkeep \;
```

Folder `services` khusus untuk komunikasi Supabase. Controller mengelola logic dan state, View menampilkan UI, Model merepresentasikan data. Binding, Middleware dan Routes menangani lifecycle dan navigasi GetX.

## 5. Siapkan Supabase

Buka [Supabase Dashboard](https://supabase.com/dashboard), buat project DapurKu dengan paket Free dan region Singapore jika tersedia. Pada menu Connect atau Settings → API Keys, salin Project URL dan Publishable Key (`sb_publishable_...`). Jangan gunakan Secret Key atau `service_role`.

### `.env`

```env
SUPABASE_URL=https://PROJECT_ID.supabase.co
SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxxx
```

Ganti kedua value dengan konfigurasi project yang sama.

### `.env.example`

```env
SUPABASE_URL=
SUPABASE_PUBLISHABLE_KEY=
```

### `.gitignore`

Tambahkan ke file bawaan, jangan mengganti seluruh file.

```gitignore
.env
.env.*
!.env.example
android/key.properties
android/local.properties
*.jks
*.keystore
```

### `pubspec.yaml`

Sesuaikan blok `flutter:` yang sudah ada. Pertahankan konfigurasi lainnya.

```yaml
flutter:
  uses-material-design: true
  assets:
    - .env
```

File `.env` tetap dapat diekstrak dari APK. Publishable Key memang ditujukan untuk client; keamanan data ditentukan oleh RLS dan autentikasi.

## 6. Environment configuration

### `lib/app/config/env_config.dart`

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

class EnvConfig {
  EnvConfig._();

  static Future<void> initialize() async {
    await dotenv.load(fileName: '.env');

    final uri = Uri.tryParse(supabaseUrl);
    final key = supabasePublishableKey;

    if (uri == null || uri.scheme != 'https' || uri.host.isEmpty) {
      throw StateError('SUPABASE_URL tidak valid.');
    }

    if (!key.startsWith('sb_publishable_')) {
      throw StateError('Gunakan Supabase Publishable Key yang valid.');
    }
  }

  static String get supabaseUrl => _getRequired('SUPABASE_URL');

  static String get supabasePublishableKey =>
      _getRequired('SUPABASE_PUBLISHABLE_KEY');

  static String _getRequired(String key) {
    final value = dotenv.env[key]?.trim();

    if (value == null || value.isEmpty) {
      throw StateError('Konfigurasi $key belum diisi pada file .env.');
    }

    return value;
  }
}
```

## 7. Bootstrap aplikasi

### `lib/main.dart`

Ganti seluruh isi file.

```dart
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

import 'app.dart';
import 'app/config/env_config.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await EnvConfig.initialize();

  await Supabase.initialize(
    url: EnvConfig.supabaseUrl,
    publishableKey: EnvConfig.supabasePublishableKey,
  );

  runApp(const DapurKuApp());
}
```

### `lib/app.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

class DapurKuApp extends StatelessWidget {
  const DapurKuApp({super.key});

  @override
  Widget build(BuildContext context) {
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
      ),
      home: const Scaffold(
        body: SafeArea(
          child: Center(child: Text('DapurKu')),
        ),
      ),
    );
  }
}
```

## 8. Konfigurasi Android

### `android/app/src/main/AndroidManifest.xml`

Tambahkan baris permission di dalam elemen `manifest`, tetapi di luar elemen `application`. Jangan mengganti manifest secara keseluruhan.

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Ubah atribut label pada elemen `application` menjadi `android:label="DapurKu"`. Pertahankan seluruh atribut lainnya.

### `android/app/build.gradle.kts`

Ubah nilai `namespace` dan `applicationId` pada blok yang sudah ada, tanpa menghapus konfigurasi Gradle lainnya.

```kotlin
namespace = "id.dapurku.app"
```

Di dalam `defaultConfig`:

```kotlin
applicationId = "id.dapurku.app"
```

Pindahkan MainActivity bawaan ke lokasi berikut, hapus file lama setelah pemindahan (jangan hapus file baru jika lokasi sudah sesuai).

### `android/app/src/main/kotlin/id/dapurku/app/MainActivity.kt`

```kotlin
package id.dapurku.app

import io.flutter.embedding.android.FlutterActivity

class MainActivity : FlutterActivity()
```

## 9. Widget test

### `test/widget_test.dart`

Ganti test counter bawaan.

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:dapurku/app.dart';

void main() {
  testWidgets('DapurKu renders successfully', (tester) async {
    await tester.pumpWidget(const DapurKuApp());
    expect(find.text('DapurKu'), findsOneWidget);
  });
}
```

## 10. README awal

### `README.md`

````markdown
# DapurKu

Aplikasi buku resep masakan pribadi berbasis Flutter dan Supabase untuk Ujian CPMK 04 Pemrograman Mobile.

## Identitas

- Nama: [Nama Mahasiswa]
- NIM: [NIM]
- Paket: 4 — Buku Resep Masakan

## Teknologi

Flutter, Dart, Supabase, PostgreSQL, GetX, Material Design 3.

## Arsitektur

MVC dengan Service Layer.

## Instalasi

```bash
cp .env.example .env
flutter pub get
```

Isi SUPABASE_URL dan SUPABASE_PUBLISHABLE_KEY dengan konfigurasi project sendiri.

```bash
flutter run
```
````

## 11. Verifikasi

```bash
flutter pub get
dart format lib test
flutter analyze
flutter test
flutter run
```

Target: aplikasi menampilkan tulisan DapurKu, analyzer tanpa error, satu widget test lulus. Ini hanya membuktikan bootstrap dan UI dasar, bukan keberhasilan query database.

Jika kembali muncul `No space left on device`, periksa `df -h`, `df -i`, dan folder besar dengan `du -xhd1 ~ 2>/dev/null | sort -hr | head -20`. Setelah menyediakan ruang, jalankan `flutter clean` dan ulangi build. Jangan mengubah dependency hanya karena warning versi tersedia.

## 12. Repository dan commit

Buat repository private bernama `mobile-cpmk04-NIM-paket4` melalui [GitHub](https://github.com/new), tanpa README, gitignore atau license bawaan. Undang `mohammadirham37` sebagai collaborator melalui Settings → Collaborators.

```bash
git init
git branch -M main
git check-ignore .env
git add .
git status
```

Pastikan `.env` tidak masuk staging dan `.env.example` serta `pubspec.lock` masuk staging. Jika `.env` sudah terlanjur dilacak, gunakan `git rm --cached .env` sebelum commit dan periksa kembali.

```bash
git commit -m "feat: initialize flutter project and dependencies"
git remote add origin https://github.com/USERNAME/mobile-cpmk04-NIM-paket4.git
git push -u origin main
git log --oneline
```

Jika remote `origin` sudah tersedia, gunakan remote yang benar, tidak perlu menambah ulang. Commit setelah pengujian nyata berhasil. Tidak perlu membuat commit ulang apabila sebelumnya sudah menyelesaikan tahap ini; terapkan hanya perubahan yang dibutuhkan secara wajar.
