---
**Version 0.1**  
---

## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     |Lucas Amoêdo/ Antonio | Document created and C1UC3 added             | 02/04 |

## C1UC3 - Maintan Clinical Record 

### 1. Brief Description

This use case allows the user to manage Clinical Records. This includes registering, editing, consulting, archiving and selecting the type of the Clinical Record.

### 2. Actors

1. Administrator
1. Attendant
1. asd
1. 213

### 3. Preconditions

The actor must be logged in in the system and there must be at least one registered patient.

### 4. Basic Flow of Events

1. This use case begins when the user is visualizing a patient's profile and clicks on Vaccination [A01]or Appointment [A02], or pressess Open in Attendance History [A03].
2. The system shows the Clinical Record form.
3. The user can edit [A04] or archive [A05] the Clinical Record.
4. The use case is finished.

### 5. Alternative Flows

#### 5.1. Register Vaccination 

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

#### 5.2. Register Appointment

1. The system shows the Appointment form.
1. The user fills the name of the veterinarian responsible for the attendance.
1. The user fills the disease history of the patient.
1. The user fills the clinical signs of the patient.
1. The user fills the state of hydration of the patient.
1. The user fills the temperature of the patient.
1. The user fills the capillary fill time of the patient.
1. The user fills the pulse of the patient.
1. The user fills the systolic blood pressure of the patient.
1. The user fills the mucosas apparent of the patient.
1. The user fills the respiratory rate of the patient.
1. The user fills the heart rate of the patient.
1. The user fills the weight of the patient.
1. The user fills the procedures with normal appointment.
1. The user fills the observations.
1. The user fills the exam selector.
1. The user fills the informations.
1. The user fills the preliminary medication.
1. The user fills the medication dosage.
1. The user fills the medication frequency.
1. The user presses the Add button.
1. The system saves the medication.
1. The user fills the diagnostic.
1. The user fills the prognostic.
1. The user fills the home specific medication name.
1. The user fills the home specific medication dosage.
1. The user fills the home specific medication frequency.
1. The user presses the save button.
1. The system saves the medication.
1. The user fills the clinic specific medication name.
1. The user fills the clinic specific medication dosage.
1. The user fills the clinic specific medication frequency.
1. The user presses the save button.
1. The system saves the medication.
1. The user presses the save the form button.
1. The system saves the appointment form.
1. The user presses the finalize attendance button.
1. The system finalizes the attendance.
1. The use case is finished.

##### 5.2.1. Appointment Registration Alternative Flow: Adding more Exams

If after step 17 the user presses the Plus button, he goes to step 16.

##### 5.2.2. Appointment Registration Alternative Flow: With Surgery or Hospitalization Procedure

If at step 14 the user chooses surgery as the procedure, the flow is the following:

1. The user fills the observation. 
1. The user fills the veterinary beds.
1. The user fills the entrance date.
1. The user fills the exit prevision date.
1. The user fills the exit date.
1. The alternative flow ends.

The user goes to step 16.

##### 5.2.3. Regesiter Specific Medication Alternative Flow: Without Clinic Medication

If after the step 29 the user decides to not fill the clinical medication form, the user goes to step 35.

##### 5.2.4. Regesiter Specific Medication Alternative Flow: Without Home Medication

If after the step 24 the user decides to not fill the home medication form, the user goes to step 30.

##### 5.2.5. Regesiter Specific Medication Alternative Flow: Adding more Home Medication

If after the step 29 the user presses the Plus button, the user goes to step 25.

##### 5.2.4. Regesiter Specific Medication Alternative Flow: Adding more Clinic Medication

If after the step 34 the user presses the Plus button, the user goes to step 30.

## 5.3. Consult Clinical Record

## 5.4. Edit Clinical Record

## 5.5. Archive Clinical Record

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

