# Samaesarn Family Trip

A lightweight trip planner for the family trip to Samaesarn. It runs as a static site and syncs shared trip data through Supabase.

## Supabase setup

- Configure Supabase Auth email links and allow redirects to the GitHub Pages URL.
- Invite family members and disable public sign-ups.
- Run this SQL in the Supabase SQL editor to create the shared table, grant the app's required table privileges, and allow invited signed-in family members to read and update the shared trip:

  ```sql
  create table if not exists public.trip_state (
    id text primary key,
    data jsonb not null,
    updated_at timestamptz not null default now()
  );

  alter table public.trip_state enable row level security;
  grant select, insert, update on public.trip_state to authenticated;

  create policy "Family can read trip state"
    on public.trip_state for select to authenticated
    using (true);

  create policy "Family can create trip state"
    on public.trip_state for insert to authenticated
    with check (true);

  create policy "Family can update trip state"
    on public.trip_state for update to authenticated
    using (true)
    with check (true);
  ```
- The app uses the `samaesarn-family-trip` row. Its first signed-in device seeds the row from its local data if the row is empty.
- The Supabase publishable key is intended for browser use; never put a `service_role` key in this app.
- The sign-in form enforces a 60-second resend cooldown to avoid duplicate magic-link emails. Supabase still controls its own email quotas and rate limits.

The browser keeps a local cache for faster loading, while Supabase is the shared source of truth.

To rebuild the bundled Supabase client after changing its dependency:

```sh
npm install
npm run build:client
```

## Publishing

The site is served from the repository's `main` branch root using GitHub Pages: https://kaweeraphat.github.io/samaesarn-family-trip/
