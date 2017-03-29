## Version 0.1  
  
| Version | Author           | Modification                     | Date  |  
| ---     | ---              | ---                              | ---   |  
| 0.1     | Flávio / Leonardo| Document created and C1UC2 added | 29/03 |  
  
# C1UC2 - Maintain Patient  
  
### 1. Brief Description  
  
This use case describes how the Clinic Worker uses the System to manage the patient (animals) records.  
  
## 2. Actors  
  
- Clinic Worker  
  
## 3. Preconditions  
  
3.1. The worker needs to be logged in on the system.  
3.2. The worker must have accessed an Owner's page.   
  
## 4. Basic Flow of Events  
  
1. The system shows all of the owner's patients registered.  
2. The system shows an option to register a new patient.  
3. The worker selects the option to register a new patient.  
4. The system shows the patient registration form.  
5. The worker inserts the patient's name, species, race, size, gender, date of birth, fur characteristics and weight.  
6. The system presents an option to either Register or Cancel the registration.  
7. The worker selects the Register option.  
8. The system displays a confirmation message.  
9. The worker confirms the registration.
10. The system lists all the owner's registered patients.  
11. The use case ends successfully.  
  
## 5. Alternative Flows  
  
### 5.1. Worker wishes to update a patient's registration.  
  
If in the step 2 of the basic flow, the worker wishes to update one of the existing registrations:  
  
1. The worker selects the Update option on the desired patient's file.  
2. The system jumps to step 4 of the Basic Flow.  
  
### 5.2. Worker wishes to delete a patient's registration.  
  
If in the step 2 of the basic flow, the worker wishes to delete one of the existing registrations:  
  
1. The worker selects the Delete option on the desired patient's file.  
2. The system displays a confirmation message.  
3. The worker confirms the operation.  
4. The system jumps to step 10 of the Basic Flow.  
  
### 5.3. Worker does not inform all the patient's informations.  

If in the step 6 of the Basic Flow:  
  
1. The system displays an Error message.  
2. The worker returns to step 6 of the Basic Flow.  
  
## 6. Post-conditions  
  
### 6.1. Successful Completion  
  
The patient has been successfully registered and the system logs have been updated.  
  
### 6.2. Failure Condition  
  
The logs have been updated accordingly.  
  
## 7. Special Requirements  
  
[SR:C1UC2-1] - The System shall keep a log with the Worker that performed the registration, the patient that was registered, the date and time of the registration. SR: Special Requirement.