# Domain-specific architecture

## Sample

- The sample is in [`menu_schema.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/migrations/20261012000000_menu_schema.sql) (the `foods` table on lines 27–39 and `menu_items` on lines 59–71), [`sync-menu/index.ts`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/functions/sync-menu/index.ts) (lines 48–79), and the cron job in [`menu_sync.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/migrations/20261022000000_menu_sync.sql) (lines 35–50).
- I designed the schema and wrote the sync function and its schedule. _(Note any AI help here.)_

## Discussion

- Dining-hall dishes repeat across days, so I split them the way Letterboxd splits films and showings: `foods` holds what gets rated, and `menu_items` records when each dish is served.
- I used Nutrislice's own ids as our primary keys, since the menu comes from Grinnell's public Nutrislice API, which makes every sync an idempotent upsert.
- I made the sync delete items the dining hall removed from a day (`index.ts` lines 66–75) and replace allergen tags, so stale data disappears.
- I scheduled a weekly `pg_cron` job that fetches this week and next using dates in Grinnell's time zone (`todayInGrinnell`), so the app always has upcoming menus.
