
## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     | Adailson | Document created; main topics written                       | 08/05 |  
| 0.2     | Adailson | Introduction developed                       | 09/05 | 
| 0.3     | Adailson | Relationships created                       | 09/05 | 

## 1. Introduction  

  This document have intention in the to show the Entity-relationship model and the diagrams supported of Project Techvet. Primarily, it's reported as abstracted entities make up the ER of business context, secondly it's found the relationships of entities of business context and finally it's described the diagrams draw for a SQL implementation in to MySQL database.

## 2. Entity–relationship model

### 2.1 Entities 


| Entities| Attributes   | 
| ---     | ---      |                                                        
| OWNER      | **id**, cpf, ownerName, ownerLastName, phoneNumber, zipCode, publicPlace, addressNumber, neighborhood, complement, city, district| 
| PACIENT      | **id**, patientName, species, breed, size, gender, birthday, coat| 
| USER | **id**, userFullName, userName, userPassword| 
| BATHGROOMING | **id**, service| 
| CLINICALRECORD | **id**, anamnesis, veterinarian, clinicalHistory, diagnosis, patientTemperature, capillaryFill, patientPulse, mucosasApparent, patientRespiratoryRate, patientHeartRate, patientWeight| 

### 2.2 Relationship
  
| Relationship| Description   | Cardinality|
| ---     | ---      |      ---      |                                                    
| OWNER **has** PACIENT | An owner can have several patients, while a patient may be an owner| **1:N**| 
| PACIENT **has** CLINICALRECORD | A patient may have multiple clinical records, while a clinical record may be only one patient.| **N:1**| 
| PACIENT **has** BATHGROOMING | A patient may have multiple services of bath and grooming, while a service of bath and grooming may be only one patient.| **N:1**| 
| USER **register** USER | A user may register multiple users, while a user may be register only one user.| **1:N**| 

  
## 3. Entity–relationship diagram
  
### 3.1 Conceptual diagram

### 3.2 Logical diagram