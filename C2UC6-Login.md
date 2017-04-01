---
**Version 0.1**  
---
  
## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     | Luiz Guilherme / Antonio | Document created and C2UC18 added             | 01/04 |
 

## C2UC6 - Login
### 1. Brief Description
This use case allows the user to enter the system through their user and password.
### 2. Actors
2.1 Administrator or Clinic Woker
### 3. Preconditions
The user must be registered in the system and can not be logged in.
### 4. Basic Flow of Events
1. This use case begins when the user open the Login Page in the system.
1. The system shows sign in formulary with username field, password field and a captcha.
1. The user fills his username and password.
1. The user resolves the captcha.
1. The system validates the captcha and enables the log in button.
1. The user press the sign in button.
1. The system validates the username and password.
1. The system logs in the user.
 
### 5. Alternative Flow
#### 5.1 Captcha not valid
If in the step 5 of the Basic Flow the user doesn’t resolve the captcha correctly:

1. The user returns to the Step 4 of the Basic Flow and the system displays an error message.

#### 5.2 Username invalid/not registered or password invalid
If in the step 7 of the Basic Flow the user doesn’t full fill the username and/or password correctly:
1. The user returns to the Step 3 of the Basic Flow and the system displays an error message.

### 6. Post-conditions
#### 6.1. Successful Completion
The clinic worker or administrator was successfully registered and the system logs were successfully updated.

#### 6.2. Failure Condition
The logs have been updated accordingly.

### 7 Special Requirements
[SR:C2UC18-1] -  The System shall keep a log with the Administrator that performed the registration, the clinic worker or administrator that was registered, the date and time of the registration.
SR: Special Requirement.

