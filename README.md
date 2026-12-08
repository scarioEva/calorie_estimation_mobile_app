# Live Food Image Calorie Estimation — Mobile App

A cross-platform mobile app that estimates the calories in a meal from a single photo, in real time. Photograph your food and the app identifies the dish and shows its nutritional information — calories and macronutrients — within seconds.

This is the mobile front end of a major project completed for the MSc in Computer Science at Nottingham Trent University (2024). The machine learning and nutrition lookup happen in the companion REST API: [calorie_prediction_rest_api](https://github.com/scarioEva/calorie_prediction_rest_api).

## How it works

1. **Capture a meal** — take a photo with the camera or pick one from the gallery.
2. **Send it for analysis** — the image is sent to the REST API, where a MobileNetV2 convolutional neural network (TensorFlow) classifies the food.
3. **See the nutrition** — the recognised food name is looked up with the CalorieNinjas API, and the app shows the calorie count and macronutrient breakdown.
4. **Save it** — every estimation is stored in your history (Cloud Firestore), with the photo kept in Firebase Storage, so you can look back at past meals.
5. **Correct it if needed** — if the model gets the dish wrong, you can manually update the food name and fetch the nutrition for the corrected dish instead.

## Features

- Live calorie estimation from food photos
- Nutritional breakdown (calories and macronutrients) for each estimation
- Estimation history with a detail view for every past meal
- Manual food-name correction when a prediction is wrong
- Sign in with email or Google (Firebase Authentication)
- Profile page

## Recognised foods

The model was trained on a subset of the Food-101 dataset covering 18 food categories:

cheesecake, chicken curry, chicken wings, churros, donuts, french fries, fried rice, garlic bread, hamburger, ice cream, macarons, omelette, onion rings, pizza, ramen, samosa, sushi, waffles

## Model performance

From the project evaluation: the MobileNetV2 model achieved **72.59% accuracy** on the test set across the 18 food categories, and calorie estimates were within **±10%** of the actual calorie content for standard portion sizes. The model is strongest on visually distinctive foods (for example pizza and sushi) and can confuse visually similar ones (for example donuts and ice cream).

## Tech stack

- **Flutter / Dart** — cross-platform app for iOS and Android
- **Firebase Authentication** — email and Google sign-in
- **Cloud Firestore** — user data and estimation history
- **Firebase Storage** — meal photos
- **image_picker** — camera and gallery access
- **http** — calls to the REST API

## Project structure

```
lib/
├── main.dart            # App entry point
├── auth_service.dart    # Authentication logic
├── firebase_options.dart # Firebase configuration
└── pages/
    ├── main_page.dart
    ├── home_page.dart
    ├── estimate_page.dart  # Photo capture and estimation flow
    ├── login_page.dart
    ├── register_page.dart
    └── profile_page.dart
```

## Setup

### Prerequisites

- Flutter SDK (Dart `>=3.5.0 <4.0.0`)
- A running instance of the [calorie_prediction_rest_api](https://github.com/scarioEva/calorie_prediction_rest_api) — the app cannot estimate calories without it

### Run

```bash
# Install dependencies
flutter pub get

# Point the app at your API server:
# in lib/pages/estimate_page.dart, set the server address to your
# machine's local IP, e.g. http://192.168.x.x:5000

# Run the app
flutter run
```

The API and the phone must be on the same network, since the app calls the API at your machine's local IP address.

## Related repositories

- [calorie_prediction_rest_api](https://github.com/scarioEva/calorie_prediction_rest_api) — Flask + TensorFlow backend that classifies food images and returns nutritional information
