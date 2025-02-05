# Workout Page
## Overview
The workout page will display the current days workout plan saved in splits and allows users to check off completed workouts and save that for later use in keeping track of progress.
## Features
* Device date/time tracking to pull appropriate day
* Text display for the current day, the split, and the workout items saved for that split
* The ability to tap on and check off completed workouts and save it for progress tracking
## Implementation 
This page uses react native and some utilities to function:
* Firebase to pull user information for saved splits and save completed workouts
* "date-fns" module to get devices date/time data and properly format it
* React Native bouncy checkbox module for checking off completed workouts 
