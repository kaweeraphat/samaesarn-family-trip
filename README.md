# Samaesarn Family Trip

A lightweight trip planner for the family trip to Samaesarn. It runs as a static site and syncs shared trip data through Supabase.

## Supabase setup

- Configure Supabase Auth email links and allow redirects to the GitHub Pages URL.
- Invite family members and disable public sign-ups.
- Create the `public.trip_state` table with row-level security policies for the `authenticated` role.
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
