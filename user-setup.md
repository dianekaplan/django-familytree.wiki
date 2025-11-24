# Context
To share your tree with family members, you'll add users for them. So in addition to the person's person record already in the tree, you'll create: 
1. a user: to handle password reset flow and login tracking
2. a profile: to specify their experience on the family tree website, things like: 
* which person they correspond to, so they'll link right to their stuff (`person_id`)
* which branches the user can access
* context display for how they relate to the 4 grandparents (`connection_notes`)
* context display specifying their furthest ancestors on the tree (`furthest_html`)
* whether they can see birthdays (`limited`)
* the user's timezone (used on the dashboard for today's birthdays and activity stream timestamps)
* if they won't be associated with a person, and you don't want them to edit users, check `guest_user`

The user records get created first, and then when you create the profile record you'll select the user by email

