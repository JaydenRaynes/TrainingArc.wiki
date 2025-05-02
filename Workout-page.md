# Workout Page
## Overview
The workout page will display the current days workout plan saved in splits and allows users to check off completed workouts and save that for later use in keeping track of progress. There is also a calendar at the top of the page where the user can select any day and see the workout for that day.
## Features
* Device date/time tracking to pull appropriate day
* Calendar for user to select any day to see their workout
* Text display for the current days workout
* Each exercise is it own modal and each set has its own check box rather than the entire exercise
* A rating system after every set for the user to rate how easy the workout is, and the uncompleted sets will adjust the reps or weight depending on the user rating
* The ability to save each exercise and set for progress tracking
* A timer system for the user to calculate how long each set took to complete 
* A calorie calculation system to display how many calories the user burned for each set or each exercise
## Implementation 
This page uses react native and some utilities to function:
* Firebase to pull user information for saved splits and save completed workouts
* "date-fns" module to get devices date/time data and properly format it
![image](https://github.com/user-attachments/assets/d5271a0a-e1f7-4e14-8c41-ccfd5c1519e2)


## Saving Workouts
Overview
Saving a workout ensures that a user's exercise progress, customizations, and AI-generated plans are persisted to Firestore for future access, tracking, and progress analysis.

Saving Logic
When saving a workout:

Ensure all fields are validated (e.g., weight, sets, and reps are numeric).
Convert any 0 weights to indicate "Body Weight" on display.
Save to Firestore using the user ID and a timestamp or custom workout name as the document key.
* React Native bouncy checkbox module for checking off completed workouts 

