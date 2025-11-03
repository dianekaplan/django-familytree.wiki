# First time
**Import the file:**
0. If using ancestry.com, go to 'Tree Settings', and check the field "Your home person in this tree" to make sure this is set to someone at the center of where the two main family groups join. (If the 'home person' is set to an outlier, the following scripts can have trouble reaching everybody). 
1. save your gedcom file into family-django/mysite/familytree/management/commands/gedcom_files
2. run this terminal command (from the root directory): python3 mysite/manage.py importgedcom demo.ged
3. afterward, set values for family/person records to help with syncing: 
4. **Do 'Review/clean up the records' steps below**


**Run scripts:**
-  python3 mysite/manage.py populateLivingBool  (update people born within 100 years and no death info to living=true)
-  python3 mysite/manage.py populateBirthYear   (additional birth year field helps comparison while we have dates and notes)
-  python3 mysite/manage.py populateDirectFamilyNumbers 17 (number each family that doesn't already have one, passing the number for the root family to start)
-  python3 mysite/manage.py populateUniqueIds  (populate unique IDs for each person record that doesn't already have one)

**Populate unique IDs back onto ancestry.com:**
- using the output of the previous command, for any new person records where we gave a unique ID, save that value to the corresponding person in your source gedcom tree (on ancestry.com, it's an "Also known as" fact). That way subsequent imports recognize that record as matching the record in your tree, and no new record will be added. 

# Subsequent times
Update your data: 
1. On your tree, populate family numbers if any new family records have been added: python3 mysite/manage.py populateDirectFamilyNumbers 17 (TODO, put starting family into a variable)
2. populate unique ID for any people added since the last import: python3 mysite/manage.py populateUniqueIds
3. In that output of updated people, for any of them who exist in your ancestry.com tree, save their value as an AKA fact

Prep the import: 
1. Export your tree from ancestry.com, and save gedcom file into the location specified above
2. Do a local test run in case there are any issues (field values saved that are too long so we need to update to accommodate it, etc)
3. make your gedcom file available in production (push code change or put it there a different way)

Do the import: 

0. In django admin, make sure all People and Families are already marked as Reviewed (so the new ones will be clear after the import)
1. Do the import in production: python3 mysite/manage.py importgedcom test_file.ged
2. **Do the 'Review/clean up the records' steps below**
3. If you imported new people: 
- populate birth year for them: python3 mysite/manage.py populateBirthYear 
- populate living bool for them: python3 mysite/manage.py populateLivingBool
- populate unique IDs for them: python3 mysite/manage.py populateUniqueIds 
- save those values into their records in ancestry.com for next time 

Note: If you find any people who already exist and just didn't have their AKA fact populated in the gedcom file, you'll want to add it and consider grabbing an updated export file at the end. 


# **Review/clean up the records:**
Newly-imported person and family records will show "Reviewed = No"
1) for new person records (reviewed=no), check/do the following: 
- check that there isn't already a person for them (with missing gedcom_uuid)- delete if dupe, and make sure to fill gedcom_uuid in source/gedcom file before importing again
- check for middle/last names living in the first name field from ancestry.com, edit display name if desired, remove any ancestry.com placeholders for unknown last names (UNBEKANNT)
- set the person's branch(es)
- Check Birthplace for any needed cleanup (those can be long on Ancestry)
- fill in their origin family if known but not populated
- update other fields like hidden, adopted, show on landing page, living bool (though that will also be checked/updated by script afterward)
- if/when record is all set, update reviewed=yes (will enable its display)

2) for new family records (reviewed=no), check/do the following: 
- check that there isn't already a family for those two spouses (delete if dupe)
- set the family's branch(es), and Original family value (probably 'no')
- if marriage date note has a full date, put it into the marriage date field
- update reviewed=yes when the record is all set, so it can be included

