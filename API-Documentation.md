# 305Soft Wiki: PlantPlanner

## API Documentation

**Purpose:**  
This section documents the Web APIs and custom cloud functions used by the PlantPlanner app. It includes information on the available endpoints, request methods, data formats, and authentication mechanisms.

### API Endpoints
| Endpoint                  | Method | Description                                         |
|---------------------------|--------|-----------------------------------------------------|
| `/api/users`              | `POST` | Registers a new user                                |
| `/api/users/{userId}`     | `GET`  | Retrieves user information                          |
| `/api/plants`             | `POST` | Adds a new plant to the user’s collection           |
| `/api/plants/{plantId}`   | `GET`  | Fetches details for a specific plant                |
| `/api/plants/{plantId}`   | `PUT`  | Updates details of an existing plant                |
| `/api/reminders`          | `POST` | Creates a new watering reminder                     |
| `/api/reminders/{reminderId}` | `GET` | Retrieves a specific reminder for a plant       |
| `/api/reminders/{reminderId}` | `DELETE` | Deletes a specific reminder                    |

### Request and Response Formats
#### `/api/users` (POST)
- **Request:**
  - **Headers:** `Content-Type: application/json`
  - **Body:**
    ```json
    {
      "username": "string",
      "email": "string",
      "password": "string"
    }
    ```
- **Response:**
  - **Status:** 201 Created
  - **Body:**
    ```json
    {
      "userId": "string",
      "username": "string",
      "email": "string",
      "createdAt": "timestamp"
    }
    ```

#### `/api/plants` (POST)
- **Request:**
  - **Headers:** `Content-Type: application/json`
  - **Body:**
    ```json
    {
      "userId": "string",
      "name": "string",
      "species": "string",
      "wateringSchedule": {
        "frequency": "string",
        "lastWatered": "timestamp"
      }
    }
    ```
- **Response:**
  - **Status:** 201 Created
  - **Body:**
    ```json
    {
      "plantId": "string",
      "userId": "string",
      "name": "string",
      "species": "string",
      "wateringSchedule": {
        "frequency": "string",
        "lastWatered": "timestamp"
      },
      "createdAt": "timestamp"
    }
    ```

#### `/api/reminders` (POST)
- **Request:**
  - **Headers:** `Content-Type: application/json`
  - **Body:**
    ```json
    {
      "plantId": "string",
      "nextWaterDate": "timestamp",
      "frequency": "string"
    }
    ```
- **Response:**
  - **Status:** 201 Created
  - **Body:**
    ```json
    {
      "reminderId": "string",
      "plantId": "string",
      "nextWaterDate": "timestamp",
      "frequency": "string",
      "createdAt": "timestamp"
    }
    ```

### Authentication
Authentication for the PlantPlanner API is managed via Firebase Authentication. Each request from an authenticated user must include a Firebase-generated token in the request headers. Tokens are issued upon user login and must be passed in the `Authorization` header for secure access.

**Example Header:**
```http
Authorization: Bearer <FirebaseToken>
