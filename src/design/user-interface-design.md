# User interface design

## Sample

- The sample is the profile screen on my `profile-screen` branch: [`profile_screen.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/profile_screen.dart) (the favorite slots on lines 255–316 and the expandable history with sort chips on lines 337–401) and [`rating_histogram.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/rating_histogram.dart).
- I designed the screen (a Letterboxd-style top four, a rating distribution, and an expandable history with sorting), and Claude Code helped implement it.

## Discussion

- I used Material 3 components throughout (cards, choice chips, bottom sheets and snackbars) with the app's existing green and orange colors.
- I followed Letterboxd's conventions, which users already know: four poster-shaped favorites, a ½–5 star histogram, and a diary-style rating list.
- I gave immediate feedback, so pinning a favorite updates instantly, a failed save reverts with a snackbar, and tapping a histogram bar shows its count.
- I used progressive disclosure, so only the four newest ratings show at first and "See all" expands the full history and its sort options in place.
- I considered a separate full-history page instead, but expanding in place won because it keeps context and needs no extra navigation.
