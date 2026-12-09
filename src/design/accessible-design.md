# Accessible design

## Sample

- The sample is [`rating_histogram.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/rating_histogram.dart) on my `profile-screen` branch, where each bar is wrapped in `Semantics` (lines 40–46) and the caption under the chart repeats the data as text.
- I designed the profile screen, and Claude Code helped implement it.

```dart
child: Semantics(
  button: true,
  label: '${starText((bucket + 1) / 2)}: $count',
  ...
```

## Discussion

- I made each histogram bar announce itself to screen readers as a button with its star level and count, so the chart isn't visual-only.
- I made sure color isn't the only signal, since the selected bar changes color and its count also appears as text below the chart.
- I used white text on the dark green favorite tiles to keep contrast high.
- I haven't validated the design with tools yet. _(Plan: Flutter's accessibility guideline tests, `meetsGuideline(textContrastGuideline)` and `androidTapTargetGuideline`, plus a TalkBack/VoiceOver pass.)_
