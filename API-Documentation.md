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
| `/api/GetPlantURL/{ImageURL}` | `GET` | Identify a plant through url or Imagepath        |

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

### Authentication
Authentication for the PlantPlanner API is managed via Firebase Authentication. Each request from an authenticated user must include a Firebase-generated token in the request headers. Tokens are issued upon user login and must be passed in the `Authorization` header for secure access.

**Example Header:**
```http
Authorization: Bearer <FirebaseToken>


### PlantNet 

The PlantNet API is a GET method-based API that allows for the identification of plant species. It supports detection through various input methods, including live camera feeds, uploaded images, image URLs, or locally stored files. PlantNet provides a plant identification system to classify plant species.

The API is free to use, offering 500 requests per day under the free tier, making it an accessible solution for projects like our Plant Planner app. This API enables plant identification, enhancing user interaction and providing valuable insights into plant species.
 
