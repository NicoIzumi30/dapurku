# DapurKu — Commit 02/13

**Database Schema, Seed & RLS | Hari pertama**

Prasyarat: project Flutter dan Supabase dari Commit 01 sudah tersedia. Tidak ada perubahan kode Flutter dalam panduan ini.

## 1. Desain database

`auth.users` memiliki banyak `resep`; setiap `resep` memiliki minimal satu `bahan`. Tabel bahan tidak memiliki `user_id` sendiri sesuai pertanyaan konsep khusus Paket 4; RLS memeriksa kepemilikan resep induk. Kolom `langkah` dan `foto_url` opsional ditambahkan untuk kebutuhan studi kasus dan desain yang dipilih. Foto belum diunggah dalam tahap database ini.

| Tabel | Kolom | Tipe / ketentuan |
|---|---|---|
| resep | id | bigint identity PK |
| resep | user_id | uuid FK auth.users, default auth.uid() |
| resep | nama | text, 3–60 karakter |
| resep | kategori | text, Sarapan/Makan Berat/Camilan/Minuman |
| resep | waktu_menit | smallint, 1–300 |
| resep | porsi | smallint, 1–20 |
| resep | tingkat | text, mudah/sedang/sulit |
| resep | favorit | boolean default false |
| resep | langkah, foto_url | text nullable |
| resep | created_at | timestamptz default now() |
| bahan | id | bigint identity PK |
| bahan | resep_id | bigint FK resep, ON DELETE CASCADE |
| bahan | nama, jumlah | text, tidak kosong |
| bahan | created_at | timestamptz default now() |

## 2. Database schema

```bash
mkdir -p supabase
touch supabase/schema.sql supabase/seed.sql
```

### `supabase/schema.sql`

Salin seluruh kode berikut ke file, lalu jalankan sekali melalui Supabase SQL Editor pada database baru. Script berada dalam satu transaksi; jika ada kegagalan, perubahan schema dibatalkan. Jika schema sudah tersedia dari implementasi sebelumnya, jangan menjalankan ulang pembuatan tabel atau menghapus data yang ada.

```sql
begin;

create table public.resep (
    id bigint generated always as identity primary key,
    user_id uuid not null default auth.uid()
        references auth.users(id) on delete cascade,
    nama text not null check (char_length(trim(nama)) between 3 and 60),
    kategori text not null check (
        kategori in ('Sarapan', 'Makan Berat', 'Camilan', 'Minuman')
    ),
    waktu_menit smallint not null check (waktu_menit between 1 and 300),
    porsi smallint not null check (porsi between 1 and 20),
    tingkat text not null check (tingkat in ('mudah', 'sedang', 'sulit')),
    favorit boolean not null default false,
    langkah text,
    foto_url text,
    created_at timestamptz not null default now()
);

create table public.bahan (
    id bigint generated always as identity primary key,
    resep_id bigint not null references public.resep(id) on delete cascade,
    nama text not null check (char_length(trim(nama)) > 0),
    jumlah text not null check (char_length(trim(jumlah)) > 0),
    created_at timestamptz not null default now()
);

create index idx_resep_user_created
    on public.resep(user_id, created_at desc, id desc);
create index idx_resep_user_kategori on public.resep(user_id, kategori);
create index idx_resep_user_waktu on public.resep(user_id, waktu_menit);
create index idx_resep_user_favorit on public.resep(user_id) where favorit = true;
create index idx_bahan_resep_id on public.bahan(resep_id);

alter table public.resep enable row level security;
alter table public.bahan enable row level security;

create policy "resep_select_own" on public.resep
for select to authenticated
using ((select auth.uid()) = user_id);

create policy "resep_insert_own" on public.resep
for insert to authenticated
with check ((select auth.uid()) = user_id);

create policy "resep_update_own" on public.resep
for update to authenticated
using ((select auth.uid()) = user_id)
with check ((select auth.uid()) = user_id);

create policy "resep_delete_own" on public.resep
for delete to authenticated
using ((select auth.uid()) = user_id);

create policy "bahan_select_own" on public.bahan
for select to authenticated
using (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id and resep.user_id = (select auth.uid())
));

create policy "bahan_insert_own" on public.bahan
for insert to authenticated
with check (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id and resep.user_id = (select auth.uid())
));

create policy "bahan_update_own" on public.bahan
for update to authenticated
using (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id and resep.user_id = (select auth.uid())
))
with check (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id and resep.user_id = (select auth.uid())
));

create policy "bahan_delete_own" on public.bahan
for delete to authenticated
using (exists (
    select 1 from public.resep
    where resep.id = bahan.resep_id and resep.user_id = (select auth.uid())
));

revoke all on public.resep, public.bahan from public, anon, authenticated;
grant select, insert, update, delete on public.resep, public.bahan to authenticated;
grant usage, select on sequence public.resep_id_seq, public.bahan_id_seq to authenticated;

create or replace function public.simpan_resep(
    p_nama text,
    p_kategori text,
    p_waktu_menit integer,
    p_porsi integer,
    p_tingkat text,
    p_bahan jsonb,
    p_langkah text default null,
    p_foto_url text default null,
    p_id bigint default null
)
returns bigint
language plpgsql
security invoker
set search_path = ''
as $$
declare
    v_resep_id bigint;
begin
    if auth.uid() is null then
        raise exception 'Pengguna belum login' using errcode = '42501';
    end if;

    if p_bahan is null or jsonb_typeof(p_bahan) <> 'array' then
        raise exception 'Format bahan tidak valid' using errcode = '22023';
    end if;

    if jsonb_array_length(p_bahan) < 1 then
        raise exception 'Minimal harus ada satu bahan' using errcode = '22023';
    end if;

    if p_id is null then
        insert into public.resep (
            nama, kategori, waktu_menit, porsi, tingkat, langkah, foto_url
        ) values (
            trim(p_nama), p_kategori, p_waktu_menit, p_porsi,
            p_tingkat, p_langkah, p_foto_url
        ) returning id into v_resep_id;
    else
        update public.resep
        set nama = trim(p_nama),
            kategori = p_kategori,
            waktu_menit = p_waktu_menit,
            porsi = p_porsi,
            tingkat = p_tingkat,
            langkah = p_langkah,
            foto_url = p_foto_url
        where id = p_id and user_id = auth.uid()
        returning id into v_resep_id;

        if v_resep_id is null then
            raise exception 'Resep tidak ditemukan atau akses ditolak'
                using errcode = '42501';
        end if;

        delete from public.bahan where resep_id = v_resep_id;
    end if;

    insert into public.bahan (resep_id, nama, jumlah)
    select v_resep_id, trim(item.nama), trim(item.jumlah)
    from jsonb_to_recordset(p_bahan) as item(nama text, jumlah text);

    return v_resep_id;
end;
$$;

revoke all on function public.simpan_resep(
    text, text, integer, integer, text, jsonb, text, text, bigint
) from public, anon, authenticated;

grant execute on function public.simpan_resep(
    text, text, integer, integer, text, jsonb, text, text, bigint
) to authenticated;

create or replace function public.check_minimum_bahan()
returns trigger
language plpgsql
security invoker
set search_path = ''
as $$
declare
    v_resep_id bigint;
begin
    if tg_table_name = 'resep' then
        v_resep_id := new.id;
    else
        v_resep_id := old.resep_id;
    end if;

    perform id from public.resep
    where id = v_resep_id
    for no key update;

    if not found then
        return null;
    end if;

    if not exists (select 1 from public.bahan where resep_id = v_resep_id) then
        raise exception 'Resep harus memiliki minimal satu bahan'
            using errcode = '23514';
    end if;

    return null;
end;
$$;

create constraint trigger resep_minimum_bahan
    after insert on public.resep
    deferrable initially deferred
    for each row execute function public.check_minimum_bahan();

create constraint trigger bahan_minimum_bahan
    after delete or update of resep_id on public.bahan
    deferrable initially deferred
    for each row execute function public.check_minimum_bahan();

revoke execute on function public.check_minimum_bahan()
from public, anon, authenticated;

commit;
```

RPC `simpan_resep` menyimpan resep dan bahan dalam satu transaksi. `p_id = null` untuk tambah; `p_id` berisi ID untuk edit dan penggantian bahan. `SECURITY INVOKER` mempertahankan RLS. Favorit tidak diubah melalui RPC. Deferred trigger memeriksa minimal satu bahan pada akhir transaksi, termasuk ketika bahan terakhir dihapus. Hapus resep menghapus bahan melalui cascade. Untuk membuat resep lewat API, gunakan RPC, bukan insert resep dan bahan melalui dua request terpisah.

## 3. Buat akun pengujian

Buka Authentication → Users → Add user → Create new user. Buat `demo@dapurku.test` dan `tester@dapurku.test`, masing-masing dengan password pengujian pilihan sendiri dan Auto confirm user aktif. Simpan password secara lokal, bukan pada repository. Akun demo menjadi pemilik seed; akun tester untuk pengujian isolasi RLS.

```sql
select id, email from auth.users order by created_at desc;
```

## 4. Seed data

### `supabase/seed.sql`

Jalankan melalui SQL Editor setelah membuat akun demo. Seeder menghindari duplikasi nama resep milik akun demo ketika dijalankan ulang.

```sql
begin;

do $$
declare
    v_user_id uuid;
    v_resep_id bigint;
    v_data jsonb;
begin
    select id into v_user_id from auth.users
    where email = 'demo@dapurku.test';

    if v_user_id is null then
        raise exception 'Buat akun demo@dapurku.test terlebih dahulu';
    end if;

    for v_data in select value from jsonb_array_elements(
        '[
            {"nama":"Nasi Goreng Spesial","kategori":"Makan Berat","waktu":20,"porsi":2,"tingkat":"mudah","favorit":true,"langkah":"Tumis bawang. Masukkan telur, nasi, dan kecap. Aduk hingga matang.","bahan":[{"nama":"Nasi putih","jumlah":"2 piring"},{"nama":"Telur","jumlah":"2 butir"},{"nama":"Bawang putih","jumlah":"3 siung"},{"nama":"Kecap manis","jumlah":"2 sdm"}]},
            {"nama":"Soto Ayam","kategori":"Makan Berat","waktu":45,"porsi":4,"tingkat":"sedang","favorit":true,"langkah":"Rebus ayam bersama bumbu. Suwir ayam dan sajikan dengan kuah.","bahan":[{"nama":"Daging ayam","jumlah":"500 gram"},{"nama":"Air","jumlah":"1 liter"},{"nama":"Kunyit","jumlah":"2 cm"},{"nama":"Serai","jumlah":"2 batang"}]},
            {"nama":"Pisang Goreng Krispi","kategori":"Camilan","waktu":15,"porsi":4,"tingkat":"mudah","favorit":false,"langkah":"Celupkan pisang ke adonan tepung, lalu goreng hingga keemasan.","bahan":[{"nama":"Pisang","jumlah":"6 buah"},{"nama":"Tepung terigu","jumlah":"150 gram"},{"nama":"Gula pasir","jumlah":"1 sdm"},{"nama":"Air","jumlah":"100 ml"}]},
            {"nama":"Roti Bakar Cokelat","kategori":"Sarapan","waktu":10,"porsi":2,"tingkat":"mudah","favorit":false,"langkah":"Oleskan mentega pada roti, tambahkan cokelat, lalu panggang.","bahan":[{"nama":"Roti tawar","jumlah":"4 lembar"},{"nama":"Meses cokelat","jumlah":"3 sdm"},{"nama":"Mentega","jumlah":"1 sdm"}]},
            {"nama":"Ayam Bakar Kecap","kategori":"Makan Berat","waktu":60,"porsi":4,"tingkat":"sedang","favorit":false,"langkah":"Marinasi ayam dengan bumbu, masak hingga matang, lalu bakar.","bahan":[{"nama":"Daging ayam","jumlah":"1 kg"},{"nama":"Kecap manis","jumlah":"5 sdm"},{"nama":"Bawang putih","jumlah":"4 siung"}]},
            {"nama":"Pancake Pisang","kategori":"Sarapan","waktu":20,"porsi":2,"tingkat":"mudah","favorit":false,"langkah":"Haluskan pisang. Campur seluruh bahan dan masak pada teflon.","bahan":[{"nama":"Pisang","jumlah":"2 buah"},{"nama":"Telur","jumlah":"1 butir"},{"nama":"Tepung terigu","jumlah":"100 gram"}]},
            {"nama":"Es Kopi Susu","kategori":"Minuman","waktu":5,"porsi":1,"tingkat":"mudah","favorit":true,"langkah":"Seduh kopi, tambahkan susu dan gula, lalu masukkan es batu.","bahan":[{"nama":"Kopi","jumlah":"1 sachet"},{"nama":"Susu cair","jumlah":"150 ml"},{"nama":"Gula aren","jumlah":"1 sdm"},{"nama":"Es batu","jumlah":"Secukupnya"}]},
            {"nama":"Tempe Mendoan","kategori":"Camilan","waktu":25,"porsi":3,"tingkat":"mudah","favorit":false,"langkah":"Celupkan tempe ke adonan tepung berbumbu dan goreng.","bahan":[{"nama":"Tempe","jumlah":"6 lembar"},{"nama":"Tepung terigu","jumlah":"150 gram"},{"nama":"Daun bawang","jumlah":"2 batang"},{"nama":"Air","jumlah":"150 ml"}]},
            {"nama":"Rendang Daging","kategori":"Makan Berat","waktu":180,"porsi":6,"tingkat":"sulit","favorit":false,"langkah":"Masak daging bersama santan dan bumbu hingga empuk dan kuah menyusut.","bahan":[{"nama":"Daging sapi","jumlah":"1 kg"},{"nama":"Santan","jumlah":"1 liter"},{"nama":"Bumbu rendang","jumlah":"200 gram"}]},
            {"nama":"Jus Alpukat","kategori":"Minuman","waktu":10,"porsi":2,"tingkat":"mudah","favorit":false,"langkah":"Blender alpukat, susu, gula, dan es batu hingga halus.","bahan":[{"nama":"Alpukat","jumlah":"2 buah"},{"nama":"Susu cair","jumlah":"150 ml"},{"nama":"Gula pasir","jumlah":"2 sdm"},{"nama":"Es batu","jumlah":"Secukupnya"}]}
        ]'::jsonb
    ) loop
        if exists (select 1 from public.resep
            where user_id = v_user_id and nama = v_data->>'nama') then
            continue;
        end if;

        insert into public.resep (
            user_id, nama, kategori, waktu_menit, porsi, tingkat, favorit, langkah
        ) values (
            v_user_id, v_data->>'nama', v_data->>'kategori',
            (v_data->>'waktu')::smallint, (v_data->>'porsi')::smallint,
            v_data->>'tingkat', (v_data->>'favorit')::boolean, v_data->>'langkah'
        ) returning id into v_resep_id;

        insert into public.bahan (resep_id, nama, jumlah)
        select v_resep_id, item.nama, item.jumlah
        from jsonb_to_recordset(v_data->'bahan') as item(nama text, jumlah text);
    end loop;
end;
$$;

commit;
```

## 5. Verifikasi schema dan data

```sql
select count(*) as total_resep from public.resep;
select count(*) as total_bahan from public.bahan;
select count(*) as total_favorit from public.resep where favorit = true;

select r.id, r.nama, count(b.id) as jumlah_bahan
from public.resep r left join public.bahan b on b.resep_id = r.id
 group by r.id, r.nama order by r.id;

select tablename, rowsecurity from pg_tables
where schemaname = 'public' and tablename in ('resep', 'bahan');

select tablename, policyname, cmd, roles from pg_policies
where schemaname = 'public' and tablename in ('resep', 'bahan')
order by tablename, policyname;

select routine_name, security_type from information_schema.routines
where routine_schema = 'public'
  and routine_name in ('simpan_resep', 'check_minimum_bahan');
```

Target pada database baru: 10 resep, 36 bahan, 3 favorit, 8 policy, RLS aktif pada kedua tabel, dua function berstatus INVOKER.

## 6. Pengujian RLS dan RPC

SQL Editor normal memakai role berprivilege. Gunakan simulasi role `authenticated` agar RLS benar-benar diperiksa. Jalankan setiap blok secara terpisah. Ganti UUID placeholder dengan UUID akun yang sudah dibuat.

### User A

```sql
begin;
set local role authenticated;
select set_config('request.jwt.claim.sub', 'UUID_USER_A', true);
select auth.uid();
select count(*) from public.resep;
select count(*) from public.bahan;
rollback;
```

Target: 10 resep, 36 bahan.

### User B

```sql
begin;
set local role authenticated;
select set_config('request.jwt.claim.sub', 'UUID_USER_B', true);
select auth.uid();
select * from public.resep;
select * from public.bahan;
update public.resep set nama = 'Percobaan Ubah Resep' returning id;
rollback;
```

Target: 0 baris jika akun B belum memiliki resep. Tidak ada resep akun A yang dapat dibaca atau diubah.

### RPC berhasil

```sql
begin;
set local role authenticated;
select set_config('request.jwt.claim.sub', 'UUID_USER_A', true);
select public.simpan_resep(
    p_nama := 'Resep Testing',
    p_kategori := 'Sarapan',
    p_waktu_menit := 15,
    p_porsi := 2,
    p_tingkat := 'mudah',
    p_bahan := '[{"nama":"Telur","jumlah":"2 butir"}]'::jsonb
);
set constraints all immediate;
select * from public.resep where nama = 'Resep Testing';
rollback;
```

Target: ID dikembalikan dan data terlihat dalam transaksi, kemudian dibatalkan oleh rollback.

### RPC gagal secara atomik

Jalankan terpisah dari pengujian berhasil.

```sql
begin;
set local role authenticated;
select set_config('request.jwt.claim.sub', 'UUID_USER_A', true);
select public.simpan_resep(
    p_nama := 'Resep Uji Rollback',
    p_kategori := 'Sarapan',
    p_waktu_menit := 15,
    p_porsi := 2,
    p_tingkat := 'mudah',
    p_bahan := '[{"nama":"","jumlah":"2 butir"}]'::jsonb
);
rollback;
```

Target: error 23514. Jika SQL Editor berhenti pada error, jalankan `rollback;` bila transaksi masih terbuka. Verifikasi dengan query baru:

```sql
select * from public.resep where nama = 'Resep Uji Rollback';
```

Target: 0 baris. Uji juga penghapusan bahan terakhir pada satu resep milik akun A dalam transaksi dan paksa pemeriksaan constraint melalui `set constraints all immediate;`; harus ditolak. Pengujian dua akun melalui aplikasi tetap diperlukan untuk dokumentasi ujian.

## 7. Screenshot dan README

Ambil screenshot aktual (jangan membuat bukti fiktif) pada dashboard Supabase:

| File | Halaman |
|---|---|
| `screenshots/supabase-resep.png` | Table Editor → resep |
| `screenshots/supabase-bahan.png` | Table Editor → bahan |
| `screenshots/supabase-rls.png` | Database → Policies, schema public; pada dashboard tertentu Authentication → Policies |

Jika kedua tabel tidak muat dalam satu screenshot, ambil screenshot tambahan untuk policy masing-masing tabel. Jangan tampilkan Secret Key atau password.

Tambahkan ke README:

```markdown
## Database Setup

1. Jalankan supabase/schema.sql melalui Supabase SQL Editor.
2. Buat akun demo@dapurku.test dengan Auto confirm user.
3. Jalankan supabase/seed.sql.
4. Pastikan Row Level Security aktif pada resep dan bahan.

Tabel resep memiliki relasi one-to-many dengan bahan dan ON DELETE CASCADE.
RLS pada bahan menggunakan EXISTS untuk memeriksa pemilik resep induk.
RPC simpan_resep menggunakan SECURITY INVOKER untuk menyimpan resep dan bahan dalam satu transaksi.
```

## 8. Commit

Setelah semua pemeriksaan berhasil:

```bash
git status
git add supabase/schema.sql supabase/seed.sql screenshots/ README.md
git diff --cached --stat
git commit -m "feat: setup database schema seed and RLS policies"
git push origin main
git log --oneline
```

Referensi: [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security), [Database functions](https://supabase.com/docs/guides/database/functions).
