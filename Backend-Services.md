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
Firebase Cloud Functions are utilized within the PlantPlanner app to automate sending reminders for plant watering and fertilizing schedules. These serverless functions ensure timely notifications by leveraging integrations with Firestore and OneSignal. Key functions include:
- **Watering Reminder Check:** This function runs every minute to check if any plants require watering. If a plant is overdue for watering, a notification is sent to the user, and the plant's watering record is updated.
- **Fertilizing Reminder Check:** This function runs every minute to check if any plants require fertilizing. If a plant is overdue for fertilizing, a notification is sent to the user, and the plant's fertilizing record is updated.
- **Send Notification:** The sendNotification() function is a reusable helper function that uses the OneSignal API to send push notifications. It accepts a message and a user’s external ID, formats the notification data, and sends it to the OneSignal API endpoint

**Examples of Cloud Function Code:**  
This is a sample function that sends a reminder notification when a plant’s watering schedule is due:
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
admin.initializeApp();

exports.minuteWateringCheck = functions.pubsub.schedule('every minute').onRun(async () => {
  // Retrieve all users from Firestore
  const users = await admin.firestore().collection('users').get();
  users.forEach(async (userDoc) => {
    const userId = userDoc.id; // Get the user's ID

    // Retrieve all plants for the current user
    const plants = await admin.firestore().collection(`users/${userId}/MyPlants`).get();
    plants.forEach(async (plantDoc) => {
      const plant = plantDoc.data(); // Get plant data

      // Check if watering reminders are enabled and if the plant needs watering
      if (plant.WateringReminders && 
          new Date() > new Date(plant.LastWatered.toDate()).setDate(
            new Date(plant.LastWatered.toDate()).getDate() + plant.WateringFrequency
          )) {

        console.log(`Sending watering notification for ${plant.Nickname}`); // Log the action

        // Send a notification to the user
        await sendNotification(`Time to water ${plant.Nickname}!`, userId);

        // Update the plant's LastWatered field to the current time
        await plantDoc.ref.update({ LastWatered: admin.firestore.FieldValue.serverTimestamp() });
      }
    });
  });
});
```

This is a sample function that sends a reminder notification when a plant’s fertilizing schedule is due:
```javascript
exports.minuteFertilizingCheck = functions.pubsub.schedule('every minute').onRun(async () => {
  // Retrieve all users from Firestore
  const users = await admin.firestore().collection('users').get();
  users.forEach(async (userDoc) => {
    const userId = userDoc.id; // Get the user's ID

    // Retrieve all plants for the current user
    const plants = await admin.firestore().collection(`users/${userId}/MyPlants`).get();
    plants.forEach(async (plantDoc) => {
      const plant = plantDoc.data(); // Get plant data

      // Check if fertilizing reminders are enabled and if the plant needs fertilizing
      if (plant.FertilizerReminders && 
          new Date() > new Date(plant.LastFertilized.toDate()).setDate(
            new Date(plant.LastFertilized.toDate()).getDate() + plant.FertilizerFrequencyInDays
          )) {

        console.log(`Sending fertilizing notification for ${plant.Nickname}`); // Log the action

        // Send a notification to the user
        await sendNotification(`Time to fertilize ${plant.Nickname}!`, userId);

        // Update the plant's LastFertilized field to the current time
        await plantDoc.ref.update({ LastFertilized: admin.firestore.FieldValue.serverTimestamp() });
      }
    });
  });
});
```
This is a reusable helper function that sends a push notification to a specific user using the OneSignal API:
```javascript
const axios = require('axios');
const ONESIGNAL_APP_ID = "YOUR_APP_ID";
const API_KEY = "YOUR_API_KEY";
const BASE_URL = "https://api.onesignal.com/notifications";

async function sendNotification(message, externalUserId) {
  try {
    // Create the notification payload
    const data = {
      app_id: ONESIGNAL_APP_ID, // OneSignal App ID
      contents: { en: message }, // Message content in English
      include_aliases: { external_id: [externalUserId] } // User's external ID
    };

    // Configure the request headers
    const config = {
      method: 'post',
      url: BASE_URL,
      headers: {
        'Authorization': `Basic ${API_KEY}`, // OneSignal API Key
        'Content-Type': 'application/json'
      },
      data: data
    };

    // Send the notification via OneSignal
    const response = await axios.request(config);
    console.log(`Notification sent: ${response.data.id}`);
  } catch (error) {
    console.error(`Error sending notification: ${error.message}`);
  }
}
```
