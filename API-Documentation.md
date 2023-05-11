This is the wiki page for the APIs documentation, specifically for calling GET/POST requests using Python.

<h1 align='center'>For Vehicles</h1>

### Vehicle Data: `/api/vehicleData/<vehicle>`
* `POST` - Send vehicle data to GCS to be updated
* **Examples in Python:**

```python
# FOR GROUND VEHICLES (i.e., ERU) ********************************************************** #
eru_data = {
  "lastUpdateTime": "2022-01-01 00:00:00",
  "speed": 0.0,
  "batteryLife": 0.0,
  "sensorOk": False,
  "latestCoordinates": {
    "lat": 0.0,
    "lng": 0.0
  }
}
# Make sure you specify the `db_type` as `vehicles` in your query string
response = requests.post("http://127.0.0.1:5000/api/vehicleData/ERU?db_type=vehicles", json=eru_data)

# Retrieve the status code of response, mainly to check whether request is successful or not
# 200 = success; 400 = client error; 500 == API error
print(response.status_code)



# FOR AIR VEHICLES (i.e., MAC, MEA) ******************************************************** #
mac_data = {
  "lastUpdateTime": "2022-01-01 00:00:00",
  "altitude": 0.0,
  "speed": 0.0,
  "pitch": 0.0,
  "roll": 0.0,
  "yaw": 0.0,
  "batteryLife": 0.0,
  "sensorOk": false,
  "latestCoordinates": {
    "lat": 0.0,
    "lng": 0.0
  }
}
# Make sure you specify the `db_type` as `vehicles` in your query string
response = requests.post("http://127.0.0.1:5000/api/vehicleData/MAC?db_type=vehicles", json=mac_data)

# Retrieve the status code of response, mainly to check whether request is successful or not
# 200 = success; 400 = client error; 500 == API error
print(response.status_code)
```





<h1 align='center'>For Frontend Client</h1>
<p align='center'>ingnore this section for now</p>

## GeoFence
* `GET /getGeofence/<vehicle_name>` - Return current GeoFence coordinates of the according vehicle

* `POST /postGeofence/<vehicle_name>` - Update current GeoFence coordinates of the according vehicle
```js
// POST request body format:
// NOTE: Geofence is an array of objects that each represents a single polygon. 
// NOTE: Each polygon is composed of the boolean 'Keep_in' and an array that can contain any number of coordinates.
{
  "geofence": [
    {
      "coordinates": [
        {
          "lat": 0.0,
          "lng": 0.0
        },
        {
          "lat": 0.0,
          "lng": 0.0
        },
        {
          "lat": 0.0,
          "lng": 0.0
        },
      ],
      "keep_in": true
    },
    {
      "coordinates": [
        {
          "lat": 0.0,
          "lng": 0.0
        },
        {
          "lat": 0.0,
          "lng": 0.0
        },
        {
          "lat": 0.0,
          "lng": 0.0
        },
      ],
      "keep_in": true
    }
  ]
}
```
## Mission Waypoint
* `GET /getMissionWaypoint/<vehicle_name>` - Return current mission waypoint coordinates of the according vehicle

## Search Area
* `GET /getSearchArea` - Return the current set of coordinates of the search area

* `POST /postSearchArea` - Update the current set of coordinates of the search area.
```js
// POST request body format:
{
  "search_area": [
    {
      "lat": 0,
      "lng": 0
    },
    {
      "lat": 0,
      "lng": 0
    },
    {
      "lat": 0,
      "lng": 0
    }
  ]
}
```


# API Implementation
### An example using Python and the `requests` module
```python
import requests

# Sample GET Request
# NOTE: It is convention to name the object resulting from a HTTP request as a 'response'
response = requests.get("http://127.0.0.1:5000/getSearchArea")

# Converting the response JSON object to a Python dictionary data structure.
data = response.json()
# This data can now be used in other parts of your code


# Sample POST Request
# Input request body is a Python dictionary, according to the format for each type of API call
request_body = {
  "search_area": [
    {
      "lat": 0,
      "lng": 0,
    },
    {
      "lat": 0,
      "lng": 0,
    },
    {
      "lat": 0,
      "lng": 0,
    }
  ]
}

# Add the request body as the input for the 'json' setting
response = requests.post("http://127.0.0.1:5000/postSearchArea", json=request_body)

# Converting the response JSON object to a Python dictionary data structure.
data = response.json()
```
