# Medium-scale architecture

## Sample

- The sample is the backend in [`supabase/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase): the schema in [`menu_schema.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/migrations/20261012000000_menu_schema.sql) and [`user_schema.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/migrations/20261013000000_user_schema.sql), the menu sync in [`functions/sync-menu/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/functions/sync-menu), and its schedule in [`menu_sync.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/migrations/20261022000000_menu_sync.sql).
- I designed and wrote the database schema (`63c3dd8`), set up the Supabase project (`c09fb8e`), and built the sync job (`d2cb503`), while my teammates built the Flutter front-end that reads from it. _(Note any AI help here.)_

## Discussion

- Our project uses a client–server architecture with a backend-as-a-service, where a thin Flutter client talks directly to Supabase and the security rules live in the database instead of a custom API server.
- This pattern gives us four components: the Flutter app (UI and local cache), Postgres (tables, views and row level security), Supabase Auth (accounts), and an Edge Function with a scheduled job that keeps the menu filled.
- The client uses Flutter/Dart with `supabase_flutter` and `shared_preferences`, and the server uses Postgres, Supabase Auth, Deno Edge Functions, `pg_cron` and `pg_net`.
- Menu data flows from Nutrislice through the sync function into the menu tables and the `daily_menu` view to the app, while user ratings flow the other way, from the app into `ratings`.
