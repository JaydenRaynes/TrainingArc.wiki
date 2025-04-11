# Overview
This page is dedicated to pulling the users workout stats and displaying their best stats about every exercise they complete. It pulls every type of exercise they have ever completed, get the stats for that specific workout, and then looks for other instances of that exercise and finds their best workout. 
# Progress Tracker
* Pulls every user completed exercise and determines their best completed set
* Displays the users best set of reps and weight
* Calculates the users best estimated max rep depending on their best set
* Has a info button that displays a line graph showing how their max rep has increased over time
# Best Estimated Rep
This page uses a calculation to determine the highest estimated one rep max that the user could do in every specific exercise. Along with this feature is a line graph that displays the user one rep max increasing every day as they increase their strength 
# Implementation
* Goes through users completed exercise and finds every instance of each workout
* If multiple copies of one exercise is detected, finds the best instance and only displays that one
* Uses the best instance and calculates the estimated max rep 
* Displays each different exercise for every completed exercise
# Code
![image](https://github.com/user-attachments/assets/c8f7fb51-c194-4ecb-9ace-4acd26e69dd4)
