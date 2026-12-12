# DapurKu — Commit 08/13

**Recipe Detail & Delete | Hari kedua — 13 Desember 2026**

Prasyarat: gunakan commit 01–07, khususnya file `07-recipe-form-dynamic-ingredients-revised.md` dengan perbaikan `Get.toNamed<dynamic>()`. Pastikan pengujian sebelumnya lulus. Semua file Dart di bawah adalah isi lengkap file, bukan potongan tambahan. Tidak perlu mengubah database, dependencies, Publishable Key, atau konfigurasi autentikasi.

## 1. Target dan struktur file

- Ketuk card pada daftar Resep atau Favorit untuk membuka detail berdasarkan ID.
- Detail menggunakan query relasi `fetchRecipeById()` yang sudah tersedia, bukan data ringkasan dari daftar.
- Tampilkan foto HTTPS dengan fallback, kategori, nama, waktu, porsi, tingkat kesulitan, status favorit, bahan dan langkah memasak.
- Edit dari detail menggunakan form yang sudah ada; muat ulang detail setelah edit berhasil.
- Hapus dengan dialog konfirmasi, loading, penanganan error, dan sinkronisasi kedua daftar.
- RLS tetap berlaku pada query detail dan delete; foreign key `ON DELETE CASCADE` menghapus bahan otomatis.
- Tombol edit langsung di card tetap tersedia. Status favorit pada detail hanya indikator; toggle belum diaktifkan.

Jalankan dari root project:

```bash
mkdir -p lib/app/views/recipe lib/app/controllers lib/app/bindings test/controllers
touch lib/app/controllers/recipe_detail_controller.dart lib/app/bindings/recipe_detail_binding.dart lib/app/views/recipe/recipe_detail_view.dart test/controllers/recipe_detail_controller_test.dart
```

File baru:

```text
lib/app/controllers/recipe_detail_controller.dart
lib/app/bindings/recipe_detail_binding.dart
lib/app/views/recipe/recipe_detail_view.dart
test/controllers/recipe_detail_controller_test.dart
```

File diperbarui:

```text
lib/app/routes/app_routes.dart
lib/app/routes/app_pages.dart
lib/app/controllers/home_controller.dart
lib/app/widgets/recipe_feed_view.dart
lib/app/views/home/recipe_list_view.dart
lib/app/views/favorite/favorite_view.dart
test/helpers/fake_recipe_service.dart
test/widget_test.dart
README.md
```

## 2. Controller detail

Controller menggunakan RecipeService dari commit 05. State detail terpisah dari form dan daftar. Request baru diblokir selama pemuatan atau penghapusan; hasil request tidak diterapkan jika controller sudah ditutup. Error delete dipisahkan dari error pemuatan sehingga detail tetap terlihat ketika penghapusan gagal. Jika hasil delete tidak pasti karena koneksi terputus, muat ulang detail atau kembali ke daftar untuk memeriksa apakah data masih ada.

### `lib/app/controllers/recipe_detail_controller.dart`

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
  final loadError = RxnString();
  final deleteError = RxnString();

  @override
  void onInit() {
    super.onInit();
    unawaited(loadRecipe());
  }

  Future<void> loadRecipe() async {
    if (isClosed || isLoading.value || isDeleting.value) return;
    isLoading.value = true;
    loadError.value = null;
    deleteError.value = null;
    try {
      final result = await _service.fetchRecipeById(recipeId);
      if (!isClosed) recipe.value = result;
    } on RecipeFailure catch (error) {
      if (!isClosed) loadError.value = error.message;
    } catch (_) {
      if (!isClosed) loadError.value = 'Gagal memuat resep. Silakan coba lagi.';
    } finally {
      if (!isClosed) isLoading.value = false;
    }
  }

  Future<void> openEdit() async {
    if (isClosed || isEditing.value || isDeleting.value ||
        isLoading.value || recipe.value == null || loadError.value != null) {
      return;
    }
    isEditing.value = true;
    try {
      final saved = await Get.toNamed<dynamic>(
        AppRoutes.recipeForm,
        arguments: recipeId,
      );
      if (saved == true && !isClosed) await loadRecipe();
    } finally {
      if (!isClosed) isEditing.value = false;
    }
  }

  Future<bool> deleteRecipe() async {
    if (isClosed || isDeleting.value || isLoading.value ||
        isEditing.value || recipe.value == null || loadError.value != null) {
      return false;
    }
    isDeleting.value = true;
    deleteError.value = null;
    try {
      await _service.deleteRecipe(recipeId);
      return !isClosed;
    } on RecipeFailure catch (error) {
      if (!isClosed) deleteError.value = error.message;
      return false;
    } catch (_) {
      if (!isClosed) deleteError.value = 'Gagal menghapus resep. Silakan coba lagi.';
      return false;
    } finally {
      if (!isClosed) isDeleting.value = false;
    }
  }
}
```

## 3. Binding dan route

Route detail menerima ID resep, bukan objek model. AuthMiddleware memastikan pengguna sudah memiliki sesi. Binding menggunakan RecipeService yang sama dengan HomeController. Tidak ada akses Supabase langsung dari View atau Controller.

### `lib/app/bindings/recipe_detail_binding.dart`

```dart
import 'package:get/get.dart';

import '../controllers/recipe_detail_controller.dart';
import '../services/recipe_service.dart';

class RecipeDetailBinding extends Bindings {
  @override
  void dependencies() {
    if (!Get.isRegistered<RecipeService>()) {
      Get.lazyPut<RecipeService>(() => RecipeService());
    }
    final recipeId = Get.arguments as int;
    Get.lazyPut<RecipeDetailController>(
      () => RecipeDetailController(Get.find<RecipeService>(), recipeId: recipeId),
    );
  }
}
```

### `lib/app/routes/app_routes.dart`

```dart
abstract class AppRoutes {
  static const login = '/login';
  static const register = '/register';
  static const home = '/home';
  static const recipeDetail = '/recipe-detail';
  static const recipeForm = '/recipe-form';
}
```

### `lib/app/routes/app_pages.dart`

```dart
import 'package:get/get.dart';

import '../bindings/home_binding.dart';
import '../bindings/recipe_form_binding.dart';
import '../bindings/recipe_detail_binding.dart';
import '../middlewares/auth_middleware.dart';
import '../views/auth/login_view.dart';
import '../views/auth/register_view.dart';
import '../views/home/home_view.dart';
import '../views/recipe/recipe_form_view.dart';
import '../views/recipe/recipe_detail_view.dart';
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
    GetPage(
      name: AppRoutes.recipeDetail,
      page: () => const RecipeDetailView(),
      binding: RecipeDetailBinding(),
      middlewares: [AuthMiddleware()],
    ),
    GetPage(
      name: AppRoutes.recipeForm,
      page: () => const RecipeFormView(),
      binding: RecipeFormBinding(),
      middlewares: [AuthMiddleware()],
    ),
  ];
}
```

## 4. Halaman detail resep

Layout Material 3 mengikuti warna dan typography yang sudah dipilih. Foto berada di bagian atas, metadata menggunakan tonal surfaces, bahan menggunakan daftar dengan pemisah, dan tombol edit serta hapus tetap berada di bawah. Foto yang tidak valid atau gagal dimuat tidak menghalangi pembacaan resep. Dialog konfirmasi memakai `showDialog<bool>` dari Flutter, bukan named route GetX bertipe bool.

### `lib/app/views/recipe/recipe_detail_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/recipe_detail_controller.dart';
import '../../models/recipe_model.dart';
import '../../themes/app_colors.dart';
import '../../widgets/empty_state.dart';

class RecipeDetailView extends GetView<RecipeDetailController> {
  const RecipeDetailView({super.key});

  Future<void> _confirmDelete(BuildContext context, RecipeModel recipe) async {
    if (controller.isDeleting.value || controller.isEditing.value) return;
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
    if (confirmed != true || !context.mounted) return;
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
      final error = controller.loadError.value;
      final deleteError = controller.deleteError.value;
      final ready = !loading && error == null;
      final busy = loading || deleting || editing;

      return PopScope(
        canPop: !deleting,
        child: Scaffold(
          appBar: AppBar(
            leading: IconButton(
              tooltip: 'Kembali',
              onPressed: deleting ? null : () => Navigator.of(context).maybePop(),
              icon: const Icon(Icons.arrow_back_rounded),
            ),
            title: const Text('Detail resep'),
            actions: [
              if (ready && recipe != null)
                Padding(
                  padding: const EdgeInsets.only(right: 20),
                  child: Tooltip(
                    message: recipe.isFavorite ? 'Resep favorit' : 'Bukan resep favorit',
                    child: Icon(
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
                    : _RecipeContent(recipe: recipe, deleteError: deleteError, onRefresh: controller.loadRecipe),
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
  final Future<void> Function() onRefresh;

  const _RecipeContent({required this.recipe, required this.deleteError, required this.onRefresh});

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
          if (deleteError != null) ...[
            Container(
              key: const ValueKey('delete-error'),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(color: AppColors.errorContainer, borderRadius: BorderRadius.circular(16)),
              child: Text(deleteError!, style: const TextStyle(color: AppColors.error)),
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
    if (uri == null || uri.scheme != 'https' || uri.host.isEmpty) return _placeholder();
    return Image.network(
      uri.toString(),
      fit: BoxFit.cover,
      loadingBuilder: (context, child, progress) => progress == null ? child : _placeholder(),
      errorBuilder: (context, error, stackTrace) => _placeholder(),
    );
  }
}
```

## 5. Hubungkan daftar ke detail

`openRecipeDetail()` menggunakan `Get.toNamed<dynamic>()`, seperti perbaikan pada form. Daftar Resep dan Favorit dimuat ulang setelah halaman detail ditutup, termasuk ketika pengguna kembali dengan tombol sistem setelah mengedit. Filter pencarian dan kategori tetap dipertahankan. Strategi ini melakukan query ulang juga saat pengguna hanya membaca detail, untuk menjaga konsistensi tanpa menyimpan flag perubahan lintas route. Tombol edit langsung pada card tetap menggunakan method sebelumnya.

### `lib/app/controllers/home_controller.dart`

```dart
import 'dart:async';

import 'package:get/get.dart';

import '../models/recipe_model.dart';
import '../routes/app_routes.dart';
import '../services/recipe_service.dart';
import 'recipe_feed.dart';

class HomeController extends GetxController {
  HomeController(RecipeService service)
      : recipeFeed = RecipeFeed(service),
        favoriteFeed = RecipeFeed(service, favoritesOnly: true);

  final RecipeFeed recipeFeed;
  final RecipeFeed favoriteFeed;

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

  List<RecipeModel> get visibleRecipes => recipeFeed.items;
  List<RecipeModel> get favoriteRecipes => favoriteFeed.items;

  @override
  void onInit() {
    super.onInit();
    unawaited(refreshRecipes());
    unawaited(refreshFavorites());
  }

  void changeTab(int index) {
    selectedIndex.value = index;
  }

  void search(String value) {
    if (searchQuery.value == value) return;
    searchQuery.value = value;
    unawaited(_reloadRecipes(delay: const Duration(milliseconds: 350)));
  }

  void changeCategory(String category) {
    if (selectedCategory.value == category) return;
    selectedCategory.value = category;
    unawaited(refreshRecipes());
  }

  Future<void> _reloadRecipes({Duration delay = Duration.zero}) {
    return recipeFeed.reload(
      search: searchQuery.value,
      category: selectedCategory.value,
      delay: delay,
    );
  }

  Future<void> refreshRecipes() => _reloadRecipes();

  Future<void> refreshFavorites() => favoriteFeed.reload();

  Future<void> refreshAll() async {
    await Future.wait([refreshRecipes(), refreshFavorites()]);
  }

  Future<void> openRecipeDetail(int recipeId) async {
    await Get.toNamed<dynamic>(AppRoutes.recipeDetail, arguments: recipeId);
    if (!isClosed) await refreshAll();
  }

  Future<void> openRecipeForm({int? recipeId}) async {
    final saved = await Get.toNamed<dynamic>(
      AppRoutes.recipeForm,
      arguments: recipeId,
    );
    if (saved == true && !isClosed) {
      await refreshAll();
    }
  }

  Future<void> loadMoreRecipes() => recipeFeed.loadMore();

  Future<void> loadMoreFavorites() => favoriteFeed.loadMore();

  @override
  void onClose() {
    recipeFeed.dispose();
    favoriteFeed.dispose();
    super.onClose();
  }
}
```

### `lib/app/widgets/recipe_feed_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../controllers/recipe_feed.dart';
import 'empty_state.dart';
import 'recipe_card.dart';

class RecipeFeedView extends StatelessWidget {
  final RecipeFeed feed;
  final Future<void> Function() onRefresh;
  final Future<void> Function() onLoadMore;
  final String storageKey;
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
        final children = <Widget>[];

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
                onTap: recipe.id == null || onDetail == null
                    ? null
                    : () => onDetail!(recipe.id!),
                onEditPressed: recipe.id == null || onEdit == null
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
                    Text(error, textAlign: TextAlign.center),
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

### `lib/app/views/home/recipe_list_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/home_controller.dart';
import '../../themes/app_colors.dart';
import '../../widgets/recipe_feed_view.dart';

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
            final filtered = controller.searchQuery.value.trim().isNotEmpty ||
                controller.selectedCategory.value != 'Semua';

            return RecipeFeedView(
              feed: controller.recipeFeed,
              onRefresh: controller.refreshRecipes,
              onLoadMore: controller.loadMoreRecipes,
              storageKey: 'recipe-feed',
              onDetail: controller.openRecipeDetail,
              onEdit: (id) => controller.openRecipeForm(recipeId: id),
              emptyIcon: filtered ? Icons.search_off_rounded : Icons.menu_book_outlined,
              emptyTitle: filtered ? 'Resep tidak ditemukan' : 'Belum ada resep',
              emptyDescription: filtered
                  ? 'Coba gunakan kata kunci atau kategori lain.'
                  : 'Koleksi resep masakanmu akan tampil di sini.',
            );
          }),
        ),
      ],
    );
  }
}
```

### `lib/app/views/favorite/favorite_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../../controllers/home_controller.dart';
import '../../widgets/recipe_feed_view.dart';

class FavoriteView extends GetView<HomeController> {
  const FavoriteView({super.key});

  @override
  Widget build(BuildContext context) {
    return RecipeFeedView(
      feed: controller.favoriteFeed,
      onRefresh: controller.refreshFavorites,
      onLoadMore: controller.loadMoreFavorites,
      storageKey: 'favorite-feed',
      onDetail: controller.openRecipeDetail,
      onEdit: (id) => controller.openRecipeForm(recipeId: id),
      emptyIcon: Icons.favorite_border_rounded,
      emptyTitle: 'Belum ada resep favorit',
      emptyDescription: 'Simpan resep favorit agar mudah ditemukan kembali.',
    );
  }
}
```

Tidak perlu mengubah `RecipeCard`, `HomeView`, `RecipeFormView`, `RecipeFormController`, `RecipeService`, atau schema SQL. RecipeCard sudah memiliki `onTap`, dan `deleteRecipe()` pada service telah menggunakan `.delete().eq('id', id).select('id').maybeSingle()` sehingga tidak menganggap penghapusan berhasil jika tidak ada baris yang dapat dihapus.

## 6. Pengujian

Fake service perlu menyediakan operasi delete tanpa mengakses Supabase. Seluruh test sebelumnya dipertahankan. Tambahkan 4 unit test controller dan 4 widget test untuk detail, konfirmasi, penghapusan, dan edit dari detail. Target total 42 test (34 sebelumnya + 8 tambahan).

### `test/helpers/fake_recipe_service.dart`

```dart
import 'package:dapurku/app/models/recipe_model.dart';
import 'package:dapurku/app/models/ingredient_model.dart';
import 'package:dapurku/app/services/recipe_service.dart';

class FakeRecipeService extends RecipeService {
  final List<RecipeModel> data = [
    RecipeModel(
      id: 1,
      name: 'Soto Ayam',
      category: 'Makan Berat',
      minutes: 45,
      servings: 4,
      difficulty: 'sedang',
      isFavorite: true,
      ingredients: const [IngredientModel(name: 'Ayam', amount: '500 gram')],
    ),
    RecipeModel(
      id: 2,
      name: 'Pisang Goreng Krispi',
      category: 'Camilan',
      minutes: 15,
      servings: 4,
      difficulty: 'mudah',
    ),
    for (var id = 3; id <= 12; id++)
      RecipeModel(
        id: id,
        name: 'Resep $id',
        category: 'Sarapan',
        minutes: 10,
        servings: 2,
        difficulty: 'mudah',
        isFavorite: id == 12,
      ),
  ];

  final requests = <({int page, String search, String? category, bool favoritesOnly})>[];
  bool failNext = false;

  @override
  Future<List<RecipeModel>> fetchRecipes({
    int page = 0,
    int limit = RecipeService.pageSize,
    String search = '',
    String? category,
    int? maxMinutes,
    bool favoritesOnly = false,
  }) async {
    requests.add((page: page, search: search, category: category, favoritesOnly: favoritesOnly));

    if (failNext) {
      failNext = false;
      throw const RecipeFailure('Koneksi bermasalah.');
    }

    return data.where((recipe) {
      return recipe.name.toLowerCase().contains(search.toLowerCase()) &&
          (category == null || category == 'Semua' || recipe.category == category) &&
          (maxMinutes == null || recipe.minutes <= maxMinutes) &&
          (!favoritesOnly || recipe.isFavorite);
    }).skip(page * limit).take(limit).toList();
  }

  bool failSave = false;
  bool failDetail = false;
  bool failDelete = false;
  final deletedIds = <int>[];
  RecipeModel? lastSaved;

  @override
  Future<RecipeModel> fetchRecipeById(int id) async {
    if (failDetail) throw const RecipeFailure('Gagal memuat resep.');
    for (final recipe in data) {
      if (recipe.id == id) return recipe;
    }
    throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
  }

  @override
  Future<int> saveRecipe(RecipeModel recipe) async {
    if (failSave) throw const RecipeFailure('Gagal menyimpan resep.');
    lastSaved = recipe;
    if (recipe.id == null) {
      final id = data.fold<int>(0, (max, item) => (item.id ?? 0) > max ? item.id! : max) + 1;
      data.insert(0, recipe.copyWith(id: id));
      return id;
    }
    final index = data.indexWhere((item) => item.id == recipe.id);
    if (index == -1) throw const RecipeFailure('Resep tidak ditemukan.');
    data[index] = recipe.copyWith(isFavorite: data[index].isFavorite);
    return recipe.id!;
  }
  @override
  Future<void> deleteRecipe(int id) async {
    if (failDelete) throw const RecipeFailure('Gagal menghapus resep.');
    final index = data.indexWhere((item) => item.id == id);
    if (index == -1) throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
    data.removeAt(index);
    deletedIds.add(id);
  }
}
```

### `test/controllers/recipe_detail_controller_test.dart`

```dart
import 'package:dapurku/app/controllers/recipe_detail_controller.dart';
import 'package:flutter_test/flutter_test.dart';

import '../helpers/fake_recipe_service.dart';

void main() {
  late FakeRecipeService service;
  late RecipeDetailController controller;

  setUp(() {
    service = FakeRecipeService();
    controller = RecipeDetailController(service, recipeId: 1);
  });

  test('Detail memuat resep dan bahan sesuai ID', () async {
    await controller.loadRecipe();
    expect(controller.recipe.value?.name, 'Soto Ayam');
    expect(controller.recipe.value?.ingredients.single.name, 'Ayam');
    expect(controller.loadError.value, isNull);
    expect(controller.isLoading.value, isFalse);
  });

  test('Gagal memuat detail dapat dicoba lagi', () async {
    service.failDetail = true;
    await controller.loadRecipe();
    expect(controller.loadError.value, isNotNull);
    expect(controller.isLoading.value, isFalse);
    service.failDetail = false;
    await controller.loadRecipe();
    expect(controller.recipe.value?.id, 1);
    expect(controller.loadError.value, isNull);
  });

  test('Hapus resep menggunakan ID yang benar dan mencegah request ganda', () async {
    await controller.loadRecipe();
    final first = controller.deleteRecipe();
    final second = controller.deleteRecipe();
    expect(await second, isFalse);
    expect(await first, isTrue);
    expect(service.deletedIds, [1]);
    expect(service.data.any((item) => item.id == 1), isFalse);
    expect(controller.isDeleting.value, isFalse);
  });

  test('Gagal hapus mempertahankan resep dan dapat dicoba ulang', () async {
    await controller.loadRecipe();
    service.failDelete = true;
    expect(await controller.deleteRecipe(), isFalse);
    expect(controller.deleteError.value, 'Gagal menghapus resep.');
    expect(controller.recipe.value?.id, 1);
    expect(service.deletedIds, isEmpty);
    expect(controller.isDeleting.value, isFalse);
    service.failDelete = false;
    expect(await controller.deleteRecipe(), isTrue);
    expect(controller.deleteError.value, isNull);
  });
}
```

### `test/widget_test.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:get/get.dart';

import 'package:dapurku/app.dart';
import 'package:dapurku/app/bindings/app_binding.dart';
import 'package:dapurku/app/controllers/home_controller.dart';
import 'package:dapurku/app/services/auth_service.dart';
import 'package:dapurku/app/services/recipe_service.dart';

import 'helpers/fake_recipe_service.dart';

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
  Get.put<RecipeService>(FakeRecipeService(), permanent: true);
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

  testWidgets('Pencarian mengirim kata kunci ke service', (tester) async {
    await pumpApp(tester, loggedIn: true);

    await tester.enterText(
      find.descendant(of: find.byType(SearchBar), matching: find.byType(EditableText)),
      'Soto',
    );
    await tester.pump(const Duration(milliseconds: 350));
    await tester.pumpAndSettle();

    final service = Get.find<RecipeService>() as FakeRecipeService;
    expect(service.requests.last.search, 'Soto');
    expect(service.requests.last.page, 0);
    expect(find.text('Soto Ayam'), findsOneWidget);
    expect(find.text('Pisang Goreng Krispi'), findsNothing);

    await tester.pumpWidget(const SizedBox.shrink());
  });


  testWidgets('FAB membuka form tambah resep', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.byTooltip('Tambah resep'));
    await tester.pumpAndSettle();
    expect(find.text('Tambah resep'), findsOneWidget);
    expect(find.byKey(const ValueKey('recipe-name')), findsOneWidget);
    await tester.tap(find.byTooltip('Kembali'));
    await tester.pumpAndSettle();
    expect(find.byType(NavigationBar), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Tombol edit memuat nama resep yang dipilih', (tester) async {
    await pumpApp(tester, loggedIn: true);
    final card = find.ancestor(
      of: find.text('Soto Ayam'),
      matching: find.byType(Card),
    );
    await tester.tap(find.descendant(of: card, matching: find.byTooltip('Edit resep')));
    await tester.pumpAndSettle();
    expect(find.text('Edit resep'), findsOneWidget);
    final field = tester.widget<TextFormField>(find.byKey(const ValueKey('recipe-name')));
    expect(field.initialValue, 'Soto Ayam');
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Card membuka detail resep beserta bahan', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.text('Soto Ayam'));
    await tester.pumpAndSettle();
    expect(find.text('Detail resep'), findsOneWidget);
    final scrollable = find.descendant(
      of: find.byType(ListView),
      matching: find.byType(Scrollable),
    );
    await tester.scrollUntilVisible(find.text('Soto Ayam'), 100, scrollable: scrollable);
    expect(find.text('Soto Ayam'), findsOneWidget);
    await tester.scrollUntilVisible(find.text('Ayam'), 150, scrollable: scrollable);
    expect(find.text('Ayam'), findsOneWidget);
    expect(find.text('500 gram'), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Batal hapus tidak mengubah data', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.text('Soto Ayam'));
    await tester.pumpAndSettle();
    await tester.tap(find.text('Hapus resep'));
    await tester.pumpAndSettle();
    expect(find.text('Hapus resep?'), findsOneWidget);
    await tester.tap(find.text('Batal'));
    await tester.pumpAndSettle();
    final service = Get.find<RecipeService>() as FakeRecipeService;
    expect(service.deletedIds, isEmpty);
    expect(find.text('Detail resep'), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Hapus terkonfirmasi menyegarkan kedua daftar', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.text('Soto Ayam'));
    await tester.pumpAndSettle();
    await tester.tap(find.text('Hapus resep'));
    await tester.pumpAndSettle();
    await tester.tap(find.widgetWithText(FilledButton, 'Hapus'));
    await tester.pumpAndSettle();
    final home = Get.find<HomeController>();
    final service = Get.find<RecipeService>() as FakeRecipeService;
    expect(service.deletedIds, [1]);
    expect(find.byType(NavigationBar), findsOneWidget);
    expect(home.visibleRecipes.any((item) => item.id == 1), isFalse);
    expect(home.favoriteRecipes.any((item) => item.id == 1), isFalse);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Edit dari detail membuka form dengan data asli', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.text('Soto Ayam'));
    await tester.pumpAndSettle();
    await tester.tap(find.text('Edit resep'));
    await tester.pumpAndSettle();
    expect(find.text('Edit resep'), findsOneWidget);
    final field = tester.widget<TextFormField>(find.byKey(const ValueKey('recipe-name')));
    expect(field.initialValue, 'Soto Ayam');
    await tester.tap(find.byTooltip('Kembali'));
    await tester.pumpAndSettle();
    expect(find.text('Detail resep'), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });
}
```

## 7. Jalankan dan verifikasi

```bash
dart format lib test
flutter analyze
flutter test test/controllers/recipe_detail_controller_test.dart
flutter test test/widget_test.dart
flutter test
flutter run
```

Target: `flutter analyze` tanpa error dan 42 test lulus. Target ini bukan hasil pengujian aktual; jalankan di perangkat sendiri. Tidak perlu `flutter clean` jika build berjalan normal.

### Pengujian manual

Gunakan akun demo untuk membaca seed. Buat satu resep uji baru melalui form sebelum menguji delete agar data seed tetap tersedia.

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| DETAIL-01 | Ketuk card dari daftar Resep | Detail menampilkan data sesuai ID dan relasi bahan |
| DETAIL-02 | Ketuk card dari Favorit | Detail resep yang sama terbuka |
| DETAIL-03 | Foto kosong atau URL tidak dapat dimuat | Placeholder tampil |
| DETAIL-04 | Detail tanpa langkah memasak | Pesan kosong tampil |
| DETAIL-05 | Edit nama dan jumlah bahan dari detail lalu simpan | Detail menampilkan perubahan setelah kembali |
| DETAIL-06 | Kembali ke daftar setelah edit | Daftar Resep dan Favorit diperbarui |
| DETAIL-07 | Tekan Hapus resep lalu Batal | Tidak ada data terhapus |
| DETAIL-08 | Hapus resep uji dan konfirmasi | Kembali ke daftar, resep hilang |
| DETAIL-09 | Hapus resep yang berstatus favorit | Hilang dari kedua daftar |
| DETAIL-10 | Gangguan koneksi saat membuka detail | Error state dan Coba lagi |
| DETAIL-11 | Gangguan koneksi saat hapus | Pesan error jika request gagal, cek ulang data setelah koneksi pulih |
| DETAIL-12 | Pengguna lain mencoba mengakses ID resep yang bukan miliknya | Service menolak akses melalui RLS |

### Verifikasi cascade melalui SQL Editor

Catat ID resep uji sebelum penghapusan. Ganti `123` dengan ID tersebut.

```sql
select id, nama from public.resep where id = 123;
select id, resep_id, nama from public.bahan where resep_id = 123;
```

Setelah penghapusan berhasil, kedua query harus menghasilkan 0 baris. SQL Editor biasanya memakai role administratif; pemeriksaan ini membuktikan keadaan data dan cascade, bukan isolasi RLS. Pengujian isolasi menggunakan akun berbeda seperti pada commit 02 dan pengujian final.

## 8. Screenshot dan README

Ambil screenshot aktual dari aplikasi, simpan misalnya sebagai `screenshots/recipe-detail.png` dan `screenshots/delete-confirmation.png`. Perbarui screenshot home jika dibutuhkan. Jangan memasukkan key rahasia atau password akun.

Tambahkan bagian berikut ke README:

```markdown
## Recipe Detail

Detail resep dimuat berdasarkan ID dan mencakup relasi bahan, kategori,
waktu memasak, porsi, tingkat kesulitan, foto opsional, serta langkah memasak.

Pengguna dapat mengedit resep melalui form dan menghapus resep setelah
konfirmasi. Bahan terkait dihapus otomatis melalui ON DELETE CASCADE.
Setelah perubahan, daftar resep dan favorit dimuat ulang.
```

Jika daftar status README masih tersedia, tandai Recipe management selesai setelah tambah, baca, edit, dan hapus terverifikasi. Status fitur toggle favorit belum perlu ditandai selesai.

## 9. Commit

```bash
git status
git diff --stat
git add lib/ test/ README.md screenshots/
git diff --cached --check
git commit -m "feat: implement recipe detail and delete confirmation"
git push origin main
git log --oneline -5
```

Lakukan commit setelah hasil test dan pengujian manual sesuai. Jangan memasukkan `.env` atau password.

## 10. Definition of Done

- [ ] Card dari Resep dan Favorit membuka detail melalui ID.
- [ ] Data bahan diperoleh melalui query relasi Supabase.
- [ ] Foto dan langkah opsional memiliki fallback.
- [ ] Error detail memiliki tombol Coba lagi.
- [ ] Edit dari detail memuat ulang data.
- [ ] Hapus membutuhkan konfirmasi dan menampilkan loading.
- [ ] Error delete tidak menutup halaman secara otomatis.
- [ ] Penghapusan resep dan cascade bahan terverifikasi.
- [ ] Daftar Resep dan Favorit diperbarui setelah detail ditutup.
- [ ] RLS dan AuthMiddleware tetap aktif.
- [ ] Flutter analyze dan seluruh test lulus.
- [ ] README, screenshot, dan commit diperbarui.

Catatan implementasi: foto tetap berupa URL HTTPS seperti commit 07. Tidak ada perubahan schema, upload galeri, atau toggle favorit. Kode diperiksa secara statis terhadap file sebelumnya, tetapi belum dikompilasi dengan Flutter SDK atau dijalankan pada Supabase pengguna.
