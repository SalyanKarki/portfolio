# Testing strategies

## Sample

- The sample is my database coverage report, [`tool/db_coverage.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/tool/db_coverage.dart) on my `threat-model` branch, which measures how much of our database the SQL tests in `supabase/tests` reach.
- I designed what the report counts and how it decides coverage, and Claude Code helped implement it.

```text
Summary
  Policies           7/20 (35%)
  Functions          5/8 (63%)
  Triggers           4/4 (100%)
  Views              0/4 (0%)
  Check constraints  1/4 (25%)
  Total              17/40 (43%)
```

## Discussion

- I used code coverage as my testing strategy for the database, because our app's rules live in SQL migrations, and `flutter test --coverage` can't see any of them.
- Line coverage doesn't fit SQL well, so I measured coverage over the pieces of the database that hold its logic: row level security policies, functions, triggers, views and check constraints.
- I decided a policy only counts as covered when a test runs its command on its table as one of its roles, since the database owner skips row level security and wouldn't actually test the policy.
- A trigger counts when a test runs one of its events on its table, a function counts when a test calls it or its trigger fires, a view counts when a test reads it, and a check constraint counts when a test expects it to reject a value.
- The report showed that the tests cover 17 of the 40 pieces (43%), including every trigger and every policy that controls writing data, which are the ones that protect students' ratings, reviews and top fours.
- It also showed what isn't covered, which is mostly the public read policies and views, plus the username, review length and top four position checks, so those are the next tests to write.
- I chose this strategy because it turns "is the database tested?" into a list of exactly which rules have a test, so I can spend testing time on the rules that matter most instead of guessing.
