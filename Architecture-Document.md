# Software Architecture Document

## Version History

Version | Author | Modification | Modification Date
------- | ------ | ------------ | -----------------
v0.1 | Lucas Amoêdo | Create Document | 26/03
v0.2 | Lucas Amoêdo, Flávio, Antônio | Elaborate Use Case Diagram | 26/03
v0.3 | Lucas Amoêdo | Elaborate logical view diagram | 26/03

## 1. Introduction

### 1.1 Purpose

This document describes the overall architecture of the TechVet application. It is intendend to guide the developers during the software's implementation, as well as to situate any other stakeholder to the system's architecture.

### 1.2 Scope

This document describes the entirety of the TechVet system, in an architectural point of view. It denotes the application's Use Cases and Class Diagrams, as well as its Logical View.

### 1.3 Definitions, Acronyms and Abbreviations

See the Glossary for term's definitions.

### 1.4 References

TODO (if needed)

## Use Case View

Following is the Use Case Diagram of the TechVet application.

![TechVet Use Case Diagram](http://i.imgur.com/AdgxeJd.png)

The Atendant actor is an authorized employee, who interacts with a pet owner, inserting relevant information into the system.

Identifier | Use Case | Brief Description
---------- | -------- |------------------
UC01 | Maintain Owner| This use case allows the user to manage an Owner. This includes registering, consulting, editing and archiving an owner.
UC02 | Maintain Patient | This use case allows the user to manage a Patient. This includes registering, editing, consulting and archiving a patient.
UC03 | Maintain Clinical Record | This use case allows the user to manage Clinical Records. This includes registering, editing, consulting, archiving and selecting the type of the Clinical Record.
UC04 | Evaluate Owner | This use case allows the user to evaluate an Owner, according to his or hers payment consistency.
UC05 | Maintain Bath and Clip Sheet | This use case allows the user to manage Bath and Clip Sheets. This includes registering, consulting and editing Bath and Clip Sheets.
UC06 | Consult Immunization Schedule | This use case allows the user to visualize the dates shceduled for vaccination.
UC07 | Visualize Hospitalization | This use case allows the user to consult the the clinic's hospitalization service, and hospitalized animals.
UC08 | Generate Recipe | In this use case the system generates a text file with the medication prescripted by the veterinarian.
UC09 | Generate Referral | In this use case the system generates an exam referral, if that exam is not performed by the clinic.
UC10 | Generate Complete Report | In this use case the system generates a report, in text file format, containig all the information of the attendance, once it is done.
UC11 | Load Exam File | This use case allows the user to perform an upload to the application of a text file containing the results of an exam.

## Logical View

![Logical View Packages](http://i.imgur.com/etifmR5.png)

![Logical View Overall](http://i.imgur.com/bZH3Y7K.png)



