# Environment variable(s)
| Name | Description | Default<br>(if not set) |
| :--- | :--- | :--- |
| LOG_LEVEL | Configures the application log level.<br>Set to DEBUG in `flaskapp/.env` for the local instance.<br><br>Ref: <https://docs.python.org/3/howto/logging.html> | INFO |

## Custom configuration for local testing
Create a new `.env*` configuration file and set it with the `-e` option when starting the webservice.

For example, for a configuration file `.env.local` in the `flaskapp` folder, the command would be:
```
python3 -m flask -A App.py -e flaskapp/.env.local run
```