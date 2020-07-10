## Important Things to do for implementation -
### 1. Add new Location
- Go to web interface - URL https://app.avniproject.org/ 
- Login with your userid and password.
- Go to [Admin](https://app.avniproject.org/#/admin/).
- Click on Locations from the menu bar.
- Now click on the Create button and create a new location.

### 2. Create new User
- Go to web interface - URL https://app.avniproject.org/ 
- Login with your userid and password.
- Go to [Admin](https://app.avniproject.org/#/admin/).
- Click on Users from the menu bar.
- Now click on the Create button and create a new user.
- If the catchment is not created already for the user please create the catchment first.

### 3. Create new Catchment - 
- Go to web interface - URL https://app.avniproject.org/ 
- Login with your userid and password.
- Go to [Admin](https://app.avniproject.org/#/admin/).
- Click on Catchment from the menu bar.
- Now click on the Create button and create a new catchment.
- In new catchment add all the locations that need to be added.

### 4. Upload bulk locations - 
- Go to the web interface - URL https://app.avniproject.org/ 
- Log in with your user id and password.
- Go to [Admin](https://app.avniproject.org/#/admin/).
- Click on Upload from the menu bar.
- First, download the sample CSV file.
- Go to Download Sample.
- Select the Locations as the type of download and click on Download button.
- Prepare the data in the same format as given in CSV.
- And now, upload that prepared file in the system,
- Go to Upload.
- Select type Locations.
- Click the button CHOOSE FILE and choose the file from your computer.
- And then upload the file by clicking on the UPLOAD button.

### 5. Upload bulk users - 
- Go to the web interface - URL https://app.avniproject.org/ 
- Log in with your user id and password.
- Go to [Admin](https://app.avniproject.org/#/admin/).
- Click on Upload from the menu bar.
- First, download the sample CSV file.
- Go to Download Sample.
- Select the Users and Catchments as the type of download and click on Download button.
- Prepare the data in the same format as given in CSV. 
- And now, upload that prepared file in the system,
- Go to Upload.
- Select type Users and Catchments.
- Click the button CHOOSE FILE and choose the file from your computer.
- And then upload the file by clicking on UPLOAD button.

### 6. Add a new Scheme with eligibility criteria-
- Check this Video - https://drive.google.com/file/d/1KODHEu84NyA5-nUcOVi5lU84vLBHORiP/view?usp=sharing
Or follow the steps given below.
- Go to the web interface - URL https://app.avniproject.org/ 
- Log in with your user id and password.
- Go to Admin.
- Click on Concept from the menu bar.
- Click on the button “New Concept”, at right-hand side above the concept table.
- Put the scheme name as NAME, select NA from the drop-down as the data type
- Click on ADD KEY VALUE. 
- Refer the following table for the key-value - 

| Eligibility Factor| Key used in the scheme Concept | Possible Values |
|-------------------|--------------------------------|-----------------|
| Frequency | recurring | yes/no |
| Local ID | eligibility_criteria_local_id_required | yes/no |
| Gender | eligibility_criteria_gender | All possible answers for gender |
| Age | eligibility_criteria_age_minimum | > age value|
| Age | eligibility_criteria_age_maximum | < age value|
| Marital Status |eligibility_criteria_marital_status | All possible answers of Marital status|
| Aadhar Card | eligibility_criteria_aadhar_card_required | yes/no|
| Bank Account | eligibility_criteria_bank_account_required | yes/no |

- From the table add the key values that are applicable for the scheme and Press the Save Button.
- When user adds any new scheme we need to add the new scheme in four existing concepts (Coded type concepts) related to the social security schemes (Enroll Scheme, Register Scheme, Scheme, Update Scheme).
- Now search for all these 4 concepts one by one.
- First, start with "Scheme" - 
- Search for the concept SCHEME from search option at the top of the page.
- Click on Edit button near Scheme (It is a pen icon In the same row of the Scheme concept )
- Now you will see, there are few options as an answer of this concept and at the end of the answer list there is an option ADD NEW ANSWER.
- Click on Add New Answer and search for the scheme, you have just created and select that as the new answer.
- Click on Submit to save the new scheme.
- Repeat this for the other three concepts also - Enroll Scheme, Register Scheme and Update Scheme.
