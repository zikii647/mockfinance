# MockFinance

MockFinance is a modern mock financial management application built with Jetpack Compose. It showcases professional UI/UX design, real-time camera integration, and a comprehensive theme switching system, making it an excellent example of modern Android development practices.

## Key Features

*   **Smart Dashboard**: Real-time display of user balance, quick action shortcuts, and a summary of recent transactions.
*   **Real-time QR Scanning**: Integrated with CameraX and Google ML Kit for authentic barcode scanning functionality using the device camera.
*   **Dark/Light Mode**: One-tap toggle between Dark and Light themes in Profile settings with automatic UI element adjustment.
*   **User Personalization**: Support for modifying usernames, simulating biometric login toggles, and a complete settings menu.
*   **Financial Operations**: Includes simulated Transfer, Top-up, and Quick Pay features that dynamically update the account balance.
*   **Wealth and Services**: Mock portfolio management (e.g., S&P 500, Bitcoin) and various financial service entry points.
*   **Transaction History**: A detailed log of all transactions with color-coded indicators for income and expenses.

## Tech Stack

*   **UI Framework**: Jetpack Compose (Material 3)
*   **Language**: Kotlin
*   **Navigation**: Navigation Compose
*   **Camera and Scanning**: CameraX + Google ML Kit Barcode Scanning
*   **Architecture**: Single-Activity, Multi-Screen Compose Architecture
*   **State Management**: Compose State Management (remember, mutableStateOf)

## Functional Overview

*   **Home**: Features a bank-card styled balance display and a horizontal scrollable list of quick actions.
*   **Scan**: Activates the real camera with a scanning frame and dynamic UI overlays.
*   **Profile**: Includes avatar display, a name editing dialog, and a theme toggle switch.

## Getting Started

1.  Open the project using Android Studio (Ladybug or newer).
2.  Ensure Android SDK 33+ is configured.
3.  Click Sync Project with Gradle Files.
4.  Run the app module on a physical device or emulator (Physical device recommended for testing the scanning feature).

## License

This project is for educational and demonstration purposes only.
