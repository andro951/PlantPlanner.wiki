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
  
#### plants.db (SQLite Database)

This database was created by pulling all of the plants from Permapeople then having ChatGPT 3.5 turbo populate the information, meaning this data is only as reliable as asking ChatGPT.

| Column Name               | Data Type  | Description                                                          |
|---------------------------|------------|----------------------------------------------------------------------|
| Id                        | INTEGER    | Primary key for the plant entry.                                     |
| PermapeopleId             | INTEGER    | Used to obtain the permapeople data for this plant.                  |
| Name                      | TEXT       | Common name of the plant.                                            |
| ScientificName            | TEXT       | Scientific name of the plant.                                        |
| Type                      | TEXT       | Type or category of the plant (e.g., shrub, tree, flower).           |
| Family                    | TEXT       | Family to which the plant belongs.                                   |
| WateringFrequencyInDays   | REAL       | Average number of days between watering.                             |
| MinTemperatureCelsius     | REAL       | Minimum temperature (in Celsius) the plant can tolerate.             |
| MaxTemperatureCelsius     | REAL       | Maximum temperature (in Celsius) the plant can tolerate.             |
| LightType                 | TEXT       | Type of light the plant prefers (e.g., full sun, partial shade).     |
| HoursOfLightPerDay        | REAL       | Minimum hours of light required per day.                             |
| MinHumidity               | REAL       | Minimum humidity level (percentage) required for the plant.          |
| MaxHumidity               | REAL       | Maximum humidity level (percentage) tolerable for the plant.         |
| MinPH                     | REAL       | Minimum soil pH required.                                            |
| MaxPH                     | REAL       | Maximum soil pH tolerable.                                           |
| ExpectedHeightMeters      | REAL       | Expected height of the plant (in meters).                            |
| ExpectedWidthMeters       | REAL       | Expected width of the plant (in meters).                             |
| FertilizerFrequencyInDays | REAL       | Average number of days between fertilizer applications.              |
| FertilizerType            | TEXT       | Type of fertilizer recommended.                                      |
| SoilType                  | TEXT       | Preferred type of soil.                                              |
| ThumbImage                | TEXT       | Path or URL to the thumbnail image for the plant.                    |
| TitleImage                | TEXT       | Path or URL to the title image for the plant.                        |
