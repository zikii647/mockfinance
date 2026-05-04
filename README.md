# MockFinance

A simple mock finance management application developed using Jetpack Compose.

## Project Overview

MockFinance is designed to demonstrate basic personal wallet application interfaces and features, including balance checking, transaction history, transfers, and top-ups. The project follows modern Android development best practices and is built entirely with Kotlin and Jetpack Compose.

## Key Features

*   **Dashboard**: View current wallet balance and quickly navigate to transfer, top-up, and history pages.
*   **Transfer**: Simulate transferring funds to a specified account, which automatically deducts the balance and records the transaction.
*   **Top-up**: Simulate adding funds to the wallet.
*   **Transaction History**: View a list of all historical transactions, including income (green) and expenses (red).

## Tech Stack

*   **Kotlin**: Primary programming language.
*   **Jetpack Compose**: Declarative UI framework.
*   **Jetpack Navigation**: Handles in-app navigation between screens.
*   **Material Design 3**: Follows the latest Android design guidelines.

## Project Structure

*   `MainActivity.kt`: Contains all page logic, routing configuration, and state management.
*   `ui/theme/`: Contains Material 3 theme, color, and typography configurations.

## How to Run

1.  Clone this project to your local machine.
2.  Open it with Android Studio (Hedgehog or newer recommended).
3.  Wait for Gradle sync to complete.
4.  Run the `app` module on an emulator or a physical device.

## License

This project is for educational and demonstration purposes only.
