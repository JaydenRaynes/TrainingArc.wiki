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

##  Dependencies
To integrate Lottie animations in React Native, install:
* npm install lottie-react-native
* npm install lottie-ios

## Implementation
1. Modify Login.tsx to Trigger the Animation Screen
   Instead of directly navigating to the home screen, we first send the user to the animation screen.
![image](https://github.com/user-attachments/assets/b03de20a-b29e-49c0-9266-e56d4a707c84)
   * Instead of going directly to the main screen, the user is first sent to /Animation/animation.
   * The nextScreen parameter determines whether they go to the biometrics page or dashboard after 
     animation.
2. Implement the Animation Screen 
    This screen plays the Lottie animation and then navigates to the correct screen.
     * Displays the animation for 5 seconds.
     * Uses useLocalSearchParams to determine the next screen (either /(tabs)/explore or /biometrics).
     * Redirects to the correct screen after animation ends.
![image](https://github.com/user-attachments/assets/b726c6fd-284a-44c0-9aa8-c1c32760605b)

## UX Improvements
* Smooth cinematic transition during login.
* Prevents sudden page jumps by delaying the navigation until the animation is done.
* Engaging UI element that makes login feel more dynamic.

```tsx
import { View } from "react-native";
import React, { useEffect, useRef } from "react";
import LottieView from "lottie-react-native";
import { useRouter, useLocalSearchParams } from "expo-router";

const AnimationScreen: React.FC = () => {
  const animation = useRef<LottieView>(null);
  const router = useRouter();
  const { nextScreen } = useLocalSearchParams();

  useEffect(() => {
    const destination = Array.isArray(nextScreen) ? nextScreen[0] : nextScreen || "/(tabs)/explore";

    // Wait 5 seconds, then navigate to next screen
    const timer = setTimeout(() => {
      router.push(destination);
    }, 5000);

    return () => clearTimeout(timer); // Cleanup timer
  }, [nextScreen]);

  return (
    <View style={{ flex: 1, alignItems: "center", justifyContent: "center", backgroundColor: "#061E44" }}>
      <LottieView
        autoPlay
        loop={false} // Stop animation after playing once
        ref={animation}
        style={{ width: 300, height: 300 }}
        source={require("../../assets/videos/Animation.json")}
      />
    </View>
  );
};

export default AnimationScreen;
