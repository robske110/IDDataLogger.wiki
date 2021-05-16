IDDataLogger provides an API for easy querying of the car's status and previous charging sessions.
**Note: This documentation is currently a work in progress**

## Authentication
IDDataLogger requires authentication to use its endpoints.
Authentication is archived using a simple static access key that is sent in the query parameter 'key'.


The available endpoints are:
## carStatus.php
available query params:
- at [a string accepted by php's DateTime constructor. Use @unixtimestamp. Timezone UTC!]
- attemptRefresh [true/false] NOT IMPLEMENTED can not be used in conjunction with at
Returns JSON. Description TODO
## carPicture.php
Gets a png picture of the car. This is usually the one fetched from VW, but technically it returns the contents of the png file from data/carPic.png at start time of the backend php process. (The png file is loaded into the database at every startup.)
## chargingSessions.php
available query params:
- endTime [unix timestamp (number) in seconds]
- beginTime [unix timestamp (number) in seconds]
Returns JSON. Description TODO
## idView/carGraphData.php
Warning: stability not guaranteed at all!