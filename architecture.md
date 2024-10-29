# 305Soft Wiki: PlantPlanner

## Architecture

**Purpose:**  
This section details the structure and components of the PlantPlanner app, covering both frontend and backend aspects. Here, you'll find a visual representation of the system architecture, along with descriptions of the main components and their interactions.

### Architecture Diagram
![Architecture Diagram](path/to/architecture-diagram.png)  
*A visual representation of PlantPlanner’s system architecture, showing the interaction between frontend, backend, and external services.*

### Frontend Architecture
The frontend of PlantPlanner is built with Flutter, providing a cross-platform experience for both iOS and Android. Key components include:

- **UI Components:** Built with Flutter widgets to create interactive and responsive elements for plant management and reminders.
- **State Management:** Using Provider for efficient state management and to ensure seamless updates across the app.
- **Routing:** Managed with Flutter’s Navigator, allowing smooth transitions between screens.
- **Libraries Used:**
  - **Flutter Widgets** for building UI.
  - **Provider** for state management.
  - **Flutter Local Notifications** for scheduling reminders.

### Backend Architecture
The backend of PlantPlanner is supported by Firebase services, enabling real-time data syncing and secure storage.

- **Database:** Firestore is used for real-time data storage and retrieval, allowing users to store plant information and care schedules.
- **Authentication:** Firebase Authentication manages user login, providing secure access.
- **Cloud Functions (Optional):** Firebase Cloud Functions can be used to handle backend logic, such as sending notifications based on watering schedules.
- **Libraries Used:**
  - **Firestore SDK** for data storage and retrieval.
  - **Firebase Auth SDK** for authentication.
  - **Firebase Functions SDK** (optional) for server-side logic.

---
