The deployment script is intended to be fetched as-needed to deploy a travis-generated image to UW-IT GCP projects.

The repo contains a sample .travis.yml file that shows a typical invocation of the deployment script after tests have successfully completed.

Three [secure environment](https://docs.travis-ci.com/user/environment-variables/) variables are required:

    DOCKER_USER: account name for docker up account to push created image
    DOCKER_PASS: password for docker hub account
    GH_AUTH_TOKEN: github user auth token to push deployment branch to private flux repository

Since the secrets are per-repository, they can't be stored/referenced centrally.


