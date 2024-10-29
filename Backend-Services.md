# 305Soft Wiki: PlantPlanner

## Backend Services

**Purpose:**  
This section details the configuration and usage of the various backend services integrated into the PlantPlanner app, covering authentication, cloud functions, database security, analytics, and remote configuration.

### Authentication
**Configuration and Usage**  
The PlantPlanner app uses Firebase Authentication to manage user sign-ins. The following methods are supported:
- **Email/Password:** Standard user registration and login using email and password.
- **Google Sign-In:** Allows users to authenticate using their Google accounts for seamless sign-in.

**Custom Rules:**  
To restrict access based on user roles or specific conditions:
- Only authenticated users can access certain parts of the database (e.g., only the plant data associated with their own user ID).
- Google Sign-In requires users to grant permissions to access their Google profile and email.

### Cloud Functions
**Overview**  
Firebase Cloud Functions are used to automate tasks within PlantPlanner. Key functions include:
- **Daily Reminder Trigger:** Automatically triggers reminders for plant watering schedules.
- **User Welcome Email:** Sends a welcome email upon successful user registration.

**Example Cloud Function Code:**  
This is a sample function that sends a reminder notification when a plant’s watering schedule is due:
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
admin.initializeApp();

exports.sendWateringReminder = functions.pubsub.schedule('every 24 hours').onRun(async (context) => {
  const plants = await admin.firestore().collection('plants').where('nextWaterDate', '<=', new Date()).get();
  plants.forEach(async (plant) => {
    const user = await admin.firestore().collection('users').doc(plant.data().userId).get();
    const message = {
      notification: { title: 'Water Reminder', body: `Time to water your plant: ${plant.data().name}` },
      token: user.data().deviceToken
    };
    await admin.messaging().send(message);
  });
});
