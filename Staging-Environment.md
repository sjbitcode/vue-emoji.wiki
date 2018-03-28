# Staging Environment

### Running this project in staging means
* app server - gunicorn
* web server - nginx
* nginx needs access to the django app's static directory and webpack dist directory
* run `python manage.py collectstatic` in app container
* run `npm run build` in web directory


***

### Gunicorn settings

The app container runs the gunicorn command, which references a config file called `gunicornconfig.py`. This file lives inside of the django project directory. Check the docker-compose-staging.yml for more information.

***

### Docker compose set up

**docker-compose file**

With staging, use the docker-compose-staging.yml file.

**staging.env file**

With staging, create a `staging.env` file. This file must have these environment variables:

_Django settings_
* `SECRET_KEY`
* `DEBUG`
* `TIME_ZONE`
* `USE_X_FORWARDED_HOST`
* `FORCE_SCRIPT_NAME`

_App server settings_
* `HOST=0.0.0.0`
* `PORT=8000`

_Gunicorn settings_
* `GUNICORN_ACCESS_LOG=gunicorn-access.log`
* `GUNICORN_ERROR_LOG=gunicorn-error.log`

_Postgres settings_
* `POSTGRES_DB`
* `POSTGRES_USER`
* `POSTGRES_PASSWORD`
* `POSTGRES_PORT`
* `POSTGRES_HOST`

**There are four services**
1. postgres
2. app
3. web
4. nginx

**There are three volumes**
* pgdata
* appstatic
* webdata

***

### Logging

In staging and production environment, we can keep track of the nginx and gunicorn access and error logs. Create a logs directory in the root level of the project. In the docker-compose-staging.yml file, we route the gunicorn logs inside of the app container to our local logs directory, and we route the nginx logs inside of the nginx container to our local logs directory. When we start the containers, you can check that the log files have been created.

***

### Shared volumes

All requests for our app and api are handled by nginx. This means that nginx needs to serve the webpack build for the vue app (index.html, bundle.js, favicon.ico), and also act as a reverse proxy for our django app. 

Nginx needs access to the webpack build and the django static files collected. To do this, we create a named volume for the webpack build called `webdata` and a named volume for the django app's static files called `appstatic` in the top-level volumes key of the docker-compose file. In doing so, these volumes can be shared across different services in our docker-compose file.

To populate data in these volumes, we expose the named volumes to the app and web services volumes. For example, in the web service volumes, we specify `webdata:/usr/src/web` and in the app service volumes, we specify `appstatic:/usr/src/app/static`.

In the nginx service volumes, we declare `webdata:/usr/src/webdata` so that the nginx service has access to the same data within its `/usr/src/webdata` directory. Therefore, in the nginx.conf file, we can point to `/usr/src/webdata` directory as the root in the location block that is set up for serving the webpack build files, and we point `/usr/src/appstatic/` as an alias to get the app's static assets.

***


### Prefixing Django app

The rest api and the Vue application that consumes the api could have been hosted separately as two different projects altogether, for example, host the api as a standalone service and host the vue app on S3. 

In this project set up, we're housing everything under the same domain (emoji.sangeeta.io) and it can get a bit tricky when routing to the right resources. 

In the vue app, we used vue-router to declare routes for the home, about, api and contact. Any other path warrants the 404 page. But what about when we want to access the api via `/api/v1`?

To do this, we prefix our django app in the nginx.conf file so that requesting `/api/v1` will be handled by the web server and not vue. To prefix the app, we have to set a script name as the prefix in nginx, and in django set `USE_X_FORWARDED_HOST` and `FORCE_SCRIPT_NAME` variables in our django settings.py file.


***

### Gotchas - Important things to remember!
* If you haven't already, create this bash alias `alias ds='docker-compose -f docker-compose-staging.yml'` to save some time typing out docker-compose commands.
* In the vuex store.js file make sure `baseUrl: localhost:8080/api/v1`