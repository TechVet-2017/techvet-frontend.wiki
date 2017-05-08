
## Version History  
  
| Version | Author   | Modification                                                | Date  |  
| ---     | ---      | ---                                                         | ---   |
| 0.1     | Adailson | Document created; main topics written                       | 08/05 |  

## 1. Introduction  
  [...]
    
## 2. Entity–relationship model

### 2.1 Entities 

OWNER = (**id**, cpf, ownerName, ownerLastName, phoneNumber, zipCode, publicPlace, addressNumber, neighborhood, complement, city, district)

PACIENT = (**id**, patientName, species, breed, size, gender, birthday, coat)

USER = (**id**, userFullName, userName, userPassword)

BATHGROOMING = (**id**, service)

CLINICALRECORD = (**id**, anamnesis, veterinarian, clinicalHistory, diagnosis, patientTemperature, capillaryFill, patientPulse, mucosasApparent, patientRespiratoryRate, patientHeartRate, patientWeight)

### 2.2 Relationship
  
OWNER – possui – PACIENT
Um proprietário pode possuir vários pacientes, enquanto um paciente só pode ser de um proprietário.
Cardinalidade **1:n**

PACIENT – possui – CLINICALRECORD
Um paciente pode possuir um único registro clínico, enquanto um registro clínico pode ser de vários veículos.
Cardinalidade **n:1**

  
## 3. Entity–relationship diagram
  
### 3.1 Conceptual diagram

### 3.2 Logical diagram