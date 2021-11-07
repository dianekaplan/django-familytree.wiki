Set environment variables (local in .bash_profile, staging/prod in heroku): 
* export ENV_ROLE=development
* export FAMILY_LOCAL_DB_PASS=[your local db password]
* export EMAIL_HOST_PASSWORD=[your email host password]
* ROOT_URL (temporary?)
* SOURCE_DATABASE_PASSWORD
* SECRET_KEY
* (everything in settings.py: ALLOWED_HOSTS, etc)

look through for the various project-specific variables (media server, etc)
* ADMIN_EMAIL_SEND_FROM: the 'from' email address to use in messages from the site (ex: forgot password flow)
* ADMIN_EMAIL_ADDRESS: email address for the admin, to contact with questions/issues
* DEFAULT_TIME_ZONE: default time zone to start with when creating new user profiles
* NEWEST_GENERATION_FOR_GUEST: guest users should see this generation or older (and not see the generations newer than this)


