> [!NOTE]
> Deployment to Render was previously done at Docker Hub, using its webhook to deploy the `master` tag image.\
> However, the webhook is triggered whenever _any_ image is pushed to Docker Hub, not just the one with the `master` tag,
> thus triggering unwanted deployments even when no changes are made to the `master` branch.

# GitHub workflow
* **Name:** Run Tests and Deploy [![Run Tests and Deploy](https://github.com/cc-wong/python-webservice-demo/actions/workflows/test-and-deploy.yaml/badge.svg)](https://github.com/cc-wong/python-webservice-demo/actions/workflows/test-and-deploy.yaml)
* **Configuration file:** `test-and-deploy.yaml`
* **Triggered by:** Push requests to
  - branches
    - `master`
    - `next-version`
  - version tags, ie. tags that begin with `version-`

<img width="727" alt="Workflow: Run tests, deploy and push Docker image" src="https://github.com/cc-wong/python-webservice-demo/assets/52849782/75881ee6-e60f-4d19-a5aa-a8851fa4f399">

For `master`:
1. Run all test cases.
2. If all tests pass: (the following are executed in parallel)
   - Trigger Render's deploy hook to deploy the webservice.
   - Build a Docker image with tag name `latest`, and push it to Docker Hub.

For `next-version`:
1. Run all test cases.

For `version-*` tags:
1. Run all test cases.
2. If all tests pass, build a Docker image with tag name the same as the Git tag, and push it to Docker Hub.