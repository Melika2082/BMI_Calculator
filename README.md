# BMI Calculator

A **Body Mass Index (BMI)** calculator app built with **Flutter**, with a Persian user interface.

## Overview

Enter your weight and height and get your BMI immediately, with a clear plain-language result telling you whether you are underweight, at a normal weight, or overweight. The interface is fully RTL and set in the Dana font.

## Key Features

- âï¸ Weight and height input with a numeric keyboard
- ð§® Instant BMI calculation
- ð·ï¸ Result classification in Persian: underweight / normal / overweight
- ð¨ Custom background shapes and a clean, modern layout
- ð®ð· Fully RTL Persian interface (Dana font)

## Technologies

- **Flutter / Dart**
- **hexcolor** â custom color palette

## Getting Started

The Flutter project lives in the `bmi_calculator-main/` folder.

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/BMI_Calculator.git
cd BMI_Calculator/bmi_calculator-main
flutter pub get
flutter run
```

> **Note:** `pubspec.yaml` declares an `images/` asset folder that is not included in this repository.

## Project Structure

```
bmi_calculator-main/
âââ lib/
â   âââ constants/      # Shared colors and constants
â   âââ screens/        # Home (calculator) screen and a tap-test screen
â   âââ widgets/        # Background shape widgets
â   âââ main.dart
âââ fonts/              # Dana font
âââ pubspec.yaml
```
