# Testing infrastructure

## Sample

- The sample is my database coverage report, [`tool/db_coverage.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/tool/db_coverage.dart) on my `threat-model` branch, which reads our migrations and SQL tests and reports what the tests cover.
- I built it to work with the team's SQL tests, including Mia's rating totals test, and Claude Code helped implement it.

```text
$ dart run tool/db_coverage.dart
...
Schema problems:
  ✗ 20261029000000_anonymous_ratings.sql: index ratings_one_per_user_serving
    on ratings uses column "served_on", which no earlier migration creates
  ✗ 20261029000000_anonymous_ratings.sql: index ratings_one_per_user_serving
    on ratings uses column "meal_name", which no earlier migration creates
```

## Discussion

- Anyone on the team can run the report with one command, `dart run tool/db_coverage.dart`, using the Dart that already comes with Flutter, so it needs no extra setup.
- It reads the SQL files directly instead of a running database, so it works on any laptop and could run in our GitHub Actions CI next to `flutter test`.
- It lists every policy, function, trigger, view and check constraint in the migrations with a ✓ or ✗, and names the test file and role that covers each one, so it's easy to see where a new test should go.
- It also checks the migrations themselves, by tracking which columns each table has after every migration and making sure each index only uses columns that exist.
- It exits with an error when it finds a problem, so a CI run that uses it would fail instead of letting the problem through.
- The first time I ran it, it caught a real bug: the anonymous ratings migration builds an index on `ratings.served_on` and `ratings.meal_name`, but no migration ever creates those columns.
- Those columns had been added straight to the live database by hand, so the app worked, but anyone building a fresh database from our migrations, like a new teammate or a test run, would fail at that migration.
- Without the report, we would only have found this when someone tried to set up the database from scratch, and the error message there wouldn't have pointed to which change was missing.
