## First time
**Import the file:**

0. If using ancestry.com, go to 'Tree Settings', and check the field "Your home person in this tree" to make sure this is set to someone at the center of where the two main family groups join. (If the 'home person' is set to an outlier, the following scripts can have trouble reaching everybody). 
1. save your GEDCOM file into family-django/mysite/familytree/management/commands/gedcom_files
2. run this terminal command (from the root directory): python3 mysite/manage.py importgedcom demo.ged
3. **Do 'Review/clean up the records' steps below**


## Subsequent times
Update your data: 
On your tree, make sure any new/changed records have the values they need: `python3 mysite/manage.py populateImportantValues`
Check output for any follow ups needed, the most important: for people who got a unique ID value set (and who also exist in your ancestry.com tree), save that value for them as an 'Also Known As' fact in ancestry.com

Prep the import: 
1. Export your tree from ancestry.com, and save GEDCOM file into the location specified above
2. Do a local test run in case there are any issues (field values saved that are too long so we need to update to accommodate it, etc)
3. make your GEDCOM file available in production (push code change or put it there a different way)

Do the import: 

0. In django admin, make sure all People and Families are already marked as Reviewed (so the new ones will be clear after the import)
1. Do the import in production: python3 mysite/manage.py importgedcom test_file.ged
2. **Do the 'Review/clean up the records' steps below**

Note: If you find any people who already exist and just didn't have their AKA fact populated in the gedcom file, you'll want to add it and consider grabbing an updated export file at the end. 


## **Review/clean up the records:**
Newly-imported person and family records will show "Reviewed = No"
1) for new person records (reviewed=no), check/do the following: 
- check that there isn't already a person for them (with missing gedcom_uuid)- delete if dupe, and make sure to fill gedcom_uuid in source/gedcom file before importing again
- check for middle/last names living in the first name field from ancestry.com, edit display name if desired, remove any ancestry.com placeholders for unknown last names (UNBEKANNT)
- set the person's branch(es)
- Check Birthplace for any needed cleanup (those can be long on Ancestry)
- fill in their origin family if known but not populated
- update other fields like hidden, adopted, show on landing page, living bool (though that will also be checked/updated by script afterward)
- if/when record is all set, update reviewed=yes (to enable its display)

2) for new family records (reviewed=no), check/do the following: 
- check that there isn't already a family for those two spouses (delete if dupe)
- set the family's branch(es), and Original family value (probably 'no')
- if marriage date note has a full date, put it into the marriage date field
- update reviewed=yes when the record is all set, so it can be included

3) Then run scripts (to set values for family/person records to help with syncing):
`python3 mysite/manage.py populateImportantValues`
For any people given unique IDs in the script above (listed in the output), save that value as an "Also known as" fact in ancestry.com. That way, subsequent import files will include it, so no new/duplicate record will be added for the person. 


## **Options/notes:**
1. You may have people in your ancestry.com tree that you **don't** want to import into this tree, for example: more far-flung relatives, additional spouses, or one parent of an ancestor where you don't have the other parent (on this tree we structure families by parentage, so we'd need a blank placeholder for a missing person). For people in the GEDCOM file you want to skip, add their first and last names into the existing `person_skip_list.txt` file, as they appear in the GEDCOM file. 