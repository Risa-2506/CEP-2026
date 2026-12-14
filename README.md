# 🏥 Healthcare Assistance & Patient Monitoring System

A healthcare mobile application designed to support Alzheimer's patients, elderly individuals, caregivers, and guardians through intelligent patient monitoring, location tracking, geofencing, cognitive assistance, and emergency management.

The system provides a connected healthcare ecosystem that prioritizes patient safety, independent living, and caregiver coordination.

---

## 🎯 Project Overview

The application focuses on two major user groups:

- **Alzheimer's Patients:** Memory assistance, cognitive engagement, daily routine management, and continuous safety monitoring.
- **Elderly Individuals:** Health tracking, emergency assistance, memory support, reminders, and optional caregiver coordination.

Caregivers and guardians are provided with dedicated dashboards to monitor patients, manage daily activities, and receive emergency notifications.

---

## ✨ Key Features

### 1. 📍 Geofencing & Patient Location Monitoring

A location-based safety system that allows caregivers to define geographical safe zones for patients.

- Caregivers configure safe zones using GPS coordinates and a specified radius.
- Patient location is tracked using device location services.
- The system checks whether the patient is within the configured safe zone.
- Alerts are triggered when a patient exits the designated boundary.
- Caregivers and guardians receive notifications along with patient location information.

**Technologies:** Expo Location, GPS, Geolocation APIs, Geocoding, Radius-Based Distance Calculation.

### 2. 🧠 Alzheimer's Care & Memory Assistance

Designed to support cognitive engagement and assist patients with everyday activities.

**Memory Game System**
- Caregivers upload family photographs and create recognition-based questions.
- Patients participate in personalized memory games.
- Scores are automatically calculated.
- Results are shared with caregivers and guardians.

**Notes & Daily Tasks**
- View caregiver-assigned notes.
- Manage daily reminders and tasks.
- Follow medication schedules and routines.

**Emergency Contacts**
- Quick access to caregivers, guardians, and family members.

### 3. 👨‍⚕️ Caregiver Dashboard

A dedicated dashboard for managing and monitoring patients.

- Upload family photographs and create memory game questions.
- Monitor patient memory game performance.
- Add notes, reminders, and daily tasks.
- Configure geographical safe zones.
- Monitor patient location.
- Receive patient safety and emergency alerts.

### 4. 👨‍👩‍👧 Guardian Dashboard

Provides family members with monitoring access.

- View patient location.
- Receive emergency and geofence alerts.
- Monitor memory game scores.
- Access important patient updates.

### 5. 👵 Elderly Care Module

An independent module designed to support elderly individuals.

- Memory Lane for nostalgic and memory-based engagement.
- Health tracking.
- Notes and reminders.
- Emergency contact access.
- Optional caregiver linkage.

### 6. 🚨 Sensor-Based Fall Detection & Emergency Management

Uses smartphone sensors to identify potential falls and abnormal movements.

**Sensors Used:**
- Accelerometer
- Gyroscope
- GPS

**Detection Workflow:**
1. Detects sudden or abnormal movement patterns.
2. Waits for patient confirmation.
3. If no response is received within the configured time, emergency alerts are triggered.
4. Caregivers and guardians are notified.

### 7. 🩺 Healthcare Assistance

**Doctor Directory**
- Browse doctors by specialization.
- View doctor details and contact information.
- Search for doctors based on medical needs.

**Home Remedies**
- Search for common illnesses.
- View natural remedies and suggestions.
- Accessible without authentication.

---

## 🔐 Authentication & Access Control

The application implements a centralized authentication system with feature-specific onboarding.

Users are assigned access based on their role and relationship within the system:

- General User
- Patient
- Caregiver
- Guardian

Dashboards and features are made available according to the user's assigned role and permissions.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Mobile Frontend | React Native, Expo |
| Navigation | Expo Router |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Location Services | Expo Location, GPS |
| Sensor Integration | Expo Sensors |
| Notifications | Push Notifications |
| Safety Monitoring | Geofencing, Radius-Based Distance Calculation |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

The application follows a client-server architecture.

```text
       React Native Mobile App
                 |
                 |
          Expo Router
                 |
                 |
          Node.js Backend
             Express
                 |
                 |
             MongoDB
                 |
       ---------------------
       |         |         |
    Patients  Caregivers  Guardians
       |         |         |
       ---------------------
                 |
       Location & Sensor Services
                 |
       ---------------------
       |                   |
    Geofencing         Fall Detection
       |                   |
       ---------------------
                 |
          Emergency Alerts
```

---

## 🔄 Development Workflow

The project follows a collaborative Git-based development workflow.

- Separate branches for individual features.
- Pull Requests for integrating changes.
- Conflict resolution and code reviews during merging.
- Main branch maintained as the stable integration branch.

---

## 🚀 Future Enhancements

- Real-time hospital integration.
- Smart wearable device integration.
- Enhanced patient activity monitoring.
- Advanced fall detection algorithms.
- Improved real-time location synchronization.

---

## 🎯 Project Goals

The primary objective is to develop a connected healthcare support platform that:

- Improves the safety of Alzheimer's and elderly patients.
- Reduces the monitoring burden on caregivers.
- Provides location-based safety through geofencing.
- Encourages cognitive engagement through personalized memory activities.
- Enables faster emergency communication.
- Supports independent living through reminders and daily assistance.

---

**Built with React Native, Node.js, Express.js, and MongoDB.**

*Technology for safer, smarter, and more connected patient care.*
