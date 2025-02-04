# Overview:
In the TrainingArc app, a Lottie animation is used as a splash screen during login to provide a smooth transition before navigating to the main dashboard. The animation enhances user experience by offering a cinematic feel when the login button is pressed.

##  Objective
* Display a Lottie animation upon successful login.
* After the animation completes, navigate the user to the main dashboard (/(tabs)/explore) or biometrics page (/biometrics) based on their login status.
* Improve UI experience with seamless transitions.

## Implementation Details
1.  Lottie Animation Integration
* The animation is implemented using the lottie-react-native package.

2.  Login Flow
* The user clicks on the "Login" button.
* The app navigates to /Animation/animation.
* The Lottie animation plays for 5 seconds.
* After completion, the user is redirected based on their login state.

