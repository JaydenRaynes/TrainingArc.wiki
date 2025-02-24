# Generating Workouts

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
