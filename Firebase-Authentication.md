Implemented email/password authentication using Firebase:
Signup: Users can create accounts with an email and password.
Login: Existing users can log in with their credentials.
Persistent Login: User Stays Login across the sessions

Key details:
After signup, the user is initialized in Firestore with an isFirstLogin flag set to true.