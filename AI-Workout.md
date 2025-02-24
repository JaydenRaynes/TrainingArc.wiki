# AI-Powered Workout Generator
This feature generates personalized workout plans based on user preferences, biometrics, and gym availability. The AI uses OpenAI's GPT API to create structured training schedules.

## Backend API (server.js)
The backend handles requests to OpenAI API to generate workouts.
It uses POST method the endpoint is /generate-workout

![image](https://github.com/user-attachments/assets/051eb2bd-1904-4e34-a2a8-3ba25ac002ac)


### Request Body
{
  "age": 22,
  "gender": "Female",
  "goal": "WeightLoss",
  "height": 173,
  "activityLevel": "Lightly Active",
  "preferences": {
    "cardioPreference": "Low",
    "focusAreas": ["Strength"],
    "gymEquipment": true
  }
}

### Resonose Example
{
  "workoutPlan": "Day 1: Strength Training\n- Squats\n- Deadlifts\n- Bench Press\n\nDay 2: Cardio\n- 30 min cycling\n- HIIT running"
}

## Frontend Components
* GenerateWorkoutScreen.tsx
Fetches user biometrics, preferences, and gym info.
Calls OpenAI API to generate a workout plan.
Displays results and allows users to regenerate workouts.
* fetchUserData.ts
Retrieves user data from Firestore.
Functions:
fetchUserBiometrics()
fetchUserPreferences()
fetchUserGym()
* openAIService.tsx
Sends a prompt to OpenAI GPT API to generate workouts.