# DapurKu — Commit 10/13

**Server-side Category & Cooking Time Filters (F3)**  
Hari ke-3 — Senin, 14 Desember 2026

Panduan ini melanjutkan commit 09 (`09-favorite-recipes.md`) setelah perbaikan lint. Tujuannya menyelesaikan F3 dengan filter kategori dan batas waktu memasak langsung di Supabase. Kategori sudah berfungsi sebelumnya; sekarang durasi dihubungkan ke seluruh alur daftar utama. Desain Material 3 dan seluruh fitur CRUD serta favorit dipertahankan.

## 1. Persiapan dan struktur file

Jalankan dari root project. Pastikan pekerjaan commit sebelumnya sudah disimpan.

```bash
git status --short
mkdir -p test/controllers
touch test/controllers/recipe_filter_test.dart
```

File baru:

```text
test/controllers/recipe_filter_test.dart
```

File diperbarui:

```text
lib/app/controllers/recipe_feed.dart
lib/app/controllers/home_controller.dart
lib/app/views/home/recipe_list_view.dart
test/helpers/fake_recipe_service.dart
test/widget_test.dart
README.md
```

Tidak perlu menambah dependency, mengubah schema, RLS, model, route, atau `RecipeService`. Ganti isi file Dart yang disebutkan di bawah dengan kode lengkapnya. File lainnya tetap seperti sebelumnya, termasuk perbaikan lint yang sudah kamu terapkan.

## 2. Konsep filter

| Filter | Parameter | Query Supabase |
|---|---|---|
| Semua kategori | `category: 'Semua'` | Tidak membatasi kategori |
| Kategori tertentu | `category: 'Camilan'` (contoh) | `.eq('kategori', category)` |
| Semua durasi | `maxMinutes: null` | Tidak membatasi durasi |
| ≤ 15 menit | `maxMinutes: 15` | `.lte('waktu_menit', 15)` |
| ≤ 30 menit | `maxMinutes: 30` | `.lte('waktu_menit', 30)` |
| ≤ 60 menit | `maxMinutes: 60` | `.lte('waktu_menit', 60)` |
| Pencarian | `search: 'Pisang'` (contoh) | `.ilike('nama', '%Pisang%')` |

Query pada `RecipeService.fetchRecipes()` sudah menggunakan `.lte()` dan menggabungkan semua kondisi aktif dengan AND, sebelum `.range(start, end)`. Tidak ada filter durasi terhadap hasil satu halaman di View atau Controller. `null` artinya tidak membatasi durasi, bukan durasi 0. Batas bersifat inklusif.

Setiap perubahan kategori/durasi/pencarian memulai kembali pagination dari halaman 0. Refresh, retry, dan load more menggunakan parameter yang sama; respons dari generasi query lama diabaikan. Filter berlaku pada tab Resep, sedangkan tab Favorit tetap menampilkan seluruh resep favorit milik akun. Pilihan filter tetap ada saat berpindah tab atau kembali dari detail/form, selama HomeController masih hidup.

## 3. RecipeFeed

Tambahkan parameter `maxMinutes` ke state query dan kirimkan pada setiap request, termasuk pagination dan refresh.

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
  int? _maxMinutes;

  bool _isCurrent(int generation) =>
      !_disposed && generation == _generation;

  Future<void> reload({
    String search = '',
    String? category,
    int? maxMinutes,
    Duration delay = Duration.zero,
  }) async {
    if (_disposed) {
      return;
    }

    final generation = ++_generation;
    _search = search.trim();
    _category = category;
    _maxMinutes = maxMinutes;
    _nextPage = 0;
    isLoading.value = true;
    isLoadingMore.value = false;
    hasMore.value = false;
    error.value = null;
    items.clear();

    if (delay > Duration.zero) {
      await Future<void>.delayed(delay);
    }

    if (!_isCurrent(generation)) {
      return;
    }

    await _fetch(generation, page: 0, append: false);
  }

  Future<void> refresh() => reload(
    search: _search,
    category: _category,
    maxMinutes: _maxMinutes,
  );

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
        maxMinutes: _maxMinutes,
        favoritesOnly: favoritesOnly,
      );

      if (!_isCurrent(generation)) {
        return;
      }

      if (append) {
        final existingIds = items.map((recipe) => recipe.id).toSet();
        items.addAll(result.where((recipe) => existingIds.add(recipe.id)));
      } else {
        items.assignAll(result);
      }

      _nextPage = page + 1;
      hasMore.value = result.length == RecipeService.pageSize;
    } on RecipeFailure catch (failure) {
      if (_isCurrent(generation)) {
        error.value = failure.message;
      }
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

## 4. HomeController

Gunakan `Rxn<int>` untuk batas durasi, dengan `null` sebagai Semua durasi. Pertahankan alur favorit dan navigasi sebelumnya.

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
  final selectedMaxMinutes = Rxn<int>();

  static const cookingTimeOptions = <int?>[null, 15, 30, 60];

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
    if (searchQuery.value == value) {
      return;
    }
    searchQuery.value = value;
    unawaited(_reloadRecipes(delay: const Duration(milliseconds: 350)));
  }

  void changeCategory(String category) {
    if (selectedCategory.value == category) {
      return;
    }
    selectedCategory.value = category;
    unawaited(refreshRecipes());
  }

  void changeMaxMinutes(int? minutes) {
    if (!cookingTimeOptions.contains(minutes) || selectedMaxMinutes.value == minutes) {
      return;
    }
    selectedMaxMinutes.value = minutes;
    unawaited(refreshRecipes());
  }

  Future<void> _reloadRecipes({Duration delay = Duration.zero}) {
    return recipeFeed.reload(
      search: searchQuery.value,
      category: selectedCategory.value,
      maxMinutes: selectedMaxMinutes.value,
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
    if (isClosed || id == null || updatingFavoriteId.value != null) {
      return;
    }
    updatingFavoriteId.value = id;
    favoriteError.value = null;
    try {
      await _service.updateFavorite(id, !recipe.isFavorite);
      if (!isClosed) {
        await refreshAll();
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
        updatingFavoriteId.value = null;
      }
    }
  }

  Future<void> openRecipeDetail(int recipeId) async {
    if (isClosed || updatingFavoriteId.value != null) {
      return;
    }
    await Get.toNamed<dynamic>(AppRoutes.recipeDetail, arguments: recipeId);
    if (!isClosed) {
      await refreshAll();
    }
  }

  Future<void> openRecipeForm({int? recipeId}) async {
    if (isClosed || updatingFavoriteId.value != null) {
      return;
    }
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

## 5. RecipeListView

Tambahkan satu baris ChoiceChip durasi di bawah kategori. Widget privat `_FilterRow<T>` menggunakan desain yang sama untuk kedua baris. Nilai reaktif dibaca di dalam `Obx`, sebelum item builder dijalankan.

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
            padding: const WidgetStatePropertyAll(
              EdgeInsets.symmetric(horizontal: 16),
            ),
            onChanged: controller.search,
          ),
        ),
        Obx(() {
          final activeCategory = controller.selectedCategory.value;
          return _FilterRow<String>(
            options: HomeController.categories,
            selectedValue: activeCategory,
            labelBuilder: (category) => category,
            onSelected: controller.changeCategory,
          );
        }),
        Obx(() {
          final activeMinutes = controller.selectedMaxMinutes.value;
          return _FilterRow<int?>(
            options: HomeController.cookingTimeOptions,
            selectedValue: activeMinutes,
            labelBuilder: (minutes) =>
                minutes == null ? 'Semua durasi' : '≤ $minutes menit',
            onSelected: controller.changeMaxMinutes,
          );
        }),
        const SizedBox(height: 12),
        Expanded(
          child: Obx(() {
            final filtered = controller.searchQuery.value.trim().isNotEmpty ||
                controller.selectedCategory.value != 'Semua' ||
                controller.selectedMaxMinutes.value != null;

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
                  ? 'Coba gunakan kata kunci, kategori, atau durasi lain.'
                  : 'Koleksi resep masakanmu akan tampil di sini.',
            );
          }),
        ),
      ],
    );
  }
}

class _FilterRow<T> extends StatelessWidget {
  const _FilterRow({
    required this.options,
    required this.selectedValue,
    required this.labelBuilder,
    required this.onSelected,
  });

  final List<T> options;
  final T selectedValue;
  final String Function(T) labelBuilder;
  final ValueChanged<T> onSelected;

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      height: 48,
      child: ListView.separated(
        scrollDirection: Axis.horizontal,
        padding: const EdgeInsets.symmetric(horizontal: 16),
        itemCount: options.length,
        separatorBuilder: (context, index) => const SizedBox(width: 8),
        itemBuilder: (context, index) {
          final option = options[index];
          final selected = selectedValue == option;
          return Center(
            child: ChoiceChip(
              label: Text(labelBuilder(option)),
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
              onSelected: (_) => onSelected(option),
            ),
          );
        },
      ),
    );
  }
}
```

## 6. FakeRecipeService

Catat nilai `maxMinutes` pada setiap request agar unit dan widget test dapat membuktikan parameter diteruskan ke service. Filter lokal di file test ini hanya simulasi server, bukan implementasi aplikasi.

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

  final requests = <({int page, String search, String? category, int? maxMinutes, bool favoritesOnly})>[];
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
    requests.add((page: page, search: search, category: category, maxMinutes: maxMinutes, favoritesOnly: favoritesOnly));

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
    if (failDetail) {
      throw const RecipeFailure('Gagal memuat resep.');
    }
    for (final recipe in data) {
      if (recipe.id == id) {
        return recipe;
      }
    }
    throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
  }

  @override
  Future<int> saveRecipe(RecipeModel recipe) async {
    if (failSave) {
      throw const RecipeFailure('Gagal menyimpan resep.');
    }
    lastSaved = recipe;
    if (recipe.id == null) {
      final id = data.fold<int>(0, (max, item) => (item.id ?? 0) > max ? item.id! : max) + 1;
      data.insert(0, recipe.copyWith(id: id));
      return id;
    }
    final index = data.indexWhere((item) => item.id == recipe.id);
    if (index == -1) {
      throw const RecipeFailure('Resep tidak ditemukan.');
    }
    data[index] = recipe.copyWith(isFavorite: data[index].isFavorite);
    return recipe.id!;
  }
  @override
  Future<void> updateFavorite(int id, bool isFavorite) async {
    favoriteUpdates.add((id: id, value: isFavorite));
    if (failFavorite) {
      throw const RecipeFailure('Gagal memperbarui favorit.');
    }
    final index = data.indexWhere((item) => item.id == id);
    if (index == -1) {
      throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
    }
    data[index] = data[index].copyWith(isFavorite: isFavorite);
  }

  @override
  Future<void> deleteRecipe(int id) async {
    if (failDelete) {
      throw const RecipeFailure('Gagal menghapus resep.');
    }
    final index = data.indexWhere((item) => item.id == id);
    if (index == -1) {
      throw const RecipeFailure('Resep tidak ditemukan atau akses ditolak.');
    }
    data.removeAt(index);
    deletedIds.add(id);
  }
}
```

## 7. Unit test filter

Tambahkan tujuh unit test. Test sebelumnya tetap dipertahankan.

### `test/controllers/recipe_filter_test.dart`

```dart
import 'dart:async';

import 'package:dapurku/app/controllers/home_controller.dart';
import 'package:dapurku/app/controllers/recipe_feed.dart';
import 'package:dapurku/app/models/recipe_model.dart';
import 'package:dapurku/app/services/recipe_service.dart';
import 'package:flutter_test/flutter_test.dart';

import '../helpers/fake_recipe_service.dart';

class PendingDurationService extends RecipeService {
  final pending = <int?, Completer<List<RecipeModel>>>{};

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
    pending[maxMinutes] = completer;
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

  test('Durasi 15 menit menyertakan batas tepat 15 menit', () async {
    await feed.reload(maxMinutes: 15);
    expect(service.requests.last.maxMinutes, 15);
    expect(feed.items.any((recipe) => recipe.minutes == 15), isTrue);
    expect(feed.items.every((recipe) => recipe.minutes <= 15), isTrue);
    expect(feed.items.any((recipe) => recipe.id == 1), isFalse);
  });

  test('Durasi 30 dan 60 menit serta reset dikirim ke service', () async {
    await feed.reload(maxMinutes: 30);
    expect(feed.items.any((recipe) => recipe.id == 1), isFalse);
    await feed.reload(maxMinutes: 60);
    expect(feed.items.any((recipe) => recipe.id == 1), isTrue);
    await feed.reload();
    expect(service.requests.map((request) => request.maxMinutes), [30, 60, null]);
    expect(feed.items.length, 10);
  });

  test('Kategori, pencarian dan durasi digabungkan', () async {
    await feed.reload(search: 'Pisang', category: 'Camilan', maxMinutes: 15);
    expect(feed.items.single.id, 2);
    final request = service.requests.single;
    expect(request.search, 'Pisang');
    expect(request.category, 'Camilan');
    expect(request.maxMinutes, 15);
    await feed.reload(search: 'Pisang', category: 'Sarapan', maxMinutes: 15);
    expect(feed.items, isEmpty);
  });

  test('Pagination dan refresh mempertahankan durasi aktif', () async {
    await feed.reload(maxMinutes: 15);
    expect(feed.items.length, 10);
    expect(feed.hasMore.value, isTrue);
    await feed.loadMore();
    expect(feed.items.length, 11);
    expect(feed.hasMore.value, isFalse);
    await feed.refresh();
    expect(feed.items.length, 10);
    expect(service.requests.map((request) => request.page), [0, 1, 0]);
    expect(service.requests.every((request) => request.maxMinutes == 15), isTrue);
  });

  test('Retry dan pergantian filter mengatur halaman dengan benar', () async {
    await feed.reload(maxMinutes: 15);
    service.failNext = true;
    await feed.loadMore();
    expect(feed.error.value, isNotNull);
    await feed.loadMore();
    expect(feed.items.length, 11);
    await feed.reload(maxMinutes: 30);
    expect(service.requests.map((request) => request.page), [0, 1, 1, 0]);
    expect(service.requests.map((request) => request.maxMinutes), [15, 15, 15, 30]);
    expect(feed.error.value, isNull);
  });

  test('Respons durasi lama tidak menimpa hasil terbaru', () async {
    final pendingService = PendingDurationService();
    final pendingFeed = RecipeFeed(pendingService);
    addTearDown(pendingFeed.dispose);
    final oldRequest = pendingFeed.reload(maxMinutes: 60);
    final newRequest = pendingFeed.reload(maxMinutes: 15);
    pendingService.pending[15]!.complete([service.data[1]]);
    await newRequest;
    pendingService.pending[60]!.complete([service.data[0]]);
    await oldRequest;
    expect(pendingFeed.items.single.id, 2);
    expect(pendingFeed.isLoading.value, isFalse);
  });

  test('Refresh setelah toggle favorit mempertahankan filter hanya pada daftar utama', () async {
    final home = HomeController(service);
    addTearDown(home.onClose);
    home.selectedMaxMinutes.value = 15;
    home.selectedCategory.value = 'Camilan';
    home.searchQuery.value = 'Pisang';
    await home.refreshAll();
    final recipe = home.visibleRecipes.single;
    await home.toggleFavorite(recipe);
    expect(home.visibleRecipes.single.isFavorite, isTrue);
    expect(home.selectedMaxMinutes.value, 15);
    expect(home.favoriteRecipes.map((recipe) => recipe.id), containsAll([1, 2, 12]));
    final mainRequests = service.requests.where((request) => !request.favoritesOnly);
    final favoriteRequests = service.requests.where((request) => request.favoritesOnly);
    expect(mainRequests.every((request) => request.maxMinutes == 15 && request.category == 'Camilan' && request.search == 'Pisang'), isTrue);
    expect(favoriteRequests.every((request) => request.maxMinutes == null && request.category == null && request.search.isEmpty), isTrue);
  });
}
```

## 8. Widget test

Pertahankan seluruh widget test commit 09 dan tambahkan dua pengujian filter. Pengujian tombol favorit pada card kedua memakai `ensureVisible` karena baris filter baru mengurangi ruang daftar.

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
    final favoriteButton = find.descendant(of: card, matching: find.byTooltip('Tambahkan ke favorit'));
    await tester.ensureVisible(favoriteButton);
    await tester.pumpAndSettle();
    await tester.tap(favoriteButton);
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

  testWidgets('Filter durasi dikirim ke service dan dapat direset', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.widgetWithText(ChoiceChip, '≤ 15 menit'));
    await tester.pumpAndSettle();

    final home = Get.find<HomeController>();
    final service = Get.find<RecipeService>() as FakeRecipeService;
    expect(home.selectedMaxMinutes.value, 15);
    expect(service.requests.last.maxMinutes, 15);
    expect(service.requests.last.page, 0);
    expect(home.visibleRecipes.every((recipe) => recipe.minutes <= 15), isTrue);
    expect(find.text('Soto Ayam'), findsNothing);
    expect(find.text('Pisang Goreng Krispi'), findsOneWidget);
    expect(tester.widget<ChoiceChip>(find.widgetWithText(ChoiceChip, '≤ 15 menit')).selected, isTrue);

    await tester.tap(find.widgetWithText(ChoiceChip, 'Semua durasi'));
    await tester.pumpAndSettle();
    expect(home.selectedMaxMinutes.value, isNull);
    expect(service.requests.last.maxMinutes, isNull);
    expect(find.text('Soto Ayam'), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });

  testWidgets('Kategori dan durasi menghasilkan empty state yang sesuai', (tester) async {
    await pumpApp(tester, loggedIn: true);
    await tester.tap(find.widgetWithText(ChoiceChip, 'Makan Berat'));
    await tester.pumpAndSettle();
    await tester.tap(find.widgetWithText(ChoiceChip, '≤ 30 menit'));
    await tester.pumpAndSettle();

    final service = Get.find<RecipeService>() as FakeRecipeService;
    expect(service.requests.last.category, 'Makan Berat');
    expect(service.requests.last.maxMinutes, 30);
    expect(find.text('Resep tidak ditemukan'), findsOneWidget);

    await tester.tap(find.widgetWithText(ChoiceChip, '≤ 60 menit'));
    await tester.pumpAndSettle();
    expect(service.requests.last.maxMinutes, 60);
    expect(find.text('Soto Ayam'), findsOneWidget);
    await tester.pumpWidget(const SizedBox.shrink());
  });
}
```

## 9. Pengujian dan verifikasi

```bash
dart fix --dry-run --code=curly_braces_in_flow_control_structures
dart fix --apply --code=curly_braces_in_flow_control_structures
dart format lib test
flutter analyze
flutter test test/controllers/recipe_filter_test.dart
flutter test test/widget_test.dart
flutter test
flutter run
```

Target: `No issues found!` dan 60 test lulus (51 test sebelumnya + 7 unit test + 2 widget test), apabila seluruh test sebelumnya masih sama. Jangan menonaktifkan lint rules untuk mencapai hasil ini. Gunakan `git diff` untuk memeriksa perubahan automatic fix. Pengujian fake service memastikan parameter benar-benar diteruskan, tetapi tidak membuktikan hasil query PostgreSQL secara langsung; lakukan pengujian manual juga.

### Pengujian manual

Login dengan akun pemilik 10 data seed. Gunakan kategori Semua dan kata kunci kosong untuk pengujian durasi. Jika data seed sudah diubah atau ditambah, jumlah hasil bisa berbeda.

| Skenario | Hasil yang diharapkan |
|---|---|
| Semua durasi | Semua resep milik akun dapat ditemukan |
| ≤ 15 menit | Pisang Goreng Krispi, Roti Bakar Cokelat, Es Kopi Susu, Jus Alpukat (seed asli: 4 resep) |
| ≤ 30 menit | Seed asli: 7 resep |
| ≤ 60 menit | Seed asli: 9 resep, Rendang Daging tidak termasuk |
| Makan Berat + ≤ 15 menit | Tidak ada hasil pada seed asli |
| Camilan + ≤ 15 menit | Pisang Goreng Krispi |
| Minuman + ≤ 15 menit + pencarian `Kopi` | Es Kopi Susu |
| Ganti durasi ketika pencarian masih debounce | Hasil mengikuti kombinasi filter terbaru |
| Pull-to-refresh ketika filter aktif | Filter tetap aktif, halaman kembali ke 0 |
| Muat lebih banyak pada filter aktif | Halaman berikutnya hanya berisi resep yang sesuai |
| Gagal memuat karena internet terputus, lalu retry | Filter tetap aktif dan halaman yang gagal dicoba ulang |
| Toggle favorit atau kembali dari detail/form | Filter Resep tetap aktif setelah daftar dimuat ulang |
| Berpindah ke tab Favorit | Semua favorit akun muncul tanpa filter durasi Resep |
| Pilih Semua dan Semua durasi | Kedua pembatas dinonaktifkan; kata kunci tetap berlaku |

Untuk membuktikan pagination terfilter, gunakan data milik akun uji dengan lebih dari 10 resep yang memenuhi batas durasi, misalnya tambahkan melalui form hingga ada 11 resep berdurasi ≤ 15 menit. Jangan mengubah data akun lain atau menonaktifkan RLS. Bandingkan hasil dengan Table Editor menggunakan filter `user_id`, `kategori` dan `waktu_menit` yang sama. Jika ingin melihat request sebenarnya pada perangkat, gunakan Flutter DevTools Network dan periksa parameter PostgREST seperti `waktu_menit=lte.15`, `kategori=eq.Camilan`, serta range halaman. Ketersediaan tampilan request bergantung pada konfigurasi perangkat. Jangan membagikan token sesi, API key atau header Authorization pada screenshot.

## 10. Screenshot dan README

Simpan screenshot aplikasi yang benar-benar dijalankan, misalnya:

```text
screenshots/filter-duration.png
screenshots/filter-combined.png
screenshots/filter-empty.png
```

Tambahkan bagian berikut pada README.md tanpa menghapus informasi sebelumnya. Perbarui status F3 jika pengujian sudah berhasil.

```markdown
## Category and Cooking Time Filters (F3)

- Filter kategori menggunakan ChoiceChip dengan query `eq` pada Supabase.
- Filter durasi menggunakan ChoiceChip Semua durasi, ≤ 15 menit, ≤ 30 menit, dan ≤ 60 menit dengan query `lte`.
- Pencarian, kategori, dan durasi dikombinasikan pada query server sebelum pagination.
- Perubahan filter mengulang pagination dari halaman pertama.
- Refresh, retry, dan load more mempertahankan filter aktif.
- Tab Favorit menggunakan query terpisah dan tidak dipengaruhi filter Resep.
```

## 11. Commit

Lakukan commit setelah analyze, unit test, widget test, dan pengujian manual berhasil.

```bash
git diff --check
git status --short
git add lib/ test/ README.md screenshots/
git commit -m "feat: implement server-side category and cooking time filters"
git push origin main
```

## 12. Definition of Done

- [ ] ChoiceChip kategori dan empat opsi durasi berfungsi.
- [ ] Filter durasi menggunakan `lte` melalui RecipeService.
- [ ] Kombinasi pencarian, kategori, dan durasi berlaku sebelum pagination.
- [ ] Refresh, retry, load more, dan perubahan favorit mempertahankan filter utama.
- [ ] Respons lama tidak menimpa query terbaru.
- [ ] Tab Favorit tetap independen.
- [ ] Tidak ada komentar atau pesan tahapan pengembangan dalam source code yang disediakan.
- [ ] Flutter analyze tanpa issues, semua test lulus, dan hasil Supabase diverifikasi.
- [ ] README dan screenshot diperbarui.
- [ ] Commit ke-10 berhasil di-push.

Target progres setelah commit: 10/13 (76,92%).

**Catatan verifikasi:** kode disusun dari file Markdown commit 05, 06 dan 09; tidak ada akses ke checkout project maupun Flutter SDK atau Supabase pengguna pada lingkungan penyusunan ini. Target test dan hasil manual di atas belum merupakan hasil eksekusi aktual.
