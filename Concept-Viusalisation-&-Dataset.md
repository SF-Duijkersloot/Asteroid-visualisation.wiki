# Concept Visualization & Dataset

## 🔍 Research Question
*"What are the characteristics of Near Earth Objects (NEOs) that have come closest to Earth in the past x period?"*

## 📝 Project Summary
This project focuses on Near Earth Objects (NEOs) that have approached Earth within a specified time period. The goal is to analyze characteristics such as size, speed, and proximity of these objects to identify and visualize trends. By looking at these data points, we aim to better understand patterns in NEO approaches and highlight any notable trends in their behavior.

## 📊 Dataset and Attributes
The project uses data from NASA's **NeoWs (Near Earth Object Web Service)** API. Each NEO entry includes detailed information, some of which is outlined below:

- **Name and ID**: Identifies each NEO uniquely.
- **Estimated Diameter**: Provides a size range in kilometers, meters, miles, and feet.
- **Close Approach Data**:
  - **Date**: The date of the closest approach to Earth.
  - **Relative Velocity**: The speed of the NEO relative to Earth, given in kilometers and miles per hour.
  - **Miss Distance**: The minimum distance between the NEO and Earth, provided in various units like kilometers, miles, and Lunar Distances (LD).
- **Potential Hazard**: Indicates if the NEO is classified as a potentially hazardous asteroid.

### Example API Response (Single NEO Entry)
```json
{
    "links": {
      "self": "http://api.nasa.gov/neo/rest/v1/neo/2465633?api_key=DEMO_KEY"
    },
    "id": "2465633",
    "neo_reference_id": "2465633",
    "name": "465633 (2009 JR5)",
    "nasa_jpl_url": "https://ssd.jpl.nasa.gov/tools/sbdb_lookup.html#/?sstr=2465633",
    "absolute_magnitude_h": 20.44,
    "estimated_diameter": {
      "kilometers": {
        "estimated_diameter_min": 0.2170475943,
        "estimated_diameter_max": 0.4853331752
      },
      "meters": {
        "estimated_diameter_min": 217.0475943071,
        "estimated_diameter_max": 485.3331752235
      },
      "miles": {
        "estimated_diameter_min": 0.1348670807,
        "estimated_diameter_max": 0.3015719604
      },
      "feet": {
        "estimated_diameter_min": 712.0984293066,
        "estimated_diameter_max": 1592.3004946003
      }
    },
    "is_potentially_hazardous_asteroid": true,
    "close_approach_data": [
      {
        "close_approach_date": "2015-09-08",
        "close_approach_date_full": "2015-Sep-08 20:28",
        "epoch_date_close_approach": 1441744080000,
        "relative_velocity": {
          "kilometers_per_second": "18.1279360862",
          "kilometers_per_hour": "65260.5699103704",
          "miles_per_hour": "40550.3802312521"
        },
        "miss_distance": {
          "astronomical": "0.3027469457",
          "lunar": "117.7685618773",
          "kilometers": "45290298.225725659",
          "miles": "28142086.3515817342"
        },
        "orbiting_body": "Earth"
      }
    ],
    "is_sentry_object": false
  }
```

## 🎨 My plan and Visualisation Concept
![tech-track-plan](https://github.com/user-attachments/assets/4f5d570b-0ca3-44fb-aa38-02c9049570e5)
