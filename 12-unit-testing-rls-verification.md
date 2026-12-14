# DapurKu — Commit 12/13

**Hari ke-3 — Senin, 14 Desember 2026**

Commit: `test: add unit tests and verify application behavior`

## 1. Tujuan

Verifikasi regresi seluruh fitur aplikasi setelah penyempurnaan validasi dan error handling. Pertahankan implementasi commit 01–11. Tidak ada perubahan UI, dependency, route, schema, atau konfigurasi autentikasi.

Pengujian dibagi menjadi tiga lapisan:

- Unit test dan widget test Flutter: model, controller, validasi, state, dan navigasi dengan fake service.
- Pengujian database: RLS, transaksi RPC, constraint, cascade delete, dan query filter pada Supabase asli.
- Pengujian manual end-to-end: aplikasi Android yang menggunakan akun nyata di Supabase.

Fake service tidak membuktikan RLS maupun transaksi PostgreSQL. Kedua hal tersebut harus diuji terpisah pada database asli.

## 2. Persiapan

Jalankan dari root project yang sehat. Jika repository lama masih corrupt, gunakan folder recovery yang sudah diverifikasi, bukan folder `.git` yang rusak.

```bash
git status
git fsck --full
flutter pub get
flutter analyze
flutter test
```

Target baseline dari panduan commit 11 adalah 77 test; gunakan hasil aktual di perangkat jika jumlahnya berbeda. Pastikan semua test lama lulus sebelum menambah test baru. Jangan mengulang `flutter create`, schema, atau seed.

File baru:

```text
test/controllers/recipe_regression_test.dart
supabase/verify_rls.sql
docs/testing.md
```

File diperbarui: `README.md`. File aplikasi tidak perlu diganti.

```bash
mkdir -p test/controllers supabase docs
touch test/controllers/recipe_regression_test.dart supabase/verify_rls.sql docs/testing.md
```

## 3. Unit test regresi

### `test/controllers/recipe_regression_test.dart`

Gunakan fake service dari commit 10 (tetap kompatibel dengan commit 11). Test baru melengkapi test sebelumnya, bukan menggantikannya. Fake tambahan menggunakan `Completer` agar pengujian request tertunda tidak bergantung pada timer atau koneksi internet.

```dart
import 'dart:async';

import 'package:dapurku/app/controllers/home_controller.dart';
import 'package:dapurku/app/controllers/recipe_detail_controller.dart';
import 'package:dapurku/app/controllers/recipe_feed.dart';
import 'package:dapurku/app/controllers/recipe_form_controller.dart';
import 'package:dapurku/app/models/recipe_model.dart';
import 'package:dapurku/app/services/recipe_service.dart';
import 'package:flutter_test/flutter_test.dart';

import '../helpers/fake_recipe_service.dart';

class PendingSaveService extends FakeRecipeService {
  final gate = Completer<void>();
  int saveCalls = 0;

  @override
  Future<int> saveRecipe(RecipeModel recipe) async {
    saveCalls++;
    await gate.future;
    return super.saveRecipe(recipe);
  }
}

class PendingFeedService extends RecipeService {
  final pending = Completer<List<RecipeModel>>();

  @override
  Future<List<RecipeModel>> fetchRecipes({
    int page = 0,
    int limit = RecipeService.pageSize,
    String search = '',
    String? category,
    int? maxMinutes,
    bool favoritesOnly = false,
  }) => pending.future;
}

RecipeFormController validForm(RecipeService service) {
  final form = RecipeFormController(service);
  form.name = 'Nasi telur regresi';
  form.minutes = '15';
  form.servings = '2';
  form.category.value = 'Sarapan';
  form.difficulty.value = 'mudah';
  form.steps = 'Masak telur lalu sajikan.';
  form.ingredients.single.name = 'Telur';
  form.ingredients.single.amount = '2 butir';
  return form;
}

void main() {
  test('Simpan dua kali saat request aktif hanya memanggil service sekali', () async {
    final service = PendingSaveService();
    final form = validForm(service);
    final first = form.save();

    expect(form.isSaving.value, isTrue);
    expect(await form.save(), isNull);
    expect(service.saveCalls, 1);

    service.gate.complete();
    final id = await first;
    expect(id, isNotNull);
    expect(form.isSaving.value, isFalse);
    expect(service.data.where((item) => item.name == form.name), hasLength(1));
  });

  test('Request gagal mempertahankan semua bahan dan draft untuk retry', () async {
    final service = FakeRecipeService()..failSave = true;
    final form = validForm(service);
    form.addIngredient();
    form.ingredients.last.name = 'Nasi';
    form.ingredients.last.amount = '1 piring';
    form.photoUrl = 'https://example.com/resep.jpg';

    expect(await form.save(), isNull);
    expect(form.saveError.value, isNotNull);
    expect(form.name, 'Nasi telur regresi');
    expect(form.minutes, '15');
    expect(form.steps, 'Masak telur lalu sajikan.');
    expect(form.photoUrl, 'https://example.com/resep.jpg');
    expect(form.ingredients.map((item) => item.name), ['Telur', 'Nasi']);
    expect(form.ingredients.last.amount, '1 piring');
    expect(form.isSaving.value, isFalse);

    service.failSave = false;
    final id = await form.save();
    expect(id, isNotNull);
    expect(form.saveError.value, isNull);
    expect((await service.fetchRecipeById(id!)).ingredients, hasLength(2));
  });

  test('Edit tanpa detail yang berhasil dimuat tidak mengirim payload', () async {
    final service = FakeRecipeService()..failDetail = true;
    final form = RecipeFormController(service, recipeId: 1);

    await form.loadRecipe();
    expect(form.loadError.value, isNotNull);
    expect(await form.save(), isNull);
    expect(service.lastSaved, isNull);

    service.failDetail = false;
    await form.loadRecipe();
    expect(form.loadError.value, isNull);
    expect(form.name, 'Soto Ayam');
    expect(form.ingredients.single.name, 'Ayam');
    expect(await form.save(), 1);
  });

  test('Respons setelah feed ditutup tidak mengubah data yang sudah ditutup', () async {
    final service = PendingFeedService();
    final feed = RecipeFeed(service);
    final request = feed.reload();
    feed.dispose();

    service.pending.complete([
      RecipeModel(
        id: 1,
        name: 'Resep tertunda',
        category: 'Sarapan',
        minutes: 10,
        servings: 2,
        difficulty: 'mudah',
      ),
    ]);

    await request;
    expect(feed.items, isEmpty);
    expect(feed.error.value, isNull);
  });

  test('Retry halaman awal mempertahankan parameter pencarian dan filter', () async {
    final service = FakeRecipeService()..failNext = true;
    final feed = RecipeFeed(service);
    addTearDown(feed.dispose);

    await feed.reload(search: 'Pisang', category: 'Camilan', maxMinutes: 15);
    expect(feed.error.value, isNotNull);
    expect(feed.isLoading.value, isFalse);
    expect(feed.items, isEmpty);

    await feed.refresh();
    expect(feed.error.value, isNull);
    expect(feed.items.single.id, 2);
    expect(service.requests.map((request) => request.page), [0, 0]);
    expect(service.requests.every((request) =>
      request.search == 'Pisang' &&
      request.category == 'Camilan' &&
      request.maxMinutes == 15), isTrue);
  });

  test('Siklus tambah edit favorit filter dan hapus tetap konsisten', () async {
    final service = FakeRecipeService();
    final home = HomeController(service);
    addTearDown(home.onClose);
    final form = validForm(service);
    final id = (await form.save())!;

    await home.refreshAll();
    expect(home.visibleRecipes.any((item) => item.id == id), isTrue);

    final edit = RecipeFormController(service, recipeId: id);
    await edit.loadRecipe();
    edit.name = 'Nasi telur baru';
    edit.ingredients.single.amount = '3 butir';
    edit.addIngredient();
    edit.ingredients.last.name = 'Nasi';
    edit.ingredients.last.amount = '1 piring';
    expect(await edit.save(), id);

    final detail = RecipeDetailController(service, recipeId: id);
    await detail.loadRecipe();
    expect(detail.recipe.value?.name, 'Nasi telur baru');
    expect(detail.recipe.value?.ingredients.first.amount, '3 butir');
    expect(detail.recipe.value?.ingredients, hasLength(2));

    await detail.toggleFavorite();
    expect(detail.recipe.value?.isFavorite, isTrue);
    home.searchQuery.value = 'Nasi telur';
    home.selectedCategory.value = 'Sarapan';
    home.selectedMaxMinutes.value = 15;
    await home.refreshAll();
    expect(home.visibleRecipes.single.id, id);
    expect(home.favoriteRecipes.any((item) => item.id == id), isTrue);

    expect(await detail.deleteRecipe(), isTrue);
    await home.refreshAll();
    expect(home.visibleRecipes, isEmpty);
    expect(home.favoriteRecipes.any((item) => item.id == id), isFalse);
    expect(service.deletedIds, [id]);
  });
}
```

Jalankan test tambahan secara terpisah.

```bash
dart format test/controllers/recipe_regression_test.dart
flutter test test/controllers/recipe_regression_test.dart
```

Target: 6 test baru lulus. Test siklus CRUD di atas memakai fake service; pengujian ini memverifikasi integrasi antar-controller, bukan transaksi jaringan atau cascade database.

## 4. Verifikasi database dan RLS

### Prasyarat

Pastikan project Supabase aktif, schema dari commit 02 sudah tersedia, dan dua akun berikut sudah terdaftar di Authentication > Users:

- Akun A: `demo@dapurku.test`
- Akun B: `tester@dapurku.test`

Jika nama email berbeda, ubah dua literal email pada bagian awal script. Tidak perlu memasukkan password, Publishable Key, maupun Service Role Key ke dalam script. Jalankan di project pengembangan sendiri melalui SQL Editor, bukan dari aplikasi.

Script menggunakan role `authenticated` dan claim JWT simulasi. Query SQL Editor tanpa penggantian role dapat melewati RLS dan tidak cukup sebagai bukti isolasi.

Seluruh fixture dibuat dalam transaksi yang diakhiri `rollback`. Data lama tidak dihapus. Sequence identity PostgreSQL dapat tetap bertambah walaupun transaksi dibatalkan; ID yang melompat adalah normal. Jalankan saat tidak ada pengujian lain yang mengubah fixture.

### `supabase/verify_rls.sql`

Salin seluruh blok dan jalankan sekaligus. Jangan hanya menjalankan bagian `do` tanpa `begin`, setup role, dan `rollback`.

```sql
begin;

select set_config('dapurku.test.user_a', coalesce((
    select id::text from auth.users where email = 'demo@dapurku.test'
), ''), true);
select set_config('dapurku.test.user_b', coalesce((
    select id::text from auth.users where email = 'tester@dapurku.test'
), ''), true);

do $$
begin
    if current_setting('dapurku.test.user_a') = ''
        or current_setting('dapurku.test.user_b') = ''
        or current_setting('dapurku.test.user_a') = current_setting('dapurku.test.user_b') then
        raise exception 'Dua akun pengujian berbeda harus tersedia';
    end if;

    if (select count(*) from pg_class c
        join pg_namespace n on n.oid = c.relnamespace
        where n.nspname = 'public' and c.relname in ('resep', 'bahan')
        and c.relrowsecurity) <> 2 then
        raise exception 'RLS harus aktif pada kedua tabel';
    end if;

    if has_table_privilege('anon', 'public.resep', 'SELECT,INSERT,UPDATE,DELETE')
        or has_table_privilege('anon', 'public.bahan', 'SELECT,INSERT,UPDATE,DELETE')
        or has_function_privilege('anon',
            'public.simpan_resep(text,text,integer,integer,text,jsonb,text,text,bigint)', 'EXECUTE') then
        raise exception 'Role anon memiliki akses yang tidak diizinkan';
    end if;
end;
$$;

set local role authenticated;

do $$
declare
    a uuid := current_setting('dapurku.test.user_a')::uuid;
    b uuid := current_setting('dapurku.test.user_b')::uuid;
    marker text := 'QA ' || txid_current()::text;
    aid bigint;
    bid bigint;
    cid bigint;
    ingredient_id bigint;
    affected integer;
    old_ingredients jsonb;
    new_ingredients jsonb;
begin
    perform set_config('request.jwt.claim.sub', a::text, true);
    perform set_config('request.jwt.claims', jsonb_build_object('sub', a, 'role', 'authenticated')::text, true);
    if auth.uid() is distinct from a or current_user <> 'authenticated' then
        raise exception 'Simulasi akun A gagal';
    end if;

    aid := public.simpan_resep(marker || ' A', 'Sarapan', 15, 2, 'mudah',
        '[{"nama":"Telur","jumlah":"2 butir"},{"nama":"Nasi","jumlah":"1 piring"}]'::jsonb);
    cid := public.simpan_resep(marker || ' C', 'Sarapan', 60, 3, 'sedang',
        '[{"nama":"Roti","jumlah":"2 lembar"}]'::jsonb);
    set constraints all immediate;
    set constraints all deferred;

    if not exists (select 1 from public.resep where id = aid and user_id = a and favorit = false)
        or (select count(*) from public.bahan where resep_id = aid) <> 2 then
        raise exception 'F1 gagal membuat resep dan bahan';
    end if;
    raise notice 'PASS F1 create dan kepemilikan';

    select id into ingredient_id from public.bahan where resep_id = aid order by id limit 1;
    perform set_config('request.jwt.claim.sub', b::text, true);
    perform set_config('request.jwt.claims', jsonb_build_object('sub', b, 'role', 'authenticated')::text, true);
    if auth.uid() is distinct from b then
        raise exception 'Simulasi akun B gagal';
    end if;

    bid := public.simpan_resep(marker || ' B', 'Minuman', 5, 1, 'mudah',
        '[{"nama":"Air","jumlah":"1 gelas"}]'::jsonb);
    set constraints all immediate;
    set constraints all deferred;
    if not exists (select 1 from public.resep where id = bid and user_id = b)
        or (select count(*) from public.bahan where resep_id = bid) <> 1 then
        raise exception 'Akun B tidak dapat mengakses data miliknya';
    end if;
    if exists (select 1 from public.resep where id in (aid, cid))
        or exists (select 1 from public.bahan where resep_id in (aid, cid)) then
        raise exception 'RLS bocor pada operasi select';
    end if;
    raise notice 'PASS RLS select resep dan bahan lintas akun';

    update public.resep set favorit = true where id = aid;
    get diagnostics affected = row_count;
    if affected <> 0 then
        raise exception 'RLS gagal mencegah update resep akun A';
    end if;
    delete from public.resep where id = aid;
    get diagnostics affected = row_count;
    if affected <> 0 then
        raise exception 'RLS gagal mencegah delete resep akun A';
    end if;
    update public.bahan set jumlah = '99 butir' where id = ingredient_id;
    get diagnostics affected = row_count;
    if affected <> 0 then
        raise exception 'RLS gagal mencegah update bahan akun A';
    end if;
    delete from public.bahan where id = ingredient_id;
    get diagnostics affected = row_count;
    if affected <> 0 then
        raise exception 'RLS gagal mencegah delete bahan akun A';
    end if;
    raise notice 'PASS RLS update dan delete lintas akun';

    begin
        insert into public.resep(user_id, nama, kategori, waktu_menit, porsi, tingkat)
        values (a, marker || ' Forged', 'Sarapan', 15, 2, 'mudah');
        raise exception 'RLS gagal mencegah pemalsuan user_id';
    exception when insufficient_privilege then
        raise notice 'PASS RLS insert resep dengan user_id akun lain';
    end;
    begin
        insert into public.bahan(resep_id, nama, jumlah) values (aid, 'Asing', '1');
        raise exception 'RLS gagal mencegah insert bahan ke resep akun lain';
    exception when insufficient_privilege then
        raise notice 'PASS RLS insert bahan lintas akun';
    end;
    begin
        update public.bahan set resep_id = aid where resep_id = bid;
        raise exception 'RLS gagal mencegah pemindahan bahan lintas akun';
    exception when insufficient_privilege then
        raise notice 'PASS RLS update parent bahan lintas akun';
    end;
    begin
        update public.resep set user_id = a where id = bid;
        raise exception 'RLS gagal mencegah pemindahan kepemilikan';
    exception when insufficient_privilege then
        raise notice 'PASS RLS update user_id';
    end;
    begin
        perform public.simpan_resep(marker || ' Hack', 'Sarapan', 15, 2, 'mudah',
            '[{"nama":"Telur","jumlah":"1 butir"}]'::jsonb, p_id := aid);
        raise exception 'RPC mengizinkan edit resep milik akun lain';
    exception when insufficient_privilege then
        raise notice 'PASS RPC edit lintas akun ditolak';
    end;

    perform set_config('request.jwt.claim.sub', a::text, true);
    perform set_config('request.jwt.claims', jsonb_build_object('sub', a, 'role', 'authenticated')::text, true);
    if auth.uid() is distinct from a
        or exists (select 1 from public.resep where id = bid)
        or exists (select 1 from public.bahan where resep_id = bid)
        or (select count(*) from public.bahan where resep_id = aid) <> 2 then
        raise exception 'Isolasi dua arah atau integritas bahan gagal';
    end if;

    update public.resep set favorit = true where id = aid;
    get diagnostics affected = row_count;
    if affected <> 1 or not exists (select 1 from public.resep where id = aid and favorit) then
        raise exception 'F2 update favorit gagal';
    end if;
    if (select count(*) from public.resep where nama like marker || '%' and favorit) <> 1 then
        raise exception 'F2 query favorit gagal';
    end if;
    raise notice 'PASS F2 toggle dan query favorit';

    if (select count(*) from public.resep where nama ilike '%' || marker || '%'
        and kategori = 'Sarapan' and waktu_menit <= 15) <> 1
        or (select count(*) from public.resep where nama ilike '%' || marker || '%'
        and kategori = 'Sarapan' and waktu_menit <= 30) <> 1
        or (select count(*) from public.resep where nama ilike '%' || marker || '%'
        and kategori = 'Sarapan' and waktu_menit <= 60) <> 2 then
        raise exception 'F3 kombinasi kategori, pencarian dan durasi gagal';
    end if;
    raise notice 'PASS F3 batas inklusif 15, 30, 60 menit';

    if public.simpan_resep(marker || ' Edited', 'Sarapan', 20, 2, 'mudah',
        '[{"nama":"Telur","jumlah":"3 butir"}]'::jsonb, p_id := aid) <> aid then
        raise exception 'RPC edit mengubah ID resep';
    end if;
    set constraints all immediate;
    set constraints all deferred;
    if not exists (select 1 from public.resep where id = aid and nama = marker || ' Edited'
        and waktu_menit = 20 and favorit)
        or (select count(*) from public.bahan where resep_id = aid) <> 1
        or not exists (select 1 from public.bahan where resep_id = aid and nama = 'Telur' and jumlah = '3 butir')
        or exists (select 1 from public.bahan where id = ingredient_id) then
        raise exception 'F1 edit gagal mengganti bahan atau mempertahankan favorit';
    end if;
    raise notice 'PASS F1 edit dan penggantian bahan';

    begin
        perform public.simpan_resep(marker || ' Invalid', 'Sarapan', 15, 2, 'mudah',
            '[{"nama":"Telur","jumlah":"1 butir"},{"nama":"","jumlah":"1"}]'::jsonb);
        raise exception 'RPC menerima bahan tidak valid';
    exception when check_violation then
        null;
    end;
    if exists (select 1 from public.resep where nama = marker || ' Invalid') then
        raise exception 'RPC insert meninggalkan resep tanpa transaksi utuh';
    end if;
    raise notice 'PASS rollback insert saat bahan gagal';

    select jsonb_agg(to_jsonb(x) order by x.id) into old_ingredients
    from public.bahan x where x.resep_id = aid;
    begin
        perform public.simpan_resep(marker || ' Invalid Edit', 'Sarapan', 30, 2, 'mudah',
            '[{"nama":"Telur","jumlah":""}]'::jsonb, p_id := aid);
        raise exception 'RPC edit menerima bahan tidak valid';
    exception when check_violation then
        null;
    end;
    select jsonb_agg(to_jsonb(x) order by x.id) into new_ingredients
    from public.bahan x where x.resep_id = aid;
    if old_ingredients is distinct from new_ingredients
        or not exists (select 1 from public.resep where id = aid and nama = marker || ' Edited' and waktu_menit = 20) then
        raise exception 'RPC edit gagal mengembalikan data lama';
    end if;
    raise notice 'PASS rollback edit mempertahankan resep dan bahan lama';

    begin
        perform public.simpan_resep(marker || ' Empty', 'Sarapan', 15, 2, 'mudah', '[]'::jsonb);
        raise exception 'RPC menerima daftar bahan kosong';
    exception when invalid_parameter_value then
        raise notice 'PASS RPC menolak bahan kosong';
    end;
    begin
        insert into public.resep(nama, kategori, waktu_menit, porsi, tingkat)
        values (marker || ' No Ingredient', 'Sarapan', 15, 2, 'mudah');
        set constraints all immediate;
        raise exception 'Constraint menerima resep tanpa bahan';
    exception when check_violation then
        raise notice 'PASS constraint resep tanpa bahan';
    end;
    set constraints all deferred;
    begin
        delete from public.bahan where resep_id = aid;
        set constraints all immediate;
        raise exception 'Constraint menerima penghapusan bahan terakhir';
    exception when check_violation then
        raise notice 'PASS constraint bahan terakhir';
    end;
    set constraints all deferred;
    if (select count(*) from public.bahan where resep_id = aid) <> 1 then
        raise exception 'Rollback penghapusan bahan terakhir gagal';
    end if;

    begin
        update public.resep set waktu_menit = 301 where id = aid;
        raise exception 'Constraint menerima durasi di luar batas';
    exception when check_violation then
        raise notice 'PASS constraint durasi';
    end;

    update public.resep set favorit = false where id = aid;
    if exists (select 1 from public.resep where id = aid and favorit) then
        raise exception 'F2 menghapus favorit gagal';
    end if;
    delete from public.resep where id = aid;
    get diagnostics affected = row_count;
    if affected <> 1 then
        raise exception 'Hapus resep sendiri gagal';
    end if;
    set constraints all immediate;
    if exists (select 1 from public.resep where id = aid)
        or exists (select 1 from public.bahan where resep_id = aid) then
        raise exception 'Delete belum berhasil';
    end if;
    perform set_config('dapurku.test.deleted_id', aid::text, true);
    raise notice 'PASS delete resep milik sendiri';
end;
$$;

reset role;

do $$
begin
    if exists (select 1 from public.bahan where resep_id = current_setting('dapurku.test.deleted_id')::bigint) then
        raise exception 'Cascade delete gagal pada pemeriksaan tanpa RLS';
    end if;
    raise notice 'PASS cascade delete terverifikasi oleh role SQL Editor';
end;
$$;

select 'PASS: seluruh assertion RLS, RPC, filter dan cascade berhasil' as hasil;
rollback;
```

### Cara membaca hasil

- Script harus selesai tanpa `ERROR`. Pesan `PASS` berasal dari assertion yang benar-benar dieksekusi. Jika SQL Editor hanya menampilkan hasil statement terakhir, lihat pesan eksekusi atau jalankan melalui client SQL yang menampilkan `NOTICE`.
- Error `42501`, `23514`, dan `22023` yang memang diharapkan ditangkap di dalam blok `exception`; bukan error yang perlu dihilangkan dari database.
- Jika ada error tak terduga, jangan mengubah policy menjadi permisif. Periksa assertion yang gagal, schema, dan role. Jalankan `rollback;` jika transaksi masih terbuka, lalu uji kembali seluruh script setelah koreksi.
- Script menguji anon melalui privilege efektif, bukan simulasi HTTP tanpa token; pengujian session dan akses via aplikasi tetap dilakukan pada bagian manual.
- Pemeriksaan cascade terakhir menggunakan role asli SQL Editor karena RLS dapat menyembunyikan bahan tanpa parent. Sekadar tidak melihat bahan sebagai `authenticated` tidak membuktikan bahwa baris benar-benar terhapus.
- Jangan jalankan ulang `schema.sql` untuk memperoleh hasil PASS. Script verifikasi tidak mengganti schema, membuat policy, atau mematikan RLS.

## 5. Pengujian manual end-to-end

Jalankan aplikasi dengan Supabase aktif.

```bash
flutter run
```

Gunakan akun A untuk data sendiri, akun B untuk verifikasi isolasi. Buat resep dengan nama unik seperti `QA Nasi Telur` dan hapus hanya data pengujian sendiri setelah selesai. Jangan hapus data seed atau resep pengguna lain.

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| M01 | Buka aplikasi tanpa sesi | Halaman login |
| M02 | Register akun uji dengan email valid | Kembali ke login setelah registrasi |
| M03 | Login password salah | Pesan kesalahan berbahasa Indonesia |
| M04 | Login akun A, tutup lalu buka aplikasi | Auto-login jika sesi valid |
| M05 | Buat resep valid dengan dua bahan | Resep tampil dan detail memuat dua bahan |
| M06 | Simpan tanpa nama atau dengan bahan kosong | Validasi tampil; tidak ada data baru |
| M07 | Uji waktu 1 dan 300 serta porsi 1 dan 20 | Nilai batas diterima jika input lain valid |
| M08 | Uji waktu 0/301, porsi 0/21 | Ditolak |
| M09 | Edit nama dan ganti dua bahan menjadi satu | ID tetap; detail memuat bahan baru saja |
| M10 | Tambah favorit dari card | Status tersimpan, tampil pada tab Favorit |
| M11 | Hapus favorit dari detail | Status berubah setelah kembali ke daftar |
| M12 | Cari menggunakan bagian nama dan beda kapital | Hasil sesuai pencarian server-side |
| M13 | Pilih kategori Sarapan dan durasi ≤15 | Semua hasil memenuhi kedua filter |
| M14 | Uji batas tepat 15, 30, 60 dan reset | Nilai sama dengan batas ikut tampil; reset normal |
| M15 | Data lebih dari 10 resep, muat lebih banyak | Halaman tambahan muncul tanpa duplikasi |
| M16 | Pull-to-refresh dengan filter aktif | Filter dipertahankan; data diperbarui |
| M17 | Buka detail tanpa foto atau URL rusak | Placeholder tampil tanpa crash |
| M18 | Tekan hapus lalu Batal | Resep tetap tersedia |
| M19 | Tekan hapus lalu konfirmasi | Resep dan bahan terhapus |
| M20 | Logout lalu login akun B | Resep dan bahan akun A tidak tampil |
| M21 | Buka akun B yang belum memiliki resep | Empty state tampil |
| M22 | Matikan internet, muat ulang daftar, hidupkan internet dan retry | Error state lalu data dapat dimuat lagi |
| M23 | Isi form, matikan internet, simpan | Error tampil, draft tetap ada; cek server sebelum retry bila hasil request ambigu |
| M24 | Logout, tekan back, buka ulang aplikasi | Tidak kembali ke halaman terproteksi tanpa login |

Untuk M15, jika akun A hanya punya 10 resep, tambahkan satu atau dua resep QA melalui aplikasi. Jangan mengubah page size hanya untuk pengujian. Untuk M22–M23, kegagalan DNS/refresh token memang bisa berasal dari jaringan; test ini tidak membuktikan SDK selalu dapat membarui token saat offline. Jika akun B sudah memiliki data, M21 dapat diuji dengan akun uji baru atau diberi status SKIP dengan alasan.

## 6. Jalankan seluruh automated test

```bash
dart fix --dry-run --code=curly_braces_in_flow_control_structures
dart format lib test
flutter analyze
flutter test test/controllers/recipe_regression_test.dart
flutter test
```

Jika analyzer masih menampilkan lint kurung kurawal, gunakan `dart fix --apply --code=curly_braces_in_flow_control_structures`, lalu format dan uji ulang. Jangan mematikan lint rule.

Target berdasarkan panduan sebelumnya: 77 + 6 = 83 test. Angka ini merupakan target, bukan hasil eksekusi. Jika baseline aktual berbeda, target = baseline aktual + 6. Pastikan seluruh suite lulus tanpa error; jangan mengubah assertion hanya untuk mendapatkan hasil hijau.

## 7. Dokumentasi hasil

### `docs/testing.md`

Isi template berikut setelah menjalankan pengujian. Ganti semua tanda `BELUM DIUJI` dan placeholder hanya berdasarkan hasil nyata. Untuk kasus yang gagal, catat penyebab dan tindak lanjut. Jangan menyimpan screenshot berisi access token, refresh token, password, atau service role key.

```markdown
# Pengujian DapurKu

## Lingkungan

- Tanggal pengujian: [tanggal aktual]
- Flutter dan Dart: [hasil flutter --version]
- Perangkat atau emulator: [nama perangkat dan versi Android]
- Database: Supabase PostgreSQL dengan RLS aktif

## Automated test

| Pengujian | Target | Hasil aktual | Status |
|---|---:|---|---|
| Flutter analyze | 0 issues | BELUM DIUJI | NOT RUN |
| Regression test | 6 test | BELUM DIUJI | NOT RUN |
| Full suite | 83 test | BELUM DIUJI | NOT RUN |

Unit test dan widget test menggunakan fake service. Hasilnya tidak digunakan sebagai bukti RLS atau transaksi database.

## Database dan keamanan

| Pengujian | Hasil aktual | Status |
|---|---|---|
| RLS aktif dan privilege anon | BELUM DIUJI | NOT RUN |
| Isolasi select resep dan bahan | BELUM DIUJI | NOT RUN |
| Isolasi insert, update, delete | BELUM DIUJI | NOT RUN |
| RPC edit lintas akun ditolak | BELUM DIUJI | NOT RUN |
| RPC create dan edit atomik | BELUM DIUJI | NOT RUN |
| Rollback insert dan edit tidak valid | BELUM DIUJI | NOT RUN |
| Constraint minimal satu bahan | BELUM DIUJI | NOT RUN |
| Constraint durasi | BELUM DIUJI | NOT RUN |
| Favorit dan filter | BELUM DIUJI | NOT RUN |
| Cascade delete | BELUM DIUJI | NOT RUN |

Script: `supabase/verify_rls.sql`. Fixture pengujian di-rollback.

## Manual end-to-end

| ID | Skenario | Hasil aktual | Status |
|---|---|---|---|
| M01 | Guest route | BELUM DIUJI | NOT RUN |
| M02 | Registrasi | BELUM DIUJI | NOT RUN |
| M03 | Login gagal | BELUM DIUJI | NOT RUN |
| M04 | Auto-login | BELUM DIUJI | NOT RUN |
| M05 | Tambah resep | BELUM DIUJI | NOT RUN |
| M06 | Input tidak valid | BELUM DIUJI | NOT RUN |
| M07 | Batas valid | BELUM DIUJI | NOT RUN |
| M08 | Batas tidak valid | BELUM DIUJI | NOT RUN |
| M09 | Edit dan ganti bahan | BELUM DIUJI | NOT RUN |
| M10 | Tambah favorit | BELUM DIUJI | NOT RUN |
| M11 | Hapus favorit | BELUM DIUJI | NOT RUN |
| M12 | Pencarian | BELUM DIUJI | NOT RUN |
| M13 | Kombinasi filter | BELUM DIUJI | NOT RUN |
| M14 | Batas durasi | BELUM DIUJI | NOT RUN |
| M15 | Pagination | BELUM DIUJI | NOT RUN |
| M16 | Pull-to-refresh | BELUM DIUJI | NOT RUN |
| M17 | Fallback foto | BELUM DIUJI | NOT RUN |
| M18 | Batal hapus | BELUM DIUJI | NOT RUN |
| M19 | Konfirmasi hapus | BELUM DIUJI | NOT RUN |
| M20 | Isolasi akun | BELUM DIUJI | NOT RUN |
| M21 | Empty state | BELUM DIUJI | NOT RUN |
| M22 | Error jaringan dan retry | BELUM DIUJI | NOT RUN |
| M23 | Draft saat penyimpanan gagal | BELUM DIUJI | NOT RUN |
| M24 | Logout dan proteksi route | BELUM DIUJI | NOT RUN |

Status yang digunakan: PASS, FAIL, SKIP, NOT RUN.

## Temuan dan tindak lanjut

[Isi sesuai hasil pengujian aktual]
```

### `README.md`

Tambahkan bagian berikut atau perbarui bagian Testing yang sudah tersedia. Tidak perlu mengganti identitas atau instruksi setup sebelumnya.

```markdown
## Testing

Jalankan `flutter analyze` dan `flutter test` untuk pengujian aplikasi.

Unit test dan widget test mencakup model, validasi, error handling, controller, navigasi, CRUD, favorit, pencarian, filter, pagination, dan skenario regresi. Pengujian tersebut menggunakan fake service.

Verifikasi database menggunakan `supabase/verify_rls.sql` dengan dua akun pengujian, role authenticated, dan rollback fixture. Pengujian manual dilakukan dengan aplikasi yang terhubung ke Supabase.

Hasil aktual dan catatan pengujian tersedia pada [dokumen pengujian](docs/testing.md).
```

Screenshot bukti yang disarankan (opsional di commit ini, dapat digunakan untuk dokumentasi akhir): `screenshots/testing-flutter-analyze.png`, `screenshots/testing-flutter-test.png`, `screenshots/testing-rls.png`. Gunakan tangkapan layar nyata setelah pengujian; tidak perlu membuat file placeholder.

## 8. Commit kedua belas

Pastikan repository Git sudah sehat dan tidak ada `.env` yang ikut staging. File SQL verifikasi berisi email akun dummy tanpa kredensial; jika memakai email pribadi untuk pengujian, kembalikan literal ke akun dummy sebelum commit.

```bash
git status
git fsck --full
git check-ignore .env
git add test/controllers/recipe_regression_test.dart supabase/verify_rls.sql docs/testing.md README.md
git diff --cached --stat
git diff --cached --name-only
git commit -m "test: add unit tests and verify application behavior"
git push origin main
```

Jika ada perbaikan lint yang belum di-commit, review `git diff` dan tambahkan file yang memang berubah. Jika screenshot bukti sudah ada, tambahkan file screenshot yang relevan secara eksplisit. Jangan menggunakan force push atau membuat riwayat commit palsu. Jika repository hasil recovery belum memiliki commit 10 atau 11, selesaikan pemulihan riwayat dahulu.

## 9. Definition of Done

- [ ] Enam unit test regresi lulus.
- [ ] Seluruh test lama tetap lulus.
- [ ] Flutter analyze tidak menemukan issue.
- [ ] Script RLS berhasil pada Supabase asli menggunakan dua akun.
- [ ] F1 create dan edit atomik serta rollback terverifikasi.
- [ ] F2 toggle favorit dan daftar favorit terverifikasi.
- [ ] F3 kombinasi pencarian, kategori dan batas durasi terverifikasi.
- [ ] Cascade delete diperiksa tanpa RLS pada fixture.
- [ ] Pengujian manual dilakukan dan hasil aktual dicatat.
- [ ] README dan dokumentasi pengujian tersedia.
- [ ] Commit kedua belas berhasil dipush pada repository yang sehat.

Catatan: kode test dan SQL disusun berdasarkan panduan commit 02, 05, 10, dan 11. Flutter SDK serta database Supabase pengguna tidak tersedia di lingkungan penyusunan, sehingga hasil eksekusi belum dapat dikonfirmasi. Jangan mengisi status PASS sampai pengujian dijalankan.

## 10. Selanjutnya

Commit 13: `docs: finalize README screenshots and submission`. Fokus pada README final, jawaban konsep, screenshot wajib, akses collaborator, video demonstrasi, dan verifikasi berkas pengumpulan.
