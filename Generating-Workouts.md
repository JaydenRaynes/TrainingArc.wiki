<html>
<body>
<!--StartFragment--><h3 data-start="216" data-end="243"><strong data-start="220" data-end="243">Generating Workouts</strong></h3><p data-start="244" data-end="485">This page documents how the <strong data-start="272" data-end="294">Workout Generation</strong> feature works in the TrainingArc application. This feature utilizes OpenAI's API to generate personalized workout plans based on user preferences, biometrics, and gym equipment availability.</p><hr data-start="487" data-end="490"><h2 data-start="492" data-end="507"><strong data-start="495" data-end="507">Overview</strong></h2><p data-start="508" data-end="686">The Workout Generation API takes user input (such as fitness level, injuries, workout goals, and gym equipment) and generates a structured workout plan tailored to their needs.</p><p data-start="688" data-end="825">This is achieved by sending a structured request to OpenAI's GPT model, which then returns a <strong data-start="781" data-end="803">7-day workout plan</strong> in a readable format.</p><hr data-start="827" data-end="830"><h2 data-start="832" data-end="851"><strong data-start="835" data-end="851">API Endpoint</strong></h2><p data-start="852" data-end="882"><strong data-start="852" data-end="860">POST</strong> <code data-start="861" data-end="880">/generate-workout</code></p><p data-start="884" data-end="960">This endpoint processes user data and generates a personalized workout plan.</p><h3 data-start="962" data-end="984"><strong data-start="966" data-end="984">Request Format</strong></h3><h4 data-start="985" data-end="1001"><strong data-start="990" data-end="1001">Headers</strong></h4>
Key | Value
-- | --
Content-Type | application/json
Authorization | Bearer YOUR_API_KEY

<hr data-start="3349" data-end="3352"><h2 data-start="3354" data-end="3389"><strong data-start="3357" data-end="3389">Customization &amp; Enhancements</strong></h2><ul data-start="3390" data-end="3699"><li data-start="3390" data-end="3507">If a user has injuries (e.g., "torn ACL"), exercises involving affected body parts <strong data-start="3475" data-end="3506">should be strictly excluded</strong>.</li><li data-start="3508" data-end="3621">Users with disabilities (e.g., "wheelchair user") should <strong data-start="3567" data-end="3620">not receive workouts involving standing movements</strong>.</li><li data-start="3622" data-end="3699"><strong data-start="3624" data-end="3650">Equipment availability</strong> at the gym should influence generated exercises.</li></ul><hr data-start="3701" data-end="3704"><h2 data-start="3706" data-end="3732"><strong data-start="3709" data-end="3732">Future Improvements</strong></h2><ul data-start="3733" data-end="3961"><li data-start="3733" data-end="3796"><strong data-start="3735" data-end="3770">Allow users to provide feedback</strong> on AI-generated workouts.</li><li data-start="3797" data-end="3899"><strong data-start="3799" data-end="3826">Enhance personalization</strong> with more detailed movement preferences (e.g., "No overhead exercises").</li><li data-start="3900" data-end="3961"><strong data-start="3902" data-end="3924">Store user history</strong> to track workout progress over time.</li></ul><hr data-start="3963" data-end="3966"><h2 data-start="3968" data-end="3988"><strong data-start="3971" data-end="3988">Related Pages</strong></h2><ul data-start="3989" data-end="4274"><li data-start="3989" data-end="4086"><a data-start="3991" data-end="4086" rel="noopener" target="_new" href="https://github.com/JaydenRaynes/TrainingArc/wiki/Setting-Up-OpenAI-API">Setting Up OpenAI API</a></li><li data-start="4087" data-end="4168"><a data-start="4089" data-end="4168" rel="noopener" target="_new" href="https://github.com/JaydenRaynes/TrainingArc/wiki/API-Reference">API Reference</a></li><li data-start="4169" data-end="4274"><a data-start="4171" data-end="4274" rel="noopener" target="_new" href="https://github.com/JaydenRaynes/TrainingArc/wiki/Handling-User-Preferences">Handling User Preferences</a></li></ul><!--EndFragment-->
</body>
</html>Generating Workouts
This page documents how the Workout Generation feature works in the TrainingArc application. This feature utilizes OpenAI's API to generate personalized workout plans based on user preferences, biometrics, and gym equipment availability.

Overview
The Workout Generation API takes user input (such as fitness level, injuries, workout goals, and gym equipment) and generates a structured workout plan tailored to their needs.

This is achieved by sending a structured request to OpenAI's GPT model, which then returns a 7-day workout plan in a readable format.

API Endpoint
POST /generate-workout

This endpoint processes user data and generates a personalized workout plan.

Request Format
Headers
Key	Value
Content-Type	application/json
Authorization	Bearer YOUR_API_KEY
Body Parameters
The request body should include user details in JSON format.

'''json
Copy
Edit
{
  "age": 25,
  "gender": "Male",
  "height": 180,
  "weight": 75,
  "fitnessGoal": "strength",
  "fitnessLevel": "intermediate",
  "workoutDuration": "1hr",
  "workoutFrequency": "4 days per week",
  "injuries": "none",
  "disabilities": "none",
  "conditions": "none",
  "intensityPreference": "moderate",
  "activityLevel": "Moderately Active",
  "preferredWorkoutType": {
    "strength": true,
    "hiit": false,
    "yoga": false
  },
  "equipmentPreference": {
    "barbells": true,
    "dumbells": true,
    "resistanceBands": false
  },
  "workoutEnvironment": {
    "gym": true,
    "home": false
  },
  "workoutSplit": {
    "fullBody": true,
    "targeted": false
  },
  "gym": {
    "name": ["Planet Fitness"],
    "equipment": [
      "Dumbbells",
      "Barbells",
      "Cable Machines",
      "Smith Machines"
    ]
  }
}
'''
Response Format
The response contains the AI-generated workout plan.

'''json
Copy
Edit
{
  "workoutPlan": "### Day 1: Strength Training\n- **Warm-up**: 5 min treadmill walk\n- **Squats**: 3 sets of 10 reps\n- **Bench Press**: 3 sets of 8 reps\n- **Deadlifts**: 3 sets of 6 reps\n\n### Day 2: Active Recovery\n- **Yoga Stretching**\n- **Foam Rolling**\n- **Light Cardio**\n..."
}'''
How It Works
The user inputs their biometrics, preferences, and gym equipment availability in the front-end.
This data is sent to the /generate-workout API.
The server formats the data into a structured prompt for OpenAI.
OpenAI returns a personalized 7-day workout plan.
The response is displayed in the app.
Error Handling
Error Message	Cause	Solution
Missing user data	The request is missing required fields	Ensure the request includes age, gender, fitness level, etc.
Failed to generate AI workout	OpenAI API did not return a response	Check OpenAI API key and request formatting
userData.conditions.join is not a function	conditions is expected to be an array but isn't	Ensure conditions is formatted correctly
Customization & Enhancements
If a user has injuries (e.g., "torn ACL"), exercises involving affected body parts should be strictly excluded.
Users with disabilities (e.g., "wheelchair user") should not receive workouts involving standing movements.
Equipment availability at the gym should influence generated exercises.
Future Improvements
Allow users to provide feedback on AI-generated workouts.
Enhance personalization with more detailed movement preferences (e.g., "No overhead exercises").
Store user history to track workout progress over time.
Related Pages
[Setting Up OpenAI API](https://github.com/JaydenRaynes/TrainingArc/wiki/Setting-Up-OpenAI-API)
[API Reference](https://github.com/JaydenRaynes/TrainingArc/wiki/API-Reference)
[Handling User Preferences](https://github.com/JaydenRaynes/TrainingArc/wiki/Handling-User-Preferences)