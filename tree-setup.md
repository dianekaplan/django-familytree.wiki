## Decide your root family and branches
Most of the data will be organized by branch of the family. Your 'root family' will be the central family of origin that you're going back from, and you can make 4 branches based on the parents of that root family's parents: take their surnames (or maiden names for the grandmothers). In the demo site, these branches are: Fischer, Connor, Abrams, and Berg. 

## Set your branches
In Django Admin (Familytree/Branches), add your 4 branch surnames. 

## Person index page
Under Search/People, people are organized into the branch(es) they belong to. In Django admin, update the people records for which branch(es) they're part of. 

## Family index page
Under Search/Families, you'll see families organized into the branch(es) they belong to. In Django admin, update the family records for which branch(es) they're part of. 

I like to show a limited list on this page, to skip families that are far out, parents of folks who married in, etc. 
- This page will only include family records with `Show on branch view` set to True. 
- Also, fill in the `Branch seq` field to group generations together: give the earliest families the lowest number, so the oldest generations will get 1, their children's families will get 2, and so on.
