# 305Soft Wiki: PlantPlanner

## Requirements

**Purpose:**  
Outline the key functional and non-functional requirements necessary for the PlantPlanner app to meet its intended goals and provide a seamless user experience.

### Functional Requirements
1. **User Account Management**
   - Users can register and log in with an email and password or Google account.
   - Users can reset passwords and update account information.

2. **Plant Management**
   - Users can add, edit, and delete plants in their collection.
   - Each plant entry includes information such as name, species, and watering schedule.

3. **Reminders**
   - The app automatically generates watering reminders based on each plant’s schedule.
   - Users receive notifications for upcoming or overdue watering tasks.

4. **User Notifications**
   - Push notifications alert users to upcoming watering tasks.
   - Users can adjust notification settings to control the frequency and type of alerts.

5. **Data Sync and Storage**
   - All plant and reminder data is stored in Firestore, allowing cross-device data access.
   - Offline access allows users to view and update their plant information even without internet connectivity.

6. **Analytics and Metrics**
   - Track key interactions (e.g., plant addition, reminder dismissals) to monitor app usage.
   - Data is aggregated to enhance feature offerings and user engagement.

### Non-Functional Requirements
1. **Performance**
   - The app should load within 3 seconds on most devices.
   - Cloud functions should execute within milliseconds to avoid delays in notifications and data sync.

2. **Security**
   - Firebase Authentication secures user data access.
   - Firestore security rules are applied to protect user data integrity and privacy.

3. **Scalability**
   - The backend infrastructure must support up to 10,000 concurrent users without degradation in performance.
   - The database should efficiently handle up to 1 million plant entries.

4. **Reliability**
   - Data sync and notifications should remain consistent, with a failure rate of less than 0.1%.
   - Firebase’s offline persistence mode ensures that users can interact with their data even if temporarily disconnected.

5. **User-Friendly Interface**
   - The app should feature a clean, intuitive UI with easy navigation.
   - Error handling must be clear and provide helpful feedback (e.g., notifying users of unsuccessful actions).

6. **Compatibility**
   - The app should work on the latest two major versions of Android and iOS.
   - PlantPlanner should adapt to various screen sizes and orientations for a consistent experience.

---

Replace specific targets as your app matures, or reach out if you need more detailed requirements for particular functionalities.
