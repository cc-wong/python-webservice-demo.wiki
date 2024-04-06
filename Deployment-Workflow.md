(Placeholder)

# GitHub workflow: Docker CI/CD
Upon a push request to `master`, build a Docker image and update the `master` tag at Docker image with it.

**Configuration file:** main.yml
1. Checkout the source to a temporary work folder for GitHub workflows.
2. Run all tests.
3. Build a Docker image.
4. Push the image to Docker Hub with the `master` tag.