# Testing strategies

## Sample

- The sample is the profile feature on my [`profile-screen` branch](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/profile-screen): [`profile_data.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/profile_data.dart) (178 lines), [`profile_screen.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/profile_screen.dart) (504 lines) and [`rating_histogram.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/rating_histogram.dart) (108 lines).
- I designed the profile feature, which Claude Code helped implement.

## Discussion

- When I ran `flutter test --coverage`, it reported only about 1 of 343 profile lines covered (`profile_data.dart` 0/81, `profile_screen.dart` 1/218, `rating_histogram.dart` 0/44), so this component is effectively untested so far.
- I kept the sorting and histogram logic (`sortReviews`, `starDistribution`, `starText`) as pure functions, which makes them easy to cover with plain unit tests.
- `ProfileScreen` takes its loaders and savers as constructor parameters (lines 12–28), so I can write widget tests that pass in fakes instead of Supabase.
- I didn't cover the Supabase query functions (`fetchMyReviews`, `setTopFood` and others) because they need a live database, so I'd rely on manual testing or a local Supabase instance for them.
- My next step is to add unit tests for sorting and the histogram, and widget tests for expanding the history and pinning favorites.
