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
| Family                    | TEXT       | Family of the plant.                                                 |
| WateringFrequencyInDays   | REAL       | Suggested number of days between watering.                           |
| MinTemperatureCelsius     | REAL       | Minimum temperature (in Celsius) the plant can tolerate.             |
| MaxTemperatureCelsius     | REAL       | Maximum temperature (in Celsius) the plant can tolerate.             |
| LightType                 | TEXT       | Type of light the plant prefers (e.g., full sun, partial shade).     |
| HoursOfLightPerDay        | REAL       | Optimal hours of light required per day.                             |
| MinHumidity               | REAL       | Minimum humidity level required for the plant.  10.0 means 10%       |
| MaxHumidity               | REAL       | Maximum humidity level tolerable for the plant. 10.0 means 10%       |
| MinPH                     | REAL       | Minimum soil pH required.                                            |
| MaxPH                     | REAL       | Maximum soil pH tolerable.                                           |
| ExpectedHeightMeters      | REAL       | Expected height of the plant (in meters).                            |
| ExpectedWidthMeters       | REAL       | Expected width of the plant (in meters).                             |
| FertilizerFrequencyInDays | REAL       | Suggested number of days between fertilizer applications.            |
| FertilizerType            | TEXT       | Type of fertilizer recommended.                                      |
| SoilType                  | TEXT       | Preferred type of soil.                                              |
| ThumbImage                | TEXT       | URL for the Permapeople thumbnail image for the plant.               |
| TitleImage                | TEXT       | URL for the Permapeople title image for the plant.                   |

FlutterFlow Queries:
PlantQuery - Takes 2 arguments;
    searchString - The string to match with the values in the table,
    column - The name of the column to match (e.g., Name/Type/Family/ScientificName)
Returns a list of rows where the searchString is contained in the specified column.  The resulting row contains data from every column (none excluded).  The strings are converted to lowercase before being checked.

GetPlantById - Takes 1 argument:
    permapeopleId - The Permapeople Id of the plant.
Returns 1 row that matches the permapeopleId.  The resulting row contains data from every column (none excluded).

The resulting rows are identical, but FlutterFlow treats them as different types, so you have to be very careful when choosing which one you want to use and sometimes need to use both depending on the input to the page.

#### MyPlants (Firebase Subcollection on the Users collection)

This collection is the list of Plants the User wanted to have in their My Plants list.  WateringFrequency and LastWatered is used to determine if a watering notification should be sent to the user if WateringReminders is true. (Same for Fertilizing)  Used to display the Plant Cards on the MyPlants page, and the Notifications on the HomePage.

| Column Name               | Data Type  | Description                                                          |
|---------------------------|------------|----------------------------------------------------------------------|
| Name                      | String     | The name of the plant.                                               |
| Nickname                  | String     | The nickname given to the plant.                                     |
| WateringFrequency         | Double     | The frequency of watering (in days).                                 |
| LastWatered               | DateTime   | The date and time when the plant was last watered.                   |
| Indoor                    | Boolean    | Indoor if true.  Outdoors if false.                                  |
| FertilizerReminders       | Boolean    | Whether fertilizer reminders are enabled or disabled.                |
| FertilizerFrequencyInDays | Double     | The frequency of fertilizer application (in days).                   |
| LastFertilized            | DateTime   | The date and time when the plant was last fertilized.                |
| PermapeopleId             | Integer    | Used to obtain the permapeople data for this plant.                  |
| WateringReminders         | Boolean    | Whether watering reminders are enabled or disabled.                  |
