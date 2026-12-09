# Medium-scale abstraction

## Sample

- The sample is [`nutrislice.ts`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/functions/sync-menu/nutrislice.ts) in [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd), specifically the `MenuBatch` class (lines 29–97) and the fetch helpers (lines 99–128), which [`index.ts`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/functions/sync-menu/index.ts) uses on lines 30–43.
- I wrote both files in commit `d2cb503` and merged them through PR #37. _(Note any AI help here.)_

```ts
// Everything scraped in one run, deduplicated by id so each upsert touches a
// row at most once.
export class MenuBatch {
  meals = new Map<number, MealRow>();
  foods = new Map<number, FoodRow>();
  menuItems = new Map<number, MenuItemRow>();
  ...
  addWeek(meal: MealRow, week: any) { ... }
}
```

## Discussion

- My code abstracts away Nutrislice's deeply nested JSON (days → menu items → foods → allergen icons) by turning it into flat rows that match our tables one-to-one.
- `MenuBatch.addWeek` collects rows into maps keyed by Nutrislice id, so duplicates collapse automatically, and the module exposes only typed row interfaces such as `FoodRow` and `MenuItemRow`.
- I kept `nutrislice.ts` as pure parsing with no database access and had `index.ts` only fetch and upsert, so either side can change without touching the other.
- This abstraction means the rest of the app never sees Nutrislice's format, and the Flutter app only reads the `daily_menu` view.
