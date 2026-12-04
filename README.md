
<div align='center'>
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/a19b3156-f618-490c-89ee-1bf68db5de50" />

### MlieMark
  <i>Accomplishing Tasks and Taking Notes in a new way!</i> 
  
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Native Wind](https://img.shields.io/badge/Native_Wind-E0FFFF?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-339939?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)

  </div>

# Demo 
<div align='center'>
  
https://github.com/user-attachments/assets/fac1e1fb-ca1e-4825-94fc-a2a5868615a3

</div>

--- 
# Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)


# Overview
A new way to accomplish tasks by completing the progress bar and taking notes along the journey. Recording the essential details and marking the milestones along the way in the user's preferred themes. 

# Features
* CRUD Operations on Notes and Task.
* Animations and smooth User Experience.
* Live Task Tracking Progress Bar.
* Dark/Light Theme Modes.
* State management by __Zustand__ for Notes, Task and Themes.
* Search Tasks or Notes in an instant.
* Notification Scheduling by __Expo Notifications__.

# Tech Stack
* **Core & Framework:** React Native, Expo, React, React Native Web
* **State & Storage:** Zustand, Expo SQLite
* **UI & Styling:** NativeWind, React Native Reanimated, Expo Vector Icons, Expo Checkbox, Expo Status Bar
* **Navigation:** React Navigation, Native Stack, Bottom Tabs, React Native Screens, Safe Area Context
* **Notifications & Utilities:** Expo Notifications, Day.js

# Architecture
```
Mobile (Expo) → SQLite Database → App responds accordingly
```

# Getting Started
### For Android App

Install the latest version of the MileMark app ```.apk``` from the releases section on your Android platform. No need to run the frontend code for the mobile platform app. For the web version, you need to run the following code in the terminal:

### For Web version (only)
```bash
cd app/frontend
npx expo start --clear
```
