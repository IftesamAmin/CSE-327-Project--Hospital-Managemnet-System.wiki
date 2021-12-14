### Use Case Name: Register

**Actor:** Patient

**Scenario:**

1. Input user unique id and password or else it won’t be saved into the database

2. Check user id and password (user authentication)

3. Save id and password (Cookies)

**Exception:**

1. Required page not found
2. No database connection

**Precondition:**

1. URL of login page from web browser
2. User must enter the unique id (phone number) to register
**Post Condition:**

1. Successful- Logging in to the system
2. Unsuccessful – Stay in same page showing error message




Use Case Name: Log In

Actor: Admin, Doctor, Doctor Assistant, Patient, Emergency Service provider

Scenario:

Input user Id and password to log in
Log in successfully
If any user except patient Login after three months, then he has to answer some security question to verify himself
Recover password
After login go to profile page
Exception:

No account associated with the provided user Id
Required page not found
No Database connection
Pre-Condition:

Visit hospitals Log In page from the browser
Patient has to register to the hospital first to log in
Doctor, Doctor Assistant, Emergency service provider have to added by the Admin first
Post-Condition:

Successful- Log in successfully
Unsuccessful- Not loading the profile or stay in the same page
Exception- Ask to enter Id, password again or stuck at the same page


Use Case Name: Take Appointment

Actor: Patient

Scenario:

Log in to the system
Search doctor by department name, doctor name
Select appointment date and time
Confirm appointment
Reschedule time If the patient takes multiple appointments at the same date and time
Exception:

Required page not found.
No database connection
Wrong Password
Pre-Condition:

Valid user id and password
Post-Condition:

Successfully appointment- Take the appointment
Unsuccessful appointment – Show error message



Use Case Name: Find A Doctor

Actor: Patient

Scenario:

User can search department
User can easily get doctor suggestions
User can check doctor information
User can check visiting hour and degree
Exception:

Required page not found
No database connection
Check the department criteria
Department and doctor not found
Precondition:

User must insert the correct department to get the doctor
Post Condition:

Successful- Get the doctor and check profile of the doctor
Unsuccessful- Not found the department and doctor name
Exception- Fail to connect with the database


Use Case Name: Take Emergency Service

Actor: Patient.

Scenario:

Login with valid user id and password.
User can select hospital services according to their needs
User can provide address to get the service from the hospital
Exception:

Required page not found
No database connection
Check available services
Check privacy
Precondition:

Valid user id and password
User must provide his/her address to get the service
Post Condition:

Successful- Get the service
Unsuccessful- Show error message
Exception- Fail to connect with the database


Use Case Name: Manage the Database

Actor: Admin

Scenario:

Log in to his profile.
See Information of any kind of actor.
Add, Delete or block any form of actor.
Update information of the actor according to their request.
Exception:

Required page not found.
No database connection.
Pre-Condition:

Enter the URL in the browser.
Log in to his profile.
Post-Condition:

Successful- Manage the database properly.
Unsuccessful- Fail to make any operation on the database.
Exception- Command undone or fail to make change in the database.


Use Case Name: Manage Appointment

Actor: Doctor Assistant

Scenario:

Log in to his profile.
Check his doctor’s appointment list.
Clear particular appointment or appointment list.
Change serial number of the appointment for emergency purpose.
Exception:

Fail to change the serial number.
Required page not found.
No database connection.
Pre-Condition:

Actor must be added by the admin first.
Actor must be appointment to a doctor.
Enter the URL in the browser.
Log in to his profile.
Post-Condition:

Successful- Manage the appointment list properly.
Unsuccessful- Fail to manage the appointments.
Exception- Ask to enter Id, password again or stuck at the same page.


Use Case Name: Check Appointment

Actor: Doctor

Scenario:

Log in to the system
Check patient previous health record
Check patient appointment list
Exception:

Required page not found.
No database connection
Wrong Password- show the message to provide the correct id and password
Pre-Condition:

Valid user id and password
Post-Condition:

Successfully appointment- Take the appointment
Unsuccessful appointment – Show error message
Exception- Fail to connect with the database


Use Case Name: Maintain own profile

Actor: Doctor

Scenario:

Log in to the system
Check the personal information
Request to the admin to change office room, visiting hour, visiting time and update degree
Exception:

Required page not found.
No database connection
Wrong password- show the message to input correct id and password
Pre-Condition:

Valid user id and password
Post-Condition:

Successful- view the information and successfully request the admin to update or change information
Unsuccessful- show error message
Exception- Fail to connect with the database



Use case Name: See Request

Actor: Emergency Service Provider.

Scenario:

User can check the request if any patient wants anything.
User will check the list of the services that the hospital provides.
Exception:

Required page not found.
No database connection.
Precondition:

Patients will have to send the services list that they want.
Post Condition:

Successful: Check request from patients.
Unsuccessful: Failed to check the request from patients.
Exception: Stay on the same page if possible.


Use Case Name: Contact Patient

Actor: Emergency service provider

Scenario:

User can see the contact number of the patients who request the emergency service.
User can contact the patients through the contact number.
Exception:

No database connection.
Required page not found.
The number is not valid.
Precondition:

User has a device that is connected to the internet.
The contact number is taken correctly.
Post Condition:

Successful: The user has provided the service to the patients.
Unsuccessful: The user can’t provide the service due to a huge load of patients.
Exception: Stay on the same page if possible.


Use case Name: Proceed Request

Actor: Emergency Service Provider

Scenario:

User has done the necessary steps to provide the emergency service to the patient.
Exception:

No database connection.
Required page not found.
Precondition:

User has the ability to fulfill the demand of the patients.
Post Condition:

Successful: Emergency service has provided.
Unsuccessful: Emergency service can’t be provided due to huge requests.
Exception: Stay on the same page if possible.