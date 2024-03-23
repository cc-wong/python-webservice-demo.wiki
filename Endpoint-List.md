Root URL: <http://localhost:5000>

| Endpoint                   | HTTP Method | Description                                                        |
| -------------------------- | ----------- | ------------------------------------------------------------------ |
| `/`                        | GET         | Prints "Hello World!"                                              |
| `/<name>`                  | GET         | Prints a personalized greeting with the name provided by `<name>`. |
| `/timestwo`                | POST        | Multiplies a number by 2.                                          |
| `/getWorkers`              | POST        | Retrieves a list of workers configured in a backend JSON file.     |
| `/calculateDate`           | POST        | Calculates a specified number of weeks before/after a given date.  |
| `/getSumoHonbashoSchedule` | GET         | Determines the Grand Sumo Tournament schedule for a given year.    |

For details, please refer to the Swagger UI API documentation: <http://localhost:5000/api/doc>\
Also available at: <https://python-webservice-demo.onrender.com/api/doc> (currently v1.2.0)