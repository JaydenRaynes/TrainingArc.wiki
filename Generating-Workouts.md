## Generating Workouts
This page documents how the Workout Generation feature works in the TrainingArc application. This feature utilizes OpenAI's API to generate personalized workout plans based on user preferences, biometrics, and gym equipment availability.

# Overview
The Workout Generation API takes user input (such as fitness level, injuries, workout goals, and gym equipment) and generates a structured workout plan tailored to their needs.

This is achieved by sending a structured request to OpenAI's GPT model, which then returns a 7-day workout plan in a readable format.
## API Endpoint
**POST** `/generate-workout`

## Description
This endpoint generates a customized workout plan based on the user's preferences, fitness level, and biometric data. The AI-powered system processes the input and returns a structured 7-day workout plan.

## Request Parameters

| Parameter              | Type    | Description |
|------------------------|---------|-------------|
| `age`                 | Integer | User's age in years |
| `gender`              | String  | Gender of the user (`"Male"` or `"Female"`) |
| `fitnessGoal`         | String  | User's primary fitness goal (e.g., `"strength"`, `"weight loss"`) |
| `workoutDuration`     | String  | Preferred workout duration (e.g., `"30 minutes"`, `"1 hour"`) |
| `equipmentPreference` | Object  | Preferences for gym equipment usage (stores only `true` values) |
| `workoutEnvironment`  | Object  | Preferred workout environment (e.g., `"gym"`, `"home"`) |
| `workoutFrequency`    | String  | How often the user wants to work out (e.g., `"5 days per week"`) |
| `activityLevel`       | String  | User's activity level (`"Sedentary"`, `"Moderately Active"`, `"Very Active"`) |
| `intensityPreference` | String  | Preferred workout intensity (`"low"`, `"moderate"`, `"high"`) |
| `cardioPreference`    | Object  | Preferred types of cardio exercises (stores only `true` values) |
| `workoutSplit`        | Object  | Preferred workout split (e.g., `"fullBody"`, `"weeklySplit"`) |
| `disabilities`        | String  | User's disabilities that should be considered for workout generation |
| `injuries`            | String  | Any injuries that need to be avoided in workouts |

## Example Request
```json
{
  "age": 25,
  "gender": "Male",
  "fitnessGoal": "strength",
  "workoutDuration": "1 hour",
  "equipmentPreference": {
    "barbells": true,
    "dumbells": true
  },
  "workoutEnvironment": {
    "gym": true,
    "home": false
  },
  "workoutFrequency": "5 days per week",
  "activityLevel": "Moderately Active",
  "intensityPreference": "moderate",
  "cardioPreference": {
    "cycling": true,
    "running": false
  },
  "workoutSplit": {
    "fullBody": true,
    "weeklySplit": false
  },
  "disabilities": "spinal fusion",
  "injuries": "tore bicep"
}
```

## Example Response
```json
{
  "workoutPlan": "# Day 1: Strength Training\n- Warm-up: 10 minutes cycling\n- Squats: 3 sets of 10\n- Bench Press: 3 sets of 10\n- Deadlifts: 3 sets of 8\n- Cool-down: Stretching"
}
```

## JavaScript Fetch Example
```javascript
fetch('/generate-workout', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(userData)
})
.then(response => response.json())
.then(data => console.log(data.workoutPlan))
.catch(error => console.error("Error:", error));
```

## Notes
- The AI ensures that the generated workouts avoid movements that conflict with the user's injuries or disabilities.
- Preferences for equipment and workout environments are dynamically processed to personalize the workout plan.
- If a user has a disability (e.g., no legs), all workouts involving leg movement (e.g., squats, running) will be omitted.

## Customization & Enhancements
- If a user has injuries (e.g., "torn ACL"), exercises involving affected body parts should be strictly excluded.
- Users with disabilities (e.g., "wheelchair user") should not receive workouts involving standing movements.
- Equipment availability at the gym should influence generated exercises.
- If there is an exercise that the user does not like, then the user has the ability to edit each individual workout from the generated list
- The user can now save the workout to their profile

## Future Improvements
- Allow users to provide feedback on AI-generated workouts.
- Enhance personalization with more detailed movement preferences (e.g., "No overhead exercises").
- Store user history to track workout progress over time.

## For more information:
- [Setting Up OpenAI API](https://github.com/JaydenRaynes/TrainingArc/wiki/Setting-Up-OpenAI-API)
- [API Reference](https://github.com/JaydenRaynes/TrainingArc/wiki/API-Reference)
- [Handling User Preferences](https://github.com/JaydenRaynes/TrainingArc/wiki/Handling-User-Preferences)
