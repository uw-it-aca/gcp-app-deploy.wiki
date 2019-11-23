The deployment script is intended to be fetched as-needed to deploy a travis-generated image to UW-IT GCP projects.

The repo contains a sample [.travis.yml](https://github.com/uw-it-aca/gcp-app-deploy/blob/master/.travis.yml.example) file that shows a typical invocation of the deployment script after tests have successfully completed.  You should only need to edit your project's .travis.yaml file and add two files containing appropriate helm values to get a working deployment.

The script first pushes the travis-generated docker image to an image repository (currently just hub.docker), gathers the tools it needs, generates a kubernetes manifest from the chart values provided by your app in:

    docker/test-values.yml
    docker/prod-values.yml

creates a branch on the appropriate flux deployment repository and submits a pull request.

Three [secure environment](https://docs.travis-ci.com/user/environment-variables/) variables are required:

    DOCKER_USER: account name for docker up account to push created image
    DOCKER_PASS: password for docker hub account
    GH_AUTH_TOKEN: github user auth token to push deployment branch to private flux repository

Secrets are encrypted with a private per-repository private key, so they need to be generated and added to each repository's .travis.yml (that is, there's currently no way to store/reference them centrally).

That's about it.

