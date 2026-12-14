# villhöver - weekly budget app

A Flutter app for keeping your "wants" spending inside a fixed weekly budget.

## What it does

- Set a weekly budget in kronor (default 1000 kr) in Settings.
- Add expenses to any day of the week, with a quick-entry field on the main screen.
- See what is left of the week's budget and what each day has cost; tap a day to see and remove its expenses.
- On Monday the week resets automatically and the finished week is saved to a budget history, shown with week numbers.
- Reset the current week by hand from Settings.
- Light and dark theme.
- Everything is stored locally on the device with `shared_preferences`.

## How to run

Requires the Flutter SDK (Dart 3.5 or later).

```bash
git clone https://github.com/mrconter1/budg.git
cd budg
mkdir -p assets/images
flutter pub get
flutter run
```

`pubspec.yaml` lists an `assets/images/` folder that is not in the repo, so create it (empty is fine) before building.

## Layout

- `lib/src/budget/` - models, weekly view, daily view, expense entry and history
- `lib/src/data/budget_repository.dart` - storage and the weekly reset
- `lib/src/settings/` - budget amount, week reset, theme

Uses `flutter_riverpod` for state and `flex_color_scheme` for theming.
