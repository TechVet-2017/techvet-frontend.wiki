---
**Version 0.1**  
---
  
## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     | Luiz Guilherme / Antonio | Document created and C2UC18 added             | 01/04 |  

## C2UC18 - Maintain User
### 1. Brief Description
This use case describes the management of all the users in the system.
### 2. Actors
2.1 Administrator
### 3. Preconditions
The administrator must be logged in the system 
### 4. Basic Flow of Events
1. This use case begins when the administrator open the Control Panel in the System.
1. The Control Panel shows the option to Register a new Clinic Worker or a new Administrator.
1. The Administrator selects the Register New Clinic Profile.
1. The Control Panel shows the form to register a New Profile.
1. The Administrator inserts a profile type (clinic worker or administrator)
1. The Administrator inserts the user complete name.
1. The Administrator inserts a unique username (to sign in).
1. The Administrator inserts a 8-character alphanumeric password.
1. The Administrator inserts a 8-character alphanumeric password confirmation.
1. The Control Panel presents at the end of the form a choice to Register or Cancel the registration.
1. The Administrator selects Register to end the registration.
1. The Control Panel asks if the Administrator is certain of the registration.
1. The Administrator selects Yes.
1. The Control Panel validates the registration and returns to the screen to system list of Clinic Workers and Administrators.
1. The use case ends successfully.

### 5. Alternative Flows

#### 5.1. Invalid User Complete Name
If in the step 6 of the Basic Flow, the Administrator entered an invalid user complete name:

1. An error will appear on the screen, telling that the name is invalid.
2. Then the Administrator returns to the Step 6 of Basic Flow.

#### 5.2. Invalid username
If in the step 7 of the Basic Flow, the Administrator entered an invalid username:

1. An error will appear on the screen, telling that the username is invalid.
2. Then the Administrator returns to the Step 7 of Basic Flow.

#### 5.3. Duplicated username
If in the step 7 of the Basic Flow, the Administrator entered an duplicated username:

1. An error will appear on the screen, telling that the username is already registered.
2. Then the Administrator returns to the Step 7 of Basic Flow.


#### 5.4. Invalid password
If in the step 8 of the Basic Flow, the Administrator entered an invalid password:

1. An error will appear on the screen, telling that the password is invalid.
2. Then the Administrator returns to the Step 8 of Basic Flow.


#### 5.5. Password not equal to confirmation password
If in the step 8 or 9 of the Basic Flow, the Administrator entered a password that don't match:

1. An error will appear on the screen, telling that the password is not equal to confirmation password.
2. Then the Administrator returns to the Step 8 of Basic Flow.

#### 5.6. Incomplete form information 
##### 5.6.1. Missing User Complete Name Information
If in the step 6 the Worker didn’t enter with complete name information and the step 14 of Basic Flow is executed:	

1. The Administrator returns to the Step 6 of the Basic Flow with an error of missing complete name.

##### 5.6.2. Missing Username information
If in the step 7 the Worker didn’t enter with username information and the step 14 of Basic Flow is executed:

1. The Worker returns to the step 7 of the Basic Flow with any error of missing username.

##### 5.6.3. Missing Password information
If in the step 8 the Worker didn’t enter with password information and the step 14 of Basic Flow is executed:

1. The Worker returns to the step 8 of the Basic Flow with any error of missing password.

##### 5.3.4. Missing Password Confirmation information
If in the step 9 the Worker didn’t enter with password confirmation information and the step 14 of Basic Flow is executed:

1. The Worker returns to the step 9 of the Basic Flow with any error of missing password confirmation.

#### 5.4. The Administrator canceled the registration
If in the step 13 of the Basic Flow the Worker hits Cancel the registration:

1. The use case returns to the step 4 of Basic Flow and ends.

#### 5.5. The Administrator was not sure of the registration
If in the step 13 of the Basic Flow the Worker decides to not end the registration:

1. The Administrator see all the information previously entered on the screen.

### 6. Post-conditions
#### 6.1. Successful Completion
The clinic worker or administrator was successfully registered and the system logs were successfully updated.

#### 6.2. Failure Condition
The logs have been updated accordingly.

### 7 Special Requirements
[SR:C2UC18-1] -  The System shall keep a log with the Administrator that performed the registration, the clinic worker or administrator that was registered, the date and time of the registration.
SR: Special Requirement.

