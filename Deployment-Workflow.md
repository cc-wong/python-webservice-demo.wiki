(Placeholder)

# GitHub workflow
**Name:** Docker CI/CD\
**Configuration file:** main.yml

Upon a push request to `master`, build a Docker image and update the `master` tag image at Docker Hub with it.
1. Checkout the source to a temporary work folder for GitHub workflows.
2. Run all tests.
3. Build a Docker image.
4. Push the image to Docker Hub using the `master` tag.

# Docker Hub webhook
**Name:** python-webservice-demo: deploy master image

Uses the Render web service's Deploy Hook to trigger a deployment of the latest `master` tag image to Render.