# DapurKu — Commit 06/13

**Recipe List, Search & Pagination | Hari kedua — 13 Desember 2026**

Prasyarat: commit 01–05 telah diterapkan. Gunakan database, RPC, Publishable Key, RecipeModel, IngredientModel, RecipeService, autentikasi dan desain Material 3 yang sudah tersedia. Tidak perlu menjalankan ulang schema atau memasang dependency baru.

Target commit ini adalah menampilkan data asli dari Supabase di tab Resep dan Favorit, pencarian nama melalui server, filter kategori melalui server, pagination 10 data per halaman, pull-to-refresh, loading, empty state, error state dan retry. Filter durasi, form, detail serta aksi perubahan favorit belum diaktifkan. Tidak ada data dummy dalam kode aplikasi; data contoh pada pengujian hanya berada di folder test.

## 1. Struktur file

Jalankan dari root project:

```bash
mkdir -p lib/app/controllers lib/app/widgets test/controllers test/helpers
touch lib/app/controllers/recipe_feed.dart lib/app/widgets/recipe_feed_view.dart
touch test/helpers/fake_recipe_service.dart test/controllers/recipe_feed_test.dart
```

File yang ditambah atau diganti:

```text
lib/app/controllers/recipe_feed.dart
lib/app/controllers/home_controller.dart
lib/app/bindings/home_binding.dart
lib/app/widgets/recipe_feed_view.dart
lib/app/widgets/recipe_card.dart
lib/app/views/home/recipe_list_view.dart
lib/app/views/favorite/favorite_view.dart
test/helpers/fake_recipe_service.dart
test/controllers/recipe_feed_test.dart
test/widget_test.dart
README.md
```

`home_view.dart`, `profile_view.dart`, `app.dart`, `main.dart`, model, service dan file autentikasi tidak perlu diubah. Pertahankan route dan HomeBinding yang dipasang pada route `/home`. Untuk setiap file Dart di bawah, ganti seluruh isinya.

## 2. State daftar resep

RecipeFeed mengelola satu daftar secara mandiri. Daftar utama dan favorit menggunakan instance berbeda agar pagination, error, dan loading tidak bercampur. Setiap refresh atau perubahan query menaikkan nomor request; respons dari request lama diabaikan. Pagination tidak menambah nomor halaman jika request gagal, sehingga tombol retry mengulang halaman yang sama.

Pencarian ditunda 350 ms agar tidak memanggil server untuk setiap ketukan. Perubahan query langsung membatalkan penggunaan hasil sebelumnya secara logis, termasuk saat request lama masih berjalan. Request HTTP yang terlanjur dikirim tidak dibatalkan di jaringan, tetapi hasilnya tidak akan mengubah state terbaru. Callback setelah halaman ditutup juga diabaikan.

### `lib/app/controllers/recipe_feed.dart`

```dart
import 'package:get/get.dart';

import '../models/recipe_model.dart';
import '../services/recipe_service.dart';

class RecipeFeed {
  final RecipeService _service;
  final bool favoritesOnly;

  RecipeFeed(this._service, {this.favoritesOnly = false});

  final items = <RecipeModel>[].obs;
  final isLoading = true.obs;
  final isLoadingMore = false.obs;
  final hasMore = false.obs;
  final error = RxnString();

  int _generation = 0;
  int _nextPage = 0;
  bool _disposed = false;
  String _search = '';
  String? _category;

  bool _isCurrent(int generation) =>
      !_disposed && generation == _generation;

  Future<void> reload({
    String search = '',
    String? category,
    Duration delay = Duration.zero,
  }) async {
    if (_disposed) return;

    final generation = ++_generation;
    _search = search.trim();
    _category = category;
    _nextPage = 0;
    isLoading.value = true;
    isLoadingMore.value = false;
    hasMore.value = false;
    error.value = null;
    items.clear();

    if (delay > Duration.zero) {
      await Future<void>.delayed(delay);
    }

    if (!_isCurrent(generation)) return;

    await _fetch(generation, page: 0, append: false);
  }

  Future<void> refresh() => reload(search: _search, category: _category);

  Future<void> loadMore() async {
    if (_disposed || isLoading.value || isLoadingMore.value || !hasMore.value) {
      return;
    }

    final generation = _generation;
    isLoadingMore.value = true;
    error.value = null;
    await _fetch(generation, page: _nextPage, append: true);
  }

  Future<void> _fetch(
    int generation, {
    required int page,
    required bool append,
  }) async {
    try {
      final result = await _service.fetchRecipes(
        page: page,
        limit: RecipeService.pageSize,
        search: _search,
        category: _category,
        favoritesOnly: favoritesOnly,
      );

      if (!_isCurrent(generation)) return;

      if (append) {
        final existingIds = items.map((recipe) => recipe.id).toSet();
        items.addAll(result.where((recipe) => existingIds.add(recipe.id)));
      } else {
        items.assignAll(result);
      }

      _nextPage = page + 1;
      hasMore.value = result.length == RecipeService.pageSize;
    } on RecipeFailure catch (failure) {
      if (_isCurrent(generation)) error.value = failure.message;
    } catch (_) {
      if (_isCurrent(generation)) {
        error.value = 'Gagal memuat resep. Silakan coba lagi.';
      }
    } finally {
      if (_isCurrent(generation)) {
        isLoading.value = false;
        isLoadingMore.value = false;
      }
    }
  }

  void dispose() {
    _disposed = true;
    _generation++;
  }
}
```

Pagination dimulai dari page 0. RecipeService sudah mengubahnya menjadi range 0–9, 10–19, dan seterusnya. Jika hasil kurang dari 10, daftar sudah mencapai akhir. Jika jumlah data tepat kelipatan 10, satu request tambahan dapat menghasilkan daftar kosong sebelum akhir diketahui. Tidak ada penghitungan total tambahan di server. ID dipakai untuk mencegah card duplikat ketika data berubah di antara request; pagination berbasis offset tetap dapat melewatkan data yang bergeser karena perubahan bersamaan, sehingga refresh memuat ulang dari awal.

## 3. HomeController

### `lib/app/controllers/home_controller.dart`

```dart
import 'dart:async';

import 'package:get/get.dart';

import '../models/recipe_model.dart';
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

`previewRecipes` dan `PreviewRecipe` dihapus. Tidak ada lagi `.where()` untuk pencarian atau filter kategori pada daftar aplikasi. Kata kunci dan kategori dikirim ke RecipeService. Tab Favorit menggunakan query `favorit = true`, bukan hanya memfilter sepuluh resep pada halaman pertama. Method `refreshAll()` disiapkan untuk sinkronisasi setelah perubahan resep.

## 4. Dependency injection

### `lib/app/bindings/home_binding.dart`

```dart
import 'package:get/get.dart';

import '../controllers/home_controller.dart';
import '../services/recipe_service.dart';

class HomeBinding extends Bindings {
  @override
  void dependencies() {
    if (!Get.isRegistered<RecipeService>()) {
      Get.lazyPut<RecipeService>(() => RecipeService());
    }

    Get.lazyPut<HomeController>(
      () => HomeController(Get.find<RecipeService>()),
    );
  }
}
```

Service tidak dibuat permanen. Kondisi `isRegistered` memungkinkan widget test menyediakan fake service tanpa menghubungi Supabase. HomeController mengikuti lifecycle route home.

## 5. Reusable RecipeCard

Tambahkan dukungan foto URL tanpa mengubah layout sebelumnya. Foto kosong atau gagal dimuat memakai placeholder. Asset lama tetap didukung. Tombol favorit dan aksi detail tetap menerima callback nullable.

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
  final String? imageAsset;
  final String? imageUrl;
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
    this.imageUrl,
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

## 6. Reusable RecipeFeedView

Satu widget untuk kedua tab. Gunakan `RefreshIndicator` dengan `AlwaysScrollableScrollPhysics` agar refresh tetap dapat dilakukan ketika daftar kosong atau pendek. Tombol `Muat lebih banyak` meminta halaman berikutnya. Loading halaman lanjutan tidak menghilangkan data yang sudah berhasil dimuat. Jika gagal, tampilkan retry pada footer; jika gagal pada halaman pertama, tampilkan error state penuh.

`PageStorageKey` berbeda untuk setiap daftar dan `primary: false` menghindari penggunaan scroll controller utama yang sama pada IndexedStack.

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
  final IconData emptyIcon;
  final String emptyTitle;
  final String emptyDescription;

  const RecipeFeedView({
    super.key,
    required this.feed,
    required this.onRefresh,
    required this.onLoadMore,
    required this.storageKey,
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

## 7. Halaman daftar resep

Pertahankan SearchBar dan category chips sesuai desain sebelumnya. Nilai observable kategori dibaca langsung di dalam Obx sebelum itemBuilder dijalankan, agar GetX dapat melacak perubahan state dengan benar.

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

## 8. Halaman favorit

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
      emptyIcon: Icons.favorite_border_rounded,
      emptyTitle: 'Belum ada resep favorit',
      emptyDescription: 'Simpan resep favorit agar mudah ditemukan kembali.',
    );
  }
}
```

Favorit sekarang menampilkan data asli dari server, tetapi aksi toggle belum dihubungkan. FAB, tap detail dan tombol favorit tetap dinonaktifkan sampai memiliki aksi yang berfungsi. Tidak ada snackbar yang menyebut tahapan pengembangan.

## 9. Pengujian

Widget test lama perlu diperbarui karena HomeController kini memanggil RecipeService. Gunakan fake service di folder test untuk menghindari koneksi Supabase dan memastikan hasil deterministik. Data contoh berikut tidak ikut menjadi data aplikasi.

### `test/helpers/fake_recipe_service.dart`

```dart
import 'package:dapurku/app/models/recipe_model.dart';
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
}
```

### `test/controllers/recipe_feed_test.dart`

```dart
import 'dart:async';

import 'package:dapurku/app/controllers/recipe_feed.dart';
import 'package:dapurku/app/models/recipe_model.dart';
import 'package:dapurku/app/services/recipe_service.dart';
import 'package:flutter_test/flutter_test.dart';

import '../helpers/fake_recipe_service.dart';

class PendingRecipeService extends RecipeService {
  final pending = <String, Completer<List<RecipeModel>>>{};

  @override
  Future<List<RecipeModel>> fetchRecipes({
    int page = 0,
    int limit = RecipeService.pageSize,
    String search = '',
    String? category,
    int? maxMinutes,
    bool favoritesOnly = false,
  }) {
    final completer = Completer<List<RecipeModel>>();
    pending[search] = completer;
    return completer.future;
  }
}

void main() {
  late FakeRecipeService service;
  late RecipeFeed feed;

  setUp(() {
    service = FakeRecipeService();
    feed = RecipeFeed(service);
  });

  tearDown(() => feed.dispose());

  test('Memuat sepuluh resep dan halaman berikutnya', () async {
    await feed.reload();
    expect(feed.items.length, 10);
    expect(feed.hasMore.value, isTrue);

    await feed.loadMore();
    expect(feed.items.length, 12);
    expect(feed.hasMore.value, isFalse);
    expect(service.requests.map((request) => request.page), [0, 1]);

    await feed.refresh();
    expect(feed.items.length, 10);
    expect(service.requests.last.page, 0);
  });

  test('Retry setelah kegagalan halaman pertama', () async {
    service.failNext = true;
    await feed.reload();
    expect(feed.error.value, 'Koneksi bermasalah.');
    expect(feed.isLoading.value, isFalse);
    expect(feed.items, isEmpty);

    await feed.refresh();
    expect(feed.error.value, isNull);
    expect(feed.items.length, 10);
  });

  test('Retry pagination mempertahankan data dan nomor halaman', () async {
    await feed.reload();
    service.failNext = true;
    await feed.loadMore();
    expect(feed.items.length, 10);
    expect(feed.error.value, isNotNull);
    expect(feed.isLoadingMore.value, isFalse);

    await feed.loadMore();
    expect(feed.items.length, 12);
    expect(feed.error.value, isNull);
    expect(service.requests.map((request) => request.page), [0, 1, 1]);
  });

  test('Favorit memakai query terpisah dan mencakup resep di halaman lain', () async {
    final favorites = RecipeFeed(service, favoritesOnly: true);
    addTearDown(favorites.dispose);

    await feed.reload();
    await favorites.reload();
    expect(feed.items.any((recipe) => recipe.id == 12), isFalse);
    expect(favorites.items.map((recipe) => recipe.id), [1, 12]);
    expect(service.requests.last.favoritesOnly, isTrue);
  });

  test('Respons lama tidak menimpa hasil pencarian terbaru', () async {
    final pendingService = PendingRecipeService();
    final pendingFeed = RecipeFeed(pendingService);
    addTearDown(pendingFeed.dispose);

    final oldRequest = pendingFeed.reload(search: 'Soto');
    final newRequest = pendingFeed.reload(search: 'Pisang');

    pendingService.pending['Pisang']!.complete([service.data[1]]);
    await newRequest;
    pendingService.pending['Soto']!.complete([service.data[0]]);
    await oldRequest;

    expect(pendingFeed.items.single.name, 'Pisang Goreng Krispi');
    expect(pendingFeed.isLoading.value, isFalse);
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
}
```

## 10. Menjalankan dan memeriksa aplikasi

```bash
df -h / /home /tmp
dart format lib test
flutter analyze
flutter test test/controllers/recipe_feed_test.dart
flutter test
flutter run
```

Target: lima unit test RecipeFeed baru, sepuluh unit test model yang sudah ada, dan lima widget test (20 total jika semua file sebelumnya digunakan). Angka ini merupakan target, bukan hasil eksekusi.

Login dengan akun `demo@dapurku.test` yang memiliki seed dari commit 02. Akun baru tanpa resep seharusnya menampilkan empty state; ini menunjukkan bahwa RLS membatasi data per akun, bukan error aplikasi. Akun `tester@dapurku.test` yang masih kosong juga tidak boleh melihat resep demo. Seed awal berisi 10 resep, 3 favorit dan foto URL kosong. Karena itu foto placeholder merupakan hasil yang normal.

### Uji pagination dengan lebih dari 10 resep

Untuk menguji halaman kedua tanpa form aplikasi, tambahkan satu resep contoh sebagai user demo lewat SQL Editor. Query berikut menggunakan role authenticated dan identitas akun demo, kemudian memanggil RPC yang sudah ada. Jalankan di project ujian saja. Query aman dijalankan ulang selama nama resep uji belum diubah.

```sql
begin;

select set_config(
  'request.jwt.claim.sub',
  (select id::text from auth.users where email = 'demo@dapurku.test'),
  true
);

set local role authenticated;

select public.simpan_resep(
  p_nama := 'Nasi Telur Praktis',
  p_kategori := 'Sarapan',
  p_waktu_menit := 12,
  p_porsi := 1,
  p_tingkat := 'mudah',
  p_bahan := '[{"nama":"Nasi putih","jumlah":"1 piring"},{"nama":"Telur","jumlah":"1 butir"}]'::jsonb
)
where not exists (
  select 1 from public.resep where nama = 'Nasi Telur Praktis'
);

commit;
```

Jika akun demo tidak tersedia, buat akun dan jalankan seeder sesuai commit 02 terlebih dahulu. Data tambahan ini bersifat opsional dan tidak mengubah `seed.sql`. Setelah refresh, daftar awal menampilkan 10 resep, kemudian tombol Muat lebih banyak menampilkan resep ke-11. Jika sebelumnya ada perubahan data, jumlahnya dapat berbeda.

Setelah selesai pengujian, data contoh tambahan dapat dihapus melalui SQL Editor dengan role admin. Query dibatasi pada akun demo dan nama resep uji; jalankan hanya jika kamu memang membuat data uji tersebut.

```sql
delete from public.resep
where user_id = (select id from auth.users where email = 'demo@dapurku.test')
  and nama = 'Nasi Telur Praktis';
```

### Manual testing

| Skenario | Hasil yang diharapkan |
|---|---|
| Login akun demo | Daftar menampilkan resep dari database |
| Login akun tester yang kosong | Empty state, tidak melihat data demo |
| Cari Soto | Hanya resep dengan nama yang cocok |
| Ketik kata kunci dengan cepat | Hasil sesuai kata kunci terakhir |
| Pilih kategori Camilan | Hanya resep kategori Camilan |
| Cari nama tidak tersedia | Empty state pencarian |
| Hapus kata kunci dan pilih Semua | Kembali ke daftar awal |
| Muat lebih banyak dengan 11 resep | Data tambahan muncul tanpa mengganti data sebelumnya |
| Tarik daftar ke bawah | Memuat kembali page 0 |
| Buka tab Favorit | Data favorit server, bukan hanya hasil page pertama |
| Matikan koneksi dan refresh | Error state dan tombol Coba lagi ketika request gagal |
| Nyalakan koneksi dan tekan Coba lagi | Daftar dimuat kembali |
| Gagal memuat halaman lanjutan | Resep sebelumnya tetap tampil dan retry tersedia |
| Logout lalu login akun lain | Daftar menggunakan session akun baru |

Pengujian koneksi mati bergantung pada timeout SDK dan jaringan perangkat; error tidak selalu muncul seketika. Jika SDK memerlukan waktu untuk menyelesaikan request, tunggu hingga request selesai. Tidak ada timeout tambahan yang memutus request HTTP pada implementasi ini.

## 11. Screenshot dan README

Perbarui `screenshots/home.png` dan `screenshots/favorite.png` menggunakan hasil aplikasi nyata. Screenshot empty atau error state dapat disimpan jika diperlukan. Jangan gunakan screenshot mockup sebagai bukti pengujian.

Ganti kalimat README sebelumnya yang menyatakan daftar masih memakai data lokal dengan bagian berikut:

```markdown
## Recipe List

Daftar resep dan favorit dimuat dari Supabase melalui RecipeService. Pencarian nama menggunakan ilike, filter kategori menggunakan eq, dan pagination mengambil sepuluh resep setiap permintaan. Daftar mendukung pull-to-refresh, loading, empty state, error state, dan retry.

RecipeFeed mengelola state setiap daftar secara terpisah, termasuk hasil query dan halaman berikutnya. Pencarian menggunakan debounce 350 ms dan mengabaikan respons lama. Data tetap dibatasi oleh RLS berdasarkan session pengguna.
```

## 12. Commit

Setelah pengujian lokal berhasil:

```bash
git status
git add lib/app/controllers/recipe_feed.dart lib/app/controllers/home_controller.dart lib/app/bindings/home_binding.dart lib/app/widgets/recipe_feed_view.dart lib/app/widgets/recipe_card.dart lib/app/views/home/recipe_list_view.dart lib/app/views/favorite/favorite_view.dart test/helpers/ test/controllers/ test/widget_test.dart README.md screenshots/
git diff --cached --stat
git diff --cached
git commit -m "feat: implement recipe list search and pagination"
git push origin main
git log --oneline -6
```

## 13. Definition of Done

- [ ] Data dummy pada kode aplikasi sudah dihapus.
- [ ] Daftar Resep dan Favorit mengambil data Supabase sesuai session.
- [ ] Search dan kategori memakai query server.
- [ ] Pagination 10 resep dan muat lebih banyak berjalan.
- [ ] Pull-to-refresh berjalan pada daftar pendek maupun panjang.
- [ ] Loading, empty state, error, dan retry tersedia.
- [ ] Hasil request lama tidak mengganti hasil terbaru.
- [ ] Profil dan logout masih berjalan.
- [ ] Flutter analyze dan seluruh test lulus.
- [ ] Screenshot, README dan commit diperbarui.

Tidak ada perubahan database schema, dependency, autentikasi atau navigasi utama. Penggunaan tombol Muat lebih banyak (bukan infinite scrolling otomatis), debounce 350 ms, dan pagination terpisah untuk Favorit merupakan keputusan implementasi. Upload foto, detail, CRUD dan toggle favorit belum diaktifkan. Flutter SDK tidak tersedia pada lingkungan penyusunan panduan; kompilasi dan pengujian Supabase perlu dilakukan di perangkatmu.

Referensi: [Flutter RefreshIndicator](https://api.flutter.dev/flutter/material/RefreshIndicator-class.html), [GetX GetxController](https://pub.dev/documentation/get/latest/get_state_manager_src_simple_get_controllers/GetxController-class.html), serta file commit 04 dan 05.
