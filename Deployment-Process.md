## Deploying to "Develop"
By default, all pull requests and commits will merged with the `develop` branch. This is my "dev" version of the site, and merging new code with this branch will automatically kick off a deployment to AWS.

You can visit the dev version of the site by going to [this link](https://develop.dydczea5xfsqm.amplifyapp.com/).

## Deploying to "Production"
The `main` branch is the one associated with the production application. Merging with `main` should only be done when the `develop` branch is in a positive state and you want to deploy your changes to the production application.

Any time you merge with the `main` branch, a new deployment to the live website will begin.

***Do this only when you are certain it is what you want to do.***