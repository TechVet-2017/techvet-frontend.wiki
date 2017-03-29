---
**Version 0.1**  
---
  
## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     | João Paulo / Adaílson | Document created and C1UC1 added             | 29/03 |  

## C1UC1 - Maintain Owner
### 1. Brief Description
This use case describes how the Clinic Worker uses the System to manage the animals owners records.
### 2. Actors
2.1 Clinic Worker
### 3. Preconditions
The worker needs to be logged in on the system.
### 4. Basic Flow of Events
1. This use case begins when the Worker open the system.
2. C2UC6-Login is performed.
3. The System shows the option to Register a new Owner.
4. The Worker selects the Register New Owner.
5. The System show the form to register a New Owner.
6. The Worker inserts the CPF.
7. The System validates the owner CPF.
8. The Worker inserts the Name, Last Name, Phone and Adress of the Owner.
9. The System presents at the end of the form a choice to Register or Cancel the registration.
10. The Worker selects Register to end the registration.
11. The System asks if the Worker is certain of the registration.
12. The Worker selects Yes and the System return to the screen to list the Owners.
13. The use case ends successfully.

### 5. Alternative Flows

#### 5.1. Invalid CPF

If in the step 6 of the Basic Flow the Worker entered an invalid CPF:

1. An error will appear on the screen, telling that the CPF is invalid.
2. Then the Worker returns to the Step 5 of Basic Flow.

#### 5.2. Duplicated CPF

If in the step 6 of the Basic Flow the Worker entered a duplicated CPF:

1. An error will appear on the screen, telling that the CPF is already on the System.
2. Then the Worker returns to the Step 5 of Basic Flow.

#### 5.3. Incomplete form information 

##### 5.3.1. Missing Name Information
If in the step 8 the Worker didn’t enter with name information and the step 10 of Basic Flow is executed:	

1. The Worker returns to the  Step 5 of the Basic Flow with an error of missing name.

##### 5.3.2. Missing Last Name information
If in the step 8 the Worker didn’t enter with last name information and the step 10 of Basic Flow is executed:

1. The Worker returns to the  step 5 of the Basic Flow with any error of missing last name.

##### 5.3.3. Missing Phone information
If in the step 8 the Worker didn’t enter with phone information and the step 10 of Basic Flow is executed:

1. The Worker returns to the step 5 of the Basic Flow with any error of missing phone.

##### 5.3.4. Missing Address information
If in the step 8 the Worker didn’t enter with address information and the step 10 of Basic Flow is executed:

1. The Worker returns to the step 5 of the Basic Flow with any error of missing address.

#### 5.4. The User canceled the registration
If in the step 10 of the Basic Flow the Worker hits Cancel the registration:

1. The use case returns to the step 3 of Basic Flow and ends.

#### 5.5. The User was not sure of the registration
If in the step 11 of the Basic Flow the Worker decides to not end the registration:

1. The Worker returns to the step 5 of the Basic Flow with all the information previously entered on the screen.

### 6. Post-conditions
#### 6.1. Successful Completion
The owner was successfully registered and the system logs were successfully updated.

#### 6.2. Failure Condition
The logs have been updated accordingly.

### 7 Special Requirements
[SR:C1UC1-1] -  The System shall keep a log with the Worker that performed the registration, the owner that was registered, the date and time of the registration.
SR: Special Requirement.

