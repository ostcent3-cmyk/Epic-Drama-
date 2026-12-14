-- Drama Epic database and secure access rules
-- Run this file in the Supabase SQL Editor.

create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  display_name text,
  role text not null default 'viewer' check (role in ('viewer', 'admin')),
  created_at timestamptz not null default now()
);

create table if not exists public.movies (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  description text,
  genre text not null default 'Drama',
  release_year integer,
  duration_minutes integer,
  video_path text not null,
  poster_path text not null,
  published boolean not null default false,
  created_by uuid references auth.users(id),
  created_at timestamptz not null default now()
);

alter table public.profiles enable row level security;
alter table public.movies enable row level security;

grant select on public.profiles to authenticated;
grant select on public.movies to anon, authenticated;
grant insert, update, delete on public.movies to authenticated;

drop policy if exists "Users read own profile" on public.profiles;
create policy "Users read own profile" on public.profiles
for select to authenticated using (id = (select auth.uid()));

drop policy if exists "Visitors read published movies" on public.movies;
create policy "Visitors read published movies" on public.movies
for select to anon, authenticated using (published = true);

drop policy if exists "Admins manage movies" on public.movies;
create policy "Admins manage movies" on public.movies
for all to authenticated
using (exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin'))
with check (exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin'));

-- Create the profile automatically when a user registers.
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = ''
as $$
begin
  insert into public.profiles (id, display_name, role)
  values (
    new.id,
    coalesce(new.raw_user_meta_data ->> 'display_name', ''),
    case when lower(new.email) = lower('centost3@gmail.com') then 'admin' else 'viewer' end
  );
  return new;
end;
$$;

drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created
after insert on auth.users
for each row execute procedure public.handle_new_user();

-- Storage buckets. Movie files are private; posters are publicly viewable.
insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values ('movies', 'movies', false, 2147483648, array['video/mp4','video/webm','video/quicktime'])
on conflict (id) do nothing;

insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values ('posters', 'posters', true, 10485760, array['image/jpeg','image/png','image/webp'])
on conflict (id) do nothing;

drop policy if exists "Public can view posters" on storage.objects;
create policy "Public can view posters" on storage.objects
for select to anon, authenticated using (bucket_id = 'posters');

drop policy if exists "Admins can read private movie files" on storage.objects;
create policy "Admins can read private movie files" on storage.objects
for select to authenticated using (
  bucket_id = 'movies'
  and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin')
);

drop policy if exists "Admins upload movie files" on storage.objects;
create policy "Admins upload movie files" on storage.objects
for insert to authenticated with check (
  bucket_id in ('movies','posters')
  and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin')
);

drop policy if exists "Admins update stored files" on storage.objects;
create policy "Admins update stored files" on storage.objects
for update to authenticated using (
  bucket_id in ('movies','posters')
  and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin')
) with check (
  bucket_id in ('movies','posters')
  and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin')
);

drop policy if exists "Admins delete stored files" on storage.objects;
create policy "Admins delete stored files" on storage.objects
for delete to authenticated using (
  bucket_id in ('movies','posters')
  and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin')
);

-- DRAMA EPIC ADMIN ACCOUNT
-- First create/sign up on the website using this email, then run this SQL.
-- Only this account is promoted; all other accounts remain viewers.
update public.profiles
set role = 'admin'
where id = (
  select id from auth.users
  where lower(email) = lower('centost3@gmail.com')
);

-- Confirm the admin account was found and promoted:
select u.email, p.role
from auth.users u
join public.profiles p on p.id = u.id
where lower(u.email) = lower('centost3@gmail.com');
