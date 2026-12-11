# DapurKu — Commit 04/13

**Material 3 Design System & App Navigation | Hari pertama**

Prasyarat: autentikasi, routing dan middleware dari Commit 03 sudah berjalan. Ganti halaman home sementara dengan navigasi utama, global theme dan reusable component sesuai desain Material 3 Google Pixel Style yang dipilih.

Pada commit ini daftar resep masih menggunakan contoh lokal untuk memvalidasi tampilan. Integrasi data Supabase, CRUD, favorit persisten, pagination, dan filter server-side belum menjadi ruang lingkup commit ini. Tombol tambah resep dan aksi detail/favorit yang belum diimplementasikan tidak diberi callback; tidak ada snackbar yang menjelaskan nomor commit atau tahapan pengembangan. Profil dan logout menggunakan sesi autentikasi asli.

## 1. Design system

| Token | Warna |
|---|---|
| Primary | #2E7D32 |
| Primary container | #DCEEDC |
| Secondary | #5E8D61 |
| Secondary container | #EAF4EA |
| Surface | #FAFBF7 |
| Surface variant | #F1F5EE |
| On surface | #1F1F1F |
| Error | #D32F2F |

Roboto, warna solid, rounded input, tonal surfaces, pill search bar, choice chips, outlined recipe cards, floating action button, dan NavigationBar Material 3. Pendekatan ini menggunakan komponen bawaan Flutter yang dikustomisasi, bukan implementasi penuh seluruh spesifikasi Material 3 Expressive. Tidak ada dependency baru.

## 2. Struktur file

```bash
mkdir -p lib/app/{themes,widgets,views/home,views/favorite,views/profile}
touch lib/app/themes/{app_colors,app_theme}.dart
touch lib/app/controllers/home_controller.dart
touch lib/app/bindings/home_binding.dart
touch lib/app/widgets/{recipe_card,empty_state}.dart
touch lib/app/views/home/recipe_list_view.dart
touch lib/app/views/favorite/favorite_view.dart
touch lib/app/views/profile/profile_view.dart
```

File yang diperbarui: `lib/app.dart`, `lib/app/routes/app_pages.dart`, `lib/app/views/home/home_view.dart`, `test/widget_test.dart` dan `README.md`. File autentikasi lainnya dan `main.dart` tetap sama.

## 3. Color system

### `lib/app/themes/app_colors.dart`

```dart
import 'package:flutter/material.dart';

class AppColors {
  AppColors._();

  static const primary = Color(0xFF2E7D32);
  static const onPrimary = Color(0xFFFFFFFF);
  static const primaryContainer = Color(0xFFDCEEDC);
  static const onPrimaryContainer = Color(0xFF123B16);
  static const secondary = Color(0xFF5E8D61);
  static const secondaryContainer = Color(0xFFEAF4EA);
  static const surface = Color(0xFFFAFBF7);
  static const surfaceVariant = Color(0xFFF1F5EE);
  static const onSurface = Color(0xFF1F1F1F);
  static const onSurfaceVariant = Color(0xFF5C635A);
  static const outline = Color(0xFF90988C);
  static const outlineVariant = Color(0xFFDDE3D9);
  static const error = Color(0xFFD32F2F);
  static const errorContainer = Color(0xFFFFE8E6);
  static const white = Color(0xFFFFFFFF);
}
```

## 4. Global theme

### `lib/app/themes/app_theme.dart`

```dart
import 'package:flutter/material.dart';

import 'app_colors.dart';

class AppTheme {
  AppTheme._();

  static ThemeData get light {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: AppColors.primary,
      brightness: Brightness.light,
    ).copyWith(
      primary: AppColors.primary,
      onPrimary: AppColors.onPrimary,
      primaryContainer: AppColors.primaryContainer,
      onPrimaryContainer: AppColors.onPrimaryContainer,
      secondary: AppColors.secondary,
      secondaryContainer: AppColors.secondaryContainer,
      onSecondaryContainer: AppColors.onPrimaryContainer,
      surface: AppColors.surface,
      onSurface: AppColors.onSurface,
      onSurfaceVariant: AppColors.onSurfaceVariant,
      outline: AppColors.outline,
      outlineVariant: AppColors.outlineVariant,
      error: AppColors.error,
      errorContainer: AppColors.errorContainer,
    );

    return ThemeData(
      useMaterial3: true,
      brightness: Brightness.light,
      fontFamily: 'Roboto',
      colorScheme: colorScheme,
      scaffoldBackgroundColor: AppColors.surface,
      appBarTheme: const AppBarTheme(
        backgroundColor: AppColors.surface,
        foregroundColor: AppColors.onSurface,
        surfaceTintColor: Colors.transparent,
        elevation: 0,
        scrolledUnderElevation: 0,
        centerTitle: false,
        titleTextStyle: TextStyle(
          fontSize: 22,
          fontWeight: FontWeight.w600,
          color: AppColors.onSurface,
        ),
      ),
      navigationBarTheme: NavigationBarThemeData(
        height: 76,
        elevation: 0,
        backgroundColor: AppColors.surfaceVariant,
        surfaceTintColor: Colors.transparent,
        indicatorColor: AppColors.primaryContainer,
        indicatorShape: const StadiumBorder(),
        labelTextStyle: WidgetStateProperty.resolveWith(
          (states) => TextStyle(
            fontSize: 12,
            fontWeight: states.contains(WidgetState.selected)
                ? FontWeight.w600
                : FontWeight.w400,
            color: AppColors.onSurface,
          ),
        ),
      ),
      searchBarTheme: const SearchBarThemeData(
        elevation: WidgetStatePropertyAll(0),
        backgroundColor: WidgetStatePropertyAll(AppColors.secondaryContainer),
        shape: WidgetStatePropertyAll(StadiumBorder()),
        constraints: BoxConstraints(minHeight: 52, maxHeight: 56),
      ),
      inputDecorationTheme: InputDecorationTheme(
        contentPadding: const EdgeInsets.symmetric(horizontal: 16, vertical: 16),
        border: _inputBorder(AppColors.outline),
        enabledBorder: _inputBorder(AppColors.outline),
        focusedBorder: _inputBorder(AppColors.primary, width: 2),
        errorBorder: _inputBorder(AppColors.error),
        focusedErrorBorder: _inputBorder(AppColors.error, width: 2),
      ),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(
          backgroundColor: AppColors.primary,
          foregroundColor: AppColors.onPrimary,
          minimumSize: const Size(0, 48),
          shape: const StadiumBorder(),
          textStyle: const TextStyle(fontSize: 14, fontWeight: FontWeight.w600),
        ),
      ),
      outlinedButtonTheme: OutlinedButtonThemeData(
        style: OutlinedButton.styleFrom(
          foregroundColor: AppColors.primary,
          minimumSize: const Size(0, 48),
          side: const BorderSide(color: AppColors.primary),
          shape: const StadiumBorder(),
        ),
      ),
      floatingActionButtonTheme: const FloatingActionButtonThemeData(
        backgroundColor: AppColors.primaryContainer,
        foregroundColor: AppColors.onPrimaryContainer,
        elevation: 3,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.all(Radius.circular(16)),
        ),
      ),
      dividerTheme: const DividerThemeData(
        color: AppColors.outlineVariant,
        thickness: 1,
        space: 1,
      ),
    );
  }

  static OutlineInputBorder _inputBorder(Color color, {double width = 1}) {
    return OutlineInputBorder(
      borderRadius: BorderRadius.circular(12),
      borderSide: BorderSide(color: color, width: width),
    );
  }
}
```

### `lib/app.dart`

Ganti seluruh isi file. Autentikasi dan route tetap dipertahankan.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import 'app/routes/app_pages.dart';
import 'app/routes/app_routes.dart';
import 'app/services/auth_service.dart';
import 'app/themes/app_theme.dart';

class DapurKuApp extends StatelessWidget {
  const DapurKuApp({super.key});

  @override
  Widget build(BuildContext context) {
    final authService = Get.find<AuthService>();

    return GetMaterialApp(
      title: 'DapurKu',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.light,
      themeMode: ThemeMode.light,
      initialRoute: authService.isAuthenticated ? AppRoutes.home : AppRoutes.login,
      getPages: AppPages.routes,
    );
  }
}
```

## 5. HomeController

### `lib/app/controllers/home_controller.dart`

Controller mengelola state tab, kategori, pencarian dan data contoh. Dart record digunakan untuk data preview. Filter ini bersifat lokal dan bukan pemenuhan F3 ujian; implementasi akhir harus menggunakan query Supabase.

```dart
import 'package:get/get.dart';

typedef PreviewRecipe = ({
  String name,
  String category,
  int minutes,
  int servings,
  String difficulty,
  bool favorite,
});

class HomeController extends GetxController {
  final selectedIndex = 0.obs;
  final selectedCategory = 'Semua'.obs;
  final searchQuery = ''.obs;

  static const categories = [
    'Semua',
    'Sarapan',
    'Makan Berat',
    'Camilan',
    'Minuman',
  ];

  static const List<PreviewRecipe> previewRecipes = [
    (
      name: 'Nasi Goreng Spesial',
      category: 'Makan Berat',
      minutes: 20,
      servings: 2,
      difficulty: 'Mudah',
      favorite: true,
    ),
    (
      name: 'Soto Ayam',
      category: 'Makan Berat',
      minutes: 45,
      servings: 4,
      difficulty: 'Sedang',
      favorite: true,
    ),
    (
      name: 'Pisang Goreng Krispi',
      category: 'Camilan',
      minutes: 15,
      servings: 4,
      difficulty: 'Mudah',
      favorite: false,
    ),
    (
      name: 'Roti Bakar Cokelat',
      category: 'Sarapan',
      minutes: 10,
      servings: 2,
      difficulty: 'Mudah',
      favorite: false,
    ),
    (
      name: 'Es Kopi Susu',
      category: 'Minuman',
      minutes: 5,
      servings: 1,
      difficulty: 'Mudah',
      favorite: true,
    ),
  ];

  void changeTab(int index) => selectedIndex.value = index;
  void changeCategory(String category) => selectedCategory.value = category;
  void search(String value) => searchQuery.value = value;

  List<PreviewRecipe> get visibleRecipes {
    final category = selectedCategory.value;
    final query = searchQuery.value.trim().toLowerCase();

    return previewRecipes.where((recipe) {
      final matchesCategory = category == 'Semua' || recipe.category == category;
      final matchesSearch = recipe.name.toLowerCase().contains(query);
      return matchesCategory && matchesSearch;
    }).toList();
  }

  List<PreviewRecipe> get favoriteRecipes =>
      previewRecipes.where((recipe) => recipe.favorite).toList();
}
```

## 6. HomeBinding

### `lib/app/bindings/home_binding.dart`

```dart
import 'package:get/get.dart';

import '../controllers/home_controller.dart';

class HomeBinding extends Bindings {
  @override
  void dependencies() {
    Get.lazyPut<HomeController>(() => HomeController());
  }
}
```

HomeController mengikuti lifecycle route home, sehingga state tidak perlu dipertahankan setelah logout.

## 7. Reusable widgets

### `lib/app/widgets/recipe_card.dart`

RecipeCard menerima data dan callback, tanpa query Supabase. Foto menggunakan placeholder bila tidak ada asset. Callback bersifat nullable; jika belum diberikan, card tidak berpura-pura melakukan aksi.

```dart
import 'package:flutter/material.dart';

import '../themes/app_colors.dart';

class RecipeCard extends StatelessWidget {
  final String name;
  final int minutes;
  final int servings;
  final String difficulty;
  final bool isFavorite;
  final String? imageAsset;
  final VoidCallback? onTap;
  final VoidCallback? onFavoritePressed;

  const RecipeCard({
    super.key,
    required this.name,
    required this.minutes,
    required this.servings,
    required this.difficulty,
    required this.isFavorite,
    this.imageAsset,
    this.onTap,
    this.onFavoritePressed,
  });

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);

    return Card(
      margin: const EdgeInsets.only(bottom: 12),
      elevation: 0,
      color: AppColors.surface,
      surfaceTintColor: Colors.transparent,
      clipBehavior: Clip.antiAlias,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(16),
        side: const BorderSide(color: AppColors.outlineVariant),
      ),
      child: InkWell(
        onTap: onTap,
        child: Padding(
          padding: const EdgeInsets.all(10),
          child: Row(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              ClipRRect(
                borderRadius: BorderRadius.circular(12),
                child: SizedBox(width: 100, height: 112, child: _buildImage()),
              ),
              const SizedBox(width: 14),
              Expanded(
                child: Padding(
                  padding: const EdgeInsets.symmetric(vertical: 4),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Text(
                        name,
                        maxLines: 2,
                        overflow: TextOverflow.ellipsis,
                        style: theme.textTheme.titleMedium?.copyWith(
                          fontWeight: FontWeight.w600,
                        ),
                      ),
                      const SizedBox(height: 8),
                      _RecipeMetadata(icon: Icons.schedule_rounded, label: '$minutes menit'),
                      const SizedBox(height: 5),
                      _RecipeMetadata(icon: Icons.people_outline_rounded, label: '$servings porsi'),
                      const SizedBox(height: 5),
                      _RecipeMetadata(icon: Icons.bar_chart_rounded, label: difficulty),
                    ],
                  ),
                ),
              ),
              IconButton(
                tooltip: onFavoritePressed == null
                    ? (isFavorite ? 'Resep favorit' : 'Bukan resep favorit')
                    : (isFavorite ? 'Hapus dari favorit' : 'Tambahkan ke favorit'),
                onPressed: onFavoritePressed,
                disabledColor: isFavorite ? AppColors.primary : AppColors.onSurfaceVariant,
                icon: Icon(isFavorite ? Icons.favorite_rounded : Icons.favorite_border_rounded),
                color: isFavorite ? AppColors.primary : AppColors.onSurface,
              ),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildImage() {
    if (imageAsset == null) return _placeholder();

    return Image.asset(
      imageAsset!,
      fit: BoxFit.cover,
      errorBuilder: (context, error, stackTrace) => _placeholder(),
    );
  }

  Widget _placeholder() {
    return Container(
      color: AppColors.secondaryContainer,
      alignment: Alignment.center,
      child: const Icon(Icons.restaurant_menu_rounded, size: 40, color: AppColors.secondary),
    );
  }
}

class _RecipeMetadata extends StatelessWidget {
  final IconData icon;
  final String label;

  const _RecipeMetadata({required this.icon, required this.label});

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Icon(icon, size: 17, color: AppColors.onSurfaceVariant),
        const SizedBox(width: 8),
        Flexible(
          child: Text(
            label,
            style: Theme.of(context).textTheme.bodySmall?.copyWith(
              color: AppColors.onSurfaceVariant,
            ),
          ),
        ),
      ],
    );
  }
}
```

### `lib/app/widgets/empty_state.dart`

```dart
import 'package:flutter/material.dart';

import '../themes/app_colors.dart';

class EmptyState extends StatelessWidget {
  final IconData icon;
  final String title;
  final String description;

  const EmptyState({
    super.key,
    required this.icon,
    required this.title,
    required this.description,
  });

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);

    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Container(
              width: 84,
              height: 84,
              decoration: BoxDecoration(
                color: AppColors.secondaryContainer,
                borderRadius: BorderRadius.circular(28),
              ),
              child: Icon(icon, size: 40, color: AppColors.primary),
            ),
            const SizedBox(height: 20),
            Text(title, textAlign: TextAlign.center, style: theme.textTheme.titleLarge),
            const SizedBox(height: 8),
            Text(
              description,
              textAlign: TextAlign.center,
              style: theme.textTheme.bodyMedium?.copyWith(color: AppColors.onSurfaceVariant),
            ),
          ],
        ),
      ),
    );
  }
}
```

## 8. RecipeListView

### `lib/app/views/home/recipe_list_view.dart`

Observable kategori dibaca langsung dalam callback Obx, sebelum itemBuilder ListView, agar GetX dapat melacak dependency reactive secara benar. Versi di bawah sudah memuat perbaikan tersebut. Search dan kategori menggabungkan filter lokal dengan state yang sama.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/home_controller.dart';
import '../../themes/app_colors.dart';
import '../../widgets/empty_state.dart';
import '../../widgets/recipe_card.dart';

class RecipeListView extends GetView<HomeController> {
  const RecipeListView({super.key});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Padding(
          padding: const EdgeInsets.fromLTRB(16, 8, 16, 12),
          child: SearchBar(
            hintText: 'Cari resep masakan...',
            leading: const Icon(Icons.search_rounded),
            padding: const WidgetStatePropertyAll(EdgeInsets.symmetric(horizontal: 16)),
            onChanged: controller.search,
          ),
        ),
        SizedBox(
          height: 48,
          child: Obx(() {
            final activeCategory = controller.selectedCategory.value;

            return ListView.separated(
              scrollDirection: Axis.horizontal,
              padding: const EdgeInsets.symmetric(horizontal: 16),
              itemCount: HomeController.categories.length,
              separatorBuilder: (context, index) => const SizedBox(width: 8),
              itemBuilder: (context, index) {
                final category = HomeController.categories[index];
                final selected = activeCategory == category;

                return Center(
                  child: ChoiceChip(
                    label: Text(category),
                    selected: selected,
                    showCheckmark: false,
                    selectedColor: AppColors.primary,
                    backgroundColor: AppColors.secondaryContainer,
                    side: BorderSide.none,
                    shape: const StadiumBorder(),
                    labelStyle: TextStyle(
                      fontSize: 12,
                      fontWeight: FontWeight.w500,
                      color: selected ? Colors.white : AppColors.onSurface,
                    ),
                    onSelected: (_) => controller.changeCategory(category),
                  ),
                );
              },
            );
          }),
        ),
        const SizedBox(height: 12),
        Expanded(
          child: Obx(() {
            final recipes = controller.visibleRecipes;

            if (recipes.isEmpty) {
              return const EmptyState(
                icon: Icons.search_off_rounded,
                title: 'Resep tidak ditemukan',
                description: 'Coba gunakan kata kunci atau kategori lain.',
              );
            }

            return ListView.builder(
              padding: const EdgeInsets.fromLTRB(16, 4, 16, 88),
              itemCount: recipes.length,
              itemBuilder: (context, index) {
                final recipe = recipes[index];

                return RecipeCard(
                  name: recipe.name,
                  minutes: recipe.minutes,
                  servings: recipe.servings,
                  difficulty: recipe.difficulty,
                  isFavorite: recipe.favorite,
                );
              },
            );
          }),
        ),
      ],
    );
  }
}
```

## 9. FavoriteView

### `lib/app/views/favorite/favorite_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/home_controller.dart';
import '../../widgets/empty_state.dart';
import '../../widgets/recipe_card.dart';

class FavoriteView extends GetView<HomeController> {
  const FavoriteView({super.key});

  @override
  Widget build(BuildContext context) {
    final recipes = controller.favoriteRecipes;

    if (recipes.isEmpty) {
      return const EmptyState(
        icon: Icons.favorite_border_rounded,
        title: 'Belum ada resep favorit',
        description: 'Simpan resep favorit agar mudah ditemukan kembali.',
      );
    }

    return ListView.builder(
      padding: const EdgeInsets.all(16),
      itemCount: recipes.length,
      itemBuilder: (context, index) {
        final recipe = recipes[index];

        return RecipeCard(
          name: recipe.name,
          minutes: recipe.minutes,
          servings: recipe.servings,
          difficulty: recipe.difficulty,
          isFavorite: recipe.favorite,
        );
      },
    );
  }
}
```

## 10. ProfileView

### `lib/app/views/profile/profile_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/auth_controller.dart';
import '../../themes/app_colors.dart';

class ProfileView extends GetView<AuthController> {
  const ProfileView({super.key});

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    final email = controller.email;
    final username = email.isEmpty ? 'Pengguna DapurKu' : email.split('@').first;
    final initial = username.isEmpty ? 'D' : username[0].toUpperCase();

    return ListView(
      padding: const EdgeInsets.all(20),
      children: [
        const SizedBox(height: 16),
        Center(
          child: CircleAvatar(
            radius: 42,
            backgroundColor: AppColors.primaryContainer,
            child: Text(
              initial,
              style: const TextStyle(
                fontSize: 32,
                fontWeight: FontWeight.w600,
                color: AppColors.onPrimaryContainer,
              ),
            ),
          ),
        ),
        const SizedBox(height: 16),
        Text(
          username,
          textAlign: TextAlign.center,
          style: theme.textTheme.headlineSmall?.copyWith(fontWeight: FontWeight.w600),
        ),
        const SizedBox(height: 6),
        Text(
          email,
          textAlign: TextAlign.center,
          style: theme.textTheme.bodyMedium?.copyWith(color: AppColors.onSurfaceVariant),
        ),
        const SizedBox(height: 32),
        Text('Akun', style: theme.textTheme.titleMedium?.copyWith(fontWeight: FontWeight.w600)),
        const SizedBox(height: 12),
        Container(
          decoration: BoxDecoration(
            color: AppColors.surfaceVariant,
            borderRadius: BorderRadius.circular(20),
          ),
          child: Column(
            children: [
              ListTile(
                leading: const Icon(Icons.email_outlined),
                title: const Text('Alamat email'),
                subtitle: Text(email),
              ),
              const Divider(indent: 16, endIndent: 16),
              const ListTile(
                leading: Icon(Icons.shield_outlined),
                title: Text('Status akun'),
                subtitle: Text('Sudah login'),
              ),
            ],
          ),
        ),
        const SizedBox(height: 24),
        Text('Tentang aplikasi', style: theme.textTheme.titleMedium?.copyWith(fontWeight: FontWeight.w600)),
        const SizedBox(height: 12),
        Container(
          decoration: BoxDecoration(
            color: AppColors.surfaceVariant,
            borderRadius: BorderRadius.circular(20),
          ),
          child: const Column(
            children: [
              ListTile(
                leading: Icon(Icons.restaurant_menu_rounded),
                title: Text('DapurKu'),
                subtitle: Text('Buku resep masakan pribadi'),
              ),
              Divider(indent: 16, endIndent: 16),
              ListTile(
                leading: Icon(Icons.info_outline_rounded),
                title: Text('Versi aplikasi'),
                subtitle: Text('1.0.0'),
              ),
            ],
          ),
        ),
        const SizedBox(height: 28),
        Obx(() {
          final loading = controller.isLoading.value;

          return OutlinedButton.icon(
            onPressed: loading ? null : _confirmLogout,
            style: OutlinedButton.styleFrom(
              foregroundColor: AppColors.error,
              side: const BorderSide(color: AppColors.error),
              minimumSize: const Size.fromHeight(48),
            ),
            icon: const Icon(Icons.logout_rounded),
            label: Text(loading ? 'Memproses...' : 'Keluar dari akun'),
          );
        }),
        const SizedBox(height: 24),
      ],
    );
  }

  Future<void> _confirmLogout() async {
    final confirmed = await Get.dialog<bool>(
      AlertDialog(
        title: const Text('Keluar dari akun?'),
        content: const Text('Kamu perlu login kembali untuk mengakses resep.'),
        actions: [
          TextButton(onPressed: () => Get.back(result: false), child: const Text('Batal')),
          FilledButton(
            style: FilledButton.styleFrom(backgroundColor: AppColors.error, foregroundColor: Colors.white),
            onPressed: () => Get.back(result: true),
            child: const Text('Keluar'),
          ),
        ],
      ),
    );

    if (confirmed == true) await controller.logout();
  }
}
```

## 11. Main navigation

### `lib/app/views/home/home_view.dart`

Ganti seluruh isi file. IndexedStack mempertahankan posisi scroll dan state ketika pengguna berpindah tab. FAB hanya ditampilkan pada halaman Resep; dalam rancangan ini dinonaktifkan sampai memiliki form yang benar-benar berfungsi.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/home_controller.dart';
import '../../themes/app_colors.dart';
import '../favorite/favorite_view.dart';
import '../profile/profile_view.dart';
import 'recipe_list_view.dart';

class HomeView extends GetView<HomeController> {
  const HomeView({super.key});

  @override
  Widget build(BuildContext context) {
    return Obx(() {
      final index = controller.selectedIndex.value;

      return Scaffold(
        appBar: _buildAppBar(index),
        body: IndexedStack(
          index: index,
          children: const [RecipeListView(), FavoriteView(), ProfileView()],
        ),
        floatingActionButton: index == 0
            ? const FloatingActionButton(
                tooltip: 'Tambah resep',
                onPressed: null,
                child: Icon(Icons.add_rounded, size: 30),
              )
            : null,
        floatingActionButtonLocation: FloatingActionButtonLocation.endFloat,
        bottomNavigationBar: NavigationBar(
          selectedIndex: index,
          onDestinationSelected: (value) {
            FocusScope.of(context).unfocus();
            controller.changeTab(value);
          },
          destinations: const [
            NavigationDestination(
              icon: Icon(Icons.restaurant_menu_outlined),
              selectedIcon: Icon(Icons.restaurant_menu_rounded),
              label: 'Resep',
            ),
            NavigationDestination(
              icon: Icon(Icons.favorite_border_rounded),
              selectedIcon: Icon(Icons.favorite_rounded),
              label: 'Favorit',
            ),
            NavigationDestination(
              icon: Icon(Icons.person_outline_rounded),
              selectedIcon: Icon(Icons.person_rounded),
              label: 'Profil',
            ),
          ],
        ),
      );
    });
  }

  AppBar _buildAppBar(int index) {
    if (index == 0) {
      return AppBar(
        titleSpacing: 16,
        title: const Row(
          children: [
            Icon(Icons.restaurant_menu_rounded, color: AppColors.primary, size: 30),
            SizedBox(width: 10),
            Text('DapurKu', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
          ],
        ),
        actions: [
          Padding(
            padding: const EdgeInsets.only(right: 12),
            child: IconButton(
              tooltip: 'Buka profil',
              onPressed: () {
                FocusManager.instance.primaryFocus?.unfocus();
                controller.changeTab(2);
              },
              icon: const CircleAvatar(
                radius: 19,
                backgroundColor: AppColors.primaryContainer,
                child: Icon(Icons.person_rounded, color: AppColors.primary, size: 24),
              ),
            ),
          ),
        ],
      );
    }

    return AppBar(title: Text(index == 1 ? 'Resep Favorit' : 'Profil'));
  }
}
```

## 12. Update routing

### `lib/app/routes/app_pages.dart`

```dart
import 'package:get/get.dart';

import '../bindings/home_binding.dart';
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
      binding: HomeBinding(),
      middlewares: [AuthMiddleware()],
    ),
  ];
}
```

## 13. Widget test

### `test/widget_test.dart`

Ganti isi file sebelumnya. Pengujian meliputi routing session, navigasi dan reaktivitas category chips.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:get/get.dart';

import 'package:dapurku/app.dart';
import 'package:dapurku/app/bindings/app_binding.dart';
import 'package:dapurku/app/controllers/home_controller.dart';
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

Future<void> pumpApp(WidgetTester tester, {required bool loggedIn}) async {
  Get.put<AuthService>(FakeAuthService(loggedIn: loggedIn), permanent: true);
  AppBinding().dependencies();
  await tester.pumpWidget(const DapurKuApp());
  await tester.pumpAndSettle();
}

void main() {
  tearDown(() => Get.reset());

  testWidgets('Menampilkan login jika session tidak tersedia', (tester) async {
    await pumpApp(tester, loggedIn: false);

    expect(find.text('Selamat datang'), findsOneWidget);
    expect(find.text('Masuk'), findsOneWidget);

    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Menampilkan navigasi jika session tersedia', (tester) async {
    await pumpApp(tester, loggedIn: true);

    expect(find.byType(NavigationBar), findsOneWidget);
    expect(find.text('DapurKu'), findsWidgets);

    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Pengguna dapat berpindah ke tab profil', (tester) async {
    await pumpApp(tester, loggedIn: true);

    await tester.tap(find.descendant(
      of: find.byType(NavigationBar),
      matching: find.text('Profil'),
    ));
    await tester.pumpAndSettle();

    final navigationBar = tester.widget<NavigationBar>(find.byType(NavigationBar));
    expect(navigationBar.selectedIndex, 2);
    expect(find.text('demo@dapurku.test'), findsWidgets);

    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Category chip memperbarui daftar resep', (tester) async {
    await pumpApp(tester, loggedIn: true);

    await tester.tap(find.widgetWithText(ChoiceChip, 'Camilan'));
    await tester.pumpAndSettle();

    final controller = Get.find<HomeController>();
    expect(controller.selectedCategory.value, 'Camilan');
    expect(controller.visibleRecipes.length, 1);
    expect(find.text('Pisang Goreng Krispi'), findsOneWidget);

    await tester.pumpWidget(const SizedBox.shrink());
  });
}
```

Empat widget test ini tidak menggantikan minimal empat unit test model, validator dan controller pada ketentuan ujian.

## 14. Verifikasi

```bash
df -h / /home /tmp
dart format lib test
flutter analyze
flutter test
flutter run
```

Target: analyzer tanpa error dan empat widget test lulus. Tidak perlu menjalankan `flutter clean` untuk setiap perubahan UI.

| Skenario | Hasil yang diharapkan |
|---|---|
| Login | Masuk halaman Resep |
| Search Soto Ayam | Resep Soto Ayam tampil |
| Pilih kategori Camilan setelah menghapus search | Pisang Goreng Krispi tampil |
| Search tanpa hasil | Empty state tampil |
| Tab Favorit | Tiga resep favorit contoh tampil |
| Tab Profil atau avatar | Email akun aktif tampil |
| FAB, aksi detail dan favorit | Belum aktif, tanpa pesan roadmap |
| Logout dan konfirmasi | Kembali ke login |
| Login kembali | Tab Resep aktif kembali |

## 15. Screenshot dan README

Simpan screenshot aplikasi yang benar-benar dijalankan: `screenshots/home.png`, `screenshots/favorite.png`, `screenshots/profile.png`. Screenshot home autentikasi sementara dapat dihapus ketika tidak diperlukan. Perbarui screenshot login/register jika theme baru mengubah tampilannya. Screenshot data contoh harus diganti dengan data aktual untuk dokumentasi final.

Tambahkan ke README:

```markdown
## Design System

DapurKu menggunakan Material Design 3 dengan pendekatan Google Pixel Style, Roboto, warna hijau, rounded components dan tonal surfaces.

Global theme terdapat pada lib/app/themes/ dan reusable component pada lib/app/widgets/.

## App Navigation

Navigasi utama terdiri dari Resep, Favorit, dan Profil menggunakan NavigationBar, IndexedStack dan GetX reactive state.
```

## 16. Commit

```bash
git status
git add lib/ test/ screenshots/ README.md
git diff --cached --stat
git commit -m "feat: implement design system and app navigation"
git push origin main
git log --oneline
```

Empat commit pertama mencakup fondasi aplikasi, database dan RLS, autentikasi, serta design system dan navigasi. Seluruh hasil pengujian harus diverifikasi pada perangkat sendiri sebelum commit. Jangan mengubah tanggal commit atau membuat riwayat pengembangan fiktif.

Referensi: [Material Design 3](https://m3.material.io/), [Flutter NavigationBar](https://api.flutter.dev/flutter/material/NavigationBar-class.html), [Flutter SearchBar](https://api.flutter.dev/flutter/material/SearchBar-class.html).
