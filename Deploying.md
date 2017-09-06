# Deploying

1. [Levels](#levels)
2. [`dev` level](#dev)
3. `staging` level
4. `production` level

# Levels

There are 4 environments:
* local-dev
* dev (API environment for mobile development)
* staging (Apple Testflight and Android Play Beta)
* production (live)

Every environment is Google Container Engine cluster. 

Here is described plan for setting up deployment for every environment. 

# Dev

Deploy on `dev` is handling by Travis CI. After `git push` if tests are successfully passed, Travis will create a new image with current codebase, and then will push it on a Google Container Registry. After that Travis will run this with `kubectl`. I propose handle secrets like API keys and DB access with Kubernetes Secrets Management. Database will be provided with Google Cloud SQL (PostgreSQL). There are official example of handling similar structure [here](https://github.com/GoogleCloudPlatform/python-docs-samples/tree/master/container_engine/django_tutorial). 
Google Cloud hasn't any built-in instrument for Redis, but it can be hosted as independent service with [Google Cloud Launcher](https://console.cloud.google.com/launcher/details/bitnami-launchpad/redis). 



