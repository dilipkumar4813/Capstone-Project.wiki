# Welcome to the Capstone-Project Space Dig Wiki!
***

## Modules

### APOD
Stands for an Astronomical picture of the day, this API will return a new value every single day.

HTTP REQUEST

`GET https://api.nasa.gov/planetary/apod`

### Mars Rover
Gets the list of images taken by Mars Rover on sol 1000.

HTTP REQUEST

`GET https://api.nasa.gov/mars-photos/api/v1/rovers/curiosity/photos?sol=1000&api_key=DEMO_KEY`

### Earth Imagery
Google maps is used to extract the latitude and longitude of the user, which is used in order to fetch the imagery for the location using NASA Api.

HTTP REQUEST

`GET https://api.nasa.gov/planetary/earth/imagery?lon=100.75&lat=1.5&date=2014-02-01&cloud_score=True&api_key=DEMO_KEY`

### CAD
Stands for Collision Approach Data, fetches CAD data.

HTTP REQUEST

`GET https://ssd-api.jpl.nasa.gov/cad.api?dist-max=10LD&date-min=2018-01-01&sort=dist`

### EPIC
Stands for Earth Polychromatic Imaging Camera, fetches EPIC data based on the recent imagery captured.

HTTP REQUEST

`GET https://api.nasa.gov/EPIC/api/natural/images?api_key=DEMO_KEY `

### NEO
Stands for Near Earth Object, fetches NEO data.

HTTP REQUEST

`GET https://api.nasa.gov/neo/rest/v1/feed?start_date=2015-09-07&end_date=2015-09-08&api_key=DEMO_KEY`

### Search
Searches through NASA database for videos and images

HTTP REQUEST

`GET https://images-api.nasa.gov/search?q={q}`

