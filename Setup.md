Set environment variables (local in .bash_profile, staging/prod in heroku): 
* export ENV_ROLE=development
* export FAMILY_LOCAL_DB_PASS=[your local db password]
* export EMAIL_HOST_PASSWORD=[your email host password]
* ROOT_URL (temporary?)
* SOURCE_DATABASE_PASSWORD
* SECRET_KEY
* (everything in settings.py: ALLOWED_HOSTS, etc)

look through for the various project-specific variables (media server, etc)