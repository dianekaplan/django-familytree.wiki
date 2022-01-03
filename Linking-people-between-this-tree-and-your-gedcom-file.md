# Initial
[will fill this in]

# After updates
## After you add people in the Django admin: 

Update people born within 100 years (and no death info) to living: 
` python3 mysite/manage.py populateLivingBool `

Populate birthyear field:
` python3 mysite/manage.py populateBirthYear`

Populate direct_family_number for any direct families back, passing the id for your root family (add notes on choosing this)- 
`python3 mysite/manage.py populateDirectFamilyNumbers 17`

Populate unique IDs for person records (for anyone new): 
`python3 mysite/manage.py populateUniqueIds`

Using the output of that command, for any of those people that also exist (or will be added) to your ancestry.com tree, populate an 'also known as' fact for them with that value


## After you import a fresh gedcom file:
python3 mysite/manage.py populateLivingBool

**Manually check imported records:**

For new person: 
- check that there isn't already a person for them (with missing gedcom_uuid)
- if it's an orphan record, link it to its origin family
- check birthdate vs birthdate note
- fill in their family branches
Remove any ancestry placeholders for unknown last names (UNBEKANNT)
For the records you keep, update necessary fields: branch values, hidden, show_on_landing_page, living, and (when all set) reviewed
Check for middle/last names living in the first name field from ancestry

For each family: 
- check that it has two parents
- check that there isn't already a family for those two parents
- note: I've seen a few cases where gedcom has wife & husband mixed up and that interferes with matching
- move marriage date note into date if it’s complete

