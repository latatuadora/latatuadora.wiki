## Adding a new itinerary

To add a new itinerary, send a `POST` request to `/itinerary/add` containing parameters as follows:

```JSON
{
  "datetime":"A date object",
  "jobber":"A user id",
  "client":"A user id"
}
```

## Getting itineraries

Send `GET` requests to any of the following routes:

* /itinerary/getAllAsFreelancer
* /itinerary/getAllAsStudio
* /itinerary/getAllAsClient
* /itinerary/getAllAsAdmin