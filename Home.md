# TechStack Used
1. Create a ReactJS project using TypeScript
2. Use Material UI (MUI) for UI components

# User Interface
1. Create a form to collect user data.
2. Create the following three sections to collect data from the user
> Section 1 - Personal Details
1. Name
* type - string
* required
* min length - 3
* max length - 20
2. Date of Birth
* type - date
* required 
* maxDate(01/01/2006) - should be 18 years ago from todays date
* minDate - should be 60 years ago from todays date
3. Gender
* type - String
* required
4. Address
* type - string
* optional
* if not null max-length - 50 characters
5. Current Location
* type - integer
* required
* use Pin code - min-length and max-length should be 6, should not start with zero
* or Geolocation API - extract Pin code - min-length and max-length of 6
6. Aadhar Card Number 
* required
* type - integer
* min-length and max-length - 12 should not start with 0 or 1
7. Mobile Number
* required
* type - integer
* pattern - define regular expression to validate phone number
* min-length - 7
* max-length - 15

> Section 2 - Education Qualification
1. Highest Qualification
* optional
* type - string
* dropdown selection - 10th, 12th, Diploma, Undergraduate, Postgraduate, None
2. Certification(optional)
* optional
* file types supported - pdf, jpeg, png
* file size - min size: 1MB, max size: 5MB

> Section 3 - Preferences
1. Job(optional)
* optional
* type - string
* job roles dropdown selection - entry-level, associate, senior, HR
2. Type
* optional
* type - string
* job type dropdown selection - internship, Full-time, Part-time
3. Location
* optional
* type - number
* Pin code -  min-length and max-length should be 6, should not start with zero
4. On-site/Remote
* optional
* type - string
* location selection - On-site, Remote, Hybrid

# Dynamic Form
1. Use JSON schema to make the form dynamic 
2. Validate the data from user using the JSON schema

