# BMI Calculator | تو چنده ؟ BMI

A Persian RTL body mass index calculator built with Flutter. Enter weight and height, tap «! محاسبه کن», and get a BMI rounded to two decimals with a plain-language Persian category.

> This is the nested Flutter project folder (`bmi_calculator-main/`). For the full overview, see the [repository README](../README.md).

## Features

- Two centered input fields: «وزن» (weight) and «قد» (height)
- Button «! محاسبه کن» calculates weight divided by height squared
- Result to two decimals, with a Persian category:

| BMI | Message shown | Meaning |
|---|---|---|
| Above 25 | شما اضافه وزن دارید | Overweight |
| 18.5 to 25 | وزن شما نرمال است | Normal weight |
| Below 18.5 | وزن شما کم‌تر از حد نرمال است | Below the normal range |

- Orange and near-black accents on a grey and white background with curved shapes
- Persian RTL interface using the Dana font from `fonts/dm.ttf`

## Notes

- There are no unit labels. Use kilograms and metres for a meaningful result.
- Empty or non-numeric input is not validated yet.
- `pubspec.yaml` declares an `images/` asset folder that is not in the repository, and its Dart SDK constraint is `<3.0.0`. You may need a compatible Flutter version or an adjusted constraint to run it.
- `lib/screens/test_screen.dart` is an unused demo screen.

## Run

```bash
flutter pub get
flutter run
```

## Structure

```text
lib/
├── main.dart
├── constants/constants.dart
├── screens/
│   ├── home_screen.dart
│   └── test_screen.dart
└── widgets/
    ├── background_shape_left.dart
    └── background_shape_right.dart
```
