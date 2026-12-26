# Samaesarn Family Trip

A lightweight trip planner for the family trip to Samaesarn. It runs as a static site and syncs shared trip data through Supabase.

## Supabase setup

- No Supabase Auth or email setup is required. Run this SQL in the Supabase SQL editor to create the shared table and allow anonymous visitors to read and update it:

  ```sql
  create table if not exists public.trip_state (
    id text primary key,
    data jsonb not null,
    updated_at timestamptz not null default now()
  );

  alter table public.trip_state enable row level security;
  grant select, insert, update on public.trip_state to anon, authenticated;

  drop policy if exists "Family can read trip state" on public.trip_state;
  drop policy if exists "Family can create trip state" on public.trip_state;
  drop policy if exists "Family can update trip state" on public.trip_state;
  drop policy if exists "Anyone can read trip state" on public.trip_state;
  drop policy if exists "Anyone can create trip state" on public.trip_state;
  drop policy if exists "Anyone can update trip state" on public.trip_state;

  create policy "Anyone can read trip state"
    on public.trip_state for select to anon, authenticated
    using (id = 'samaesarn-family-trip');

  create policy "Anyone can create trip state"
    on public.trip_state for insert to anon, authenticated
    with check (id = 'samaesarn-family-trip');

  create policy "Anyone can update trip state"
    on public.trip_state for update to anon, authenticated
    using (id = 'samaesarn-family-trip')
    with check (id = 'samaesarn-family-trip');
  ```
- The app uses the `samaesarn-family-trip` row. Its first device seeds the row from its local data if the row is empty.
- The Supabase publishable key is intended for browser use; never put a `service_role` key in this app.
- **This intentionally makes the trip data public and editable.** Anyone who can reach the site and its public Supabase key can read, insert, or change the shared trip row. Do not store private information or credentials in it.

The browser keeps a local cache for faster loading, while Supabase is the shared source of truth.

To rebuild the bundled Supabase client after changing its dependency:

```sh
npm install
npm run build:client
```

## Publishing

The site is served from the repository's `main` branch root using GitHub Pages: https://kaweeraphat.github.io/samaesarn-family-trip/
