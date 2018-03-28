# Development Environment

### Running this project in development means
* app server - Django's dev server `python manage.py runserver`
* no web server 
* vue app and django app are decoupled. Run `npm run dev` to run dev server for vue app


***


### Docker compose set up

**docker-compose.yml file**

With development, use the docker-compose.yml file.

**dev.env file**

With development, use or create a `dev.env` file. This file must have these environment variables:

_Django settings_
* `SECRET_KEY`
* `DEBUG`
* `TIME_ZONE`

_App server settings_
* `HOST=0.0.0.0`
* `PORT=8000`

_Postgres settings_
* `POSTGRES_DB`
* `POSTGRES_USER`
* `POSTGRES_PASSWORD`
* `POSTGRES_PORT`
* `POSTGRES_HOST`

**There are only two services**
1. postgres
2. app (running on localhost:8000)

**There is only one volume**
* pgdata


***


### Gotchas - Important things to remember!
* If you haven't already, create this bash alias `alias dc='docker-compose'` to save some time typing out docker-compose commands. The docker-compose.yml file is implied.
* In the vuex store.js file make sure `baseUrl: localhost:8000/v1`
* Since the django app and vue app are decoupled, you need `django-cors-headers` enabled in order for django app to allow vue app to make api calls to it.