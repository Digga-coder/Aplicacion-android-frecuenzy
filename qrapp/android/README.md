# Frecuenzy Scanner - Android Project

This project contains the source code for the Frecuenzy QR Scanner Android App.

## Prerequisites

-   Android Studio Iguana or later
-   JDK 17
-   Android SDK 34

## Project Structure

-   `app/src/main/java/com/frecuenzy/scanner/` - Kotlin Source Code
    -   `data/` - Room Database, DAOs, Repository, Managers
    -   `domain/` - Models
    -   `ui/` - Jetpack Compose UI (Activities, ViewModels)
-   `app/src/main/res/` - Resources (XML, Strings, Themes)

## How to Build

1.  Open Android Studio.
2.  Select "Open" and navigate to this `android` folder.
3.  Wait for Gradle Sync to complete.
4.  Connect an Android device or start an Emulator.
5.  Click "Run" (Green Play Button).

## Key Features

-   **Offline-first**: Uses Room Database with SQLCipher encryption.
-   **QR Scanning**: Uses ZXing Embedded.
-   **Data Import**: Imports `frecuenzy_database_export.json`.
-   **Data Export**: Exports scan logs to CSV.

## Note

This code was generated based on the provided specifications. Ensure you have the `frecuenzy_database_export.json` file available on the device to test the import functionality.
