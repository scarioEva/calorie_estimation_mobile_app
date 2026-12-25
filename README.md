# Live Food Image Calorie Estimation — Mobile App

A cross-platform mobile app that estimates the calories in a meal from a single
photo, in real time. Photograph your food and the app identifies the dish and
shows its nutritional information — calories and macronutrients — within
seconds.

This is the mobile front end of a major project completed for the MSc in
Computer Science at Nottingham Trent University (2024) by Akhil Ashokan,
supervised by Professor Bradley Patrick. The machine learning and nutrition
lookup happen in the companion REST API:
[calorie_prediction_rest_api](https://github.com/scarioEva/calorie_prediction_rest_api).

## The problem

Obesity and diet-related illnesses are rising worldwide, yet the traditional
ways of tracking what you eat — manually recording meals and counting calories
— are burdensome, inaccurate and hard to keep up over time. This project uses
the smartphone camera, computer vision and machine learning to make dietary
tracking as simple as taking a photo: point the camera at a meal and get an
immediate calorie estimate, so people can manage their dietary intake more
effectively.

## Aim

Develop a machine learning model that classifies food items from images,
associates them with their names, and estimates their calorie content using
data from an external nutrition API — and build a Flutter mobile app around it
with login, image capture and an estimation history, connected to the model
through a Python REST API.

### Project objectives

The objectives set for the project were:

| Objective | Target |
| --- | --- |
| Train a food image classification model | At least 80% accuracy and 75% precision/recall in most food categories, trained on a subset of the Food-101 dataset |
| Integrate an external nutrition API | Calorie estimates at least 90% accurate against a known nutritional database, with a response time under 2 seconds per query |
| Build a RESTful API service | Handle at least 100 concurrent requests with a response time under 2 seconds and accurate JSON responses for all endpoints |
| Build the mobile app | Clean, smooth user interface, with image capture to calorie result displayed within 5 seconds |

These were the targets set at the start of the project. The results actually
achieved are reported under [Evaluation](#evaluation) below.

## How it works

The full workflow, from photo to saved record:

1. **Sign in** — log in with email and password or with Google
   (Firebase Authentication). The home page then shows your estimation
   history.
2. **Capture a meal** — on the Estimate page, take a photo with the camera or
   pick one from the gallery (`image_picker`).
3. **Send it for analysis** — the image is sent as a multipart `POST` request
   to the `/predict` endpoint of the REST API.
4. **Food recognition** — on the server, a MobileNetV2 convolutional neural
   network (TensorFlow, loaded from `food101_model.h5`) classifies the photo
   into one of 18 food categories.
5. **Nutrition lookup** — the recognised food name is looked up with the
   CalorieNinjas nutrition API, which returns the calorie count and
   macronutrient breakdown (protein, fat, carbohydrates) plus other dietary
   data such as fibre, sugar, sodium, potassium and cholesterol.
6. **See the result** — the app shows the food name and a table of its
   nutritional information.
7. **Correct it if needed** — if the model gets the dish wrong, tap
   **Change Name**, type the correct food name, and the app calls the API's
   `/get-food-details` endpoint to fetch the nutrition for the corrected dish
   instead.
8. **Save it** — tap save and the photo is uploaded to Firebase Storage
   (under `food_images/`) while the food name, nutrition data and timestamp
   are stored in Cloud Firestore under `users/{uid}/estimates`. Every
   estimation is kept in your history, with the photo, so you can look back
   at past meals.
9. **Browse your history** — the home page lists previous estimations, each
   showing the food's image, name and the date it was created. Tapping a
   card opens a detail view with the image, food name and full nutritional
   information.

## Screens

| Screen | What it does |
| --- | --- |
| `lib/pages/login_page.dart` | Sign in with email and password, or with Google |
| `lib/pages/register_page.dart` | Create a new account (Firebase Authentication) |
| `lib/pages/main_page.dart` | Decides which screen to show based on whether the user is signed in |
| `lib/pages/home_page.dart` | Estimation history — list of past meals with image, name and date; tap a card for the detail view |
| `lib/pages/estimate_page.dart` | Photo capture / gallery pick, the API calls to `/predict` and `/get-food-details`, the nutrition table, the Change Name dialog and saving to Firebase |
| `lib/pages/profile_page.dart` | Account details — email, name and profile picture — from Firebase Authentication |

Supporting files: `lib/main.dart` (app entry point),
`lib/auth_service.dart` (authentication logic) and
`lib/firebase_options.dart` (Firebase configuration).

## Features

- Live calorie estimation from food photos
- Nutritional breakdown (calories and macronutrients, plus fibre, sugar,
  sodium, potassium and cholesterol where the nutrition API returns them) for
  each estimation
- Estimation history with a detail view for every past meal
- Manual food-name correction when a prediction is wrong, with the nutrition
  re-fetched for the corrected dish
- Sign in with email or Google (Firebase Authentication), plus registration
- Profile page with account details
- Photos stored in Firebase Storage; estimation records stored in
  Cloud Firestore

## Recognised foods

The model was trained on a subset of the Food-101 dataset (over 100,000
images across 101 categories), focusing on 18 food categories that represent
a common diet. The class names are listed in `food_list.txt` in the API repo:

| | | |
| --- | --- | --- |
| cheesecake | chicken curry | chicken wings |
| churros | donuts | french fries |
| fried rice | garlic bread | hamburger |
| ice cream | macarons | omelette |
| onion rings | pizza | ramen |
| samosa | sushi | waffles |

## Model

The food classifier is a **MobileNetV2** convolutional neural network
(Sandler et al., 2018), chosen for its lightweight, efficient design:
depthwise separable convolutions and an inverted residual structure keep the
parameter count and computational cost low, which makes it well suited to
real-time use on mobile and resource-constrained devices. The model was
trained by transfer learning — starting from weights pre-trained on a large
dataset and fine-tuned on the 18 food classes — in an Anaconda Jupyter
Notebook, using training code adapted from a Kaggle food image classification
notebook. The trained model is saved as `food101_model.h5` and served by the
REST API. Other architectures reviewed in the project report include
EfficientNetB0, VGG16 and Support Vector Machines; MobileNetV2 was chosen
for the balance of accuracy and efficiency.

## Evaluation

### Model performance

From the project evaluation (Chapter 5 of the report):

- The MobileNetV2 model achieved **72.59% accuracy** on the test set across
  the 18 food categories.
- Calorie estimates were within **±10%** of the actual calorie content for
  **standard portion sizes**.
- The model is strongest on visually distinctive foods — for example **pizza
  and sushi**, whose textures, colours and shapes are easy to tell apart.
- It can confuse visually similar foods — for example **donuts and ice
  cream**, which are similar in colour and texture — as shown by the
  confusion matrix in the report.
- Calorie accuracy drops for **non-standard portion sizes**, because portion
  size is estimated from a 2D photo; this is the main limitation of the
  current approach.

### Mobile app user testing

The app was tested across its core features — image capture and upload, user
authentication, profile management, food details retrieval and navigation.
Findings from testing, and what was changed in response:

- **Image capture and upload** worked across different network conditions and
  file sizes, but uploading large images slowed the app down. Image
  compression was applied to large uploads and error handling was improved
  to give more informative messages on poor connections.
- **Authentication and profile** worked correctly for Google sign-in and
  showed accurate profile information (email, name, profile picture). One
  issue — an updated profile picture not appearing immediately on the profile
  page — was fixed so profile changes update in real time.
- **Food details** displayed correctly and the food name could be changed
  when needed, but feedback on server errors was sometimes unclear, so error
  messages were made more detailed.
- **First-time users** found the app simple and easy to navigate, but wanted
  more guidance on first use, so instructional prompts and tooltips were
  added to guide key steps such as capturing and uploading images.
- **Upload feedback** — users reported slowdowns with large images, so the
  upload process was optimised and progress indicators made clearer.
- **Design feedback** — users suggested the food images on cards should have
  rounded corners for a more polished look; this was implemented. A dedicated
  profile page was also added to the bottom navigation menu for easier access
  to account details.

## Tech stack

| Technology | Role |
| --- | --- |
| **Flutter / Dart** (`>=3.5.0 <4.0.0`) | Cross-platform app for iOS and Android from a single codebase |
| **firebase_core** `^2.24.2` | Initialises Firebase services in the app |
| **firebase_auth** `^4.16.0` | Email and Google sign-in, registration |
| **google_sign_in** `^6.2.1` | Google Sign-In integration |
| **cloud_firestore** `^4.14.0` | NoSQL database — user data and estimation history |
| **firebase_storage** `^11.6.0` | Meal photos |
| **image_picker** `^1.1.2` | Camera capture and gallery selection |
| **http** `^1.2.2` | HTTP calls to the REST API |
| **intl** `^0.19.0` | Date/time formatting for history entries |
| **font_awesome_flutter** `^10.7.0` | Icons (navigation bar, logout and delete buttons) |
| **cupertino_icons** `^1.0.8` | iOS-style icons |

Flutter was chosen for its single codebase across Android and iOS, hot reload
for rapid iteration, rich customisable widget toolkit and its close
integration with Firebase. Dart is the language behind Flutter, with
`async`/`await` support that keeps network calls and image handling readable.

## Project structure

```
.
├── lib/
│   ├── main.dart             # App entry point
│   ├── auth_service.dart     # Authentication logic
│   ├── firebase_options.dart # Firebase configuration
│   └── pages/
│       ├── main_page.dart    # Signed-in routing
│       ├── home_page.dart    # Estimation history list + detail view
│       ├── estimate_page.dart# Photo capture, API calls, nutrition table,
│       │                     # Change Name dialog, save to Firebase
│       ├── login_page.dart
│       ├── register_page.dart
│       └── profile_page.dart
├── assets/
│   ├── logo.png
│   └── profile.jpg
└── pubspec.yaml              # Dependencies (Flutter 3.5+, Dart >=3.5.0 <4.0.0)
```

## Setup

### Prerequisites

- Flutter SDK (Dart `>=3.5.0 <4.0.0`)
- A Firebase project configured for the app (`lib/firebase_options.dart`)
- A running instance of the
  [calorie_prediction_rest_api](https://github.com/scarioEva/calorie_prediction_rest_api)
  — the app cannot estimate calories without it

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

The API and the phone must be on the same network, since the app calls the
API at your machine's local IP address. The API runs on port `5000` by
default.

### Development and testing environment

The project was developed on an HP Omen laptop (AMD Ryzen 5-4600H,
Windows 11) using Visual Studio Code, and the app was tested on a Redmi K20
Pro running Android 11.

## Data and privacy

- Meal photos are uploaded to Firebase Storage; estimation records (food
  name, nutrition data, image link and timestamp) are stored in Cloud
  Firestore under each user's own `users/{uid}/estimates` collection.
- Food photos can accidentally include identifiable information about the
  user or their surroundings, so the project report notes that personal data
  should not be stored or shared without consent, and that the app should be
  transparent about what data is collected and how it is used. The report
  also covers security (encryption of data at rest and in transit, secure
  authentication) and legal compliance with data protection regulations such
  as GDPR.

## Limitations

- **One food item per photo** — the model classifies a single dish; a plate
  with several different foods is not recognised item by item.
- **18 food categories only** — dishes outside these classes cannot be
  recognised, and regional or homemade dishes may not be represented.
- **Portion size is estimated from a 2D photo** — calorie accuracy falls for
  non-standard portion sizes.
- **Visually similar foods** (for example donuts and ice cream) can be
  confused.
- **Photo quality matters** — lighting, camera angle and image quality all
  affect recognition.
- **Local server only** — the API runs on a local machine and is reachable
  only on the same network; it is not publicly hosted.

## Future work

Ideas identified in the project report for taking the system further:

- **Better portion size estimation** — 3D modelling / volume estimation,
  augmented reality or other computer vision techniques to measure portion
  size more precisely from a photo.
- **Multi-food item recognition** — identify and calculate calories for
  several foods in a single image.
- **User customisation** — let users enter custom portion sizes, ingredients
  or their own recipes, and feed corrections back into the system so its
  estimates improve over time.
- **A bigger, more diverse food database** — more categories, including
  regional cuisines and traditional dishes, so the tool works for a wider
  range of diets and cultures.
- **More nutritional metrics** — beyond calories and macronutrients, add
  micronutrients (vitamins and minerals) and dietary fibre.
- **Better user experience** — interactive tutorials, progress tracking and
  integration with wearable devices.
- **Public hosting** — deploy the API on a public cloud server (for example
  AWS EC2 or Heroku, behind Nginx/Gunicorn with an SSL certificate) so
  anyone can use the service over the internet.

## Related repositories

- [calorie_prediction_rest_api](https://github.com/scarioEva/calorie_prediction_rest_api)
  — Flask + TensorFlow backend that classifies food images and returns
  nutritional information

## Project background

- **Report:** "Live Food Image Calorie Estimation Using Mobile App and
  Machine Learning", Akhil Ashokan (N1202438), MSc Computer Science,
  Nottingham Trent University, 2024.
- **Dataset:** Food-101 (Kaggle), 100,000+ images across 101 categories,
  with 18 categories used here.
- **Model:** MobileNetV2 (Sandler et al., 2018), trained by transfer
  learning; training code adapted from the Kaggle notebook "Food Image
  Classification" (2021).
- **Methodology:** Agile / Scrum, developed in two-to-four-week sprints with
  continuous testing and user feedback.

## Copyright and Licence

Copyright (c) 2024 Akhil Ashokan. All rights reserved. Shared for
portfolio viewing only. No copying, reuse, redistribution, or submission
as coursework without written permission. See the [LICENSE](LICENSE) file.
