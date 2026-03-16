# ShabatFlashLight

An Android app that automatically turns on the flashlight at scheduled times.
Perfect for Shabbat and Jewish holidays.

## Features
- Schedule flashlight on/off times
- Weekly or one-time schedules
- Auto night mode based on sunset/sunrise
- Dark/Light theme
- Hebrew and English support 
- RTL/LTR text direction support

## Tech Stack
- Kotlin
- Jetpack Compose
- Material3
- Room Database
- AlarmManager

## Screenshots

### Home Screen
<img src="screenshots/home.png" width="250" alt="Home Screen">

### Create Alarm
<img src="screenshots/create_alarm.png" width="250" alt="Create Alarm">

### Settings
<img src="screenshots/settings.png" width="250" alt="Settings">

### Help
<img src="screenshots/help.png" width="250" alt="Help">

### Tutorial
<img src="screenshots/tutorial.png" width="250" alt="Tutorial">

### Dark Mode
<img src="screenshots/dark_mode.png" width="250" alt="Dark Mode">

## Requirements
- Android 8.0+
- Camera permission (for flashlight)

## Permissions
- `CAMERA` - required to control the flashlight
- `SCHEDULE_EXACT_ALARM` - to schedule precise on/off times