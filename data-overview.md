# Data overview



## 1) overall setup

### Branches: 
Some relatives/users are only related to one part of the family, so we want to only show them people/images related to them. Define family branches in the admin UI as a way of (a) sorting people for clearer display and (b) showing each user the people they're related to. Typically you'll build your family tree out from a starting point (you!), and use four branches: one for each grandparent. You'll create these branches at the beginning, and they're used to help organize how the data is displayed, and to limit what a particular user will see. 

### Users: 
We use Django's built-in functionality for users, password reset, etc

### Profiles: 
Then we use profiles to associate them with their person in the tree, set which branch(es) they have access to, and add other metadata for how they connect into the tree

## 2) family tree
### Person records
### Family records

## 3) adding the good stuff
### images, image_person
### videos, video_person
### notes

## Using the Django admin to add/edit records