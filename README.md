# Food Waste Tracker

**TM2213 Mobile Programming** · Wang Xinyuan · A178631  
Universiti Kebangsaan Malaysia · Semester 1, 2026/2027 · Dr Mohamad Norizal bin Abdullah

[Open the e-Portfolio](https://w1192486378-wq.github.io/A178631_WangXinyuan_DrNorizal_Project2/) · [Lab 1–5 recordings and reflections](https://w1192486378-wq.github.io/A178631_WangXinyuan_DrNorizal_Project2/#labs)

## SDG 12 · Responsible Consumption and Production

Food Waste Tracker helps people check what they have before shopping, look for recipes that use ingredients on hand and record food available for sharing.

| Android Studio project | Source | Demonstration |
| --- | --- | --- |
| Project 1 — In-memory inventory | [Download Project 1 ZIP](https://w1192486378-wq.github.io/A178631_WangXinyuan_DrNorizal_Project2/A178631_WangXinyuan_DrNorizal_Project1%20%281%29.zip) | [YouTube](https://youtu.be/ln4YyrUDrAw) |
| Project 2 — Local storage, sharing and recipes | [Download Project 2 ZIP](https://w1192486378-wq.github.io/A178631_WangXinyuan_DrNorizal_Project2/A178631_WangXinyuan_DrNorizal_Project2.zip) | [YouTube](https://youtu.be/6P7Xhc34hEA) |

Extract the two archives into separate folders. Each contains a complete Gradle project and its own README. Open the folder containing `settings.gradle.kts` in Android Studio. Both projects use Android SDK 37, Gradle 9.6.1 and an emulator or device running API 24 or higher. Use JDK 21 for Gradle.

## Project 1 · Local inventory

Sync Gradle and run **Food Waste P1**. No Firebase configuration is needed. The five screens share a ViewModel. Items are kept in memory for the current session.

1. From Welcome, open Add Food. Enter Apple and 5. Submit the form.
2. Food List shows the new row. Tap it to view Food Details and go back.
3. Return to Welcome. Add Banana and 3. Return to Welcome and open ALL for Food Summary.
4. Expect two entries and eight units. Each row counts once, including repeated names.

## Project 2 · Setup

**Before building**, place a valid Firebase configuration in `app/google-services.json`. This file is excluded from the ZIP. The Google Services Gradle task requires it.

1. Use the original Firebase project or register an Android app with the application ID `com.example.foodwaste` in a new Firebase project.
2. Download the matching `google-services.json` and put it in the app module beside `app/build.gradle.kts`. Enable Email/Password sign-in and create a Cloud Firestore database. The app needs read and create access to `sharedFoods` for authenticated users.
3. Sync Gradle and run the app with internet access. Register a test account, then sign in. A new Firebase project starts with its own users and records.

## Project 2 · Features

- **Local food list**. Add an item and open its details. Room keeps the list in food_database on this installation. The local table has no account field, so different accounts on the same installation share that list.
- **Find & Share**. Search the local list, choose a food and enter a positive amount up to its available quantity. The app saves a sharing record in Firestore and leaves the local quantity unchanged.
- **ALL**. Review entry counts, total quantities and sharing totals. Cloud records load after sign-in. The list also updates after a successful upload.
- **Recipe Search**. Enter chicken and press Search. Retrofit requests a fixed [recipe list](https://dummyjson.com/recipes?limit=0). Kotlin serialization reads the names and ingredients. The phone matches ingredient text without case sensitivity and displays each matching recipe once.
- **Accelerometer**. Open Recipe Search, hold the phone upright and enter text. Tilt sideways to clear the field. The X reading must first be between −3 and 3, then above 7 or below −7 m/s². Holding the phone tilted does not repeatedly clear new input. Return to centre to enable the next tilt. Search results stay on screen. Manual search works without a sensor.

## Code map

| Topic | Source files |
| --- | --- |
| Navigation, login, sensor lifecycle | MainActivity.kt |
| Local persistence | Entity.kt, DAO.kt, database.kt, FoodRepository.kt |
| Shared state, Firestore and recipe request | FoodViewModel.kt |
| Fixed GET request and JSON conversion | ApiService.kt, AppContainer.kt |
| Ingredient matching and display | Recipe.kt, RecipeScreen.kt |

The ten routes are login, register, welcome, add, list, details, summary, search, share and recipe. This revision uses the [DummyJSON Recipes API](https://dummyjson.com/docs/recipes). A recording of the earlier TheMealDB version can show different dishes.

## Course materials and acknowledgements

I used the TM2213 lectures on Compose, navigation, architecture, web APIs, Room, cloud storage and hardware sensors. I used ChatGPT to help reconstruct Project 1, revise and debug Kotlin code, and organise and edit this portfolio.
