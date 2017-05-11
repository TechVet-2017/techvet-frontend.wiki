**Version 0.2**  
---

## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     |Lucas Amoêdo/ Antonio | Document created and C1UC3 added             | 02/04 |
| 0.2     | Antonio Carvalho | Update, search, edit, delete added            | 11/05 |


### 1. Brief Description

This use case allows the user to manage Clinical Vaccination Record. This includes registering, editing, consulting and deleting.

### 2. Actors

1. Administrator
1. Attendant

### 3. Preconditions

The actor must be logged in in the system and there must be at least one registered patient.

### 4. Basic Flow of Events

1. This use case begins when the user is visualizing a patient's profile and clicks on Vaccination [A01]or Appointment [A02], or pressess Open in Attendance History [A03].
2. The system shows the Clinical Record form.
3. The user can edit [A04] or delete [A05] the Clinical Record.
4. The use case is finished.

### 5. Alternative Flows

#### 5.1. Register Vaccination [A01]

1. The system shows the Vaccination Clinical Record form.
1. The user fills the name of the veterinarian responsible for the attendance.
1. The user fills the state of hydration of the patient.
1. The user fills the temperature of the patient.
1. The user fills the capillary fill time of the patient.
1. The user fills the pulse of the patient.
1. The user fills the systolic blood pressure of the patient.
1. The user fills the mucosas apparent of the patient.
1. The user fills the respiratory rate of the patient.
1. The user fills the heart rate of the patient.
1. The user fills the weight of the patient.
1. The user fills the vaccination application date.
1. The user fills the vaccination name.
1. The system automatically fills the return date according to the vaccination name.
1. The user fills the vaccination laboratory.
1. The user presses the save button.
1. The system saves the vaccination registration.
1. The user fills the vermifugation application date. 
1. The user fills the vermifuge name.
1. The system automatically fills the weight of the patient.
1. The user fills the vermifuge dosage.
1. The user selects the vermifuge dosage measure unit. 
1. The user fills the return date.
1. The user presses the save button.
1. The system saves the vaccination registration.
1. The user presses the Finalize Attendance.
1. The system saves the clinical record.
1. The use case is finished. 

##### 5.1.1. Register Vaccination Alternative Flow: Without Vermifugation

If after the step 17 the user decides to not fill the vermifugation form, the user goes to step 26.

##### 5.1.2. Register Vaccination Alternative Flow: Without Vaccination

If after the step 11 the user decides to not fill the vaccination form, the user goes to step 18.

##### 5.1.3. Register Vaccination Alternative Flow: Adding more Vaccinations

If after the step 17 the user presses the Plus button, the user goes to step 12.

##### 5.1.4. Register Vaccination Alternative Flow: Adding more Vermifugations

If after the step 25 the user presses the Plus button, the user goes to step 18.

#### 5.2. Consult Vaccination [A03]

If in the step 1 of the basic flow, the worker wishes to search an existing register:

The worker select the clinical record ID that he wants to see. The system open the clinical record form. The user case ends.

#### 5.3. Edit Vaccination [A04]

If in the step 3 of the basic flow, the worker wishes to update one of the existing registrations:

1. The worker selects the Update option on the desired clinical record.
2. The system jumps to step 1 of the register vaccination.

#### 5.4. Delete Vaccination [A05]

If in the step 3 of the basic flow, the worker wishes to delete one of the existing registrations:

1. The worker selects the Delete option on the desired clinical record.
1. The system displays a confirmation message.
1. The worker confirms the operation.
1. The user case ends.

### 6. Invalid Alternative Flows

#### 6.1. Invalid Text Fields

The fields: veterinarian, lymph nodes, vermifuge can not receive numbers.
The fields: temperature, systolic blood pressure, heart rate, respiratory rate, capilary fill time, weight, date, application date, return date vermifugation dosage, entrance date, exit prevision date and exit date can not receive letters.

#### 6.2. Incomplete Form Information 

##### 6.2.1. Missing Veterinarian Attendance Name

If at step 22 of the Register Vaccination Alternative Flow or the step 36 of the Register Appointment Alternative Flow the veterinarian attendance name is missing, the user goes to step 2 and then goes back to step 22 or 36, respectively.

##### 6.2.2. Missing At Least One Vaccination or Vermifugation Registration

If at step 22 there is no vaccination nor vermifugation registered, the user goes to step after step 11.

##### 6.2.3. Missing Information in Vaccination or Vermifugation Registration

If at step 22 there are any missing field information in either vaccination or vermifugation registration, the user goes back to the step of the field he missed to fill.

##### 6.2.4. Missing Procedure Information

If at step 35 the procedure is not filled, the user goes to step 14.

### 10. Post-conditions

### 6. Invalid Alternative Flows

#### 6.1. Invalid Text Fields

The fields: veterinarian, lymph nodes, vermifuge can not receive numbers.
The fields: temperature, systolic blood pressure, heart rate, respiratory rate, capilary fill time, weight, date, application date, return date vermifugation dosage, entrance date, exit prevision date and exit date can not receive letters.

#### 6.2. Incomplete Form Information 

##### 6.2.1. Missing Veterinarian Attendance Name

If at step 22 of the Register Vaccination Alternative Flow or the step 36 of the Register Appointment Alternative Flow the veterinarian attendance name is missing, the user goes to step 2 and then goes back to step 22 or 36, respectively.

##### 6.2.2. Missing At Least One Vaccination or Vermifugation Registration

If at step 22 there is no vaccination nor vermifugation registered, the user goes to step after step 11.

##### 6.2.3. Missing Information in Vaccination or Vermifugation Registration

If at step 22 there are any missing field information in either vaccination or vermifugation registration, the user goes back to the step of the field he missed to fill.

##### 6.2.4. Missing Procedure Information

If at step 35 the procedure is not filled, the user goes to step 14.
