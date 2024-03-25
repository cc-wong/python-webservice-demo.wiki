# Related to the webservice
| File/folder | Description |
| :--- | :--- |
| App.py | Main Python module for the webservice. |
| honbasho_calendar.py | Module for operations related to the Grand Sumo Tournament schedule.<br/>Used by endpoint `/getSumoHonbashoSchedule`. |
| flaskapp/__init__.py | Python file related to Flask app initialization. |
| data | Data file(s) used by the webservice. |
| test_*.py | Test cases for Python modules.<br/>The name after "test_" denotes the corresponding Python module. |
| api/doc/swagger.yaml | Swagger UI YAML file for the local development environment copy of the API documentation. |

# Related to Docker deployment
| File/folder | Description |
| :--- | :--- |
| Dockerfile<br/>compose.yaml | Docker deployment configuration files. |
| requirements.txt | Dependency library declaration used during Docker deployment. |
| docker-python-kubernetes.yaml | Configuration file for running Kubernetes at your local machine's Docker Desktop. |
| .dockerignore | Configures the files and directories to ignore on Docker deployment. |

# Others
| File/folder | Description |
| :--- | :--- |
| .github/workflows/main.yml | GitHub workflow configuration file. |
| docs/ | Files related to the API documentation hosted at this repository's GitHub pages. |
| README.md | The contents of this repository's README section. |
