# Testing technologies

## Sample

- _(Choose a test file that uses an advanced tool. My current code has no tests of its own yet, so see the plan below.)_
- _(Describe my contribution.)_

## Discussion

- I plan to use fixture-based tests for `nutrislice.ts`, which I wrote as pure functions so Deno's test runner can check the parsing against saved real Nutrislice responses.
- I plan to use dependency injection with fakes, since `ProfileScreen` accepts its data functions as parameters and widget tests can run without a network.
- I plan to use `flutter test --coverage` to measure what the tests reach, since my profile code is currently near 0%.
- _(Where I'd use these techniques again.)_
