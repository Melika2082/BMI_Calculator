# BMI Calculator | تو چنده ؟ BMI

A Persian RTL body mass index calculator built with Flutter. Enter weight and height, tap «! محاسبه کن», and get a BMI rounded to two decimals with a plain-language Persian category.

## Features

- Two centered input fields with orange hints: «وزن» (weight) and «قد» (height)
- Orange bold text button «! محاسبه کن»
- **BMI formula**: weight divided by height squared
- Result shown to two decimals in large type, with a category underneath:

| BMI | Message shown | Meaning |
|---|---|---|
| Above 25 | شما اضافه وزن دارید | Overweight |
| 18.5 to 25 | وزن شما نرمال است | Normal weight |
| Below 18.5 | وزن شما کم‌تر از حد نرمال است | Below the normal range |

- Clean grey and white background with orange curved shapes on both sides
- Orange `#FF3D00` and near-black `#212121` accents
- Persian RTL interface using the Dana font loaded from `fonts/dm.ttf`

## Status and Notes

- There are no unit labels. The formula expects weight in kilograms and height in metres to give a meaningful BMI.
- Empty or non-numeric input is not validated yet.
- The Flutter project lives in the `bmi_calculator-main/` folder. Run Flutter commands from there.
- `pubspec.yaml` declares an `images/` asset folder that is not in the repository.
- The project uses an older Dart SDK constraint (`<3.0.0`). With a current Flutter release you may need to relax it before running.
- `lib/screens/test_screen.dart` is an unused demo screen and is not part of the calculator flow.

## Technologies

- Flutter and Dart
- `hexcolor` for the custom color palette
- `cupertino_icons`

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone the repository and run from the nested project folder:

```bash
git clone https://github.com/Melika2082/BMI_Calculator.git
cd BMI_Calculator/bmi_calculator-main
flutter pub get
flutter run
```

## Project Structure

```text
BMI_Calculator/
├── README.md
└── bmi_calculator-main/
    ├── fonts/
    │   └── dm.ttf                    # Dana font
    ├── lib/
    │   ├── main.dart                 # App entry and theme
    │   ├── constants/
    │   │   └── constants.dart        # Shared colors
    │   ├── screens/
    │   │   ├── home_screen.dart      # Inputs, BMI calculation and result
    │   │   └── test_screen.dart      # Unused demo screen
    │   └── widgets/
    │       ├── background_shape_left.dart
    │       └── background_shape_right.dart
    ├── pubspec.yaml
    └── README.md
```
