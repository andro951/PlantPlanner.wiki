# 305Soft Wiki: PlantPlanner

## Database Schema

**Purpose:**  
This section provides a detailed structure of the Firestore database used in the PlantPlanner app, including a visual database diagram, an explanation of the collections and documents, and field details with data types. The schema follows the 305Soft standard JSON schema.

### Database Diagram
![Database Diagram](path/to/database-diagram.png)  
*A visual representation of the Firestore collections and documents structure for PlantPlanner.*

### Collections and Documents
1. **Users**  
   - **Description:** Stores information for each user.
   - **Document Structure:** Each document is named by the user’s unique ID and contains personal details and settings.
   
2. **Plants**  
   - **Description:** Contains information on each plant added by users.
   - **Document Structure:** Each document is named with a unique plant ID and includes details about the plant type, care schedule, and reminders.

3. **Reminders**  
   - **Description:** Manages individual watering reminders for each plant.
   - **Document Structure:** Each document is named by a unique reminder ID and stores details on the timing and frequency of watering notifications.

### Fields and Data Types
#### Users Collection
| Field           | Data Type  | Description                             |
|-----------------|------------|-----------------------------------------|
| `userId`        | `string`   | Unique identifier for each user         |
| `username`      | `string`   | User’s display name                     |
| `email`         | `string`   | User’s email address                    |
| `settings`      | `map`      | User-specific app settings              |
  
#### Plants Collection
| Field           | Data Type  | Description                             |
|-----------------|------------|-----------------------------------------|
| `plantId`       | `string`   | Unique identifier for each plant        |
| `userId`        | `string`   | Reference to the owner in Users         |
| `name`          | `string`   | Name of the plant                       |
| `species`       | `string`   | Type or species of the plant            |
| `wateringSchedule` | `map`   | Watering details (frequency, last date) |

#### Reminders Collection
| Field           | Data Type  | Description                             |
|-----------------|------------|-----------------------------------------|
| `reminderId`    | `string`   | Unique identifier for each reminder     |
| `plantId`       | `string`   | Reference to associated plant in Plants |
| `nextWaterDate` | `timestamp`| Date and time for the next reminder     |
| `frequency`     | `string`   | How often to remind (e.g., weekly)      |

### JSON Schema
Here’s the 305Soft standard JSON schema for the database structure:

```json
{
  "Users": {
    "userId": "string",
    "username": "string",
    "email": "string",
    "settings": {
      "notificationsEnabled": "boolean",
      "theme": "string"
    }
  },
  "Plants": {
    "plantId": "string",
    "userId": "string",
    "name": "string",
    "species": "string",
    "wateringSchedule": {
      "frequency": "string",
      "lastWatered": "timestamp"
    }
  },
  "Reminders": {
    "reminderId": "string",
    "plantId": "string",
    "nextWaterDate": "timestamp",
    "frequency": "string"
  }
}
