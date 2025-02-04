# Overview
The Settings Page allows users to customize their experience by modifying profile information, adjusting app preferences, managing notifications, and updating security settings.

# Features
## Profile Settings
* Allows users to update their name, age, and gender.
* Saves user data for a personalized experience.
* Implements a drop-down menu for a cleaner UI.
## App Preferences
* Users can toggle Dark Mode.
* Themed settings ensure consistent UI.
* Updates preferences asynchronously.
## Notification Settings
* Allows users to enable or disable notifications.
* Provides a Date-Time Picker for scheduling reminders.
* Includes a Test Notification feature.
## Privacy & Security
* Users can sign out from their account.
* Two-Factor Authentication (future feature).
* Option to delete an account permanently.
## Change Password Modal
* Users can change their password securely.
* Requires re-authentication for security.
* Provides real-time error handling.
#  Implementation Details
The Settings Page is structured using React Native and utilizes:

* Firebase Authentication for profile and security settings.
* React Native Reanimated for dropdown animations.
* Expo DateTimePicker for scheduling notifications.
* React Navigation for navigation between settings.

# How to Use
## Enable Dark Mode
* Navigate to App Preferences.
* Toggle the Dark Mode switch.
* The UI updates immediately.
## Set Notification Time
* Navigate to Notification Settings.
* Enable notifications.
* Select notification time using the DateTime Picker.
## Change Password
* Go to Privacy & Security.
* Tap Change Password.
* Enter old and new passwords.
* Tap Confirm.
