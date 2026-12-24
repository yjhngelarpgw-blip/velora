# VELORA
BEYOND PRODUCTIVITY. Platform produktivitas: tugas, kalender, catatan, keuangan, dokumen, riset, belajar.

## Teknologi dan struktur
HTML, CSS, JavaScript dalam satu file `index.html`; Supabase (Auth, Database, Storage); GitHub Pages; Chart.js; Lucide.

    velora/
      index.html
      README.md

## Setup
1. Buat proyek di supabase.com.
2. Isi `SUPABASE_URL` dan `SUPABASE_KEY` (publishable) di `index.html`. Jangan pakai secret/service_role key.
3. SQL Editor: jalankan SQL Tabel, lalu SQL Storage. Sekali saja, matikan terjemahan browser.
4. Upload ke GitHub, aktifkan Settings > Pages (branch main).
5. Supabase > Authentication > URL Configuration: isi Site URL dan Redirect URLs dengan alamat Pages.

## Keamanan
Row Level Security aktif: tiap akun hanya mengakses datanya sendiri. Uji dengan dua akun.

## Batasan
Belum ada upload dokumen, format MLA/Chicago, riwayat setoran, push/email, dan username. Timer fokus hilang jika halaman di-refresh.

## Changelog
- 2.5: pencarian global, Focus Mode, CSV, integrasi modul.
- 2.4: sepuluh tema, atur shortcut dan widget.
- 2.3: notifikasi dan aktivitas.
- 2.2: dashboard pintar.
- 2.1: desain dashboard dan navigasi bawah.
- 2.0: coba lagi saat gagal muat, ekspor data, README.
- 1.9: enam tema.
- 1.8: lihat/sembunyikan sandi, konfirmasi sandi.
- 1.7: Profil dan Pengaturan terpisah, foto dan banner.
- 1.6: desain ulang.
- 1.0: rilis awal.

## SQL Tabel
```sql
create function touch() returns trigger language plpgsql as $$begin new.updated_at=now();return new;end$$;
create table tasks(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,due date,status text);
create index on tasks(user_id);
alter table tasks enable row level security;
create policy own on tasks for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on tasks for each row execute function touch();
create table events(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,date date,time time);
create index on events(user_id);
alter table events enable row level security;
create policy own on events for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on events for each row execute function touch();
create table transactions(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), type text,amount numeric(14,0) check (amount>0),category text,date date,description text);
create index on transactions(user_id);
alter table transactions enable row level security;
create policy own on transactions for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on transactions for each row execute function touch();
create table budgets(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), category text,month text,amount numeric(14,0) check (amount>0));
create index on budgets(user_id);
alter table budgets enable row level security;
create policy own on budgets for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on budgets for each row execute function touch();
create table savings_goals(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,target numeric(14,0) check (target>0),saved numeric check (saved>=0));
create index on savings_goals(user_id);
alter table savings_goals enable row level security;
create policy own on savings_goals for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on savings_goals for each row execute function touch();
create table documents(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,category text,status text,content text);
create index on documents(user_id);
alter table documents enable row level security;
create policy own on documents for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on documents for each row execute function touch();
create table research_projects(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,kind text);
create index on research_projects(user_id);
alter table research_projects enable row level security;
create policy own on research_projects for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on research_projects for each row execute function touch();
create table research_chapters(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), project_id uuid references research_projects on delete set null,section text,progress int check (progress between 0 and 100),content text);
create index on research_chapters(user_id);
alter table research_chapters enable row level security;
create policy own on research_chapters for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id and (research_chapters.project_id is null or exists(select 1 from research_projects r where r.id=research_chapters.project_id and r.user_id=auth.uid())));
create trigger touch before update on research_chapters for each row execute function touch();
create table refs(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), authors text,year numeric check (year>=0),title text not null,source text,doi text,category text,project_id uuid references research_projects on delete set null);
create index on refs(user_id);
alter table refs enable row level security;
create policy own on refs for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id and (refs.project_id is null or exists(select 1 from research_projects r where r.id=refs.project_id and r.user_id=auth.uid())));
create trigger touch before update on refs for each row execute function touch();
create table learning_subjects(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null);
create index on learning_subjects(user_id);
alter table learning_subjects enable row level security;
create policy own on learning_subjects for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on learning_subjects for each row execute function touch();
create table learning_materials(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,subject_id uuid references learning_subjects on delete set null,status text,content text);
create index on learning_materials(user_id);
alter table learning_materials enable row level security;
create policy own on learning_materials for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id and (learning_materials.subject_id is null or exists(select 1 from learning_subjects r where r.id=learning_materials.subject_id and r.user_id=auth.uid())));
create trigger touch before update on learning_materials for each row execute function touch();
create table study_sessions(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,subject_id uuid references learning_subjects on delete set null,date date,time time,minutes numeric check (minutes>=0),status text);
create index on study_sessions(user_id);
alter table study_sessions enable row level security;
create policy own on study_sessions for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id and (study_sessions.subject_id is null or exists(select 1 from learning_subjects r where r.id=study_sessions.subject_id and r.user_id=auth.uid())));
create trigger touch before update on study_sessions for each row execute function touch();
create table learning_goals(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,achieved numeric check (achieved>=0),target numeric check (target>=0));
create index on learning_goals(user_id);
alter table learning_goals enable row level security;
create policy own on learning_goals for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id);
create trigger touch before update on learning_goals for each row execute function touch();
create table notes(id uuid primary key default gen_random_uuid(), user_id uuid not null default auth.uid() references auth.users on delete cascade, created_at timestamptz default now(), updated_at timestamptz default now(), title text not null,content text,project_id uuid references research_projects on delete set null,material_id uuid references learning_materials on delete set null);
create index on notes(user_id);
alter table notes enable row level security;
create policy own on notes for all to authenticated using (auth.uid()=user_id) with check (auth.uid()=user_id and (notes.project_id is null or exists(select 1 from research_projects r where r.id=notes.project_id and r.user_id=auth.uid())) and (notes.material_id is null or exists(select 1 from learning_materials r where r.id=notes.material_id and r.user_id=auth.uid())));
create trigger touch before update on notes for each row execute function touch();
```

## SQL Storage
```sql
insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values ('profile', 'profile', false, 2097152, array['image/jpeg','image/png','image/webp']);

create policy "profile_own" on storage.objects for all to authenticated
using (bucket_id = 'profile' and (storage.foldername(name))[1] = auth.uid()::text)
with check (bucket_id = 'profile' and (storage.foldername(name))[1] = auth.uid()::text);
```

## SQL 2.2 (jalankan sekali, setelah SQL Tabel)
```sql
alter table research_projects add column if not exists due date;

create table if not exists user_preferences (
  user_id uuid primary key default auth.uid() references auth.users on delete cascade,
  data jsonb not null default '{}',
  updated_at timestamptz default now()
);
alter table user_preferences enable row level security;
create policy "prefs_own" on user_preferences for all to authenticated
using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

## SQL 2.5 (jalankan sekali, setelah SQL 2.2)
```sql
alter table tasks add column if not exists goal_id uuid references learning_goals on delete set null;
alter table documents add column if not exists project_id uuid references research_projects on delete set null;
alter policy own on tasks with check (auth.uid() = user_id and (goal_id is null or exists
  (select 1 from learning_goals r where r.id = tasks.goal_id and r.user_id = auth.uid())));
alter policy own on documents with check (auth.uid() = user_id and (project_id is null or exists
  (select 1 from research_projects r where r.id = documents.project_id and r.user_id = auth.uid())));
```
