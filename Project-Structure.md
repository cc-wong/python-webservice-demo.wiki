# Related to the webservice
| File/Directory | Description |
| :--- | :--- |
| App.py | Main Python module for the webservice. |
| honbasho_calendar.py | Module for operations related to the Grand Sumo Tournament schedule.<br/>Used by endpoint `/getSumoHonbashoSchedule`. |
| flaskapp/__init__.py | Python file related to Flask app initialization. |
| data | Data file(s) used by the webservice. |
| test_*.py | Test cases for Python modules.<br/>The name after `test_` denotes the corresponding Python module. |
| api/doc/swagger.yaml | Swagger UI YAML file for the local development environment copy of the API documentation. |

# Related to Docker deployment
| File/Directory | Description |
| :--- | :--- |
| Dockerfile<br/>compose.yaml | Docker deployment configuration files. |
| requirements.txt | Dependency library declaration used during Docker deployment.<br/>When running the webapp with the Python command line, you may run `pip install -r requirements.txt` to install the dependencies. |
| docker-python-kubernetes.yaml | Configuration file for running Kubernetes at your local machine's Docker Desktop. |
| .dockerignore | Configures the files and directories to ignore on Docker deployment. |

# Others
| File/Directory | Description |
| :--- | :--- |
| .github/workflows/main.yml | GitHub workflow configuration file. |
| docs/ | Files related to the API documentation hosted at this repository's GitHub pages.<br/>The `swagger.yaml` here should be updated to align with the one at `api/doc/` on each release when the changes are pushed to the `master` branch. |
| README.md | The contents of this repository's README section. |
