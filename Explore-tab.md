# Gym Finder

The **Gym Finder** feature allows users to locate nearby gyms based on their current location. It fetches data from external APIs and displays interactive gym markers on a map, providing essential details like name, address, and available equipment.

## Features
- **Find Nearby Gyms** – Uses location services to fetch gyms in the user's area.
- **Interactive Map** – Displays tappable gym markers that show gym details.
- **Real-time Updates** – Updates gym listings dynamically.

---

## API Endpoints

### 🔍 Fetch Nearby Gyms
**Description:** Retrieves a list of nearby gyms based on the user’s location.

| Parameter   | Type    | Description                          |
|------------|---------|--------------------------------------|
| `latitude`  | `float` | User's current latitude            |
| `longitude` | `float` | User's current longitude           |

**Response Example:**
```json
{
  "gyms": [
    {
      "name": "Planet Fitness",
      "place_id": "testGym",
      "address": "123 Example St, Ruston, LA 10001",
      "location": {
        "latitude": 32.543,
        "longitude": -92.6375
      },
      "equipment": [
        "Treadmills",
        "Dumbbells",
        "Barbells",
        "Weight Machines"
      ]
    }
  ]
}
```

## Interactive Map Integration
The Gym Finder feature is integrated with a map that displays gym locations using markers. Users can tap on a marker to view gym details in a popup.

# How It Works:
- The app fetches gyms from the API.
- Gym locations are plotted as interactive markers.
- Tapping a marker displays a popup with the gym's name, address, and equipment list.
- Users can select a gym as their preferred location.

## Example
```
{
  "latitude": 32.543,
  "longitude": -92.6375,
  "name": "Planet Fitness",
  "place_id": "testGym"
}
```

## Future Improvements
🗺️ Route Planning: Provide navigation directions to selected gyms.
🏢 Gym Reviews & Ratings: Display user-generated reviews.
🔄 Live Capacity Updates: Show real-time crowd levels in gyms.
