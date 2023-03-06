This is the wiki page for the APIs documentation, specifically for calling GET/POST requests using Python.

# API Endpoints

### Sending Data: `/send`
* `POST` Get General Stage:
```js
// POST request body format:
{
  "id": "GET General Stage"
}
// NOTE: The output response JSON will contain info for the current stage
```
* `POST` Manual Control Override:
```js
// POST request body format:
{
  "id": "Manual Control Override",
  "data": {
    "vehicle_name": "MAC",
    "mode": "Automatic"
  }
}
```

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
