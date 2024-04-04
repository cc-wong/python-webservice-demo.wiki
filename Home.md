# Environments

Environment | Base URL | Remark(s)
---: | :--- | :---
Local development/testing | <http://localhost:5000/> |
On [Render](https://render.com/) | <https://python-webservice-demo.onrender.com> | - Runs the version at `master` branch.<br>- Spins down after some time of inactivity.<br>Startup (cold start) is triggered when an endpoint is called in this case, which may take around 30-50 seconds.[^1]
On Azure | <https://python-ws-demo.azurewebsites.net/> | - Runs the version at `master` branch.<br>- Using free tier. CPU time limited to 60 minutes/day, and service will become unavailable for the day when the quota is used up.<br>[Unloads after some time of inactivity](https://learn.microsoft.com/en-us/troubleshoot/azure/app-service/web-apps-performance-faqs#how-do-i-decrease-the-response-time-for-the-first-request-after-idle-time), apparently 20 minutes; may take more than one minute to bring it back up after that.

[^1]: My reference.

# Endpoints
The full API documentation is hosted at [this repository's Pages](https://cc-wong.github.io/python-webservice-demo).
* API calls by the "Try it out" feature are made to the Render instance.

Local copy of API documentation for testing your local webservice instance: <http://localhost:5000/api/doc>

| Endpoint                   | HTTP Method | Description                                                        |
| -------------------------- | ----------- | ------------------------------------------------------------------ |
| `/`                        | GET         | Prints "Hello World!".                                             |
| `/<name>`                  | GET         | Prints a personalized greeting with the name provided by `<name>`. |
| `/timestwo`                | POST        | Multiplies a number by 2.                                          |
| `/getWorkers`              | POST        | Retrieves a list of workers configured in a backend JSON file.     |
| `/calculateDate`           | POST        | Calculates a specified number of weeks before/after a given date.  |
| `/getSumoHonbashoSchedule` | GET         | Determines the Grand Sumo Tournament schedule for a given year.    |
| `/healthcheck`             | GET/HEAD.   | May be used to implement healthcheck mechanism.                    |

# Environment variable(s)
| Name | Description |
| :--- | :--- |
| LOG_LEVEL | Configures the application log level. (Default: INFO)<br>Ref: <https://docs.python.org/3/howto/logging.html> |