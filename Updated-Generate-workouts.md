# 🏋️‍♂️ Generate Workout Screen

This screen generates a personalized, AI-powered workout plan for the user based on their biometrics, fitness goals, selected gym equipment, and preferred start date. Users can review, edit, and save their generated workout to Firestore.

---

## 🚀 Features

- Accepts user input:
  - Biometrics (age, weight, height)
  - Fitness goals (e.g., muscle gain, fat loss, strength)
  - Experience level
  - Equipment (based on selected gym)
  - Start date
- AI-generated weekly workout plan via OpenAI
- Editable exercises per day
- Saves structured workouts to Firestore for tracking

---

## 🧠 AI Integration

This screen uses OpenAI's API to generate workout routines based on the user's preferences and gym data. The prompt is dynamically constructed and the response is parsed into a structured weekly workout plan.

---

## 📦 Firestore Schema

```json
{
  "userId": "user_123",
  "startDate": "04-14-2025",
  "goal": "hypertrophy",
  "workoutDays": [
    {
      "day": "Day 1",
      "date": "04-14-2025",
      "exercises": [
        {
          "name": "Barbell Squat",
          "sets": 4,
          "reps": 8,
          "rest": "90 sec"
        }
      ]
    }
  ]
}
```

// Convert YYYY-MM-DD to MM-DD-YYYY
const formatDate = (rawDate: string): string => {
  const [year, month, day] = rawDate.split('-');
  return `${month}-${day}-${year}`;
};

Navigate to the Generate Workout screen.

Fill in biometrics and goal preferences.

Select your gym and start date.

Tap "Generate Plan".

Review and optionally edit the generated plan.

Tap "Save Plan" to store in Firestore.

Support for advanced split routines (PPL, UL, etc.)

Integration with a nutrition recommender

Weekly progress analysis and adaptation

Calendar sync and workout reminders
