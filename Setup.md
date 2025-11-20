Set environment variables (local in .bash_profile, staging/prod in heroku): 
* export ENV_ROLE=development
* export FAMILY_LOCAL_DB_PASS=[your local db password]
* export EMAIL_HOST_PASSWORD=[your email host password]
* ROOT_URL (reflecting your app name, etc)
* DATABASE_PASSWORD
* SECRET_KEY
* (everything in settings.py: ALLOWED_HOSTS, etc)

In settings.py, set the various project-specific variables (media server, etc)
* ROOT_FAMILY: family ID of the base of the tree (likely the one YOU grew up in, or the person requesting this tree)
* NEWEST_GENERATION_FOR_GUEST: guest users should see this generation or older (and not see the generations newer than this)
* ADMIN_EMAIL_SEND_FROM: the 'from' email address to use in messages from the site (ex: forgot password flow)
* ADMIN_EMAIL_ADDRESS: email address for the admin, to contact with questions/issues
* DEFAULT_TIME_ZONE: default time zone to start with when creating new user profiles
* ALLOWED_HOSTS: update this section with any non-heroku host, custom domain, etc


