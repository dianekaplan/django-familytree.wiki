## Decide your root family and branches
Most of the data will be organized by branch of the family. Your 'root family' will be the central family of origin that you're going back from, and you can make 4 branches based on the parents of that root family's parents: take their surnames (or maiden names for the grandmothers). In the demo site, these branches are: Fischer, Connor, Abrams, and Berg. 

## Set your branches
In Django Admin (Familytree/Branches), add your 4 branch surnames. 

## Person index page
Under Search/People, you'll see people organized into the branch(es) they belong to.

## Family index page
Under Search/Families, you'll see families organized into the branch(es) they belong to. I like to show a limited list on this page, to skip families that are far out, parents of folks who married in, etc. 
- This page will only include family records with `Show on branch view` set to True. 
- Also, fill in the `Branch seq` field to group generations together: give the earliest families the lowest number, so the oldest generations will get 1, their children's families will get 2, and so on.


## Family history
When you've built out a great big family tree and you want to share it with relatives, one of the biggest challenges is how to draw the user to the *good* stuff, and how to give an overall picture of all the data. The family history section is where you can put together a narrative for each branch of your family: important migrations and connections down to then present day, person/family links, whatever you want to highlight. 

For each branch you define, put an html file with that branch history: naming convention "family_2.html" (where 2 is the branch id you see in Django admin), saved under templates/familytree/custom/family_history. These will be displayed (to users who can access that branch) on the Family History page. 


