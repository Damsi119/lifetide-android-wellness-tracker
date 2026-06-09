# LifeTide – Android Wellness Tracker App

LifeTide is a Kotlin-based Android mobile application designed to help users manage daily wellness activities such as habit tracking, mood journaling, hydration tracking, reminders, achievements, and weekly progress summaries.

The project focuses on Android application development using Kotlin, XML layouts, Material Design components, local data storage, navigation, and user-friendly mobile UI design.

## Features

* Onboarding screens
* User login and registration
* Dashboard with daily progress overview
* Habit tracker
* Add, update, complete, and delete habits
* Habit categories, targets, progress, and streaks
* Mood journal with emoji-based mood entries
* Mood notes and tags
* Mood history and mood chart
* Hydration tracker
* Daily water intake goal
* Quick add water intake buttons
* Custom water intake entry
* Hydration reminders
* Weekly summary screen
* Achievements system
* Profile settings
* Notification settings
* Export and import app data using JSON
* Home screen widgets for quick access
* Responsive layouts for phone and tablet screens

## Technologies Used

* Kotlin
* Android XML Layouts
* Android Studio
* Material Design Components
* RecyclerView
* SharedPreferences
* AlarmManager
* AppWidgetProvider
* MPAndroidChart
* Gradle Kotlin DSL

## Project Structure

```text
LifeTide/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/moodflow/
│   │   │   │   ├── adapters/
│   │   │   │   ├── data/
│   │   │   │   ├── model/
│   │   │   │   ├── UI/
│   │   │   │   ├── views/
│   │   │   │   ├── widget/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   ├── DashboardFragment.kt
│   │   │   │   ├── HabitsFragment.kt
│   │   │   │   ├── MoodJournalFragment.kt
│   │   │   │   ├── HydrationFragment.kt
│   │   │   │   ├── SettingsFragment.kt
│   │   │   │   ├── LoginActivity.kt
│   │   │   │   └── RegisterActivity.kt
│   │   │   └── res/
│   │   │       ├── layout/
│   │   │       ├── drawable/
│   │   │       ├── values/
│   │   │       └── menu/
│   └── build.gradle.kts
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
```

## Main Modules

### Dashboard

The dashboard displays the user’s daily progress, motivational content, hydration status, mood overview, streaks, and active/completed habits.

### Habit Tracker

The habit tracker allows users to create and manage habits with categories, targets, progress tracking, streaks, and completion status.

### Mood Journal

The mood journal allows users to record daily moods using emoji-based entries, notes, and tags. It also displays mood history and mood progress using charts.

### Hydration Tracker

The hydration tracker helps users monitor daily water intake, set goals, add quick water entries, add custom amounts, reset daily progress, and enable hydration reminders.

### Settings

The settings section includes profile updates, notification settings, achievements, weekly summary access, and data export/import using JSON.

## Local Data Storage

This project stores user data locally using SharedPreferences. It does not use an external database, backend server, or Firebase.

Stored data includes:

* User profile
* Habits
* Mood entries
* Hydration progress
* Water intake records
* Achievements
* User settings

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Anuradha-dol/lifetide-android-wellness-tracker.git
```

2. Open the project in Android Studio.

3. Let Android Studio sync the Gradle files.

4. Connect an Android device or start an emulator.

5. Click Run.

## Requirements

* Android Studio
* Kotlin support
* Android SDK
* Minimum SDK: 24
* Target SDK: 34

## Dependencies

Main dependencies used in this project:

* AndroidX Core KTX
* AndroidX AppCompat
* Material Components
* AndroidX Activity
* ConstraintLayout
* RecyclerView
* MPAndroidChart
* Google Flexbox
* JUnit
* Espresso

## Project Purpose

This project was developed to improve practical Android development skills, including Kotlin programming, XML UI design, fragment navigation, local storage handling, reminder scheduling, widget implementation, and mobile application UI/UX design.

## Author

Anuradha Dolamulla

GitHub: https://github.com/Anuradha-dol
