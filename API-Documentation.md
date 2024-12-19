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
| `/api/reminders/{reminderId}` | `GET` | Retrieves a specific reminder for a plant        |
| `/api/reminders/{reminderId}` | `DELETE` | Deletes a specific reminder                   |
| `/api/notifications/send` | `POST` | Sends a notification to a specific user             |
| `/api/notifications/check-watering` | `POST` | Triggers a check for watering reminders   |
| `/api/notifications/check-fertilizing` | `POST` | Triggers a check for fertilizing reminders|
| `/api/GetPlantURL/{ImageURL}` | `GET` | Identify a plant through url or Imagepath        |
| `/api/PlantDiseaseIdentification/{plant}`| `GET`| Provide information about common plant diseases|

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

#### `/api/notifications/send` (POST)
- **Request:**
  - **Headers:** `Content-Type: application/json, Authorization: Bearer <FirebaseToken>`
  - **Body:**
    ```json
    {
      "message": "string",
      "userId": "string"
    }
    ```
- **Response:**
  - **Status:** 200 OK
  - **Body:**
    ```json
    {
      "status": "success",
      "details": "Notification sent successfully"
    }
    ```

#### `/api/notifications/check-watering` (POST)
- **Request:**
  - **Headers:** `Authorization: Bearer <FirebaseToken>`
  - **Body:**
    ```json
    {
    }
    ```
- **Response:**
  - **Status:** 200 OK
  - **Body:**
    ```json
    {
      "status": "success",
      "details": "Watering reminders processed"
    }
    ```

#### `/api/notifications/check-fertilizing` (POST)
- **Request:**
  - **Headers:** `Authorization: Bearer <FirebaseToken>`
  - **Body:**
    ```json
    {
    }
    ```
- **Response:**
  - **Status:** 200 OK
  - **Body:**
    ```json
    {
      "status": "success",
      "details": "Fertilizing reminders processed"
    }
    ```


### Authentication
Authentication for the PlantPlanner API is managed via Firebase Authentication. Each request from an authenticated user must include a Firebase-generated token in the request headers. Tokens are issued upon user login and must be passed in the `Authorization` header for secure access.

**Example Header:**
```http
Authorization: Bearer <FirebaseToken>
```
#### `/api/GetPlantURL` (GET)
- **Request:**
  - **Headers:** `Content-Type: application/json`
  - **Query Parameters:**
    ```
     | Parameter Name    | Required | Type   | Description                            |
     |-------------------|----------|--------|----------------------------------------|
     | `images`          | Yes      | String | Images URLs or IMAGE PATHS             |
     | `organs`          | Yes      | String |Referential in which to search the plant|
     | `include-related-images`| No | boolean|  the most similar images will be returned |
     | `no-reject`       | No       | boolean| Disables "no result" in case of reject class match |
     | `nb-results`      | No       | Integer| Max. number of species in identification results |
     | `type`            | No       | String | Model type: use "kt" for new POWO / WGSRPD based floras and identification engine (2023+)|
     | `api-key`         | Yes      | String | i18n (default: en) Available values : en, fr, es, pt, de, it, ar, |
     | `lang`            | No       | String | Comma-separated list of fields to include in the response |

    ```
- **Response:**
  - **Status:** 200 (Success)
  - **Body:**
    ```json
    {
      "BestMatch": "string",
      "CommonNames": "string",
      "similarImages": "string",
      "resultspecies": "string",
      "msimg": "array[images]"
    }
    ```
### PlantNet 
The PlantNet API (/api/GetPlantURL) is a GET method-based API that allows for the identification of plant species. It supports detection through various input methods, including live camera feeds, uploaded images, image URLs, or locally stored files. PlantNet provides a plant identification system to classify plant species.
The API is free to use, offering 500 requests per day under the free tier, making it an accessible solution for projects like our Plant Planner app. This API enables plant identification, enhancing user interaction and providing valuable insights into plant species.


#### `/api/PlantDiseaseIdentification/{plant}` (GET)
- **Request:**
  - **Headers:** ``
  - **Query Parameters:**
    ```
     | Parameter Name    | Required | Type   | Description                            |
     |-------------------|----------|--------|----------------------------------------|
     | `Key`             | Yes      | String | Private Key API  |
     | `Page`            | Yes      | Integer|Refers to number of page results|
     | `ID`              | No       | Integer|  ID of a plant |
     | `q`               | No       | String | queries plant diseases by plant name |

    ```
- **Response:**
  - **Status:** 200 (Success)
  - **Body:**
    ```json
    {
      "ScientificName": "string",
      "CommonNames": "string",
      "DescribeDisease": "string",
      "QuestionDisease": "string",
      "DetailDisease": "string",
      "DiseaseHost": "array[string]",
      "ThumbnailImage": "array[images]"
      "Diseasesecure": "array[string]"
      "LongSolution": "array[string]"
      "EasySolutio": "array[string]"

    }
    ```
### Perenual API
The Perenual API (/api/PlantDiseaseIdentification/{plant}) is a GET method-based API designed for identifying and diagnosing common plant diseases. By providing a plant species string, the API retrieves detailed information about potential diseases, remedies, and additional insights to support plant care and health. This API offers 100 free requests per day, making it a practical choice for projects like our Plant Planner app. It helps users detect and address plant health issues effectively, ensuring informed solutions.


### OneSignal API
The OneSignal API (/api/notifications/send) is a POST method-based API integrated with Firebase Cloud Functions to deliver push notifications for plant care reminders and updates. By specifying a user and message, the API sends notifications tailored to watering and fertilizing schedules. This API offers 150 free requests per second per app, making it a scalable and efficient solution for high-demand applications. It enhances user engagement by ensuring timely and personalized notifications, supporting effective and consistent plant care.