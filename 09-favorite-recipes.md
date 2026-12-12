# DapurKu — Commit 09/13

**Favorite Recipes (F2) | Hari kedua — 13 Desember 2026**

Gunakan commit 01–08, termasuk file revisi commit 07. Pastikan pengujian sebelumnya lulus. Seluruh blok Dart adalah isi lengkap file, bukan tambahan parsial. Tidak ada dependency atau perubahan schema SQL. Publishable Key, RLS, desain Material 3, dan navigasi `Get.toNamed<dynamic>()` tetap digunakan.

## 1. Target dan struktur file

- Aktifkan tombol hati dari daftar Resep, tab Favorit, dan halaman detail.
- Simpan perubahan `favorit` pada Supabase menggunakan `RecipeService.updateFavorite(id, value)` yang sudah ada.
- Gunakan pembaruan setelah server mengonfirmasi sukses, bukan optimistic update. Jika gagal, status lama dipertahankan dan error tampil di halaman.
- Nonaktifkan aksi favorit lain selama request daftar berjalan; detail mencegah edit, hapus dan refresh bersamaan dengan perubahan favorit.
- Setelah toggle di daftar, muat ulang kedua feed dari server. Setelah toggle di detail, perbarui model detail dan muat ulang kedua feed saat kembali ke home.
- Search dan kategori tetap dipertahankan. Pagination kembali ke halaman pertama setelah refresh agar offset tidak salah saat anggota daftar favorit berubah.

Jalankan dari root project:

```bash
mkdir -p test/controllers
touch test/controllers/favorite_controller_test.dart
```

File baru:

```text
test/controllers/favorite_controller_test.dart
```

File diperbarui:

```text
lib/app/controllers/home_controller.dart
lib/app/widgets/recipe_card.dart
lib/app/widgets/recipe_feed_view.dart
lib/app/views/home/recipe_list_view.dart
lib/app/views/favorite/favorite_view.dart
lib/app/controllers/recipe_detail_controller.dart
lib/app/views/recipe/recipe_detail_view.dart
test/helpers/fake_recipe_service.dart
test/widget_test.dart
README.md
```

`RecipeService`, `RecipeModel`, `RecipeFeed`, `HomeBinding`, route, dan schema tidak perlu diubah. Service sudah memeriksa hasil update sehingga ID yang tidak tersedia atau akses ditolak tidak dianggap berhasil.

## 2. HomeController

HomeController mengelola status request favorit di kedua tab. Setelah perubahan berhasil, `refreshAll()` mengambil data server dan mempertahankan parameter pencarian serta kategori.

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
      : _service = service,
        recipeFeed = RecipeFeed(service),
        favoriteFeed = RecipeFeed(service, favoritesOnly: true);

  final RecipeService _service;
  final updatingFavoriteId = Rxn<int>();
  final favoriteError = RxnString();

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

  Future<void> toggleFavorite(RecipeModel recipe) async {
    final id = recipe.id;
    if (isClosed || id == null || updatingFavoriteId.value != null) return;
    updatingFavoriteId.value = id;
    favoriteError.value = null;
    try {
      await _service.updateFavorite(id, !recipe.isFavorite);
      if (!isClosed) await refreshAll();
    } on RecipeFailure catch (error) {
      if (!isClosed) favoriteError.value = error.message;
    } catch (_) {
      if (!isClosed) favoriteError.value = 'Gagal memperbarui favorit. Silakan coba lagi.';
    } finally {
      if (!isClosed) updatingFavoriteId.value = null;
    }
  }

  Future<void> openRecipeDetail(int recipeId) async {
    if (isClosed || updatingFavoriteId.value != null) return;
    await Get.toNamed<dynamic>(AppRoutes.recipeDetail, arguments: recipeId);
    if (!isClosed) await refreshAll();
  }

  Future<void> openRecipeForm({int? recipeId}) async {
    if (isClosed || updatingFavoriteId.value != null) return;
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

## 3. RecipeCard

Tombol hati menunjukkan status resep dan spinner untuk resep yang sedang diperbarui. Card tidak mengakses database.

### `lib/app/widgets/recipe_card.dart`

```dart
import 'package:flutter/material.dart';

import '../themes/app_colors.dart';

class RecipeCard extends StatelessWidget {
  final String name;
  final int minutes;
  final int servings;
  final String difficulty;
  final bool isFavorite;
  final bool isFavoriteLoading;
  final String? imageAsset;
  final String? imageUrl;
  final VoidCallback? onTap;
  final VoidCallback? onEditPressed;
  final VoidCallback? onFavoritePressed;

  const RecipeCard({
    super.key,
    required this.name,
    required this.minutes,
    required this.servings,
    required this.difficulty,
    required this.isFavorite,
    this.isFavoriteLoading = false,
    this.imageAsset,
    this.imageUrl,
    this.onTap,
    this.onEditPressed,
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
              Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  IconButton(
                    tooltip: isFavoriteLoading
                        ? 'Memperbarui favorit'
                        : (isFavorite ? 'Hapus dari favorit' : 'Tambahkan ke favorit'),
                    onPressed: isFavoriteLoading ? null : onFavoritePressed,
                    disabledColor: isFavorite ? AppColors.primary : AppColors.onSurfaceVariant,
                    icon: isFavoriteLoading
                        ? const SizedBox(width: 20, height: 20, child: CircularProgressIndicator(strokeWidth: 2))
                        : Icon(isFavorite ? Icons.favorite_rounded : Icons.favorite_border_rounded),
                    color: isFavorite ? AppColors.primary : AppColors.onSurface,
                  ),
                  if (onEditPressed != null)
                    IconButton(
                      tooltip: 'Edit resep',
                      onPressed: onEditPressed,
                      icon: const Icon(Icons.edit_outlined),
                      color: AppColors.primary,
                    ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildImage() {
    final url = imageUrl?.trim();
    final uri = url == null ? null : Uri.tryParse(url);

    if (uri != null && uri.scheme == 'https' && uri.host.isNotEmpty) {
      return Image.network(
        uri.toString(),
        fit: BoxFit.cover,
        errorBuilder: (context, error, stackTrace) => _placeholder(),
      );
    }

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

## 4. RecipeFeedView

State request dan pesan kegagalan dibaca langsung dalam `Obx`. Callback dari card diteruskan ke HomeController.

### `lib/app/widgets/recipe_feed_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../controllers/recipe_feed.dart';
import '../models/recipe_model.dart';
import 'empty_state.dart';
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
              child: Text(actionError, style: TextStyle(color: Theme.of(context).colorScheme.error)),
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

## 5. Halaman daftar

Hubungkan callback favorit pada daftar utama.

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
              updatingFavoriteId: controller.updatingFavoriteId,
              favoriteError: controller.favoriteError,
              onFavorite: controller.toggleFavorite,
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

Gunakan callback dan state yang sama pada tab Favorit.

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
      updatingFavoriteId: controller.updatingFavoriteId,
      favoriteError: controller.favoriteError,
      onFavorite: controller.toggleFavorite,
      onDetail: controller.openRecipeDetail,
      onEdit: (id) => controller.openRecipeForm(recipeId: id),
      emptyIcon: Icons.favorite_border_rounded,
      emptyTitle: 'Belum ada resep favorit',
      emptyDescription: 'Simpan resep favorit agar mudah ditemukan kembali.',
    );
  }
}
```

## 6. Detail resep

Detail menyimpan status favorit melalui service dan memperbarui model hanya setelah berhasil. Bahan dan informasi lain tetap dipertahankan dengan `copyWith`.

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
    if (isClosed || isLoading.value || isDeleting.value || isUpdatingFavorite.value) return;
    isLoading.value = true;
    loadError.value = null;
    deleteError.value = null;
    favoriteError.value = null;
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

  Future<void> toggleFavorite() async {
    final current = recipe.value;
    if (isClosed || current == null || isLoading.value || isDeleting.value ||
        isEditing.value || isUpdatingFavorite.value || loadError.value != null) return;
    isUpdatingFavorite.value = true;
    favoriteError.value = null;
    try {
      final next = !current.isFavorite;
      await _service.updateFavorite(recipeId, next);
      if (!isClosed) recipe.value = current.copyWith(isFavorite: next);
    } on RecipeFailure catch (error) {
      if (!isClosed) favoriteError.value = error.message;
    } catch (_) {
      if (!isClosed) favoriteError.value = 'Gagal memperbarui favorit. Silakan coba lagi.';
    } finally {
      if (!isClosed) isUpdatingFavorite.value = false;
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
      if (saved == true && !isClosed) await loadRecipe();
    } finally {
      if (!isClosed) isEditing.value = false;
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

Tombol hati di app bar aktif. Pesan kegagalan ditampilkan pada konten detail; tombol hati dapat ditekan lagi setelah request selesai.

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
    if (controller.isDeleting.value || controller.isEditing.value || controller.isUpdatingFavorite.value) return;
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
            Container(
              key: const ValueKey('favorite-error'),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(color: AppColors.errorContainer, borderRadius: BorderRadius.circular(16)),
              child: Text(favoriteError!, style: const TextStyle(color: AppColors.error)),
            ),
            const SizedBox(height: 16),
          ],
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

## 7. Pengujian

Fake service mengubah data di memori dan mencatat request tanpa koneksi ke Supabase.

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
  bool failFavorite = false;
  final favoriteUpdates = <({int id, bool value})>[];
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
  Future<void> updateFavorite(int id, bool isFavorite) async {
    favoriteUpdates.add((id: id, value: isFavorite));
    if (failFavorite) throw const RecipeFailure('Gagal memperbarui favorit.');
    final index = data.indexWhere((item) => item.id == id);
    if (index == -1) throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
    data[index] = data[index].copyWith(isFavorite: isFavorite);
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

Enam unit test baru menguji sinkronisasi, pencegahan request ganda, dan kegagalan.

### `test/controllers/favorite_controller_test.dart`

```dart
import 'package:dapurku/app/controllers/home_controller.dart';
import 'package:dapurku/app/controllers/recipe_detail_controller.dart';
import 'package:flutter_test/flutter_test.dart';

import '../helpers/fake_recipe_service.dart';

void main() {
  late FakeRecipeService service;
  late HomeController home;
  late RecipeDetailController detail;

  setUp(() {
    service = FakeRecipeService();
    home = HomeController(service);
    detail = RecipeDetailController(service, recipeId: 1);
  });

  tearDown(() {
    home.onClose();
  });

  test('Tambah favorit menyinkronkan daftar utama dan favorit', () async {
    await home.refreshAll();
    final recipe = home.visibleRecipes.firstWhere((item) => item.id == 2);
    await home.toggleFavorite(recipe);
    expect(service.favoriteUpdates, [(id: 2, value: true)]);
    expect(home.visibleRecipes.firstWhere((item) => item.id == 2).isFavorite, isTrue);
    expect(home.favoriteRecipes.any((item) => item.id == 2), isTrue);
    expect(home.updatingFavoriteId.value, isNull);
  });

  test('Hapus favorit mengeluarkan resep dari tab favorit', () async {
    await home.refreshAll();
    final recipe = home.favoriteRecipes.firstWhere((item) => item.id == 1);
    await home.toggleFavorite(recipe);
    expect(service.favoriteUpdates, [(id: 1, value: false)]);
    expect(home.visibleRecipes.firstWhere((item) => item.id == 1).isFavorite, isFalse);
    expect(home.favoriteRecipes.any((item) => item.id == 1), isFalse);
  });

  test('Request favorit ganda dicegah dan filter tetap dipertahankan', () async {
    home.selectedCategory.value = 'Camilan';
    home.searchQuery.value = 'Pisang';
    await home.refreshAll();
    final recipe = home.visibleRecipes.single;
    final first = home.toggleFavorite(recipe);
    final second = home.toggleFavorite(recipe);
    await Future.wait([first, second]);
    expect(service.favoriteUpdates, [(id: 2, value: true)]);
    expect(home.visibleRecipes.single.id, 2);
    expect(home.visibleRecipes.single.isFavorite, isTrue);
    expect(home.selectedCategory.value, 'Camilan');
    expect(home.searchQuery.value, 'Pisang');
  });

  test('Gagal memperbarui favorit mempertahankan status dan bisa dicoba ulang', () async {
    await home.refreshAll();
    final recipe = home.visibleRecipes.firstWhere((item) => item.id == 2);
    service.failFavorite = true;
    await home.toggleFavorite(recipe);
    expect(home.favoriteError.value, 'Gagal memperbarui favorit.');
    expect(home.visibleRecipes.firstWhere((item) => item.id == 2).isFavorite, isFalse);
    expect(home.favoriteRecipes.any((item) => item.id == 2), isFalse);
    expect(home.updatingFavoriteId.value, isNull);
    service.failFavorite = false;
    await home.toggleFavorite(recipe);
    expect(home.favoriteError.value, isNull);
    expect(home.favoriteRecipes.any((item) => item.id == 2), isTrue);
  });

  test('Detail mengubah favorit tanpa menghilangkan bahan dan mencegah request ganda', () async {
    await detail.loadRecipe();
    final first = detail.toggleFavorite();
    final second = detail.toggleFavorite();
    await Future.wait([first, second]);
    expect(service.favoriteUpdates, [(id: 1, value: false)]);
    expect(detail.recipe.value?.isFavorite, isFalse);
    expect(detail.recipe.value?.ingredients.single.name, 'Ayam');
    expect(detail.isUpdatingFavorite.value, isFalse);
  });

  test('Gagal mengubah favorit dari detail tidak mengubah model', () async {
    await detail.loadRecipe();
    service.failFavorite = true;
    await detail.toggleFavorite();
    expect(detail.favoriteError.value, 'Gagal memperbarui favorit.');
    expect(detail.recipe.value?.isFavorite, isTrue);
    expect(detail.isUpdatingFavorite.value, isFalse);
    service.failFavorite = false;
    await detail.toggleFavorite();
    expect(detail.favoriteError.value, isNull);
    expect(detail.recipe.value?.isFavorite, isFalse);
  });
}
```

Pertahankan pengujian sebelumnya dan tambahkan tiga widget test favorit.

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

  testWidgets('Favorit dari card muncul pada tab Favorit', (tester) async {
    await pumpApp(tester, loggedIn: true);
    final card = find.ancestor(of: find.text('Pisang Goreng Krispi'), matching: find.byType(Card));
    await tester.tap(find.descendant(of: card, matching: find.byTooltip('Tambahkan ke favorit')));
    await tester.pumpAndSettle();
    final home = Get.find<HomeController>();
    expect(home.visibleRecipes.firstWhere((item) => item.id == 2).isFavorite, isTrue);
    await tester.tap(find.descendant(of: find.byType(NavigationBar), matching: find.text('Favorit')));
    await tester.pumpAndSettle();
    expect(find.text('Pisang Goreng Krispi'), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Hapus favorit dari tab favorit menyinkronkan daftar resep', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.descendant(of: find.byType(NavigationBar), matching: find.text('Favorit')));
    await tester.pumpAndSettle();
    final card = find.ancestor(of: find.text('Soto Ayam'), matching: find.byType(Card));
    await tester.tap(find.descendant(of: card, matching: find.byTooltip('Hapus dari favorit')));
    await tester.pumpAndSettle();
    expect(find.text('Soto Ayam'), findsNothing);
    final home = Get.find<HomeController>();
    expect(home.visibleRecipes.firstWhere((item) => item.id == 1).isFavorite, isFalse);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Favorit pada detail diperbarui dan daftar disegarkan ketika kembali', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.text('Soto Ayam'));
    await tester.pumpAndSettle();
    await tester.tap(find.byTooltip('Hapus dari favorit'));
    await tester.pumpAndSettle();
    expect(find.byTooltip('Tambahkan ke favorit'), findsOneWidget);
    await tester.tap(find.byTooltip('Kembali'));
    await tester.pumpAndSettle();
    final home = Get.find<HomeController>();
    expect(home.favoriteRecipes.any((item) => item.id == 1), isFalse);
    expect(home.visibleRecipes.firstWhere((item) => item.id == 1).isFavorite, isFalse);
    await tester.pumpWidget(const SizedBox.shrink());
  });
}
```

## 8. Jalankan dan verifikasi

```bash
dart format lib test
flutter analyze
flutter test test/controllers/favorite_controller_test.dart
flutter test test/widget_test.dart
flutter test
flutter run
```

Target: 51 test lulus (42 sebelumnya + 6 unit test + 3 widget test), jika semua file sebelumnya telah diterapkan. Jumlah ini adalah target, bukan hasil kompilasi yang telah diverifikasi.

### Pengujian manual

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| FAV-01 | Login akun demo dan tekan hati kosong pada daftar | Hati terisi dan resep muncul di Favorit |
| FAV-02 | Tekan hati terisi di tab Favorit | Resep hilang dari Favorit, tetapi tetap ada di Resep |
| FAV-03 | Buka detail dan ubah status favorit | Ikon detail berubah setelah server sukses |
| FAV-04 | Kembali dari detail | Daftar Resep dan Favorit disegarkan |
| FAV-05 | Tekan hati berkali-kali saat request berjalan | Tidak ada request ganda |
| FAV-06 | Matikan jaringan setelah daftar tampil lalu tekan hati | Pesan error tampil, status tidak diubah secara lokal |
| FAV-07 | Nyalakan jaringan lalu coba kembali | Perubahan berhasil |
| FAV-08 | Cari resep atau pilih kategori, lalu ubah favorit | Filter tetap aktif, pagination dimulai dari awal |
| FAV-09 | Logout, login kembali dengan akun sama | Status favorit tetap tersimpan di database |
| FAV-10 | Login akun kedua | Tidak melihat resep favorit akun pertama |

Jika server sudah menyimpan perubahan tetapi koneksi terputus sebelum respons diterima, status lokal bisa berbeda sampai refresh berikutnya. Gunakan pull-to-refresh untuk membaca status sebenarnya.

### Verifikasi Supabase

Jalankan di SQL Editor untuk memeriksa data akun demo:

```sql
select r.id, r.nama, r.favorit
from public.resep r
join auth.users u on u.id = r.user_id
where u.email = 'demo@dapurku.test'
order by r.id;
```

Nilai `favorit` harus mengikuti perubahan aplikasi. SQL Editor merupakan pemeriksaan administrator, bukan bukti pengujian RLS; lakukan pengujian dengan dua akun melalui aplikasi.

## 9. Screenshot dan README

Ambil screenshot dari aplikasi yang benar-benar berjalan. Perbarui `screenshots/favorite.png` dan `screenshots/recipe-detail.png` jika diperlukan.

Tambahkan ke README:

```markdown
## Favorite Recipes

Pengguna dapat menambah dan menghapus resep favorit melalui daftar resep, tab Favorit, dan halaman detail.

Status favorit disimpan pada kolom favorit di tabel resep. Daftar favorit menggunakan query server dengan filter favorit = true dan pagination. Setelah perubahan berhasil, daftar resep dan favorit disinkronkan kembali dengan Supabase. Row Level Security membatasi akses berdasarkan kepemilikan resep.
```

Centang bagian Favorite recipes pada Development Status setelah pengujian berhasil.

## 10. Commit

```bash
git status
git diff --stat
git add lib/ test/ README.md screenshots/
git commit -m "feat: implement favorite recipes"
git push origin main
git log --oneline -9
```

## 11. Definition of Done

- [ ] Toggle favorit pada card berfungsi.
- [ ] Toggle favorit pada detail berfungsi.
- [ ] Status favorit tersimpan di Supabase.
- [ ] Tab Favorit hanya memuat resep favorit dari server.
- [ ] Daftar disinkronkan setelah perubahan.
- [ ] Loading dan error handling berjalan.
- [ ] Tidak ada request toggle ganda.
- [ ] Seluruh test lulus dan flutter analyze tanpa error.
- [ ] README dan screenshot diperbarui.
- [ ] Commit kesembilan berhasil di-push.

Kode telah disusun dari file commit sebelumnya dan diperiksa secara statis. Flutter SDK serta project Supabase pengguna tidak tersedia untuk pengujian langsung di lingkungan penyusunan panduan.
