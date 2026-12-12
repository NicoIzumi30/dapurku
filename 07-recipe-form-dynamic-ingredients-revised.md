# DapurKu — Commit 07/13

**Recipe Form & Dynamic Ingredients | Hari kedua — 13 Desember 2026**

Prasyarat: commit 01–06 sudah diterapkan. Gunakan model, RecipeService, HomeController, RecipeFeed, tema Material 3, Supabase Publishable Key, serta RPC `simpan_resep` yang sudah tersedia. Tidak perlu menjalankan ulang schema atau seeder. Seluruh file Dart yang ditampilkan di bawah merupakan isi lengkap file; untuk file yang sudah ada, ganti isinya.

## 1. Target dan struktur file

- FAB membuka form tambah resep; tombol edit pada card membuka form yang sama dengan data asli.
- Form memuat nama, kategori, waktu memasak, porsi, tingkat kesulitan, foto opsional, langkah memasak, dan bahan dinamis.
- Bahan dapat ditambah atau dikurangi, dengan minimal satu bahan yang valid.
- Simpan melalui RPC atomik; perubahan bahan lama diganti dalam transaksi yang sama. Favorit tidak ikut diubah.
- Setelah berhasil, kembali ke daftar dan refresh daftar Resep serta Favorit dengan filter pencarian yang masih aktif.
- Loading, error, retry dan pencegahan submit berulang tersedia. Foto menggunakan URL HTTPS opsional, bukan upload galeri atau Supabase Storage. Foto tidak wajib.
- Tidak ada dependency tambahan. Detail baca saja, hapus, dan toggle favorit belum diaktifkan.

Jalankan dari root project:

```bash
mkdir -p lib/app/views/recipe lib/app/controllers lib/app/bindings lib/app/utils test/controllers test/utils
touch lib/app/controllers/recipe_form_controller.dart lib/app/bindings/recipe_form_binding.dart lib/app/views/recipe/recipe_form_view.dart lib/app/utils/recipe_validator.dart
touch test/controllers/recipe_form_controller_test.dart test/utils/recipe_validator_test.dart
```

File baru:

```text
lib/app/utils/recipe_validator.dart
lib/app/controllers/recipe_form_controller.dart
lib/app/bindings/recipe_form_binding.dart
lib/app/views/recipe/recipe_form_view.dart
test/controllers/recipe_form_controller_test.dart
test/utils/recipe_validator_test.dart
```

File diperbarui:

```text
lib/app/routes/app_routes.dart
lib/app/routes/app_pages.dart
lib/app/controllers/home_controller.dart
lib/app/views/home/home_view.dart
lib/app/views/home/recipe_list_view.dart
lib/app/views/favorite/favorite_view.dart
lib/app/widgets/recipe_card.dart
lib/app/widgets/recipe_feed_view.dart
test/helpers/fake_recipe_service.dart
test/widget_test.dart
README.md
```

## 2. Validasi sesuai database

Kategori: Sarapan, Makan Berat, Camilan, Minuman. Tingkat kesulitan: `mudah`, `sedang`, `sulit`. Nama resep 3–60 karakter setelah trim, waktu 1–300 menit, porsi 1–20, bahan memiliki nama dan jumlah tidak kosong. Langkah dan foto opsional. URL foto dibatasi HTTPS dan harus memiliki host; ini hanya memeriksa format, bukan memastikan gambar tersedia. PostgreSQL tetap melakukan validasi melalui constraint dan RLS.

### `lib/app/utils/recipe_validator.dart`

```dart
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
    final number = int.tryParse((value ?? '').trim());
    return number != null && number >= 1 && number <= 300
        ? null
        : 'Waktu harus 1–300 menit.';
  }

  static String? servings(String? value) {
    final number = int.tryParse((value ?? '').trim());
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
    if (text.isEmpty) return null;
    final uri = Uri.tryParse(text);
    if (uri == null || uri.scheme != 'https' || uri.host.isEmpty ||
        uri.userInfo.isNotEmpty || RegExp(r'\s').hasMatch(text)) {
      return 'Gunakan URL foto HTTPS yang valid.';
    }
    return null;
  }
}
```

## 3. RecipeFormController

Controller menyimpan draft form, memuat resep lama dengan relasi bahan, memvalidasi data, membangun RecipeModel, dan memanggil `RecipeService.saveRecipe()`. View hanya mengirim input dan menampilkan state. Baris bahan mempunyai identitas objek yang stabil agar menghapus satu baris tidak memindahkan nilai input ke bahan lain. Data yang sedang diedit tidak ditimpa ketika penyimpanan gagal. `save()` mengembalikan ID jika sukses, dan null jika gagal. Tidak perlu mengubah service dari commit 05.

### `lib/app/controllers/recipe_form_controller.dart`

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
    if (isEditing) unawaited(loadRecipe());
  }

  Future<void> loadRecipe() async {
    final id = recipeId;
    if (id == null || isClosed || isLoading.value || isSaving.value) return;

    isLoading.value = true;
    loadError.value = null;
    saveError.value = null;

    try {
      final recipe = await _service.fetchRecipeById(id);
      if (isClosed) return;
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
      if (ingredients.isEmpty) ingredients.add(IngredientDraft());
    } on RecipeFailure catch (failure) {
      if (!isClosed) loadError.value = failure.message;
    } catch (_) {
      if (!isClosed) loadError.value = 'Gagal memuat resep. Silakan coba lagi.';
    } finally {
      if (!isClosed) isLoading.value = false;
    }
  }

  void addIngredient() {
    if (!isSaving.value) ingredients.add(IngredientDraft());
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
    if (error != null) return error;
    if (ingredients.isEmpty) return 'Minimal harus ada satu bahan.';

    for (final item in ingredients) {
      final error = RecipeValidator.ingredientName(item.name) ??
          RecipeValidator.ingredientAmount(item.amount);
      if (error != null) return error;
    }
    return null;
  }

  Future<int?> save() async {
    if (isClosed || isSaving.value || isLoading.value || loadError.value != null) {
      return null;
    }
    if (isEditing && _original == null) return null;
    saveError.value = validateDraft();
    if (saveError.value != null) return null;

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
      if (!isClosed) saveError.value = failure.message;
      return null;
    } catch (_) {
      if (!isClosed) saveError.value = 'Gagal menyimpan resep. Silakan coba lagi.';
      return null;
    } finally {
      if (!isClosed) isSaving.value = false;
    }
  }
}
```

## 4. Binding dan route

Form memiliki controller dengan lifecycle tersendiri. Route menerima ID resep untuk edit atau null untuk tambah. RecipeService tetap berasal dari dependency injection; jika form dibuka tanpa HomeBinding, binding dapat menyediakan service. AuthMiddleware diterapkan pada route form.

### `lib/app/bindings/recipe_form_binding.dart`

```dart
import 'package:get/get.dart';

import '../controllers/recipe_form_controller.dart';
import '../services/recipe_service.dart';

class RecipeFormBinding extends Bindings {
  @override
  void dependencies() {
    if (!Get.isRegistered<RecipeService>()) {
      Get.lazyPut<RecipeService>(() => RecipeService());
    }
    final recipeId = Get.arguments as int?;
    Get.lazyPut<RecipeFormController>(
      () => RecipeFormController(Get.find<RecipeService>(), recipeId: recipeId),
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
  static const recipeForm = '/recipe-form';
}
```

### `lib/app/routes/app_pages.dart`

```dart
import 'package:get/get.dart';

import '../bindings/home_binding.dart';
import '../bindings/recipe_form_binding.dart';
import '../middlewares/auth_middleware.dart';
import '../views/auth/login_view.dart';
import '../views/auth/register_view.dart';
import '../views/home/home_view.dart';
import '../views/recipe/recipe_form_view.dart';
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
      name: AppRoutes.recipeForm,
      page: () => const RecipeFormView(),
      binding: RecipeFormBinding(),
      middlewares: [AuthMiddleware()],
    ),
  ];
}
```

## 5. Halaman tambah dan edit resep

Gunakan satu form Material 3 dengan section informasi, bahan, dan langkah memasak. Form edit baru ditampilkan setelah detail dan bahan berhasil dimuat. Gunakan scroll view agar keyboard tidak menutupi input dan tombol. Setiap bahan mempunyai dua field terpisah, nama dan jumlah dengan satuan. Saat menyimpan, tombol, input dan navigasi kembali dinonaktifkan agar request tidak terkirim berulang kali. Kegagalan simpan muncul pada form tanpa menghapus input. Tombol simpan melakukan validasi UI dan controller sebelum request.

### `lib/app/views/recipe/recipe_form_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:get/get.dart';

import '../../controllers/recipe_form_controller.dart';
import '../../themes/app_colors.dart';
import '../../utils/recipe_validator.dart';
import '../../widgets/empty_state.dart';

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
    if (controller.isSaving.value) return;
    FocusScope.of(context).unfocus();
    if (!_formKey.currentState!.validate()) return;
    final id = await controller.save();
    if (!mounted || id == null) return;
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
                    if (value != null) controller.category.value = value;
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
              Container(
                padding: const EdgeInsets.all(12),
                decoration: BoxDecoration(
                  color: AppColors.errorContainer,
                  borderRadius: BorderRadius.circular(12),
                ),
                child: Text(error, style: const TextStyle(color: AppColors.error)),
              ),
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

## 6. Hubungkan form ke daftar

HomeController membuka form dan menerima hasil navigasi. Jika penyimpanan sukses, kedua feed di-refresh. Jika filter kategori atau kata kunci aktif dan resep baru tidak cocok dengan filter tersebut, resep tidak muncul sampai filter dihapus. Hal ini merupakan perilaku yang benar. FAB membuka tambah dan ikon pensil membuka edit. Tombol favorit masih bersifat indikator; tap detail belum diaktifkan.

### `lib/app/controllers/home_controller.dart`

Gunakan `Get.toNamed<dynamic>()` agar tipe hasil navigasi sesuai dengan `GetPageRoute<dynamic>` yang dibuat oleh GetX. Hasil `true` tetap menjadi penanda penyimpanan berhasil, sehingga kedua daftar hanya dimuat ulang setelah resep berhasil disimpan. Jangan menggunakan `Get.toNamed<bool>()` untuk route ini karena dapat memicu kesalahan cast pada Flutter Navigator.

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

### `lib/app/views/home/home_view.dart`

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
            ? FloatingActionButton(
                tooltip: 'Tambah resep',
                onPressed: () {
                  FocusManager.instance.primaryFocus?.unfocus();
                  controller.openRecipeForm();
                },
                child: const Icon(Icons.add_rounded, size: 30),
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
  final VoidCallback? onEditPressed;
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
                    tooltip: onFavoritePressed == null
                        ? (isFavorite ? 'Resep favorit' : 'Bukan resep favorit')
                        : (isFavorite ? 'Hapus dari favorit' : 'Tambahkan ke favorit'),
                    onPressed: onFavoritePressed,
                    disabledColor: isFavorite ? AppColors.primary : AppColors.onSurfaceVariant,
                    icon: Icon(isFavorite ? Icons.favorite_rounded : Icons.favorite_border_rounded),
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
      onEdit: (id) => controller.openRecipeForm(recipeId: id),
      emptyIcon: Icons.favorite_border_rounded,
      emptyTitle: 'Belum ada resep favorit',
      emptyDescription: 'Simpan resep favorit agar mudah ditemukan kembali.',
    );
  }
}
```

## 7. Pengujian

FakeRecipeService sebelumnya hanya mendukung pengambilan daftar. Tambahkan implementasi fetch detail dan save agar pengujian tidak menghubungi Supabase. Fake menyimpan data dalam memori, bukan pengganti pengujian RPC/RLS asli. Pengujian model dan RecipeFeed sebelumnya tetap digunakan.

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
}
```

### `test/utils/recipe_validator_test.dart`

```dart
import 'package:dapurku/app/utils/recipe_validator.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('Nama resep mengikuti batas 3 sampai 60 karakter', () {
    expect(RecipeValidator.name('  ab  '), isNotNull);
    expect(RecipeValidator.name('Nasi goreng'), isNull);
    expect(RecipeValidator.name(List.filled(61, 'a').join()), isNotNull);
  });

  test('Waktu memasak mengikuti batas 1 sampai 300', () {
    expect(RecipeValidator.minutes('0'), isNotNull);
    expect(RecipeValidator.minutes('301'), isNotNull);
    expect(RecipeValidator.minutes('abc'), isNotNull);
    expect(RecipeValidator.minutes('1'), isNull);
    expect(RecipeValidator.minutes('300'), isNull);
  });

  test('Porsi mengikuti batas 1 sampai 20', () {
    expect(RecipeValidator.servings('0'), isNotNull);
    expect(RecipeValidator.servings('21'), isNotNull);
    expect(RecipeValidator.servings('20'), isNull);
  });

  test('Kategori dan tingkat harus sesuai pilihan', () {
    expect(RecipeValidator.category('Sarapan'), isNull);
    expect(RecipeValidator.category('Semua'), isNotNull);
    expect(RecipeValidator.difficulty('mudah'), isNull);
    expect(RecipeValidator.difficulty('Mudah'), isNotNull);
  });

  test('Nama dan jumlah bahan wajib diisi', () {
    expect(RecipeValidator.ingredientName(' '), isNotNull);
    expect(RecipeValidator.ingredientAmount(''), isNotNull);
    expect(RecipeValidator.ingredientName('Telur'), isNull);
    expect(RecipeValidator.ingredientAmount('2 butir'), isNull);
  });

  test('Foto boleh kosong atau berupa URL HTTPS', () {
    expect(RecipeValidator.photoUrl(''), isNull);
    expect(RecipeValidator.photoUrl('https://example.com/photo.jpg'), isNull);
    expect(RecipeValidator.photoUrl('http://example.com/photo.jpg'), isNotNull);
    expect(RecipeValidator.photoUrl('bukan url'), isNotNull);
  });
}
```

### `test/controllers/recipe_form_controller_test.dart`

```dart
import 'package:dapurku/app/controllers/recipe_form_controller.dart';
import 'package:flutter_test/flutter_test.dart';

import '../helpers/fake_recipe_service.dart';

void fillDraft(RecipeFormController controller) {
  controller.name = 'Nasi Telur';
  controller.minutes = '15';
  controller.servings = '2';
  controller.ingredients.first.name = 'Telur';
  controller.ingredients.first.amount = '2 butir';
}

void main() {
  late FakeRecipeService service;
  late RecipeFormController controller;

  setUp(() {
    service = FakeRecipeService();
    controller = RecipeFormController(service);
  });

  test('Bahan dapat ditambah dan minimal satu dipertahankan', () {
    final first = controller.ingredients.first;
    controller.removeIngredient(first);
    expect(controller.ingredients.length, 1);
    controller.addIngredient();
    controller.removeIngredient(first);
    expect(controller.ingredients.length, 1);
    expect(identical(controller.ingredients.first, first), isFalse);
  });

  test('Form tidak valid tidak mengirim request simpan', () async {
    expect(await controller.save(), isNull);
    expect(controller.saveError.value, isNotNull);
    expect(service.lastSaved, isNull);
  });

  test('Tambah resep mengirim data dan bahan ke service', () async {
    fillDraft(controller);
    controller.addIngredient();
    controller.ingredients.last.name = 'Garam';
    controller.ingredients.last.amount = '1 sdt';
    final id = await controller.save();
    expect(id, isNotNull);
    expect(service.lastSaved!.id, isNull);
    expect(service.lastSaved!.ingredients.length, 2);
    expect(service.lastSaved!.toRpcParams()['p_bahan'], [
      {'nama': 'Telur', 'jumlah': '2 butir'},
      {'nama': 'Garam', 'jumlah': '1 sdt'},
    ]);
    expect(controller.isSaving.value, isFalse);
  });

  test('Edit memuat bahan dan mempertahankan favorit', () async {
    final edit = RecipeFormController(service, recipeId: 1);
    await edit.loadRecipe();
    expect(edit.name, 'Soto Ayam');
    expect(edit.ingredients.single.name, 'Ayam');
    edit.name = 'Soto Ayam Baru';
    edit.ingredients.single.amount = '600 gram';
    expect(await edit.save(), 1);
    expect(service.lastSaved!.id, 1);
    expect(service.data.first.isFavorite, isTrue);
    expect(service.data.first.ingredients.single.amount, '600 gram');
  });

  test('Gagal simpan mempertahankan input dan dapat dicoba lagi', () async {
    fillDraft(controller);
    service.failSave = true;
    expect(await controller.save(), isNull);
    expect(controller.name, 'Nasi Telur');
    expect(controller.ingredients.single.name, 'Telur');
    expect(controller.saveError.value, isNotNull);
    expect(controller.isSaving.value, isFalse);
    service.failSave = false;
    expect(await controller.save(), isNotNull);
    expect(controller.saveError.value, isNull);
  });

  test('Gagal memuat detail bisa diulang', () async {
    final edit = RecipeFormController(service, recipeId: 1);
    service.failDetail = true;
    await edit.loadRecipe();
    expect(edit.loadError.value, isNotNull);
    expect(await edit.save(), isNull);
    service.failDetail = false;
    await edit.loadRecipe();
    expect(edit.loadError.value, isNull);
    expect(edit.name, 'Soto Ayam');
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
}
```

## 8. Jalankan dan verifikasi

```bash
df -h / /home /tmp
dart format lib test
flutter analyze
flutter test test/utils/recipe_validator_test.dart
flutter test test/controllers/recipe_form_controller_test.dart
flutter test test/widget_test.dart
flutter test
flutter run
```

Target: 20 test sebelumnya + 6 validator + 6 controller + 2 widget = 34 test, jika semua file sebelumnya dipakai. Ini target, bukan hasil eksekusi. Flutter SDK tidak tersedia di lingkungan penyusunan panduan.

### Pengujian manual

Gunakan akun demo atau akun pengujian sendiri. Jangan mengubah data pengguna lain.

| Skenario | Hasil yang diharapkan |
|---|---|
| Tekan FAB | Form tambah terbuka dengan satu bahan kosong |
| Isi nama kurang dari 3 karakter | Validasi muncul; tidak ada request simpan |
| Waktu 0/301 atau porsi 0/21 | Ditolak |
| Isi bahan kosong | Ditolak |
| Tambah tiga bahan, hapus bahan tengah | Nama dan jumlah dua bahan lain tetap benar |
| Hapus bahan terakhir | Tombol hapus nonaktif |
| Isi URL foto HTTP | Ditolak; HTTPS atau kosong diterima |
| Simpan resep valid | Kembali ke daftar, kedua feed dimuat ulang |
| Buka ikon edit | Form berisi data resep termasuk seluruh bahan |
| Edit nama, ganti bahan, kosongkan langkah/foto | Data berubah, nilai opsional menjadi null |
| Edit resep favorit | Status favorit tetap sama |
| Matikan koneksi lalu simpan | Error tampil saat request gagal, input tetap ada |
| Nyalakan koneksi lalu simpan lagi | Berhasil jika request sebelumnya benar-benar gagal |
| Tekan kembali saat tidak menyimpan | Keluar dari form tanpa menyimpan draft |
| Login akun lain | Resep baru milik akun sebelumnya tidak terlihat |

Jika terjadi timeout setelah menekan Simpan, cek daftar terlebih dahulu sebelum mengulang pembuatan resep: request mungkin sudah berhasil di server meskipun respons tidak sampai ke perangkat. RPC menjamin atomisitas per request, bukan idempotensi lintas request.

### Verifikasi melalui SQL Editor

Ganti nama pada query dengan nama resep yang kamu buat; query ini hanya membaca data. SQL Editor berjalan dengan akses admin, sehingga hasil ini membuktikan penyimpanan dan relasi, bukan pengujian isolasi RLS.

```sql
select r.id, r.nama, r.kategori, r.waktu_menit, r.porsi,
       r.tingkat, r.favorit, r.langkah, r.foto_url,
       count(b.id) as jumlah_bahan
from public.resep r
left join public.bahan b on b.resep_id = r.id
where r.nama = 'Nasi Telur'
group by r.id;
```

```sql
select r.id, r.nama as resep, b.nama as bahan, b.jumlah
from public.resep r
join public.bahan b on b.resep_id = r.id
where r.nama = 'Nasi Telur'
order by r.id, b.id;
```

Untuk menguji rollback, gunakan pengujian SQL RPC dengan bahan tidak valid pada panduan database sebelumnya. Form Flutter menolak input tersebut sebelum request. Uji RLS dengan dua akun melalui aplikasi tetap diperlukan.

## 9. Screenshot dan README

Ambil screenshot asli aplikasi:

```text
screenshots/recipe-create.png
screenshots/recipe-edit.png
screenshots/recipe-ingredients.png
```

Perbarui `screenshots/home.png` dengan hasil resep yang sudah tersimpan jika diperlukan. Tambahkan bagian berikut ke README setelah Recipe List:

```markdown
## Recipe Form

DapurKu menyediakan form tambah dan edit resep dengan input bahan dinamis. Setiap resep mempunyai minimal satu bahan. Nama, kategori, durasi, porsi, tingkat kesulitan, serta bahan divalidasi sebelum disimpan. Foto melalui URL HTTPS dan langkah memasak bersifat opsional.

Penyimpanan resep dan bahan menggunakan RPC simpan_resep dalam satu transaksi PostgreSQL. Saat resep diubah, daftar bahan diganti secara atomik dan status favorit tetap dipertahankan. Setelah penyimpanan berhasil, daftar resep dan favorit dimuat ulang melalui RecipeService.
```

Jika README masih memiliki checklist Development Status, sesuaikan isinya dengan fitur yang benar-benar telah selesai. Jangan menandai CRUD lengkap sebelum detail dan hapus berjalan.

## 10. Commit

Setelah pengujian lokal berhasil:

```bash
git status
git add lib/ test/ README.md screenshots/
git diff --cached --stat
git diff --cached
git commit -m "feat: implement recipe form and dynamic ingredients"
git push origin main
git log --oneline -7
```

## 11. Definition of Done

- [ ] FAB membuka form tambah.
- [ ] Edit dari daftar memuat data dan bahan asli.
- [ ] Input bahan dinamis, minimal satu bahan, dan validasi bekerja.
- [ ] Simpan memanggil RPC dan tidak mengubah favorit.
- [ ] Error simpan mempertahankan draft; error muat memiliki retry.
- [ ] Kedua feed diperbarui setelah simpan.
- [ ] Foto URL dan langkah opsional dapat disimpan atau dikosongkan.
- [ ] Flutter analyze dan seluruh test lulus.
- [ ] Screenshot, README dan commit diperbarui.

Catatan implementasi: tidak ada upload foto lokal, perubahan schema, dependency baru, atau penghapusan resep pada commit ini. Form menggunakan pilihan kategori dan tingkat default, dan draft yang dibatalkan tidak disimpan. Icon edit disediakan langsung pada card agar fitur edit dapat digunakan tanpa halaman detail. Source code telah disesuaikan secara statis dengan panduan commit sebelumnya; belum dikompilasi atau dijalankan terhadap Supabase milikmu.
